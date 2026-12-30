# Tooling: Public Overload Compatibility

> **Status:** Open · **Priority:** P2 · **Target:** M3 (Tooling)
> **Source:** [Integer Semantics, decision 7.3](../concepts/research/essential/INTEGER_SEMANTICS.md#public-overload-compatibility)

---

## Description

Compare the public overloads of a baseline library and a proposed revision.
Resolve the same client calls against both interfaces under the same
language rules. Report a breaking change whenever a previously valid,
unambiguous call selects a different declaration, becomes ambiguous or
loses every applicable candidate.

## Problem

A library adds `f(Int, Int)` alongside `f(Int<8>, Int<8>)`. A client that
calls `f(5, 10)` still compiles. Its literals now select the new overload.
Checking only for removed signatures or compilation failures misses this
change even when the selected overload determines a wire format.

## Spec Impact

### If this tool exists

Library authors can review affected calls before publishing. Each confirmed
break includes a reproducible call, the relevant argument types or literal
values, the old signature, the new signature or diagnostic, and the
selection rule responsible. For ambiguity, list the competing signatures.

### If this tool does NOT exist

Authors must compare resolutions manually. Compiling clients against the
new version exposes ambiguity but can miss a silent change of target.

## Language Feature Dependencies

- [Visibility](../../what/SEMANTIC_MODEL.md#visibility) determines which
  declarations a client can call in each version.
- [Integer overload resolution](../concepts/research/essential/INTEGER_SEMANTICS.md#overload-resolution-across-multiple-arguments)
  distinguishes literal fit from typed range inclusion and compares
  preferences across all supplied arguments.
- [Type inference](../../what/concepts/TYPE_INFERENCE.md#inference-boundaries)
  supplies the argument and expected result context for each call.

## Spec Documents Affected

- [Type Checker](../architecture/TYPE_CHECKER.md) supplies resolved calls
  and diagnostics. Compare declarations across versions by their public
  identity, independently of source order or build-local identifiers.
- [Evolution Model](../EVOLUTION_MODEL.md#breaking-changes) will define
  release policy. This check concerns source recompilation and overload
  selection. Binary compatibility and changes inside function bodies
  require separate analysis.

## Acceptance Cases

Use the two versions above with `x: Int<8>` and `y: Int<8>`. Calls are
pseudocode.

| Call | Baseline | Revision | Finding |
|---|---|---|---|
| `f(5, 10)` | Bounded | Unbounded | Breaking, changed target |
| `f(x, 10)` | Bounded | Ambiguous | Breaking, conflicting preferences |
| `f(x, y)` | Bounded | Bounded | Unchanged |
| `f(200, 10)` | No match | Unbounded | Newly admitted |

Also remove the sole bounded overload from the baseline. Report loss of
the match for `f(x, y)`. Reordering the two declarations in the revision
must preserve all outcomes.

## Notes

Analyze changed public overload sets even when client sources are unavailable.
For integer parameters, test typed arguments, literals at and around range
boundaries, and mixed calls. Distinguish a confirmed break from incomplete
coverage. If generic constraints or other limits prevent a complete comparison,
report the unresolved cases. Passing a sample of calls alone cannot establish
compatibility for all clients.
