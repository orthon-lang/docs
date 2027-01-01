# String Interning

> **Status: OPEN RESEARCH · Deferrable · Library candidate.**
> Extracted from [Data Model](../essential/DATA_MODEL.md#open-questions).
> No `Symbol` type, literal syntax or global pool is assumed.

## Problem

A parser sees the name `x` in two functions. It may want to keep the
spelling once while preserving two distinct declarations. Does an application
need to control how names are shared and when the table is released?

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
3. Which guarantee, if any, would require language support? Revisit the
   original `Symbol` proposal only with a concrete failure of the library
   alternatives. Run the [Decision Pipeline](../../../process/DECISION_PIPELINE.md)
   before designing a language feature.
