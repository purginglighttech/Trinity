# IPC — Inter-Process Communication

**Status:** Draft v0.1 — consolidation (2026-09-28). This chapter makes
no new decisions. It gathers the locked IPC verdicts currently
scattered across `DECISIONS.md`, `os/chain_contract.md`,
`os/scheduler.md`, `os/fang.md`, `os/interrupts.md`,
`os/memory_model.md`, `security/hel.md`, and `security/session_keys.md`,
states them in one place, reconciles one stale phrasing, and marks the
undecided points as open questions for the owner's formal return.

**Book path:** `os/ipc.md`

## 1. Inherited constraints

- Core's ABI is twelve syscalls; three are IPC — `ipc_send`,
  `ipc_recv`, `ipc_reply` — and a fourth, `share_window`, provisions
  shared memory windows. Everything else rides IPC (`os/fang.md`
  §14).
- No POSIX. Every interface designed from the ground up.
- Capability purity: holding the channel *is* the right. No ambient
  authority extends to any IPC path.
- Absolute layering: Gate → Chain → Fang → Core. No skipping, no
  lateral calls. Chains never call Chains.
- Need-to-know layering: no layer exposes upward what the layer above
  does not strictly need; the HAT → SAT → AAT chain is the mechanism.
- Auditability is a veto criterion: options that make auditing harder
  are excluded unless best-available with the cost priced.

## 2. The IPC taxonomy (locked, consolidated)

Trinity has seven IPC kinds, each capability-gated, each
session-scoped where sessions exist:

| # | Kind | Direction | Primitive |
|---|------|-----------|-----------|
| 1 | Control messages | any → any, across a capability channel | `ipc_send` / `ipc_recv` |
| 2 | Bulk-data windows | Core-provisioned, per-session | `share_window` + SPSC rings |
| 3 | Interrupt notification | Core → Fang | registered endpoint + `reply_cap`; ack via `ipc_reply` |
| 4 | Hel log channels | every layer → Hel | send-only capabilities |
| 5 | CRL distribution | Hel → session-table holders (Core, Chains) | signed push over local IPC |
| 6 | Critical alerts | Hel → owner | Hel-exclusive channel (Core + hardware only) |
| 7 | Heartbeats | Core ↔ Hel | 1 s interval; 3 missed = Hel lost |

One thing that looks like IPC but isn't: **IPIs** (`RESCHEDULE`,
`WAKE`, `TLB_INVALIDATE`) are Core-to-Core, below the capability
layer, on reserved Core-owned vectors. No tokens, no sessions, no
upper-layer visibility. They are not IPC; they are Core talking to
itself across cores (`os/interrupts.md` §7.2, `os/scheduler.md` §7).

## 3. Control IPC (locked fragments)

- **Capability-gated.** A thread sends on a channel it holds, to the
  peer its capability names. The Fang's rule is the general rule:
  IPC only to the party the channel names — for a Fang, its Chain,
  and nothing else (`os/fang.md` §9). A Gate app holds a separate
  AAT (and session) per Chain it uses (`os/chain_contract.md` §7).
- **Session-keyed.** One session per token (SAT/AAT): session
  granularity follows the capability, and the blast radius is the
  token's scope by construction. Handshake: Dilithium5/Kyber1024,
  SHAKE256 KDF, Ascon-128a data phase. Re-key every 15 minutes or
  1M messages; old keys zeroed immediately. The handshake rides the
  existing IPC — no new syscalls — and the Koda VM performs it
  transparently beneath the driver: bytecode never touches keys
  (`security/session_keys.md`).
- **Sessions die with their token chain.** Revocation is active
  teardown: Hel's CRL reaches every session-table holder with a
  1-second bound and acknowledged receipt; a non-acking subscriber's
  sessions freeze. `REVOKED_PENDING` carries bounded grace for
  in-flight work; `REVOKED_FORCED` carries none
  (`security/session_keys.md`, `security/hel.md` §8).
