---
created: 2026-11-30
title: Clean up function return type annotations
area: documentation
severity: minor
files:
  - how/syntax/FUNCTION_RETURN_SYNTAX.md
---

## Problem

Some Orthon function declarations in the documentation still use `->` to introduce the return type. The agreed spelling uses `:`.

## Solution

Replace `->` with `:` wherever it introduces the return type in an Orthon function declaration. For example, change `fun compute(a: Int, b: Int) -> Int` to `fun compute(a: Int, b: Int): Int`. Preserve other uses of `->` and examples that explicitly document historical syntax.
