---
title: "Four Wasm Components on a Cortex-M4F, Without a Runtime"
author: "Christof Petig"
date: "2026-12-07"
github_name: "cpetig"
excerpt_separator: <!--end_excerpt-->
---

As far as I know, the only widely known way to run WebAssembly components on a microcontroller today is Wasmtime. The components are translated to Pulley bytecode on the host and run by the Pulley interpreter on the device. That needs a few hundred KB of flash for the runtime (measured below), and an interpreter is slower than native code.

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

![The four components are composed by wac into one component. meld fuses it into one core module, synth compiles that to a Thumb-2 object, which is linked into the Embassy firmware. The composed component also runs in Wasmtime, on the host and with Pulley on the board, the core module also in wasmi on the board.](../images/wasm-components-cortex-m4f-pipeline.svg)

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

With scalar interfaces meld can wire all eight calls between the components directly, without copying anything. `--share-stack` places the four components next to each other in one memory, sized by what they actually use instead of one 64 KiB page each, and gives them a single shadow stack (sound here, because the components call each other strictly one at a time). `--memory-page-size 1` declares this memory with the [custom page sizes](https://github.com/WebAssembly/custom-page-sizes) proposal, so it is exactly 27,232 bytes instead of a whole 64 KiB page. synth then emits a bounds check against the memory size for every load and store. The result is 19.4 KB of Thumb-2 code, with one global symbol per exported function, e.g. `wasm-embedded:monitors/monitors@0.1.0#temp`.

### How one memory replaces four

Merging memories is the part of meld that changes the most, so here is what it does. A component's code computes addresses as if its memory started at 0. meld can only move a component to another place in a shared memory if it knows which constants in the code and the data are addresses. A finished module doesn't say that, but `wasm-ld` keeps the information when it is called with `--emit-relocs`. meld reads these relocations and adds the component's base address to every address constant, in the code as well as in pointers within the data segments. Pointers computed at run time start from these constants, so they end up in the right place too. Nothing is translated at run time: The fused module accesses memory exactly like each component did before, only at a different offset. Tables are not merged, each component keeps its own (here a single entry each, which is never called).

The price is isolation. The module as a whole is still sandboxed, but within it any component can read and write the memory of the others, e.g. through a wrong index. Every component also has to be built with relocations, and in this mode they share one shadow stack, which I have to size by hand. meld's own design notes treat one memory per component (`--memory multi`) as the isolating mode and the shared memory as a secondary mode for small devices ([ADR-4](https://github.com/pulseengine/meld/blob/main/safety/adr/ADR-4-inter-component-isolation-model.md), [ADR-6](https://github.com/pulseengine/meld/blob/main/safety/adr/ADR-6-shared-memory-address-relocation.md)). I measured both, see below.

## Linking it into Embassy

synth's relocatable code expects three registers to be set by the caller: R11 holds the base of linear memory, R10 its size and R9 the table of globals. The rest is regular AAPCS, so a Rust firmware can call the exports directly, after setting up these registers.

Every load and store is checked against R10 before it touches memory. This is a one-byte load at a constant offset from `r1`, as synth emits it with `--safety-bounds software`:

```text
movw   r12, #0x6a11       @ offset + size of the access
sub.w  r12, r10, r12      @ highest address the access may start at
cmp    r10, r12
bhs    1f
udf    #0                 @ trap: the memory is smaller than the access
1: cmp r1, r12
bls    2f
udf    #0                 @ trap: out of bounds
2: movw r12, #0x6a10
add.w  r12, r1, r12
ldrb.w r2, [r11, r12]
```

The checks cost about 2% here. With `--safety-bounds mpu` synth leaves them out and the firmware has to program the MPU instead. synth also compiles modules with several memories: Memory 0 is at R11, every further memory at an address fixed by the linker, with its own size for the checks. Rust can't reserve R10 and R11 for the whole program, so every call goes through a small trampoline which saves the caller's values and restores them afterwards:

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

The firmware also contains references:

- the same Rust code compiled natively;
- the same fused module, translated to C by [wasm2c](https://github.com/WebAssembly/wabt/tree/main/wasm2c) (wabt 1.0.36) and compiled by clang 22, with explicit bounds checks (no guard pages on a microcontroller);
- the same fused module with one memory per component (`meld --memory multi`), also compiled by synth;
- the fused module in [WAMR](https://github.com/bytecodealliance/wasm-micro-runtime) 2.4.6, compiled ahead of time by `wamrc` (running from flash or copied to SRAM) and with its fast interpreter;
- the fused module, interpreted by [wasmi](https://github.com/wasmi-labs/wasmi) 2.0.5;
- the composed component itself, unfused, in Wasmtime's no_std runtime with the Pulley interpreter. A small host tool precompiles it to `pulley32` bytecode, and the firmware uses it in place from flash.

Every input goes to all engines, their results are compared on every call, and each call is timed with the Cortex-M cycle counter. At boot a benchmark of 1,000 recorded temperature readings runs through them. No mismatch so far. WAMR is only part of this boot benchmark, in separate phases of the same firmware image, because it doesn't fit into SRAM together with wasmi.

On the host a second test feeds 30,000 random operations over several simulated nights to the composed component in Wasmtime 51, the fused module in wasmi and the native code, and checks that every alert type actually fires. This test was worth writing: It found that meld 0.76 doesn't relocate the components' stack pointers when it merges them into one memory without `--share-stack`. Whether that corrupts anything depends on the order of the components in the composition. Two out of three orders computed wrong results, on the host and on the board. With `--share-stack` meld places the stack explicitly, and all orders agree with Wasmtime.

Average cycles per temperature reading at 168 MHz, all from one build:

| | runs | cycles | x native |
|---|---|---|---|
| native Rust | the Rust code | 13,948 | 1 |
| WAMR AoT, code in SRAM | the fused module | 18,992 | 1.4 |
| WAMR AoT, code in flash | the fused module | 27,728 | 2.0 |
| wasm2c + clang `-Os` | the fused module | 30,846 | 2.2 |
| synth AoT | the fused module, one memory | 43,978 | 3.2 |
| synth AoT | the fused module, one memory per component | 56,984 | 4.1 |
| wasmi | the fused module | 181,552 | 13.0 |
| WAMR fast interpreter | the fused module | 226,093 | 16.2 |
| Wasmtime with Pulley | the composed component | 631,968 | 45.3 |

These numbers move by up to about 20% from build to build, even for identical wasm, because the code placement in flash interacts with the F4's flash accelerator (in another build synth's code took 51,341 cycles). Compare rows of one build, not across builds.

**Isolation costs 14 to 30% here**, depending on the build. With one memory per component every component keeps its own stack, so the four memories need 30,240 bytes instead of 27,232, and synth loads the addresses of the memories other than memory 0 from a constant pool. The code grows from 19.4 to 22.3 KB. meld's `--memory-page-size 1` currently only applies to the merged memory, so I shrank each memory to its used size with a small script (sound here, because the components never grow their memory).

WAMR's AoT code is the fastest wasm here, with software bounds checks and stack checks on. `wamrc` is based on LLVM. Run from flash, like the native code and the other compiled engines, it takes 2.0 times native, a bit faster than wasm2c. Copied to SRAM it comes within 1.4 times of native code, but that comparison favours WAMR, because SRAM has no wait states, and it needs more RAM. WAMR runs core modules, so it also gets the module meld fused. It has no custom page sizes, but it shrinks a memory which never grows to the used size on its own, so it checks against the same 27,232 bytes.

wasm2c with clang is 1.4 to 1.7 times faster than synth on the same module, its code is larger (27.8 KB at `-Os`). clang keeps values in registers and optimises the checks together with the surrounding code (each is a compare and a branch against the memory size), while synth's `--relocatable` path uses a straightforward instruction selector, which keeps many values on the stack and computes every check from scratch. wasm2c also counts the call depth in every function, which synth doesn't.

So synth isn't the fastest option today. For a fused core module both WAMR and wasm2c are good choices. What synth offers is the embedding: Code that addresses memory and globals relative to registers, an object to link without any runtime (WAMR's AoT runtime takes 74 KB of flash), the multi-memory and MPU support, and the work towards components with async interfaces described below.

Wasmtime has a disadvantage here: The composed component has four memories of one 64 KiB page each, which don't fit into the 192 KiB of internal SRAM, so Wasmtime's heap is in the external SDRAM. With wasmi moved to SDRAM as well, wasmi takes 262,764 cycles, so Pulley is about 2.4 times slower than wasmi on this workload. Pulley also runs the unfused component, including the canonical ABI calls between the components.

And the cost in memory:

| | flash | RAM |
|---|---|---|
| firmware without interpreters (Embassy, LCD, defmt, native reference, AoT components) | 84.8 KB | |
| of which the AoT components | 19.4 KB code + 13 KB data segments | 27.2 KB linear memory |
| wasm2c + clang `-Os`, same module | 27.8 KB code | 27.2 KB linear memory |
| WAMR AoT from flash, in addition | 74 KB runtime + 33.8 KB AoT file | 41 KB heap |
| WAMR AoT in SRAM, in addition | 74 KB runtime + 35.1 KB AoT file | 94 KB heap |
| WAMR fast interpreter, in addition | 92 KB runtime + 25.5 KB wasm | 75 KB heap |
| wasmi, in addition | 600 KB | 95 KB heap |
| Wasmtime with Pulley, in addition | 418 KB runtime + 48.6 KB precompiled component | 325 KB heap |

WAMR is built with clang `-Os` in a minimal configuration, its heap figures include the linear memory and 8 KB of wasm stack. wasmi is version 2.0.5 with the features `stable`, `validate` and `auto-dispatch`. Wasmtime is a current development build (53.0.0-dev) with only `runtime`, `component-model` and `pulley`, configured for no virtual memory and no signals, and with Pulley's SIMD opcodes compiled out as the [minimal build guide](https://docs.wasmtime.dev/examples-minimal.html) suggests. With `opt-level = "z"` its runtime shrinks to 359 KB. Both are built with `opt-level = "s"` otherwise, and I didn't try harder to slim them down, so take these numbers with a grain of salt. Start-up is in Wasmtime's favour: It only deserializes and instantiates the precompiled component (11 ms), while wasmi compiles the module at boot (56 ms).

Splitting the code into components costs little: The fused components and the same code as one core module are within the build-to-build variation. One layout was consistently slower, with the temperature component placed after the others. In its disassembly many address constants of that component no longer fit into an instruction. Some of the details are already reported upstream ([synth#1828](https://github.com/pulseengine/synth/issues/1828): `memory.copy` and `memory.fill` are lowered to byte loops), so there is room for improvement without changing anything on the firmware side.

## What is still open

**Isolation between components.** One memory per component works and costs 14 to 30% (above). Protecting each memory with the MPU, so that the checks can go, is the next step.

**Stack sizes.** The shared shadow stack is sized by hand: 12 KiB for the temperature component, because wohl's monitor state is constructed on the stack, plus 1 KiB for the hub which calls it. meld warns about this, as it can't prove the bound itself.

**The stack pointer bug** described above should be fixed in meld ([meld#755](https://github.com/pulseengine/meld/issues/755)). Until then `--share-stack` is the safe choice for a shared memory.

**Zero data.** meld needs relocation information to move the components within the shared memory (`--emit-relocs`). With it, `wasm-ld` writes the zero-initialized `.bss` as explicit data segments. Most of the 13 KB of data segments are zeros, which costs flash and, in wasmi, heap.

**synth version.** synth 0.91 can't pass 64-bit values in register pairs to internal calls ([synth#929](https://github.com/pulseengine/synth/issues/929)), which wohl's timestamps need, so I use synth from its main branch until 0.92 is released. synth's worst-case execution time analysis supports the Cortex-M4 but not yet the M4F ([synth#1829](https://github.com/pulseengine/synth/issues/1829)), although both execute the same integer code.

**Asynchronous components.** wohl's own components use WASI 0.3 style asynchronous exports with lists and records. With two changes outside the components' code (the WIT functions marked `async`, a `no_std` stand-in for `Mutex`, [wohl#140](https://github.com/pulseengine/wohl/issues/140)) they already run on the board: meld fuses them with one memory each, synth compiles them, and the firmware provides the async built-ins (`task.return`, `context.get/set`). This is enough because wohl's functions never actually wait. It takes about 100,000 cycles per reading with the memories in SDRAM, and agrees with the native code on every call. Components that really wait need a scheduler on the device, and meld and synth still have open points ([meld#756](https://github.com/pulseengine/meld/issues/756), [meld#757](https://github.com/pulseengine/meld/issues/757), [synth#1830](https://github.com/pulseengine/synth/issues/1830)). This is where I would like to go next.

## Try it

You need an STM32F429I-DISC1 (or a similar Cortex-M4F board, with some porting), a nightly Rust toolchain and probe-rs. For the Wasmtime comparison a Wasmtime checkout next to the repository is needed, otherwise build the firmware with `--no-default-features --features wasmi`:

```bash
git clone https://github.com/cpetig/wasm-embedded && cd wasm-embedded
scripts/setup.sh            # pinned meld and synth, wac, wasm-tools, probe-rs
scripts/pipeline.sh         # components -> wac -> meld -> synth
cd firmware && cargo run --release
```

Toolchain used for this post: meld 0.76.0, synth main (`c840aef4`, after 0.91.0), wac-cli 0.12.0, wabt 1.0.36 and clang 22 for wasm2c, WAMR 2.4.6, wit-bindgen 0.63, wasm-tools 1.263.0, wasmi 2.0.5, Wasmtime 53.0.0-dev (`a634bd2ce0`), Embassy (git), Rust nightly 1.102 (2026-11-25).

Thanks to the PulseEngine project for meld, synth and the verified wohl engines, and to the Embassy, WAMR, wasmi and Wasmtime maintainers! For me the nice surprise was how little glue the firmware needs: The components stay ordinary components, built with the usual tools, and the microcontroller only sees a C-like library.