- **Share-nothing message passing is the architecture.** Locks are
  the exception — short and few. Isochronous threads never take
  blocking locks; their IPC is bounded lock-free SPSC rings, the
  same pattern as the Fang notification channel (`os/scheduler.md`
  §8).
- **Chain visibility.** The Chain sees only the Fang's IPC surface:
  IPC threads serving session-keyed requests about service, never
  hardware. The service ABI names no register (`os/fang.md` §§8,
  10).

### Open — control-plane semantics

- **Q1. Blocking and backpressure.** Does `ipc_send` block when the
  receiver's queue is full (rendezvous), or is delivery buffered?
  What is the bound, and what does the sender observe under
  pressure? Unspecified anywhere.
- **Q2. Receive selectivity.** Does `ipc_recv` name a channel, or
  wait on any of the thread's channels? Is there a multi-channel
  wait? Unspecified.
- **Q3. Ordering.** Is FIFO per channel guaranteed? Unspecified.
- **Q4. Message size.** Is there a maximum control-message size? Do
  large messages fragment, or must bulk payloads always move
  through shared windows? Unspecified.
- **Q5. Reply correlation.** `security/hel.md` §6 log entries carry
  "session ID, IPC transaction ID where applicable" — where does an
  IPC transaction ID come from? Is there a request/reply correlation
  discipline, or is correlation reconstructed from sessions alone?
  Unspecified.

## 4. Bulk-data IPC (locked)

- Core provisions per-session shared windows: SPSC rings, producer
  RW / consumer RO (`os/memory_model.md` §11).
- The same region may be IOMMU-mapped so devices DMA straight into
  the buffer — zero copies, zero new trust.
- Nobody allocates on anyone else's behalf: Core provisions
  per-domain pools at load; each domain allocates within its own.
  A Chain's pool comes from Core — what it receives from bundling
  Fangs is SATs, not memory (`os/memory_model.md` §7).
- Mapping lifecycle: born from live grants, die with them. CRL
  revocation and quarantine tear every page-table and IOMMU entry
  derived from the grant. Use-after-revoke is impossible by
  construction (`os/memory_model.md` §8).

### Open — window mechanics

- **Q6. Negotiation.** Who initiates `share_window` — caller,
  callee, or both ends? Who approves, and what bounds window
  sizing? Presumably Core policy at session establishment; needs
  stating.
- **Q7. Async completion to Gate.** `os/chain_contract.md` §6.2
  permits non-critical operations to return pending handles with
  completion delivered later. By what mechanism does completion
  reach the Gate module — control IPC on the session channel?
  Needs locking.

## 5. Interrupt notification (locked, one reconciliation)

- **Flow.** Device asserts IRQ → Core masks the source at the APIC
  (storm protection) → Core builds the notification `{vector,
  timestamp, reply_cap}` → delivers it to the Fang's registered
  endpoint (`recv_cap` path; registration rejected unless every
  declared source matches the HAT) → Fang services the hardware →
  Fang consumes the reply capability → Core issues EOI and unmasks
  (`os/interrupts.md` §§3.1–3.3).
- **Exactly one ack per interrupt.** The reply capability is
  single-use and instance-bound: it cannot be replayed,
  transferred, or aimed at another interrupt. No ack-of-ack —
  invocation is a syscall, not a packet; Core observes consumed /
  dead-thread / slow-handler directly (`os/interrupts.md` §3.3,
  `os/fang.md` §7).
- **The capability is an observation mechanism, not just an ack
  mechanism.** Consumed in time: handled. Not consumed, thread
  dead: mask the IRQ, log to Hel, escalate. Not consumed, thread
  alive, deadline passed: too slow — mask, log, pattern escalates
  to quarantine (`os/fang.md` §7).
- **Dead-man deadlines detect dead drivers** — network 10 ms, audio
  20 ms, storage 50 ms, input/display/default 100 ms. Late acks
  accepted but logged (warning); patterns → rate-limit +
  forensics; never-acks → source stays masked, escalate to Fang
  quarantine. Deadlines answer *is the driver alive*; pipeline
  latency is the scheduler's work (`os/interrupts.md` §6).
