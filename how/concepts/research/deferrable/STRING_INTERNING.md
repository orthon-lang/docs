# String Interning

> **Status: DEFERRED · Library hypothesis.**
> Extracted from [Data Model, item 4](../essential/DATA_MODEL.md#ten-discrepancies-under-review).

## Research decision

**LOCKED by the author for the v0.1 review · 2027-01-01.** Exclude
`Symbol` from the [fundamental types](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01).
Defer explicit string interning to library research. No library API,
literal syntax or global pool is required by this decision.

## Problem

A parser sees a parameter named `x` in each of two functions. The spelling
can share one entry in a table. Each use of `x` must still resolve to the
parameter in its own function. A shared key alone cannot distinguish the
two declarations. This case needs no additional fundamental type.

The deferred question is whether an application needs explicit control
over the scope and lifetime of a table beyond transparent reuse of strings.

## Examples from other languages

- [Python sys.intern](https://docs.python.org/3/library/sys.html#sys.intern)
  returns a string. Clients retain a reference to benefit from reuse.
- [.NET String.Intern](https://learn.microsoft.com/en-us/dotnet/api/system.string.intern)
  exposes a runtime pool. Interning every literal automatically is not guaranteed.

## Implications for Orthon

Compare ordinary String with transparent storage reuse, a scoped library
table returning opaque keys, and a nominal name type for APIs that only
need to distinguish names from free text. A collection of known alternatives
can use a closed sum. Fresh unique tokens solve a different problem.

Any optimization must preserve observable [identity](../../../../what/SEMANTIC_MODEL.md#identity)
and [equality](../../../../what/concepts/EQUALITY.md). The spelling alone
cannot identify the declaration selected by [name resolution](../../../architecture/NAME_RESOLUTION.md).
Use the [text comparison cases](../essential/UNICODE_TEXT.md#equality-and-normalization)
to test keys that look alike but have different scalar sequences.

## Open questions

1. Which workload needs a stable handle or explicit reclamation beyond
   transparent reuse? Compare repeated identifiers with mostly distinct input.
2. Can a library reject a key from another table and prevent use after the
   table expires? What bounds memory for untrusted input?
3. What lifetime and equality guarantees would a scoped library key need?
   Test identical spellings in two independently created tables.

Reopen the fundamental type decision only if a concrete program requires a
guarantee that ordinary strings, nominal types and a scoped library table
cannot provide. Record the failing case and run the
[Decision Pipeline](../../../process/DECISION_PIPELINE.md) before proposing
a language change.
