# Goggles 3 radio-DSP notes

Interoperability reverse-engineering notes on the **DJI Goggles 3 "Sparrow2" radio DSP**,
published so an open, free tooling path for these goggles is possible — nobody should have
to pay for a closed add-on to get a good HD picture out of hardware they own.

- **[DEMOD-WRITEUP.md](DEMOD-WRITEUP.md)** — how the HD video-link demodulator works: the
  CEVA-X VLIW core, the complex-conjugate-multiply vector primitive, the streaming correlator
  loop, block-float scaling, and the VLIW scheduling rules. Findings, with the validation
  method.
- **[TOOLCHAIN-DIRECTION.md](TOOLCHAIN-DIRECTION.md)** — a direction note for building an
  open disassembler/assembler for the core, with pointers to public prior art.

**Scope and limits.** This is receive-side only, derived from static analysis of hardware I
own. It contains **no** vendor firmware, keys, memory dumps, device serials, or
device-access/unlock methods, and nothing about transmitting — only a structural description
of how the DSP computes. Corrections and independent confirmations are welcome.

Text licensed **CC BY 4.0** (see [LICENSE](LICENSE)).