- **Reconciliation (2026-09-28):** `os/interrupts.md` §3.3 says the
  ack "rides on the existing `send_cap` primitive." That phrasing
  predates the locked 12-syscall table, which names the primitive
  `ipc_reply`: "Consume the single-use reply capability — interrupt
  ack rides here; no new syscall" (`os/fang.md` §14; `DECISIONS.md`
  §2). The authoritative statement is `ipc_reply`. Recorded, not
  erased: the interrupts chapter was written before the table
  existed.

## 6. Hel's IPC residence (locked) and open mechanics

- **Residence.** Hel is a Core-launched isolated privileged service
  — its own protection domain, a sibling of the layer stack, not in
  Core, not a Fang, not a Chain. Core starts Hel before any Fang
  loads. All communication is capability IPC (`security/hel.md`
  §3).
- **Log channels.** Every layer holds a send-only log channel to
  Hel — a capability, so holding the channel *is* the right to log
  as that identity. Core attests source identity at ingestion from
  the channel, not the message. Ingestion is single-threaded on
  Hel's dedicated core; per-source rate limits apply, and log
  flooding is itself an attack signal (`security/hel.md` §7).
- **CRL distribution.** Hel signs the CRL with its identity key
  (Dilithium5, from measured boot) and pushes it over local IPC to
  every session-table holder (Core, Chains): 1-second bound,
  acknowledged receipt. A subscriber that doesn't ack is
  non-compliant — its sessions freeze until it acks or is itself
  investigated (`security/hel.md` §8).
- **Critical alerts.** Hel owns a dedicated alert channel to the
  user that traverses only Core and hardware — no Chain, no Fang,
  no Gate module on the path. The shell may mirror an alert for
  convenience; the mirror is never authoritative. Presentation
  carries the user-chosen trust sigil, rendered only by the
  trusted path (`security/hel.md` §12).
- **Heartbeats.** Core and Hel exchange heartbeats at a 1 s
  interval; 3 missed beats = Hel lost = graceful halt. A
  slow-but-alive Hel reports *degraded*, never silence
  (`security/hel.md` §9).

### Open — Hel's IPC mechanics

- **Q8. The critical channel's physical path.** The trusted path
  needs a Core-owned minimal output — reserved text console /
  firmware console / serial — that survives a quarantined display
  Fang. `security/hel.md` §12 deferred this hardware hook to the
  Fang chapter; the Fang chapter never defined it. Still open.
- **Q9. CRL push channels.** Which capability channels carry CRL
  pushes to Core and to each Chain — pre-established at load, or
  opened per push? Needs stating.

## 7. What IPC is not (locked)

- Map/unmap, IOMMU programming, device registry access, and HAT
  issuance are Core-internal operations driven by the HAT lifecycle.
  There is no syscall — and no IPC channel — by which a domain could
  invoke them (`os/fang.md` §14).
- IPIs are below the capability layer (§2). Treating a `RESCHEDULE`
  as IPC would put scheduler signaling inside the token system it
  must be able to preempt; the layering is deliberate.
- The Koda VM's session handshakes happen beneath the driver,
  unseen. They use the IPC path but are not part of any layer's IPC
  surface (`os/fang.md` §12).

## 8. Open decisions (burn-down)

1. ~~Consolidate the scattered IPC verdicts into one chapter.~~ —
   **RESOLVED (2026-09-28):** this chapter.
2. Control-plane blocking and backpressure semantics (Q1).
3. Receive selectivity / multi-channel wait (Q2).
4. Per-channel ordering guarantees (Q3).
5. Control-message size bound and fragmentation policy (Q4).
6. Reply correlation / IPC transaction IDs (Q5).
7. `share_window` negotiation: initiator, approver, sizing bounds
   (Q6).
8. Async completion delivery to Gate modules (Q7).
9. Critical alert channel's physical path — the hardware hook (Q8).
10. CRL push channel mechanics (Q9).

Items 2–10 are the owner's to answer on formal return to the
project. No item blocks the rest of the design; §§2–7 are locked
and buildable as stated.
