---
status: complete
---

# Constrained construction in every build

Amended EDR-080 in place and resolved C-008 in commit `a3dd1d5`. The constructor declares one result. Success creates the wrapper, rejection returns the declared error, and extracting a bare value requires evidence of success. The general Checked Application review remains open.

Verified the documented outcomes for proven, refuted and unknown predicates in both result and bare-value contexts. Checked raw assignment, parameters, returns, decoding, ABI adaptation and forwarding an existing value under both v0.1 policies. Reviewed check elimination against result type, payload, evaluation order and observable effects. All 31 local link occurrences in the changed lines resolve, including their heading anchors. The staged diff passed the whitespace check.
