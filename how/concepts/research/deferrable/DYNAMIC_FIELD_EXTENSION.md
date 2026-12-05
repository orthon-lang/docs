# Dynamic Field Extension

> **Status:** Deferred research hypothesis; not an accepted Orthon feature.
> **Last updated:** 2026-12-05.
> **Source:** Author review of SLOTS on 2026-12-05.
> This document preserves a deferred idea. The amendment to EDR-063 is
> pending formal Human Sign-off; this hypothesis does not supersede it.

## Problem

Some data has names that are known only at runtime. Should an instance of
a declared type be able to acquire fields that its type did not declare?
No concrete use case requiring this capability instead of a mapping has
been established in the SLOTS review. The capability is deferred without
a target version.

## Example

The following is pseudocode, not accepted Orthon syntax:

```text
Point declares x and y.
Read point.x: access a declared field.
Write point.x: change an existing value, subject to mutation rules.
Add point.color: extend the instance with an undeclared field.
```

Only the third operation requires dynamic field extension. Listing fields
through reflection does not extend an instance. A mapping with runtime
keys also does not add fields to the mapping object's type.

## Existing Research

The [original SLOTS research](../important/SLOTS.md) compares fixed-field
types with Python-style dynamic attributes. The
[accepted SLOTS document](../../../../what/concepts/SLOTS.md) and
[EDR-063](../../../decision_records/architecture/EDR-063-slots.md) currently
describe an explicit `dynamic` modifier. That accepted text is under
review; its reconciliation is tracked in the
[SLOTS amendment draft](../important/SLOTS.md#review-2026-12-05--proposed-edr-amendment).

## Implications for Orthon

- Checking access to declared fields is independent of allowing new fields
  at runtime. The author retained the former and deferred the latter.
- Dynamic extension would need its own type, access, and mutation rules.
  It is not implied by reflection or by mutability of existing fields.
- Closed fields do not by themselves promise a particular memory layout,
  compact storage, or ABI stability.
- The deferred `Slot` storage annotation is a separate question. This
  hypothesis neither defines nor accepts it.

## Alternatives to Investigate

| Option | Question to resolve |
|--------|---------------------|
| Mapping with runtime keys | Does existing mapping composition satisfy the actual use case? |
| Declared field containing a mapping | Can extensible metadata remain explicit without changing the object's fields? |
| Separate open-record abstraction | Can openness be isolated from ordinary declared types? |
| Explicit extension permission on a type | What guarantees remain available to callers? |

## Syntax Status

`dynamic` is a provisional spelling inherited from EDR-063, not a newly
accepted keyword. No replacement spelling or grammar is selected here.
The semantic question must be reviewed before a syntax-only decision.
The [Syntax Decision Queue](../../../syntax/README.md#decision-queue)
tracks this dependency by pointer; any eventual notation must follow the
[Syntax Pipeline](../../../SYNTAX_PIPELINE.md).

## Open Questions

1. What concrete user task cannot be handled adequately by a mapping?
2. Would extension change the instance's type, or preserve an open type?
3. How are added fields typed, accessed, removed, and checked for absence?
4. How do extension and removal interact with aliases, ownership, mutation,
   contracts, and serialization?
5. Which restrictions must reflective operations preserve?
6. Is this a language capability, a library abstraction, or unnecessary?

## Reopening Criteria

Reopen when a concrete use case and an example expose a limitation of the
mapping alternatives. Run the
[Decision Pipeline](../../../process/DECISION_PIPELINE.md) before detailed
design. Acceptance requires concept review, validation, Human Sign-off,
and its own EDR; this hypothesis alone grants no extension capability.
