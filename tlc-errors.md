# TLC and SANY messages: meaning, usual cause, fix

Exact wording differs slightly between TLC versions. Match on the key phrase, not the whole sentence. SANY is the parser; TLC is the model checker. If SANY fails, TLC never starts.

## A. Parsing and semantic errors (SANY)

### 1. "Parsing or semantic analysis failed" / "Was expecting ... Encountered ..."
**Meaning:** a syntax error. The line and column point at where the parser gave up, which is often just after the real mistake.
**Usual causes:** a missing `==`; `=` used where `==` is needed in a definition; unbalanced parentheses or `<< >>`; a conjunction list whose `/\` bullets are not aligned in the same column; the closing `====` line missing.
**Fix:** look at the line reported and the one before it. Align bulleted `/\` and `\/` lists exactly.

### 2. "Unknown operator: `X`"
**Meaning:** `X` is used but not defined or declared at that point.
**Usual causes:** a typo; a missing `EXTENDS` (for example `Len` needs `Sequences`, `Cardinality` needs `FiniteSets`, `+` needs `Naturals` or `Integers`); using a definition above the place where it is defined. TLA+ definitions must come before their use.
**Fix:** add the module to `EXTENDS`, fix the spelling, or move the definition up.

### 3. "Multiply-defined symbol" / "Multiple declarations or definitions for symbol X"
**Meaning:** the same name is defined twice, or a bound variable reuses the name of an existing definition, variable or constant.
**Fix:** rename one. A common case is `\E state \in ...` when `state` is also a `VARIABLE`.

### 4. Level errors, for example "Level error in applying operator" or a message that an expression has the wrong level
**Meaning:** a primed or temporal expression is used where only a state-level expression is allowed.
**Usual causes:** priming an expression that already contains a prime (`(x')'`); using an action inside an invariant; a temporal operator inside an action.
**Fix:** invariants may contain no primes; actions may contain primes but no `[]` or `<>`.

### 5. "Could not find module X" / "Cannot find source file for module X"
**Meaning:** a module named in `EXTENDS` or `INSTANCE` is not on the path.
**Fix:** the file name must equal the module name plus `.tla`, and it must be in the same folder (or be a standard module). The name in the `---- MODULE X ----` line must match the file name.

## B. Configuration errors

### 6. "The configuration file did not specify the initial state predicate" (or the next-state relation)
**Meaning:** the `.cfg` file has neither `SPECIFICATION` nor `INIT` plus `NEXT`.
**Fix:** add `SPECIFICATION Spec`, or `INIT Init` and `NEXT Next`.

### 7. "The constant parameter X is not assigned a value by the configuration file"
**Meaning:** a `CONSTANT` declared in the spec has no value in the model.
**Fix:** add it under `CONSTANTS`, for example `N = 3` or `Nodes = {n1, n2}`.

### 8. "The invariant X specified in the configuration file is not defined" (same for properties)
**Meaning:** the name in the `.cfg` file does not match a definition in the spec.
**Fix:** check spelling and capitalisation. Names are case-sensitive.

### 9. An invariant is rejected because it is not a state predicate
**Meaning:** something listed under `INVARIANTS` contains primes or temporal operators.
**Fix:** move temporal formulas to `PROPERTIES`. Put `[]` formulas under `PROPERTIES` or list the plain predicate under `INVARIANTS` without the `[]`.

## C. Evaluation errors

### 10. "Attempted to enumerate ... a non-enumerable set" or "TLC encountered a non-enumerable quantifier bound"
**Meaning:** TLC had to list the elements of an infinite set.
**Usual causes:** `\E n \in Nat : ...`, `x \in Int` in `Init`, `Seq(S)` in a type invariant used as a generator, `SUBSET Nat`.
**Fix:** bound it. Use `0..MaxN` with `MaxN` a constant. `x \in Nat` is fine as a **test** on a known value; it fails only when TLC must **generate** values from it.

```tla
\* fails: TLC must enumerate Nat
Init == x \in Nat
\* works
Init == x \in 0..MaxX
```

### 11. "Attempted to apply function ... to argument ... which is not in the domain of the function"
**Meaning:** `f[a]` where `a` is not in `DOMAIN f`.
**Usual causes:** indexing a sequence at 0 or beyond `Len`; `Head` or `Tail` of an empty sequence; a record field that does not exist; a map that has no entry yet for that key.
**Fix:** guard the access (`a \in DOMAIN f /\ ...`, `q # <<>>`), or initialise the function over the whole domain.

### 12. "Attempted to check equality of ... with ..." / "Attempted to compare ..." (non-comparable values)
**Meaning:** TLC refuses to compare values of different kinds, such as a string with an integer, or a model value with a string.
**Usual causes:** using `"none"` as a placeholder in a variable that otherwise holds integers; mixing model values and strings in one set.
**Fix:** use one kind of value per variable. For "no value", use a dedicated model value constant (for example `CONSTANT Nil`) or keep everything as strings.

### 13. "In evaluation, the identifier X is either undefined or not an operator"
**Meaning:** TLC reached a name it cannot evaluate.
**Usual causes:** a variable that is read before any action or `Init` gives it a value; a constant with no value; an operator used with the wrong number of arguments.
**Fix:** make sure `Init` assigns every variable and the `.cfg` file assigns every constant.

### 14. "Successor state is not completely specified by the next-state action" / a variable "is not assigned a value"
**Meaning:** some action does not say what happens to a variable in the next state.
**Usual cause:** a missing `UNCHANGED`. The message usually names the variable.
**Fix:** every disjunct of `Next` must give a primed value for every variable or list it in `UNCHANGED`.

```tla
\* wrong: says nothing about y'
Inc == x' = x + 1
\* right
Inc == x' = x + 1 /\ UNCHANGED y
```

### 15. "The first conjunct ... is not a state predicate / the variable X is not assigned in the initial state"
**Meaning:** `Init` does not determine a value for every variable.
**Fix:** give each variable `v = ...` or `v \in ...` in `Init`.

### 16. An attempt to evaluate a primed variable before it has a value
**Meaning:** an action reads `x'` before the conjunct that assigns `x'`. TLC evaluates conjuncts left to right, top to bottom.
**Fix:** put the assignment `x' = ...` before any conjunct that reads `x'`.

### 17. "Attempted to compute the value of an expression of form CHOOSE x \in S: P, but no element of S satisfied P"
**Meaning:** the `CHOOSE` has nothing to choose.
**Usual cause:** `S` is empty in some reachable state.
**Fix:** guard with `S # {}` or with `\E x \in S : P`. Remember `CHOOSE` is deterministic: it always picks the same element, so it does not model a nondeterministic choice. Use `\E` in an action for that.

### 18. Evaluating `Cardinality` of a set that is not finite or not enumerable
**Fix:** only apply `Cardinality` to finite sets built from the model's constants.

### 19. "Attempted to construct a set with too many elements" (the message gives a limit)
**Meaning:** an intermediate set is huge, typically `SUBSET S` or `[S -> T]` with large `S`.
**Fix:** shrink the constants, or rewrite to avoid building the whole set. Instead of `\E f \in [S -> T] : P(f)`, build the function step by step in actions.

### 20. Java `StackOverflowError`
**Meaning:** a recursive operator or function recursed too deeply, or does not terminate.
**Fix:** check the base case. Recursive operators need a `RECURSIVE` declaration and a strictly shrinking argument.

## D. Property violations

### 21. "Invariant X is violated."
**Meaning:** TLC found a reachable state where `X` is false and prints the shortest trace to it (with breadth-first search and one worker; with several workers the trace may not be the shortest).
**What to do:** read the last two states. The last step is the one that broke the invariant; find which guard should have prevented it. If `TypeOK` is the one violated, the cause is nearly always a typo or a wrong assignment in the spec.

### 22. "Invariant X is violated by the initial state."
**Meaning:** `Init` itself allows a bad state.
**Fix:** tighten `Init`, or the invariant is wrong.

### 23. "Deadlock reached."
**Meaning:** a reachable state in which no action is enabled.
**Two cases:** (a) the system is meant to finish, and this state is normal termination; (b) a real deadlock.
**Fix:** for (a), turn the check off (`-deadlock` flag or `CHECK_DEADLOCK FALSE`), or add an explicit `Terminating == Done /\ UNCHANGED vars` disjunct. For (b), the trace shows how every process came to be waiting.

### 24. "Temporal properties were violated." followed by a trace ending in "Back to state N" or "Stuttering"
**Meaning:** a liveness property fails. The counterexample is an infinite behaviour: a prefix, then a loop that repeats forever, or a state where the system stutters forever.
**What to do:**
- If the trace ends in **stuttering**, the spec allows the system to stop. Add fairness to the action that should have happened.
- If it ends in a **loop**, find the action that is enabled somewhere in the loop but never taken. If it is enabled only on and off, weak fairness is not enough: use `SF`.
- If fairness is right and the loop is realistic, the design can starve: a real finding.

### 25. "Action property ... is violated" / a step violating `[][A]_v`
**Meaning:** a step changed `v` without satisfying `A`. The trace's last step is the offending one.

### 26. "Assumption ... is false"
**Meaning:** an `ASSUME` in the spec does not hold for the constant values in the model.
**Fix:** change the constants in the `.cfg` file to satisfy it.

## E. Warnings and resource problems

### 27. A warning that liveness checking with a symmetry set may be unsound
**Meaning:** `SYMMETRY` is declared and temporal properties are being checked. Symmetry reduction can cause TLC to miss liveness violations.
**Fix:** remove `SYMMETRY` when checking liveness; keep it for invariants.

### 28. `java.lang.OutOfMemoryError`
**Fix:** give Java more memory (`java -Xmx8g -cp ...`), reduce constants, add a state constraint, or use `-simulate`.

### 29. The run never ends; the "states left on queue" count keeps growing
**Meaning:** the state space is infinite or far too large.
**Usual causes:** an unbounded counter, an ever-growing sequence or message set, a history variable.
**Fix:** add a `CONSTRAINT` such as `Len(log) <= MaxLen` in the `.cfg` file, or bound the variable in the actions. A constraint stops exploration beyond the bound; it does not make the property true there.

### 30. The fingerprint collision probability reported at the end
**Meaning:** TLC stores hashes of states. The final report estimates the chance that two different states collided, which would mean a state was skipped. Small values (far below one in a million) are normal; a large value means the result is less trustworthy and the model is very large.

### 31. "Too many possible next states for the last state in the trace"
**Meaning:** a single state has an enormous number of successors.
**Usual cause:** an action that picks from a huge set, for example `\E m \in [Nodes -> Values] : ...`.
**Fix:** restrict the choice, or split the action into smaller steps.

### 32. TLC reports success with 1 or very few distinct states
**Meaning:** not an error message, but a warning sign: the guards are probably never true, so nothing happens.
**Fix:** check that `Init` and the guards agree on spelling and values (`"Idle"` vs `"idle"`). Add a temporary invariant such as `state[c] # "holding"` and confirm TLC can violate it.
