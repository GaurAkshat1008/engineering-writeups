# Twice-applied: recovering a cross-business stock saga without repeating destructive writes

*Akshat Gaur · Backend engineer, SupplyNote (procurement and inventory SaaS for F&B chains)*

## The problem

Two businesses share one physical store. Each runs its own books in our inventory system, so every
internal transfer into that store has to exist in **both**: the purchase order, the goods-received
note (GRN), any returns, and the stock movement itself.

The hard requirement was that **the two sides never drift**. A stock posting is effectively a
destructive write: it moves quantity and weighted-average price (WAP), and downstream feeds
(reports, accounts payable) consume it. Doing it twice is as bad as not doing it at all.

## The design

- **A durable journal.** Every cross-business movement is a `MirrorJob` that moves through
  `planned → source_applied → done`, with `compensating` / `compensated` / `abandoned` as terminal paths.
  Each line records its source and target ledger entries.
- **Triggered by model hooks, not by call sites.** There were about 10 write paths for orders and
  bills. A missed call site would cause silent drift, so save hooks only mark a document `pending`
  (cheap and durable) and a worker does the real sync.
- **All-or-nothing mirrors.** If any line can't be mapped to the partner's catalogue, nothing is
  written and the source is marked `failed` with the reason. New mirrors are saved hidden and
  revealed only after every line is written.
- **Forward recovery for stock-in, compensation for returns.** A stock-in can always be retried into
  success. A return can't, because the partner may forbid negative stock, so returns get a pre-flight
  check plus compensating steps.
- **Idempotency keys** on ledger entries, scoped to the job, so a replay can't double-post.
- **A verifier** (every 15 minutes, and a "Verify now" button) re-derives both sides and compares
  quantities.

It looked solid, and it broke twice in production anyway.

## Failure 1: two appliers, one job (Nov 17)

The first real one-off stock sync (80 lines) was **applied twice concurrently**. The HTTP request
applied the job inline, and the 1-minute sweeper picked up the same `source_applied` job at the same
moment. Closing-stock deltas were computed from stale reads, so about 45 products ended up with
doubled or negative stock at the partner. The verifier caught the divergence and marked the link
`broken`, which blocked further receiving on it, so the damage stayed contained.

**Root cause:** idempotency keys stop the *same* write from landing twice, but these were two
appliers each computing a *different* delta from stale state. Idempotency wasn't enough; I needed
mutual exclusion.

**Fix:** `withJobLease`, an atomic compare-and-set claim (`leaseUntil`, 15 minutes) that reloads the
job after claiming it. A busy job returns `{busy: true}` instead of an error, and the sweeper skips
anything leased or touched in the last 60 seconds.

## Failure 2: recovery code that replayed a destructive action (Nov 26)

Partner stock was **added twice on 15 bills**, and this one was subtler:

1. A user double-submitted a receive on a bill that was already received.
2. The second request created a new `planned` job, received nothing, and returned without touching it.
3. Two minutes later, my **stale-plan recovery** found the orphaned job. It was built to handle
   requests that die between "source stock moved" and "job marked applied", so it checks the
   *ledger*, not the job's flags.
4. It found the *first* receive's source ledger entries, adopted them as its own, and posted the
   partner side **again**.

I'd added the recovery path precisely so that a crashed request could never leave a silent one-sided
divergence. It worked as designed, but with the wrong inputs, so the recovery path itself became the
duplicate writer.

A second race showed up in the same investigation. The sweeper and the verifier both synced the same
pending documents. Our job scheduler only serialises a job against *itself*, not against other jobs,
so it could create duplicate mirror documents.

**Fixes:**
- **Discard unstarted plans.** A request that moves nothing deletes its own plan instead of leaving
  an orphan.
- **Bounded adoption.** Recovery may only adopt ledger entries created after the job itself, and
  only entries no other job has already claimed.
- **No job reuse.** Planning always creates a new job, because reusing an in-flight one let a
  concurrent request reset it.
- **A source-level lease** for document sync, written through the native driver. Our ORM version
  silently bumps `updatedAt` on every update, which would have made the verifier treat every mirror
  as stale.
- **A unique partial index** on mirror documents as a backstop, applied after a dry run against
  production confirmed 0 existing duplicates.

## The repair

The data was already wrong in production, so I wrote a cleanup script with **three modes: dry-run,
apply and undo.** Apply writes a full JSON backup first.

- Dry-run listed exactly which ledger entries were duplicates: ones tagged to a job that had adopted
  another job's source entries.
- Apply **soft-deleted 324 duplicate entries** and **reversed stock and WAP on 130 products**.
- Afterwards, current stock matched the latest ledger entry for every affected product.
- POS sale entries posted in between were deliberately not shifted, matching how the app's own
  GRN-delete behaves, so the repair and the product agree.

## What I took from it

1. **Idempotency, exclusion and recovery are three separate problems.** Keys stop identical replays,
   leases stop concurrent appliers, and recovery needs its own bounds on what it is allowed to claim.
   I had the first, then added the third, and needed the second before the third was safe.
2. **The recovery path is the most dangerous code in the system.** It runs rarely, on weird state,
   with authority to write. It needs tighter preconditions than the happy path, not looser ones.
3. **Fail closed and visibly.** The `broken` link state and the verifier are why both incidents
   stayed small: divergence blocked further writes instead of compounding.
4. **Every repair needs dry-run, backup and undo.** You only get to touch production state once
   without them.

## Why this is relevant to an agent harness

Swap "sweeper and request" for "two agent steps after a retry", and "stock posting" for "a config
change in an ERP". It's the same problem: long-running work that must survive crashes, retries and
duplicate triggers **without repeating a destructive action**, plus recovery that is checkpointed,
lease-guarded and verified against the system of record rather than the agent's own memory of what
it did.
