# TLC Error Messages Explained (TLA+ / PlusCal)

A plain-English guide to the errors and warnings you get from **TLC**, the TLA+ model checker, and **SANY**, its parser: what each message means, the usual cause, and the fix.

- **[tlc-errors.md](tlc-errors.md)**: 32 TLC and SANY messages and situations, grouped by kind.
- **[pitfalls.md](pitfalls.md)**: 22 common modeling pitfalls in distributed-systems specs, each with a wrong and a right TLA+ snippet.

Wording differs slightly between TLC versions, so match on the key phrase.

## Quick index

| You see | Kind | Jump to |
|---|---|---|
| "Parsing or semantic analysis failed", "Was expecting ... Encountered ..." | Syntax | [1](tlc-errors.md#a-parsing-and-semantic-errors-sany) |
| "Unknown operator" | Missing EXTENDS or typo | [2](tlc-errors.md#a-parsing-and-semantic-errors-sany) |
| "The configuration file did not specify the initial state predicate" | Config | [6](tlc-errors.md#b-configuration-errors) |
| "The constant parameter X is not assigned a value" | Config | [7](tlc-errors.md#b-configuration-errors) |
| "Attempted to enumerate ... a non-enumerable set" | Infinite set | [10](tlc-errors.md#c-evaluation-errors) |
| "Attempted to apply function ... not in the domain" | Bad index or key | [11](tlc-errors.md#c-evaluation-errors) |
| "Attempted to check equality of ... with ..." | Mixed value kinds | [12](tlc-errors.md#c-evaluation-errors) |
| "Successor state is not completely specified" | Missing UNCHANGED | [14](tlc-errors.md#c-evaluation-errors) |
| "CHOOSE ... no element of S satisfied P" | Empty choice | [17](tlc-errors.md#c-evaluation-errors) |
| "Invariant X is violated" | Safety bug | [21](tlc-errors.md#d-property-violations) |
| "Deadlock reached" | No enabled action | [23](tlc-errors.md#d-property-violations) |
| "Temporal properties were violated", trace ends in "Stuttering" or "Back to state" | Liveness | [24](tlc-errors.md#d-property-violations) |
| `java.lang.OutOfMemoryError`, run never ends | State explosion | [28](tlc-errors.md#e-warnings-and-resource-problems) |

## The three questions for any counterexample

When TLC gives you a trace, decide which of these is wrong before changing anything:

1. **The design**: the system really can do this. That is a real bug, and the most valuable thing TLC can find.
2. **The spec**: your TLA+ does not model the design faithfully (a missing guard, a missing `UNCHANGED`).
3. **The property**: what you asked TLC to check is wrong or too strong.

For a liveness failure, check fairness first. Without a fairness condition in `Spec`, the system may stutter forever, so every `<>` and `~>` property fails.

## Want an AI agent to do this for you?

These two files are part of the **TLA+ Model Checking Helper** skill for AI coding agents. The full skill adds step-by-step procedures for reading specs, walking counterexample traces, writing invariants and fairness conditions, an English-to-TLA+ phrasebook, and example specs with a deliberately broken one to practise on.

[TLA+ Model Checking Helper on Agensi ($2)](https://agensi.io/skills/tla-model-checking-helper-explain-specs-and-tlc-errors)

## Corrections

If a message here is wrong or out of date for your TLC version, open an issue with the exact text TLC printed.

Published by Sub Martingale. Free to read and share with attribution.
