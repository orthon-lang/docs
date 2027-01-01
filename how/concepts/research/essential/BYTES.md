# Bytes

> **Status: RESEARCH HYPOTHESIS** · Essential tier · Candidate semantics for review

## Problem and working hypothesis

A network frame declares a payload length of three octets. The payload `41 00 FF` occupies all three positions, including the zero byte. A reader must be able to retain, slice, and forward those bytes unchanged.

**Option A — LOCKED in this hypothesis.** For v0.1, `Byte` is a transparent standard-library alias for `Uint<8>` under the [integer identity rules](INTEGER_SEMANTICS.md#byte-identity). Every octet is valid. The name documents binary data in an API while preserving all integer operations and generic type arguments. A wider integer can enter directly with proof of fit. Otherwise, request checked application of the destination constructor.

A count of type `Uint<8>` can pass wherever a `Byte` is expected. A distinct nominal byte would prevent that substitution at the cost of explicit conversions during binary parsing. An API that must distinguish a packet length from an opcode can give those fields distinct domain types.

## Standards and language evidence

| Reference | Consequence for binary data |
|---|---|
| IEEE 1003.1 / POSIX | POSIX specifies eight bits per byte. Unix filename components can contain non-UTF-8 bytes. Slash separates components and NUL terminates a C pathname. A path adapter must preserve native names and check NUL independently of UTF-8 validity. [POSIX limits](https://man7.org/linux/man-pages/man0/limits.h.0p.html), [pathname contract](https://man7.org/linux/man-pages/man7/pathname.7.html) |
| Binary-to-text encodings | Base16, Base32, and Base64 turn arbitrary octets into printable text. Decoding Base64 produces bytes whose interpretation is a separate operation. [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) |
| Go | The predeclared byte alias gives uint8 a domain-specific name while retaining its integer operations. [Go specification](https://go.dev/ref/spec#Numeric_types) |
| OCaml | Mutable bytes and immutable strings both admit arbitrary octets. Both index in bytes and return a char in 0..255. Buffer mutability and the element domain are independent choices. [Bytes](https://ocaml.org/manual/5.4/api/Bytes.html), [String](https://ocaml.org/manual/5.4/api/String.html) |
| Python | Indexing bytes yields an integer in 0..255. Slicing yields bytes. The two operations distinguish one octet from a buffer containing one octet. [Binary sequence types](https://docs.python.org/3/library/stdtypes.html#binary-sequence-types-bytes-bytearray-memoryview) |

## Byte collections

```orthon
payload[3]       # payload@get(3)
payload[2..3]    # payload@get(2..3)
```

For the payload above, the first expression yields the byte 255. The second produces a borrowed span containing `00 FF`. An ordinary byte collection suffices. Length counts octets, and iteration yields one Byte per position. The [natural numbers hypothesis](../important/NATURAL_NUMBERS.md) gives len a nonnegative Int result. [Indexing](../../../../what/concepts/INDEXING.md) starts at one. [Slicing](../../../../what/concepts/SLICE.md) uses inclusive bounds, permits an empty slice, and checks nonempty ranges. A contiguous slice borrows its source under the [Span](../../../../what/concepts/SPAN.md) lifetime rule. A strided selection yields an iterator.

A single `FF` is valid in any position. When a caller requests text, the [Unicode text hypothesis](UNICODE_TEXT.md#utf-8-decoding) defines the conversion.

## Decision pipeline and review probes

| Pipeline questions | Provisional outcome |
|---|---|
| 1–3. Problem, layer, primitives | Preserve arbitrary octets in buffers and binary interfaces. Compose the standard-library alias with existing collections. |
| 4–7. Principles, semantics, composition, syntax | The alias names the full unsigned eight-bit domain. Ordinary integer conversions, indexing, and slicing suffice. |
| 8–10. Optimization, compatibility, scope | Storage choices must preserve octet values at the binary boundary. The [original candidate list](DATA_MODEL.md#original-type-candidates) no longer determines type identity. Reconsider nominal typing if representative binary parsers regularly confuse octets with counts. |

For the [language design gate](../../../gates/_language-design.md), check integer construction at -1, 0, 255, and 256. Only 0 and 255 fit. Round-trip the three-octet frame above and a Unix filename containing FF. Verify that the empty slice has length zero and that the pathname adapter rejects a component containing NUL.
