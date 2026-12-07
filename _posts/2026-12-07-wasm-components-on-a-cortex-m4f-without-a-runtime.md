---
title: "Four Wasm Components on a Cortex-M4F, Without a Runtime"
author: "Christof Petig"
date: "2026-12-07"
github_name: "cpetig"
excerpt_separator: <!--end_excerpt-->
---

As far as I know, the only way to run WebAssembly components on a microcontroller today is Wasmtime. The components are translated to Pulley bytecode on the host, and the Pulley interpreter on the device needs 160 to 300 KB of flash on a Cortex-M4F, depending on the enabled features. That is a lot for a small device, and an interpreter is slower than native code.

I wanted to try the other extreme: No runtime on the device at all. The composition of components is fixed when the firmware is built, so the components can be combined and compiled to native code on the host, and the result is linked into the firmware like a C library. This post describes an experiment on an STM32F429 discovery board, with four components written in Rust, two tools from the [PulseEngine](https://github.com/pulseengine) project and [Embassy](https://embassy.dev) as the operating system. Everything is in [cpetig/wasm-embedded](https://github.com/cpetig/wasm-embedded).
<!--end_excerpt-->

## The application

The [wohl](https://github.com/pulseengine/wohl) project of PulseEngine contains home monitoring engines, written in `no_std` Rust. I took three of them:

- **temp** watches a temperature zone for freezing, overheating and rapid changes.
- **door** watches a door contact, it reports a door left open too long and a door opened at night.
- **alert** decides which alerts are actually sent (subscriptions, deduplication, rate limiting).

Each engine became its own component. A fourth component, **hub**, imports the other three and exports what the firmware calls. The interfaces are deliberately scalar, so the canonical ABI never needs to copy memory or allocate:

```wit
interface alert {
    subscribe: func(zone: u32, alert-type: u8, channel: u8) -> bool;
    dispatch: func(zone: u32, alert-type: u8, time-s: u32) -> bool;
    clear-expired: func(time-s: u32);
}

interface monitors {
    configure: func(freeze-cc: s32, overheat-cc: s32, rate-cc: s32) -> u32;
    temp: func(value-cc: s32, time-s: u32) -> u32;
    door: func(open: bool, time-s: u32) -> u32;
    tick: func(time-s: u32) -> u32;
}

world hub {
    import temp;
    import door;
    import alert;
    export monitors;
}
```

The components are built with `wit-bindgen` for the `wasm32-wasip2` target, so rustc emits components directly. They are `no_std` and import nothing from WASI. Two flags keep the code lean for what follows: `-C relocation-model=static` (the target defaults to position-independent addresses) and `-C link-self-contained=no` (which drops WASI's start-up code). Nothing else in them is specific to microcontrollers.

On the board the internal temperature sensor feeds `temp`, the blue user button plays the door, and the LCD shows the temperature graph, the alerts and a live performance comparison.

![The STM32F429 discovery board running the demo. The LCD shows the temperature graph, the door state, six alert indicators and bars with the cycles per call of native code, AoT-compiled wasm and wasmi.](../images/wasm-components-cortex-m4f-board.jpg)

## From components to Thumb-2

![The four components are composed by wac into one component. meld fuses it into one core module, synth compiles that to a Thumb-2 object, which is linked into the Embassy firmware. The composed component also runs in Wasmtime on the host, the core module also in wasmi on the board.](../images/wasm-components-cortex-m4f-pipeline.svg)

[`wac`](https://github.com/bytecodealliance/wac) composes the four components into one. This composed component is an ordinary component, it also runs in Wasmtime. Then two PulseEngine tools take over:

- [meld](https://github.com/pulseengine/meld) fuses the composition into a single core module. It resolves the imports between the components, generates the adapters for the calls between them and merges their memories.
- [synth](https://github.com/pulseengine/synth) compiles that core module ahead of time into a relocatable ARM ELF object.

```bash
wac plug hub.wasm --plug temp.wasm --plug door.wasm --plug alert.wasm -o composed.wasm
meld fuse --memory shared --share-stack --memory-page-size 1 --exports world \
    -o monitors.wasm composed.wasm
synth compile monitors.wasm --target cortex-m4f --relocatable --all-exports \
    --embedder-data-init --embedder-global-init --safety-bounds software -o monitors.o
```

With scalar interfaces meld can wire all eight calls between the components directly, without copying anything. `--share-stack` places the four components next to each other in one memory, sized by what they actually use instead of one 64 KiB page each, and gives them a single shadow stack (sound here, because the components call each other strictly one at a time). `--memory-page-size 1` declares this memory with the [custom page sizes](https://github.com/WebAssembly/custom-page-sizes) proposal, so it is exactly 27,232 bytes instead of a whole 64 KiB page. synth then emits a bounds check against the memory size for every load and store. The result is 19.9 KB of Thumb-2 code, with one global symbol per exported function, e.g. `wasm-embedded:monitors/monitors@0.1.0#temp`.

## Linking it into Embassy

synth's relocatable code expects three registers to be set by the caller: R11 holds the base of linear memory, R10 its size and R9 the table of globals. The rest is regular AAPCS, so a Rust firmware can call the exports directly, after setting up these registers. Rust can't reserve R10 and R11 for the whole program, so every call goes through a small trampoline which saves the caller's values and restores them afterwards:

```text
synth_call:
    push {r4, r9, r10, r11, ip, lr}
    ldr  r4, =SYNTH_CTX
    ldr  r11, [r4, #0]      @ linear memory base
    ldr  r10, [r4, #4]      @ linear memory size
    ldr  r9,  [r4, #8]      @ globals
    blx  r3                 @ the wasm export
    pop  {r4, r9, r10, r11, ip, pc}
```

This is sound here because the fused module has no imports, so it never calls back into Rust, Embassy schedules tasks cooperatively, and interrupt handlers preserve these registers anyway. The linear memory lives in the F429's 64 KiB core-coupled RAM, separate from everything else. Data segments and the initial values of the globals are extracted by the firmware's `build.rs` and copied in at start-up (synth's `--embedder-data-init` contract). Besides these few lines the AoT path needs nothing from the firmware: No allocator and no runtime.

## Is it correct, and is it fast?

The firmware also contains two references: The same Rust code compiled natively, and the same fused core module interpreted by [wasmi](https://github.com/wasmi-labs/wasmi) 2.0.5. Every input goes to all three engines, their results are compared on every call, and each call is timed with the Cortex-M cycle counter. At boot a benchmark of 1,000 recorded temperature readings runs through all three. No mismatch so far.

On the host a second test feeds 30,000 random operations over several simulated nights to the composed component in Wasmtime 51, the fused module in wasmi and the native code, and checks that every alert type actually fires. This test was worth writing: It found that meld 0.76 doesn't relocate the components' stack pointers when it merges them into one memory without `--share-stack`. Whether that corrupts anything depends on the order of the components in the composition. Two out of three orders computed wrong results, on the host and on the board. With `--share-stack` meld places the stack explicitly, and all orders agree with Wasmtime.

Average cycles per temperature reading at 168 MHz:

| | native Rust | synth AoT | wasmi |
|---|---|---|---|
| four components, fused by meld | 14,699 | 44,716 (3.0x) | 178,040 (12.1x) |
| the same, with temp placed after door and alert | 14,699 | 50,312 (3.4x) | 178,040 (12.1x) |
| the same code as one core module | 14,650 | 42,976 (2.9x) | 175,307 (12.0x) |

And the cost in memory:

| | flash | RAM |
|---|---|---|
| whole firmware without wasmi (Embassy, LCD, defmt, native reference, AoT components) | 84.5 KB | |
| of which the AoT components | 19.9 KB code + 13 KB data segments | 27.2 KB linear memory |
| wasmi, in addition | about 600 KB | 95 KB heap |

The 600 KB for wasmi are for version 2.0.5 with the features `stable`, `validate` and `auto-dispatch`, built with `opt-level = "s"`. I didn't try to slim it down, so take this number with a grain of salt.

The AoT code runs at about a third of native speed. synth's `--relocatable` path currently uses a straightforward instruction selector, which keeps many values on the stack. The bounds checks cost only about 2%. Splitting the code into components costs only 4% for the AoT build, as long as the temperature component comes first in the composition. If meld places it after the other components, the AoT code gets about 13% slower, while wasmi doesn't care. In the disassembly of the slow variant many address constants of the temperature component no longer fit into an instruction. I haven't checked whether this explains the whole difference. The photo above was taken with the slow variant. Some of the details are already reported upstream ([synth#1828](https://github.com/pulseengine/synth/issues/1828): `memory.copy` and `memory.fill` are lowered to byte loops), so there is room for improvement without changing anything on the firmware side.

## What is still open

**Isolation between components.** All four components share one linear memory. The module as a whole is sandboxed, but a misbehaving component could overwrite the state of its neighbours. meld can also keep one memory per component (`--memory multi`). Compiling multi-memory modules for microcontrollers and protecting each memory with the MPU is the next step.

**Stack sizes.** The shared shadow stack is sized by hand: 12 KiB for the temperature component, because wohl's monitor state is constructed on the stack, plus 1 KiB for the hub which calls it. meld warns about this, as it can't prove the bound itself.

**The stack pointer bug** described above should be fixed in meld ([meld#755](https://github.com/pulseengine/meld/issues/755)). Until then `--share-stack` is the safe choice for a shared memory.

**Zero data.** meld needs relocation information to move the components within the shared memory (`--emit-relocs`). With it, `wasm-ld` writes the zero-initialized `.bss` as explicit data segments. Most of the 13 KB of data segments are zeros, which costs flash and, in wasmi, heap.

**Workarounds.** synth 0.91 can't yet pass 64-bit values in register pairs to internal calls ([synth#929](https://github.com/pulseengine/synth/issues/929)), so the components are built with aggressive inlining. synth's worst-case execution time analysis supports the Cortex-M4 but not yet the M4F ([synth#1829](https://github.com/pulseengine/synth/issues/1829)), although both execute the same integer code.

**Asynchronous components.** wohl's own components use WASI 0.3 style asynchronous interfaces with lists and records. Bringing these through meld and synth needs the async canonical built-ins on the device. This is where I would like to go next.

## Try it

You need an STM32F429I-DISC1 (or a similar Cortex-M4F board, with some porting), a nightly Rust toolchain and probe-rs:

```bash
git clone https://github.com/cpetig/wasm-embedded && cd wasm-embedded
scripts/setup.sh            # pinned meld and synth, wac, wasm-tools, probe-rs
scripts/pipeline.sh         # components -> wac -> meld -> synth
cd firmware && cargo run --release
```

Toolchain used for this post: meld 0.76.0, synth 0.91.0, wac-cli 0.12.0, wit-bindgen 0.63, wasm-tools 1.263.0, wasmi 2.0.5, Embassy (git), Rust nightly 1.102 (2026-11-25).

Thanks to the PulseEngine project for meld, synth and the verified wohl engines, and to the Embassy and wasmi maintainers! For me the nice surprise was how little glue the firmware needs: The components stay ordinary components, built with the usual tools, and the microcontroller only sees a C-like library.
