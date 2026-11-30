# Scheduler (draft v0.1 — opened 2026-09-26)

**Status:** Draft v0.1. Opened at the user's direction after the
interrupts chapter completed. Hel deep-dive remains queued.

## 1. Inherited constraints

- Tickless Core-owned timer: TSC-deadline mode, microsecond resolution,
  fires at the next scheduling event; default timeslice 4 ms
  (`os/interrupts.md` §7.1).
- Dedicated-core rule and policy: scheduler IPIs target the general
  pool only; dedication is a lease with automatic return; anti-hoarding
  cap of 3 cores or 25%, whichever is less; core classes are
  performance, efficiency, neuro (`os/interrupts.md` §7.2).
- Latency acceptance tests: an online game with no lag spikes under
  system load; music that never stutters while compiling
  (`os/interrupts.md` §6). Deadlines detect dead drivers; the scheduler
  owns latency.
- Fang is single-task (`os/interrupts.md` §2).
- Four principles all collide here: Security, Modularity, Concurrency,
  Ease of Use.

## 2. Open decisions (burn-down)

1. ~~Schedulable entities: what Core schedules, and where M:N lives.~~ —
   **RESOLVED (2026-09-26):** threads (§4).
2. ~~Latency classes: the QoS dimension — classes, timeslices,
   preemption rules.~~ — **RESOLVED (2026-09-26):** four classes (§5).
3. ~~Core classes and the dedication mechanism: request/grant/lease/
   revoke protocol, class-aware placement.~~ — **RESOLVED
   (2026-09-26):** request/grant/lease/revoke protocol (§6).
4. ~~Placement and balancing: how threads land on cores; work-stealing
   vs. central queue; IPI usage within the general pool.~~ —
   **RESOLVED (2026-09-26):** per-core runqueues + work stealing (§7).
5. ~~Priority inversion: locks and dependencies across latency classes.~~ —
   **RESOLVED (2026-09-26):** architectural answer (§8).
6. ~~Security interface: quarantine preemption/death-grant, Hel's own CPU
   guarantee, side-channel posture (SMT siblings, timing).~~ —
   **RESOLVED (2026-09-26):** quarantine protocol, Hel's core, SMT
   and timing posture (§9).

## 3. Scheduler–Hel interface (recorded 2026-09-26)

- Hel gets a non-starvable CPU guarantee (dedicated core or reserved
  capacity — mechanism TBD): attacker code must not be able to starve
  the watcher.
- Compromise response (§7.8) drives the scheduler: preempt-and-freeze
  suspect threads immediately (RESCHEDULE IPI within the general pool).
- Scheduling decisions are forensic evidence: placement, preemption,
  and migration are Hel-logged metadata (counters on the hot path,
  events logged).
