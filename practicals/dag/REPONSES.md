# Answers

## Q1

Two examples of operations that cannot take the fast path:

- **Two concurrent lock requests**: alice and bob both ask for the same lock. Only one can get it, and the result depends on who goes first. The shared state is the lock.
- **A swap in a liquidity pool**: the price depends on the pool's reserves, which every swap modifies. The shared state is the pool's reserves.

In both cases, several people can write to the same object, so we need a total order, and therefore consensus.

## Q2

We use the asset transfer object of lecture 5 (slide 9), with `transfer(x, y, a)` and `read(x)`. A `transfer` behaves like a write and a `read` like a read.

|                 | `transfer(u, v, -)`                             | `read(u')`                       |
|-----------------|------------------------------------------------|----------------------------------|
| `transfer(x, y, -)` | conflict if they share an account (`u = x`, `v = x`, ...) | `transfer` overwrites `read`     |
| `read(x)`       | `transfer` overwrites `read`                   | no conflict                      |


## Q3

Alice and bob both own the account `x`, which balance equals 1. We build a consensus between them with:

- `A`: the asset transfer object,
- `R_Alice`, `R_Bob`: two ordinary registers.

```
propose(v):                      // p is alice or bob
  R_p <- v                       // 1. write my proposal
  tmp <- A.transfer(x, ..., 1)   // 2. try to empty x
  if tmp = true:
     return R_p                  // 3a. I won: my value
  return R_other                 // 3b. I lost: the other's value
```

## Q4

Alice has 5, bob has 10. Alice runs `transfer(alice, bob, 10)` (call it `a`), bob runs `transfer(bob, alice, 5)` (call it `b`). States are written (alice, bob).

| Order | Responses | State right after `b` | Final state |
|-------|-----------|-----------------------|-------------|
| `a` then `b` | `a` = false (5 < 10), `b` = true | (10, 5) | (10, 5) |
| `b` then `a` | `b` = true, `a` = true (alice now has 10) | (10, 5) | (0, 15) |

Winner: there is none that each process can recognise on its own. Bob gets `true` in both orders, so his response does not tell him which order happened. Only alice sees a difference (`false` or `true`).

Indistinguishability graph: it has two nodes, the orders `a·b` and `b·a`. They are linked, because `b` gets the same response (`true`) in both and leaves the same state right after it, (10, 5). So the graph has one connected component.

Result of Kane et al.: with only one connected component, the object does not need consensus, and it can be implemented without it. This is because `b` overwrites `a`: applying `b` after `a` gives the same state and response as `b` alone, since `a` failed and changed nothing.

## Q5

(a) Alice pays 10 to bob (`t1`), who has 0, then bob pays 10 to carol (`t2`). The network is asynchronous, so a third validator `V3` can receive `t2` before `t1`. At that moment `V3` sees bob with a balance of 0, so it cannot apply `t2` (or it applies it and the balance becomes wrong). Then it receives `t1`. Final result:

- the other validators: bob = 0, carol = 10,
- `V3`: bob = 10, carol = 0 (the transfer `t2` was lost).

So `V3` ends with a different balance.

(b) The broadcast must be a **causal-order broadcast** (with reliable delivery): a transfer is delivered only after the transfers it depends on, here the credit `t1` that funds `t2`. Then no validator applies `t2` before `t1`. The protocol does **not** need consensus ("nobody ordered anything"): transfers that are not causally related commute, so they can be applied in any order. We only need a quorum to certify each transfer, not a global order.

(c) If alice is Byzantine and signs two different transfers of her whole balance, two validators can apply different ones and their balances diverge. Causal order is not enough: we need a broadcast that prevents the double spend (a quorum of validators must accept only one transfer per asset, which is the fast path).

With 4 validators (`f = 1`), a transfer is certified when a quorum of 3 distinct validators accepted it. Accepting is implicit: a validator votes by pointing to the block that contains the transfer in its next block, so 3 distinct blocks citing it are enough, and a slow validator is not waited for. Two quorums of 3 out of 4 share at least 2 validators, so at least one is honest, and an honest validator never accepts two conflicting transfers. So alice's two transfers can never both be certified.

## Q6

A block must reference a quorum (2f+1) of blocks of the previous round, because it proves that the author has seen what a quorum of validators have seen. Two quorums share at least one honest validator, so the history of a block always overlaps with what the others have seen. This is what makes votes meaningful and certification safe.

If a validator could build on a single parent:

- it could build on the block of a Byzantine or slow validator, so its history would be small and it could vote "accept" on a transaction without knowing a conflicting one that most validators already saw;
- a Byzantine validator could build its own private chain, and nothing would force the validators to agree on the past, so the DAG would be a set of separate chains and not one common structure;
- the progress of the round would not mean anything: a validator could advance alone, without a quorum, so a quorum of accept votes would not be reached reliably.

## Q7

In `DAG.Insert`, a block whose parents are unknown is put in `suspended` and retried each time a new block enters the DAG. It is not dropped, because it may become valid later.

If a validator processed a block without its causal history, it could conclude wrongly:

- that a transaction is **safe to accept**, because it does not see any conflicting transaction, while a conflicting one sits in the missing part of the history. It would vote "accept" on both conflicting transactions, which breaks rule (2) of the fast path (accept at most one transaction per asset);
- that a transaction has **not been voted on** or has a different set of votes than the others, so two validators could count different votes and certify differently.

So the DAG must stay causally complete: a validator only uses a block when it holds everything below it.

## Q8

Equivocation is not forbidden (a validator cannot stop a Byzantine one from signing two blocks), so it is neutralised by counting **distinct authors**, in two places:

- **`selectParents` (`validator.go`)**: it keeps only one block per author of the previous round (`byAuthor`, and `if _, dup := byAuthor[b.Author]; dup { continue }`). So an equivocator never gets two parents in my block, and it counts once in the quorum of parents.
- **`tally` (`validator.go`)**: it counts the accept votes **per transaction and per author**, and certifies at `Quorum()` distinct accepting validators. So an equivocator that votes in two blocks is counted once, and it cannot push a transaction to the quorum alone.

(`DAG.Add` also counts distinct authors among the parents for `ErrWeakSupport`, and `store` records the equivocators in `Equivocators`, but they are only detected there, not blocked.)
