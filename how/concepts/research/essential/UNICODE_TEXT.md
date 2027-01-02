# Unicode Text

> **Status: RESEARCH HYPOTHESIS** · Essential tier · Candidate semantics for review

## Problem and working hypothesis

A parser consumes one Unicode scalar at a time. A network frame prefixes its payload with an octet count. An editor deletes a whole accent-bearing letter in one keystroke. For the letter formed by U+0065 followed by U+0301, the three answers are **two scalars, three UTF-8 bytes, and one extended grapheme cluster**. An integer position obtained for one operation cannot be passed unchanged to the other two.

**Grapheme view — LOCKED for this hypothesis.** Expose extended grapheme clusters through a standard-library view of `String`. Editors can select whole clusters without adding a primitive `Grapheme` type.

The candidate scalar model uses immutable `String` with checked `Char` elements. The receiver determines the element unit for length, indexing, slicing, and iteration together. Parsers can traverse scalars directly. The [bytes hypothesis](BYTES.md) defines the octets at the encoding boundary.

## Standards and their boundaries

| Reference | Consequence for the design |
|---|---|
| Unicode and ISO/IEC 10646 | The repertoire and encoding forms are synchronized. Unicode additionally specifies properties and algorithms. A code point lies in U+0000..U+10FFFF. A scalar excludes U+D800..U+DFFF. Assignment to a particular character is a separate property. [Unicode conformance](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-3/), [Unicode and ISO](https://www.unicode.org/faq/unicode_iso.html) |
| ASCII and UTF-8 | The 7-bit US-ASCII repertoire uses the same octets in UTF-8. UTF-8 assigns each scalar one encoding of one to four octets. Overlong sequences, surrogate encodings, truncated sequences, and values above U+10FFFF are invalid. [US-ASCII / ANSI X3.4](https://www.rfc-editor.org/rfc/rfc20), [RFC 3629 §§3–4](https://www.rfc-editor.org/rfc/rfc3629#section-3) |
| UTF-16 | A supplementary scalar occupies two 16-bit code units. A lone surrogate at an API boundary requires a decoding decision. Endianness matters when serializing units into octets. [RFC 2781 §§2–4](https://www.rfc-editor.org/rfc/rfc2781#section-2) |
| Unicode segmentation | UAX #29 supplies default extended grapheme boundaries for operations such as cursor movement. A cluster can contain arbitrarily many combining marks. Glyph count and terminal column width require separate information. [UAX #29](https://www.unicode.org/reports/tr29/) |
| Unicode normalization | NFC and NFD give canonical comparison keys. NFKC and NFKD also fold compatibility distinctions, such as a superscript digit and its ordinary counterpart. Visual similarity alone establishes neither relation. [UAX #15](https://www.unicode.org/reports/tr15/) |

## Evidence from modern languages

| Language | Unit of length, indexing, and slicing | Equality and design consequence |
|---|---|---|
| OCaml | Immutable `string` admits arbitrary bytes. `String.length`, `s.[i]`, and `String.sub` use bytes. The element type `char` spans 0..255. Mutable `bytes` shares that unit. `Uchar.t` represents validated scalars. `String.get_utf_8_uchar` reports decoding validity and consumed length. | String equality compares byte contents. Separating mutability from validity leaves callers responsible for checking a byte substring before treating it as text. [String](https://ocaml.org/manual/5.4/api/String.html), [Bytes](https://ocaml.org/manual/5.4/api/Bytes.html), [Uchar](https://ocaml.org/manual/5.4/api/Uchar.html) |
| Go | A string admits arbitrary bytes. Length, integer indexing, and slices use bytes. Range iteration decodes runes and reports byte offsets. An invalid encoding yields U+FFFD and advances one byte. | Equality compares bytes. The aliases byte and rune denote uint8 and int32 respectively, so the rune type alone cannot guarantee scalar validity. [Go specification](https://go.dev/ref/spec#String_types) |
| Rust | A str contains valid UTF-8. Length counts bytes. Single integer subscripting is unavailable. Byte ranges must start and end on scalar boundaries. The checked get operation can return None. Iteration can yield bytes or scalar-valued chars. | Equality preserves exact contents. Efficient byte offsets and validated text coexist when substring boundaries are checked. [str](https://doc.rust-lang.org/std/primitive.str.html) |
| Python | A str holds Unicode code points, including possible surrogate code points. Length and slices use code points. An index returns a one-code-point str. A bytes index returns an integer. | Content comparison preserves the code-point sequence. A length-one string removes the need for a distinct character type but its type cannot express a single-element parameter. [Built-in types](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str) |
| Java | Length, charAt, and substring use UTF-16 units. A substring can contain only one half of a supplementary character. codePoints exposes a different traversal. | String.equals compares contents in UTF-16 units. A 16-bit char is appropriate at this ABI boundary, insufficient for a scalar in a parser. [String](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html) |
| Swift | Count and iteration use Character, an extended grapheme cluster. Subscripts and slices use String.Index. Separate views expose Unicode scalars, UTF-8, and UTF-16. Computing the character count can require traversal. | Equality recognizes canonical equivalence. An editor gains natural defaults, while comparing exact external representations requires an explicit encoding view. [Swift language guide](https://raw.githubusercontent.com/swiftlang/swift-book/main/TSPL.docc/LanguageGuide/StringsAndCharacters.md) |

## Candidate value contracts

| Name | Domain and construction | Boundary |
|---|---|---|
| Char | One scalar. Construct from a checked integer in 0..0xD7FF or 0xE000..0x10FFFF. A Uint<32> can carry this refinement. Conversion back to its integer value is total. | Keep the type distinct from unrestricted integers so arithmetic cannot manufacture a surrogate. It admits U+0000, unassigned scalars, and noncharacters. Its physical layout is a Strategy choice. |
| String | An immutable finite sequence of Char values with an exact, well-formed UTF-8 encoding. Literals and runtime decoders enforce the same domain. | Construction from bytes follows the strict UTF-8 contract below. |
| Grapheme view | Segment a String into default extended grapheme clusters. Yield borrowed text spans, each covering one cluster in the source. | No extra primitive character type. Declare the supported Unicode version for segmentation and normalization. Joins can change boundaries, so an editor must segment across a splice. |

The [integer hypothesis](INTEGER_SEMANTICS.md) measures widths in **bits**. Uint<16> cannot hold U+1F600. A single UTF-16 code unit can also be a surrogate. The scalar numbering needs 21 bits with excluded values. Uint<32> is the smallest proposed v0.1 carrier wide enough. A grapheme has no fixed integer width. The [minimum review](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01) includes String and leaves its element contract open. The accepted [literal types](../../../../what/concepts/LITERAL_TYPES.md) already depend on String as a base type. A checked Char constructor is sufficient to evaluate the hypothesis without adding character literal syntax.

### Char as a constrained type

**LOCKED for research by the author, 2027-01-02.** The standard library
defines `Char` as a derived nominal [constrained type](../../../../what/concepts/CONSTRAINED_TYPES.md#type-identity).
Every instance represents exactly one Unicode scalar in every build.
The following pseudocode illustrates the predicate with a candidate carrier.

```text
type Char = Uint<32> requires n where
    n <= 0xD7FF || (0xE000 <= n && n <= 0x10FFFF)
```

For example, adding one to the integer value of U+D7FF yields 0xD800.
That integer cannot become a `Char`. A transparent alias would admit it.
The [arithmetic proposal](INTEGER_SEMANTICS.md#arithmetic-on-constrained-types)
keeps integer operations on the carrier from producing a `Char` implicitly.

Every entry path, including decoding and foreign input, must establish
the predicate by proof or validation before producing a value. A failed
check never creates an instance. A build policy cannot remove this
guarantee. [C-008](INTEGER_SEMANTICS.md#constrained-type-construction)
still requires an amendment to [EDR-080](../../../decision_records/architecture/EDR-080-constrained-types.md#desugaring).
Use the [current call hypothesis](CHECKED_APPLICATION.md#single-declared-result)
when reviewing constructor results. This decision leaves the carrier,
storage layout, literal syntax and default unit of String indexing open.

## UTF-8 decoding

Strict decoding returns `Result<String, Utf8Error>`. Report the first ill-formed subsequence's starting byte position, using Orthon's 1-based indexing. Encoding is total. For valid input, encoding after decoding recovers every byte, including an initial encoded U+FEFF. Replacement decoding requires a separately named operation.

## Length, positions, and slices

```orthon
text[1]         # text@get(1)
text[1..2]      # text@get(1..2)
```

For text containing U+0065 U+0301, the first expression yields the scalar U+0065. The second selects the complete accented letter. Selecting only position 2 yields a valid text span containing a combining mark. An editor that selects the first grapheme gets the complete letter in one operation.

| Receiver | len and forward traversal | Position and contiguous slice |
|---|---|---|
| String | Count scalars and iterate Char. | Position i selects scalar i. An inclusive scalar range selects a borrowed, valid text span. It may split a grapheme. |
| UTF-8 byte view | Count and iterate octets. | Position i selects a Byte. An inclusive byte range yields bytes, including incomplete encodings. Re-enter text through strict decoding. |
| Grapheme view | Count and iterate clusters under the declared UAX #29 version. | Position i locates cluster i by traversal. An inclusive range of whole clusters selects a contiguous text span. |

Use the existing [indexing](../../../../what/concepts/INDEXING.md) and [slice](../../../../what/concepts/SLICE.md) contracts. The first element is at 1, the last at len, and 1..0 is empty. Out-of-bounds element access and out-of-bounds nonempty ranges fail bounds checking. A strided selection yields an iterator. A contiguous text slice borrows its source under the [Span](../../../../what/concepts/SPAN.md) lifetime rule. The name StrSpan remains open. Following the [natural numbers hypothesis](../important/NATURAL_NUMBERS.md), len returns Int with the postcondition that its result is nonnegative.

With flat UTF-8, a stored byte count gives constant-time byte length. Scalar count and grapheme count can require a linear scan. So can locating the nth element or the endpoints of a text slice. Building the borrowed span after locating its endpoints requires no copy. Iterating once is linear in input size, whereas repeatedly indexing successive scalars from the start can be quadratic. Caching scalar counts, adding a sparse index, or using fixed-width scalar storage changes time and space costs. The accepted slice record speaks of random access and explicitly shows string slices. Review whether that term promises constant-time lookup before accepting a scanning implementation.

## Equality and normalization

```orthon
a === b          # eq(a, b)
a == b           # equal(a, b)
a is b           # same(a, b)
```

For String, propose exact scalar-sequence comparison for structural equality and retain the semantic equality fallback to it. Exact UTF-8 comparison implements the same relation for well-formed strings, independent of allocation or internal encoding. Identity follows the existing [equality contract](../../../../what/concepts/EQUALITY.md). Interning must never alter the two content comparisons.

For example, U+00E9 and U+0065 U+0301 compare unequal under both content operators. Comparing their NFC forms gives true. An exact-key map can hold both entries. A canonical-key map must normalize both insertion and lookup and hash the same normalized key. Normalizing on input would lose the original byte spelling. Giving only semantic equality Swift-style canonical equivalence would preserve the spelling but allow semantically equal keys with different scalar lengths and slices. Case folding, compatibility folding, and locale-sensitive collation require their own API choices.

## Review probes

| Input or operation | Expected observation |
|---|---|
| Empty text, ASCII A, and embedded NUL | Empty has length zero in all views. A and NUL each occupy one byte, one scalar, and one cluster in isolation. A C-string adapter checks interior NUL. |
| U+1F600 | Four UTF-8 bytes, two UTF-16 units, one scalar, one cluster. Scalar position 1 returns the whole scalar. The first two UTF-8 bytes alone fail strict decoding. |
| Family emoji U+1F468 200D 1F469 200D 1F467 200D 1F466 | 25 UTF-8 bytes, seven scalars, one default cluster. A scalar slice through the first joiner is valid text. A grapheme slice selecting position 1 retains the whole family. |
| Concatenate U+0065 and U+0301 | Scalar lengths add to two. The two separate one-cluster inputs become one cluster. The original spelling survives a UTF-8 round trip. |
| Hex bytes 41 FF, C0 80, ED A0 80, F4 90 80 80, or E2 82 | Every input is valid binary data. Strict decoding fails at position 2 for the first and position 1 for the rest. |
| Integer boundaries D7FF, D800, DFFF, E000, 10FFFF, 110000 (hex) | Char construction succeeds for D7FF, E000, and 10FFFF. It rejects the other three in every build. |
| U+00B2 and ASCII digit 2 | Different exact keys and different NFC keys. NFKC maps both to the same digit. |

## Decision pipeline and gate

| Pipeline questions | Provisional outcome |
|---|---|
| 1–3. Problem, layer, primitives | String already participates in core literal typing. Specify its element invariant. Build Char through checked construction and provide codecs and Unicode views at library level. |
| 4–5. Principles and observable semantics | One unit per receiver keeps len, traversal, and @get consistent. Validation, exact equality, and the choice of element change observable results. |
| 6–7. Composition and syntax | Use the accepted indexing and inclusive range patterns, borrowed spans, and Result. Library operations suffice for segmentation and normalization. |
| 8. Optimization | Storage encoding, caches, and scalar lookup tables can vary while preserving every result above. Measure memory and repeated lookup as well as single-pass iteration. |
| 9. Compatibility | Preserve string literal typing, the equality fallback, and accepted string slices. Check random-access expectations and the text-span return contract in formal review. |
| 10. Worth adding | Retain distinct text and binary contracts. Scalar defaults impose an explicit view on editors. Grapheme defaults impose segmentation on parsers and make lengths depend on Unicode rules. Byte defaults would require either arbitrary binary strings or a separate rule for slices inside a scalar. |

Before acceptance, apply the [language design gate](../../../gates/_language-design.md) to a parser, a UTF-8 round trip, and an editor selection. Run the Unicode version's GraphemeBreakTest and NormalizationTest data against candidate library behavior. Compare single-pass traversal and repeated indexing with flat UTF-8 and indexed storage, including the cost on an embedded target. Reopen the default if representative workloads need a different unit more often, or if accepted random-access guarantees rule out the proposed cost. These are review criteria for a hypothesis.
