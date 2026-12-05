# VolMax Independent Verification: libmodbus v3.2.0

![Summary of verified properties](figures/01-verification-summary.png)

**Goal.** Establish, with machine-checked evidence, whether core request-handling and data-encoding code in [libmodbus](https://github.com/stephane/libmodbus) v3.2.0 is free of memory-safety errors and undefined behaviour, and where its API safety relies on the caller.

**Result.** Within the verified scope, no memory-safety or undefined-behaviour defect was found. One API boundary was characterized. `modbus_reply_exception()` was verified memory-safe for Modbus TCP requests of at least 8 bytes. In one concrete negative test with a 6-byte request, it performed two out-of-bounds reads. This is characterized as a caller precondition boundary on the normal `modbus_receive()` path, without categorically excluding a vulnerability on unverified execution paths.

This is a public summary of a completed private study (22 November 2026) by VolMax Studio Lab d.o.o. It reports results. It is **not** a reproduction package: the verification code and procedures are not included.

## Audited software

| Item | Value |
| --- | --- |
| Upstream | [stephane/libmodbus](https://github.com/stephane/libmodbus), `LGPL-2.1-or-later` |
| Version | `v3.2.0`, commit `a9b025d12289855490b10d77461c99e001abfc0f` |
| Files under verification | `src/modbus.c`, `src/modbus-data.c`, unmodified |
| Tools | CBMC 6.11.0 (bounded model checking of C source); gcc 13.3.0 with AddressSanitizer and UndefinedBehaviorSanitizer |

## Bounded model checking (CBMC 6.11.0)

Checks enabled: array bounds, pointer validity, signed overflow, division by zero, and loop-unwinding completeness. Unwinding assertions failed in 0 of 6 runs.

| Check | Property | Properties checked | Failed | Result |
| --- | --- | ---: | ---: | --- |
| OBL-1 | Float wire encoding and decoding: no undefined behaviour, bit-exact round trip, all four byte orders (`abcd`, `dcba`, `badc`, `cdab`), covering every 32-bit pattern including subnormals, −0.0, ±Inf and NaNs | 188 | 0 | **Verified** |
| OBL-2 | Bit/byte packing helpers: bounds safety and round trip | 51 | 0 | **Verified** |
| OBL-3 | `modbus_reply()` over Modbus TCP: no read past the request length, no response overflow beyond 260 bytes, all 256 function codes | 1,514 | 0 | **Verified** |
| OBL-4 | `modbus_reply_exception()` with a request of at least 8 bytes: memory safety and exact 9-byte exception frame | 412 | 0 | **Verified** |
| OBL-5 | Control: a deliberate 1-byte overflow must be reported (shows the checks are not vacuous) | 16 | 1 (`src/modbus-data.c:52`) | **Caught, as expected** |
| OBL-6 | API boundary: `modbus_reply_exception()` with a 6-byte request | 373 | 2 (`src/modbus.c:1282-1283`) | **Boundary confirmed, as expected** |

### The API boundary (OBL-6)

`modbus_reply_exception(ctx, req, exception_code)` has no request-length parameter. It reads the unit identifier and function code at `req[header_length - 1]` and `req[header_length]`, which are the 7th and 8th bytes for Modbus TCP. The verification covered two situations. For requests of at least 8 bytes (OBL-4), none of the 412 properties failed. For one concrete 6-byte request (OBL-6), CBMC reported out-of-bounds reads at `src/modbus.c:1282` and `1283`. Other request lengths below 8 bytes were not tested, so no claim is made about them. On the canonical path, requests come from `modbus_receive()`. The study therefore characterizes this as a caller precondition boundary that the API documentation could state explicitly, without categorically excluding a vulnerability on unverified execution paths.

## Runtime verification (ASan + UBSan)

| Group | Cases | Concrete assertions |
| --- | ---: | ---: |
| Float encoding edge patterns, four byte orders | 4 | 56 |
| Bit packing grid and clamping | 2 | 291 |
| `modbus_reply()`: valid function codes, truncated buffers, illegal values and addresses | 4 | 23 |
| `modbus_reply_exception()`: valid and invalid exception codes | 2 | 14 |
| **Total** | **12 / 12 passed** | **384** |

An instrumentation control confirmed that the sanitizers were active: a deliberate heap-buffer-overflow was detected.

An internal adversarial review, conducted read-only by a separate AI agent within VolMax Studio Lab, returned **VERIFIED WITH LIMITATIONS**, with 0 critical and 0 major findings (two minor documentation and hygiene findings). This was not an external independent review or peer review.

## Limits of these conclusions

- **Source semantics, not machine code.** CBMC reasons about C source semantics. It does not establish compiler or x86-64 binary equivalence.
- **Bounded domains.** The symbolic register maps are small and the request lengths are bounded by the Modbus TCP maximum of 260 bytes. Network I/O is modelled, not executed. The full 65,536-entry address space is not explored symbolically.
- **Excluded subsystems.** Modbus RTU serial framing and CRC, socket and receive I/O, `modbus_proxy`, Windows code paths, debug formatting and link-recovery reconnect loops are not covered.
- **Not certification.** This is not a proof-assistant verification and not IEC 61508 or IEC 62443 certification.
- **Not reproducible from this package alone.** The values come from frozen private evidence. The verification code is not published.

## Contents

| Path | Content |
| --- | --- |
| `README.md` | This summary |
| `figures/01-verification-summary.png`, `.svg` | Results figure |
| `data/verification-summary.json` | Machine-readable results (values copied from frozen evidence) |
| `PROVENANCE.md` | Where the numbers come from |
| `RIGHTS.md` | Rights and attribution |
| `SHA256SUMS` | Package manifest |

## Attribution

libmodbus is © Stéphane Raimbault and contributors and is licensed under LGPL-2.1-or-later. This package contains no libmodbus source code. It names functions, files and line numbers of the audited version to identify what was verified. CBMC is developed by the CProver project; AddressSanitizer and UndefinedBehaviorSanitizer are part of GCC. Naming these tools does not imply endorsement by their authors.

---

VolMax Studio Lab d.o.o. · Independent Technical Verification · [www.volmax-studio.rs](https://www.volmax-studio.rs) · volmax.core@gmail.com
Copyright © 2026 VolMax Studio Lab d.o.o. All rights reserved. See [RIGHTS.md](RIGHTS.md).