- **Unaccounted scheduling delay is a scheduler fault.** Some latency
  is expected and budgeted per pipeline (decision #2); a thread held
  past its class bound means the scheduler is mismanaging its
  resources, and that is logged to Hel as a fault — not as normal
  operation.

## 4. Schedulable entities (locked)

**Core schedules threads.** The thread is the unit: M threads
multiplexed 1:1 over N cores, preemptively, by Core. Each thread lives
in exactly one protection domain — a Fang's thread, a Chain worker, a
Gate module's thread — and carries a latency class (decision #2). A
Fang, being single-task, is typically one thread: an event loop on its
notification channel.

The second M:N lives in user runtimes, where it belongs: a Koda program
multiplexing a thousand bytecode tasks over its four Core threads is
the Koda VM's business — invisible to Core, invisible to Hel's
reconstruction. Scheduler activations (domains scheduling themselves on
virtual CPUs) were rejected per the auditability veto: a scheduler Hel
cannot reconstruct is a scheduler that cannot be secured.

## 5. Latency classes (locked)

Four classes, the QoS dimension the acceptance tests run on:

| Class | Driven by | Timeslice | Preempts |
|-------|-----------|-----------|----------|
| Isochronous | period (e.g. audio buffer interval) | period-bound, not slice-bound | everything below |
| Interactive | wakeup latency bound | shorter than normal | normal, batch |
| Normal | fairness | 4 ms (default) | batch |
| Batch | throughput | longer than normal | — |

- **Isochronous** carries the strongest guarantee in the system: the
  thread runs at least every period or there is a glitch. Natural
  dedicated-core candidates, but the class works in the general pool
  too.
- **Interactive** exists for "run *now*": input, the game's net path,
  UI. Bounded wakeup latency, not just short slices.
- **Batch** gets long timeslices on purpose: fewer context switches is
  better throughput, which is what batch wants.
- **Class is granted, not claimed.** A thread declares its class at
  creation; Core polices the grant. Realtime priority is not available
  on request — no ambient authority extends to scheduling.
- **Gate modules declare scheduling priority in their manifest** as a
  plain-language flag — `low`, `mid`, `high`, `critical` — granted by
  the user at install/enable time like any other capability. The
  mapping is fixed: `low`→batch, `mid`→normal, `high`→interactive,
  `critical`→isochronous. No declaration means `mid`. The flag cannot
  be escalated at runtime; changing it requires re-grant. (Fang and
  Chain thread classes are assigned by Core policy at load — a driver
  thread's class follows its device.)
- **No starvation.** A runnable higher-class thread preempts, but every
  runnable thread runs within a bounded window. The compile finishes;
  it just yields the millisecond audio needs.
- Each pipeline's expected latency is a **budget**; exceeding it is a
  scheduler fault logged to Hel (§3).

## 6. Dedication mechanism (locked)

- **Request.** A thread asks Core for dedication naming *class*
  (performance/efficiency/neuro), *count*, and the latency budget that
  justifies it. Core checks the per-claimant cap (3 cores or 25%,
  whichever is less), the general-pool floor (no grant may take the
  pool below 50% of total cores), and availability, then grants or
  denies **with reason**. A
  denial is not a failure: the scheduler offers general-pool capacity
  instead — burst parallelism is scheduled, not dedicated.
- **Lease lifecycle.** The grant is bound to the requesting thread.
  Explicit release or thread death returns the core to the general
  pool immediately — no stranded cores. Core or the owner may revoke:
  reclaim for the system, or as part of compromise response.
- **Class-aware placement.** P-cores serve isochronous/interactive
  work and are the dedication target for latency-critical tasks.
  E-cores take batch and normal throughput. Neuro cores are never in
  the general pool: allocated exclusively through their Fang, since no
  general-purpose work exists for them.
- **Beyond-cap requests go to the owner,** not to Core's judgment.
  Core enforces the cap mechanically; the override path is explicit
  and human.

## 7. Placement and balancing (locked)

Per-core runqueues with work stealing, inside the general pool:

- A waking thread prefers its last core — migration means cold caches.
- Class-aware first placement: isochronous/interactive wake preferring
  P-cores, batch preferring E-cores.
- An idle core steals from the most loaded core's queue, but steals
  *down*, never up: it takes the lowest-class runnable fitting its
  core class, so an E-core never yoinks an interactive thread away
  from P-cores that could serve it better.
- When a high-class thread wakes and every suitable core runs
  lower-class work, Core sends RESCHEDULE to the best candidate —
  the §7.2 IPI rule working inside the pool.
- Load information stays cheap: per-core counters, no global lock in
  the fast path. Static pinning at creation is not used in the pool;
  the pinning use-case is already served by dedication (§6).

SMT-sibling placement is deferred to the security interface (#6):
sibling threads share execution resources, which is a side channel.

## 8. Priority inversion (locked)

The answer is architectural — it falls out of the principles rather
than being bolted on:

- **Rule 1:** isochronous threads never take blocking locks. Their IPC
  is lock-free: bounded single-producer/single-consumer rings, the same
  pattern as the Fang notification channel. A period guarantee and a
  blocking lock are mutually exclusive — the class choice already
  picked the guarantee.
- **Rule 2:** where blocking locks exist (normal and batch threads),
  priority inheritance is the backstop. A lock holder temporarily runs
  at the highest class of its waiters, so a batch holder needed by
  interactive work finishes at interactive speed and releases.
- **Rule 3:** inheritance is the backstop, not the plan. The plan is
  share-nothing message passing; locks are the exception — short and
  few.

Inversion cannot happen in the paths that matter (lock-free by rule);
where it can happen, it is bounded by inheritance.

## 9. Security interface (locked)

- **Quarantine: Hel detects, Core executes.** Hel never touches
  scheduler structures directly. A freeze order deschedules the
  suspect thread immediately — RESCHEDULE IPI if it runs on another
  core — and holds it frozen, death not granted: granting death destroys evidence,
  freezing preserves it for forensics. Death is granted in
  active-damage cases. A suspect's dedication lease is revoked and
  its core fenced; the core returns to the pool only after Hel
  clears it.
- **Hel's CPU guarantee, in practice.** Hel permanently holds one
  core, outside all caps — its threads are pinned there and the
  general scheduler's runqueues never see that core. A fork bomb can
  saturate every pool core and Hel still runs, still logs, still
  orders quarantines. The watcher is load-bearing; load-bearing gets
  dedicated resources. No scheduler IPI ever disturbs that core
  (§7.2, `os/interrupts.md`).
- **SMT siblings, in practice.** If two logical cores are hyperthread
  siblings, they share execution ports, caches, and branch predictors
  — a side channel. So the scheduler never places threads from
  different protection domains on the same sibling pair: siblings run
  threads from one domain, or one sibling idles. An install/boot
  option disables SMT entirely for the paranoid.
- **Timing.** High-resolution timing is a granted capability, not
  ambient — no ambient authority extends to the clock. Threads observe
  their own scheduling events and nothing else; the fine-grained
  "who ran where, when" record belongs to Hel alone.
