# Open-toolchain direction for the Goggles 3 radio DSP


This is a *direction* note for building an **open** RE toolchain for the Goggles 3
"Sparrow2" radio DSP, so the project never depends on closed, paid custom-firmware tooling.

## The core is a known quantity

The Sparrow2 radio DSP is a **CEVA-X-family VLIW** core (scalar side + two 8-lane vector
units; its version register reads a fixed, recognisable ID) — not a bespoke secret ISA. Two
independent open RE efforts already ship working assemblers/disassemblers for it and **agree
on the encoding**, which is strong evidence the ISA is correctly understood. Build on that
agreement:

- an OpenOFDM-lineage goggles mod with a Python assembler/disassembler/simulator and working
  plaintext DSP images;
- a separately authored CEVA-X SDK with device-tagged ISA/vector documentation.

Check each project's license before reusing code; a clean, fact-derived reimplementation is
the safe path for anything shipped under the project's own license.

## Two mechanics decide the design

1. **Line reversal.** Program memory is lines of eight 16-bit cells, executed **highest cell
   first** (the mapping is its own inverse). De-reverse lines into execution order *before*
   decoding — cleanest as a custom Ghidra loader/analyzer that emits an execution-order
   block, not something to model inside the processor grammar.
2. **VLIW packets.** An opcode-cell bit flags "packet continues." Model a packet as a
   disassembly unit the way Ghidra already does for Hexagon or TI C6x. A readable-disassembly
   MVP can decode cell-by-cell first and add parallel semantics later.

## Recommended shape

- **Reader half → a fresh Ghidra processor module**, written from the (non-copyrightable)
  encoding facts plus the de-reversal loader. This is the piece no existing open tool
  provides, and it's what unlocks real static analysis of the kernels.
- **Writer half → an assembler + hand-written vector kernels, not an LLVM backend.** A C
  backend for a VLIW, no-interlock, line-reversed ISA is months of work for little gain; HD
  demod is a kernel-authoring task on top of an assembler.

## Validation without the vendor key

Stock vendor DSP images are encrypted and can't be a target — and you don't need them.
Validate with a **round-trip gate**: disassemble a *plaintext* image (the open mods already
ship some), re-encode every instruction, and require byte-exact output; cross-check by
decoding the same blob with two independent decoders and diffing. Track one number per
release: **decode coverage on a real DSP kernel** (not just a bootloader). That single metric
is the honest measure of how complete the ISA model is. (In my own build this round trip is
byte-exact on a full kernel — see the companion write-up.)

## Where the demod lives

Full detail is in the companion write-up; the short version for planning: the HD demod's
heavy lifting is a **streaming complex matched filter** — a per-lane complex
conjugate-multiply (`out = in · conj(ref)`) on the vector unit, block-float scaled, inside a
zero-overhead hardware loop (load → complex-MAC → store, two load units feeding one multiply
unit). That's pilot correlation / channel estimation / phase derotation — the OFDM demod
core. The kernels are hand-scheduled software-pipelined VLIW with a no-interlock latency, so
a reimplementation must honour the scheduling gaps (a result read too early reads as zero).

## The prize

A faithful open disassembler plus the core's packed-complex multiply primitive makes open
OcuSync-style demod kernels a tractable, *open* target — no NDA tooling, no paid plugin. The
goal is to give the toolchain and the direction away so nobody has to pay for closed firmware
tools to get a good picture out of these goggles.
