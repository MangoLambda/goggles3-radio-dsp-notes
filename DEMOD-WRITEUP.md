# Reverse-engineering the DJI Goggles 3 HD video-link demodulator

**By Mishan W. — independent interoperability research, 2026-12-26.**

*This is a findings-only write-up. It contains no vendor firmware, no keys, no memory
dumps, no device serials, and no device-access or unlock methods — only a structural
description of how the receiver's signal-processing DSP works, derived from my own analysis
of hardware I own. My goal is to make an open, free tooling path possible so nobody has to
pay for a closed add-on to get a good picture out of these goggles.*

---

## Summary

The DJI Goggles 3 "Sparrow2" radio does its video-link signal processing on a programmable
**CEVA-X-family VLIW DSP** — not a bespoke, secret black box. I recovered enough of that
core's instruction set to read its signal-processing kernels, and the structure of the HD
demodulator is now clear:

- The heavy lifting is a **packed-complex conjugate multiply-accumulate** on the DSP's
  vector unit — i.e. a **complex matched filter / correlator**.
- It runs as a **streaming loop**: load complex samples, multiply them by the complex
  conjugate of a reference vector, scale, store — under a zero-overhead hardware loop.
- That loop is the classic shape of **pilot correlation / channel estimation / phase
  derotation** — the core inner loops of an OFDM/QAM receiver.
- The kernels are **hand-scheduled, software-pipelined VLIW** with a no-interlock
  pipeline, which has direct consequences for anyone trying to re-implement them.

Everything below is a description of mechanism. None of it depends on, or discloses, how
one gets code onto the device.

## Why / scope

These goggles put their demodulator in reprogrammable DSP firmware. If that instruction set
is understood, an open project can read — and eventually write — the demod, instead of
depending on closed, paid custom-firmware tooling. This is interoperability research on
hardware I own: I analysed the DSP code statically, identified the core, and built my own
disassembler for it. I am publishing the **findings** so others can build on them. I am not
publishing firmware, keys, dumps, or any access method.

## The DSP

The radio DSP is a **CEVA-X-family VLIW** signal processor. The properties that matter for
reading its code:

- **16-bit instruction cells**, one to a few cells per instruction. Program memory is laid
  out in fixed-width lines, and the core executes the cells of each line **from the highest
  cell downward** — so any disassembler has to put a line back into execution order before
  it decodes anything. (The reordering is its own inverse, which makes it easy to get right
  and easy to get subtly wrong.)
- A **scalar side** (control, address generation, two load/store units, a hardware-loop
  unit) plus **two SIMD vector units** of eight 32-bit lanes each.
- **Zero-overhead hardware loops** (a single setup instruction runs a fixed body N times
  with no per-iteration branch) and a **no-interlock pipeline** (the hardware does not stall
  for a not-yet-ready result; correct code schedules around the latency itself).

I confirmed the architecture the honest way: I wrote an independent disassembler for the
core (a processor module for a standard open reverse-engineering framework) and held it to a
**round-trip gate** — disassemble a plaintext DSP image, and require that the recovered
instructions re-encode to the original bytes exactly. On a real signal-processing kernel
image (not just a trivial bootloader) that round trip is **byte-exact across the board**,
and it agrees with an independently written decoder on the same bytes. That byte-exactness
is what lets me make the claims below with confidence rather than hand-waving.

## The vector primitive: a complex matched filter

