# Common TLA+ modeling pitfalls in distributed-systems specs

Each entry: what goes wrong, a wrong and a right snippet, and how to spot it.

## 1. Forgetting UNCHANGED
An action that does not mention a variable does not leave it alone: it allows it to become anything. TLC usually reports that the successor state is not completely specified.
```tla
\* wrong
Send(m) == msgs' = msgs \cup {m}
\* right
Send(m) == msgs' = msgs \cup {m} /\ UNCHANGED <<state, log>>
```

## 2. A variable primed in only some branches
```tla
\* wrong: the second disjunct says nothing about y'
Step == \/ (x' = x + 1 /\ y' = y)
        \/ (x' = 0)
\* right
Step == \/ (x' = x + 1 /\ y' = y)
        \/ (x' = 0 /\ UNCHANGED y)
```

## 3. Using = where \in is meant in Init (or the reverse)
`x = {1, 2}` makes `x` a set. `x \in {1, 2}` makes `x` either 1 or 2, giving two initial states.
```tla
Init == leader \in Nodes        \* any node may start as leader
Init == leaders = {}            \* a set of leaders, initially empty
```

## 4. Assuming the network is perfect
A model where every sent message is delivered exactly once, in order, hides most distributed bugs. Decide explicitly which failures you allow.
```tla
\* messages as a set that only grows: models delay, reordering and duplication
Send(m)    == msgs' = msgs \cup {m}
Receive(m) == m \in msgs /\ ...          \* m stays in msgs, so it can be received again
\* message loss as its own action
Lose(m)    == m \in msgs /\ msgs' = msgs \ {m} /\ UNCHANGED otherVars
```

## 5. Sequences where a set would do
A sequence records order and multiplicity, which multiplies the state space. If the protocol does not depend on order, use a set. If it depends on counts but not order, use a bag (the `Bags` module) or a function to counts.

## 6. Liveness without fairness
`Spec == Init /\ [][Next]_vars` allows stuttering forever, so `<>Done` is always violated.
```tla
Spec == Init /\ [][Next]_vars /\ WF_vars(Next)
```

## 7. Weak fairness where strong fairness is needed
If another process can disable an action and re-enable it again and again, `WF` promises nothing. Competing for a lock is the classic case.
```tla
\* starvation is still possible under WF: Acquire(c) is disabled each time someone else holds the lock
Fairness == \A c \in Clients : SF_vars(Acquire(c))
```

## 8. Fairness on the whole of Next
`WF_vars(Next)` only says "some step eventually happens". It does not say that a particular process ever gets a turn. Put fairness on the specific actions that must make progress.

## 9. An invariant that is true but not inductive
TLC checks invariants over reachable states, so a non-inductive invariant still passes. It matters when you later try to prove it (with TLAPS or by hand): you need extra conjuncts describing the reachable states. To look for them, check the candidate as `Init` in a second model (`INIT Inv`, `NEXT Next`, `INVARIANT Inv`) with a small type-bounded state space.

## 10. Vacuous properties
A property can pass because its premise never happens.
```tla
\* passes trivially if no node ever becomes "leader" (for example because of a typo "Leader")
\A n \in Nodes : state[n] = "leader" => HasQuorum(n)
```
Check reachability: add the temporary invariant `\A n \in Nodes : state[n] # "leader"` and confirm TLC **violates** it.

## 11. Atomicity that is too coarse
An action that reads shared state, decides, and writes back in one step cannot be interrupted, so races vanish from the model.
```tla
\* too coarse: read and write in one atomic step
Incr(p) == counter' = counter + 1
\* finer: separate read and write, so two processes can read the same value
Read(p)  == pc[p] = "read"  /\ tmp' = [tmp EXCEPT ![p] = counter] /\ pc' = [pc EXCEPT ![p] = "write"] /\ UNCHANGED counter
Write(p) == pc[p] = "write" /\ counter' = tmp[p] + 1 /\ pc' = [pc EXCEPT ![p] = "done"] /\ UNCHANGED tmp
```

## 12. Atomicity that is too fine
Splitting purely local computation into many steps adds states without adding behaviours. Only split at points where another process can observe or interfere.

## 13. Unbounded state
A counter, term number, log or message set that only grows gives an infinite state space.
```tla
\* in the .cfg file
CONSTRAINT StateConstraint
\* in the spec
StateConstraint == \A n \in Nodes : term[n] <= MaxTerm /\ Len(log[n]) <= MaxLog
```
Or put the bound in the guard: `term[n] < MaxTerm /\ ...`.

## 14. Checking liveness under a state constraint
A constraint cuts behaviours off at the bound. A liveness property may then fail (or pass) only because of the cut. Prefer bounding inside the actions when checking liveness, and treat liveness results under a constraint with suspicion.

## 15. Symmetry sets with liveness, or with values that are not interchangeable
`SYMMETRY` is sound for invariants only when the model values really are interchangeable (the spec never orders or names them individually). With temporal properties it can hide violations.

## 16. History and debugging variables left in
A variable that records everything that ever happened makes every state unique. Remove it, or keep it only in a separate debugging model.

## 17. Model values versus ordinary values
`Nodes = {n1, n2}` in the `.cfg` file makes `n1` and `n2` model values: they can be compared for equality with each other but not with strings or numbers, and they have no order. If the spec uses `n1 < n2`, use integers instead (`Nodes = {1, 2}`).

## 18. CHOOSE used for nondeterminism
`CHOOSE x \in S : P(x)` always returns the same element for the same `S`. It models "some fixed arbitrary element", not "any element".
```tla
\* wrong: always the same node is elected
Elect == leader' = CHOOSE n \in Nodes : TRUE
\* right: any node may be elected
Elect == \E n \in Nodes : leader' = n
```

## 19. Crashes and recovery left out
If nodes can fail, model it: a `Crash(n)` action that clears volatile state and keeps durable state, and a `Recover(n)` action. Be explicit about which variables are durable. Many protocol bugs appear only after a crash between two writes.

## 20. Modeling time with real numbers or large counters
TLC cannot explore dense time. Model timeouts as nondeterministic actions ("a timeout may fire whenever the node is waiting") rather than as clock arithmetic.

## 21. EXCEPT on the wrong level
```tla
\* wrong: replaces the whole function with a single value
state' = "leader"
\* right: updates one entry
state' = [state EXCEPT ![n] = "leader"]
\* nested
log' = [log EXCEPT ![n] = Append(@, entry)]      \* @ stands for the old value log[n]
```

## 22. Testing only one configuration
Two nodes hide quorum bugs; three is usually the smallest interesting size for consensus-style protocols. Run at least two sizes and say which sizes were checked.