The single most telling instruction is the vector unit's **complex multiply with
conjugate** (`vmpyxp{conj}` in the core's own mnemonics). Per lane it computes

```
out_j = in_j * conj(ref_j)
```

on **packed int16 complex** values (each 32-bit lane holds a complex number, real part in
the low half), across all eight lanes at once, followed by a **block-floating-point scaling
stage** (a scaling register selects a right-shift so the fixed-point result keeps its
dynamic range) and a wrap to 16 bits with **no saturation**.

Why this one instruction gives the game away: **multiplying by the complex conjugate is
correlation.** `A · conj(B)` is the per-sample term of a complex dot product ⟨A, B⟩. A
dedicated conjugate-multiply vector op is the fingerprint of a **digital matched-filter
receiver** (OFDM/QAM), not of a generic DSP — it is what you build pilot correlation,
channel estimation, carrier/phase derotation, and equalisation out of.

### Cross-check on Goggles N3

[MangoLambda's N3 measurements](https://github.com/MangoLambda/xc-dsp-toolbox/blob/168fdb5bdfa47b044ca59e036aa7164e3c58f459/findings/n3/RECEIVER.md)
give two useful test cases for a simulator. They apply to Goggles N3 on firmware
`01.00.0900`. They leave the Goggles 3 shift values unverified.

For inputs `a + jb` and `c + jd`, take the low 16 bits after each arithmetic shift.

```
real = (a*c + b*d) >> shift
imag = (b*c - a*d) >> shift
```

The 20 conjugate-multiply trials matched a shift of 16 at `vps0 = 0`. A separate
product probe tested five settings with 12 [scale trials](https://github.com/MangoLambda/xc-dsp-toolbox/blob/168fdb5bdfa47b044ca59e036aa7164e3c58f459/findings/n3/receiver-trials.jsonl)
each.

| N3 `vps0` | 0 | 2 | 5 | 9 | 14 |
|---|---:|---:|---:|---:|---:|
| Matching shift | 16 | 15 | 12 | 10 | 5 |

At setting 0, all 384 shifted components in the 12 scale trials fit in a
signed 16-bit word. Those trials alone cannot distinguish clipping from
wrapping. The examples below use the same file, with the real component
in the low half.

- **Conjugation and rounding.** In the first `conjugate` row, word 2 (zero-based),
  `00030004` and `7FFF0010` yield `FFFE0001` at setting 0. The imaginary
  numerator is −131020. An arithmetic shift gives −2, whereas truncation toward
  zero gives −1.
- **Overflow.** In the first `scale` row at setting 5, word 0, `7FFF8000` and
  `7FFE0001` yield `FFF7FFE0`. The shifted components are 262112 and 262135.
  Saturating both to signed 16 bits would give `7FFF7FFF`.

## The demod kernel, end to end

The demodulator's inner loop has a very recognisable streaming-correlator shape:

```
set loop count
hardware-loop (body below, repeated):
    vector-load   complex sample blocks  from input buffer  (pointer += stride)
    complex-MAC   out = in * conj(ref)   (per lane, block-float scaled)
    vector-store  result blocks          to output buffer   (pointer += stride)
```

- **Input:** blocks of complex (I/Q) samples streamed from a buffer, advanced by a fixed
  stride each iteration.
- **Compute:** each block is multiplied, lane by lane, by the complex conjugate of a second
  operand and block-float-scaled. If the second operand is a block of received samples
  against known pilots, this is a correlation; against a stored channel estimate, it's
  equalisation; against a derotation phasor, it's carrier/phase correction. All three are
  the same primitive.
- **Output:** the correlation/estimate results, written to an output buffer at a fixed
  stride.
- **Datapath:** two load units feed one multiply unit — the classic dual-load streaming
  multiply-accumulate arrangement — all wrapped in a zero-overhead hardware loop.

So the demod's heavy lifting is a **streaming complex matched filter**. Sync,
de-interleaving and FEC all hang off the correlator / channel-estimate outputs this loop
produces; the correlation loop is the part that has to be fast and right, and it's the part
I've now mapped.

## Scheduling: hand-tuned software-pipelined VLIW

One more finding matters for anyone re-implementing this. These kernels are
**software-pipelined by hand**: a load and a multiply for different iterations are issued
**together in the same VLIW packet** for throughput. Because the core has **no interlocks**,
there is a fixed latency between producing a vector result and being able to consume it —
on the order of a few packets — and **reading a result too early returns zero**, not the old
value. (Concretely, a store of a just-computed product must sit a few packets after it, and
feeding it straight back into the vector ALU needs one more packet still.)

The practical consequence: a correct re-implementation can't just emit the instructions in
data order; it has to honour those scheduling gaps (or insert the right number of filler
slots). This is exactly why a naïve linear disassembly of a hot kernel looks "interleaved"
or garbled — the loads and multiplies of adjacent iterations are deliberately woven
together.

## Why this matters

With the core identified, a faithful disassembler, and this map of the demod — the
conjugate-multiply primitive, the streaming correlator loop, the block-float scaling, and
the scheduling rules — an **open** OcuSync-style demodulator on this hardware is a tractable
target rather than a mystery. The point of writing it down is to hand that structure to the
open-tooling community so a good HD picture out of these goggles doesn't depend on any closed
or paid firmware plugin.

## Method & reproducibility (what I can stand behind)

- The core is a **CEVA-X-family VLIW**; its architecture (line-reversed execution, scalar +
  two 8-lane vector units, zero-overhead loops, no interlocks) is independently checkable by
  anyone who writes a decoder and round-trips it.
- My disassembler reaches **byte-exact round-trip on a full real kernel image**, which is
  the honest measure that the instruction model is complete, and it agrees with a second,
  independently written decoder.
- The demod findings (conjugate-multiply correlator, the streaming loop, block-float
  scaling, the pipeline latency and packet interleaving) are read directly from that
  verified disassembly.

No vendor firmware, keys, dumps, serials, or device-access methods are included here or
needed to verify any of the above — the findings are statements about how the DSP computes,
not about how to open the device.

---

*Corrections and independent confirmations welcome. I'll follow up with the open goggles
project directly.*
