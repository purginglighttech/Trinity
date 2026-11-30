# Hel — Security Logging and Forensics

**Status:** Deep dive in progress (2026-09-26). Stub sections below are
decided; §2 lists what the deep-dive must resolve.

**November settlements folded in 2026-11-29:** quarantine authority
(§8), the SystemAI relationship (§13), Hel's self-set rules (§14).

## 1. Inherited constraints

Everything Hel-related already locked elsewhere:

- **Residence:** Core-launched isolated privileged service, own
  protection domain, sibling of the layer stack — not in Core, not a
  Fang, not a Chain. Starts before any Fang loads. Capability IPC.
- **Log store:** append-only, Hel-only writes. Reads via a dedicated
  audit capability held by owner-designated audit tooling (Gate module,
  manifest-declared, user-granted at enable). Hash-chained entries,
  tamper-evident. Closed to the watched, open to the watcher.
- **Load-bearing:** Hel loss = graceful system halt, not degraded
  operation (`security/session_keys.md` §5.4). Entailed by the
  principles (`philosophy/non_negotiables.md`).
- **CRL:** 1-second propagation bound over local IPC, acknowledged
  receipt (`security/session_keys.md`).
- **Interrupt events** (`os/interrupts.md` §8): ack-deadline exceeded,
  storm rate-limited, double/wrong-instance ack, Fang quarantined,
  spurious threshold breach, vector conflict attempt. Hel sees routing
  metadata only — never device data.
- **Scheduler interface** (`os/scheduler.md` §3, §9): Hel holds a
  dedicated core; Hel detects → Core executes quarantine (freeze
  default, death granted for active damage; lease revocation; core fencing);
  scheduling decisions are forensic evidence (counters hot path,
  events logged); unaccounted scheduling delay is a scheduler fault.
- **Auditability veto** (`philosophy/non_negotiables.md`): anything
  that makes auditing harder is not considered unless it's the best
  option available.

## 2. Open decisions (burn-down)

1. ~~Event taxonomy and severity: what gets logged, at what severity,
   from every layer.~~ — **RESOLVED (2026-09-26):** three severities,
   split logs with global_seq, registry-structured entries (§6).
2. ~~Log pipeline: ingestion, hash-chaining, physical store layout,
   retention — and the full-store policy.~~ — **RESOLVED
   (2026-09-26):** capability-attested ingestion, per-source rate
   limits, SHAKE256 chains with TPM-anchored segments, dedicated log
   Fang; critical-full → halt (§7).
3. ~~Compromise response: the §7.8 phases — detect, freeze, investigate,
   recover — including CRL mechanics.~~ — **RESOLVED (2026-09-26):**
   five phases, CRL with acknowledged receipt, reflex vs. judgment,
   tiered quarantine consequences, trust floor, no silent halts (§8).
4. ~~The halt protocol: graceful halt and resume, step by step.~~ —
   **RESOLVED (2026-09-26):** tiered triggers, close-notice-drain-park-sleep,
   bounded drain, TPM-anchored park, heartbeat Hel-loss detection (§9).
5. ~~Who watches Hel: runtime self-protection beyond measured boot.~~ —
   **RESOLVED (2026-09-26):** regress terminates at the anchor; Core
   watches structure (drain-liveness, re-measurement, IPC
   confinement, domain integrity), Hel owns semantics, the owner
   closes the loop (§11).
6. ~~Audit interface: what the owner sees, alert thresholds, queries.~~ —
   **RESOLVED (2026-09-26):** unhideable ambient indicator, Hel-exclusive
   critical channel with trust sigil, three-mode queries, halt screen,
   resume report, tuning-as-critical, export (§12).

## 3. Residence (decided 2026-09-26)

Hel is a **Core-launched, isolated privileged service** — its own
protection domain, a sibling of the layer stack rather than a layer in
it. Core starts Hel at boot **before any Fang loads**: everything
depends on Hel (including the halt rule), so it must be up first. All
communication is capability IPC.

Where Hel is *not*:

- **Not in Core.** Core stays minimal — 12 syscalls, interrupt controller,
  timer, IPC. Hel's logging, forensics, CRL maintenance, and compromise
  analysis are far too much code for the microkernel.
- **Not a Fang.** Fangs are device drivers — one device, one Fang. Hel
  drives nothing.
- **Not a Chain.** Chains are Gate-facing service interfaces. Nothing
  consumes Hel as a service — everything reports to it.

## 4. The log store (decided 2026-09-26)

- **Writes:** Hel only, append-only. No other entity holds a write
  capability to the log store, ever.
- **Reads:** audit is the point of the store, so read access exists —
  but it is a **dedicated audit capability**, held only by
  owner-designated audit tooling. In practice: a Gate audit module that
  declares the log-read capability in its manifest, granted by the user
  at enable time under the module permission model. Hel itself reads
  for analysis. No Fang, no Chain, no ordinary Gate module ever holds
  the read capability — a compromised component must neither learn what
  Hel knows nor touch the record.
- **Tamper evidence:** log entries are hash-chained — each entry commits
  to the previous one — so any reader can verify nothing was altered or
  deleted. The chain is anchored at Hel startup (measured boot) and the
  anchor is re-verifiable.

A forensics system nobody can read is a write-only black hole. The store
is closed to the watched and open to the watcher.

## 5. Load-bearing status

Hel issues break security, and broken security breaks the foundation the
other principles stand on (`philosophy/non_negotiables.md`). Therefore:

- Hel loss = graceful system halt, not degraded operation
  (`security/session_keys.md` §5.4).
- The halt is entailed by the principles, not a policy choice.

## 6. Event taxonomy and severity (locked)

**Three severities:** `info` (routine trail: session established,
module enabled, core dedicated/returned), `warning` (wrong but
contained: ack deadline exceeded, storm rate-limited, scheduling-delay
fault), `critical` (compromise-response territory: Fang quarantined,
CRL published, halt initiated). Critical alerts the owner immediately;
warning goes to a digest; info is queryable history.

**Split logs, tagged entries, one global order.** Each severity gets
its own append-only log, each independently hash-chained — so
retention and rotation are per-severity and trivial. Every entry is
tagged with its severity *and* carries Hel's global sequence number,
assigned at ingestion in arrival order. The three chains interleave
into one total order: forensics can still show the warning that
preceded the critical by 3 ms. Each chain verifies on its own;
global_seq monotonicity is checkable per chain. This is the answer to
"split or tagged": both, with the sequence number bridging them.

**Retention** (defaults, owner-configurable): critical 365 days,
warning 90 days, info 30 days. Rotation seals a segment with an anchor
hash; the next segment's first entry commits to the previous anchor,
so the chain survives rotation. Only the owner may purge, via the
audit capability — and the purge is itself logged as a critical event
*before* it happens. When the store fills, oldest info goes first;
critical is never dropped for space (full-store policy is §7's
problem).

**Entry structure.** The taxonomy is a closed, versioned registry:
every loggable event has a type code with a fixed metadata schema,
declared per layer and registered with Hel at boot. A Fang cannot
invent log fields — no ambient authority over the audit trail. Each
entry carries:

- `global_seq` — Hel's ingestion order; the total order across logs
- `severity` — the tag
- `timestamp` — Core's monotonic clock, taken *at ingestion*.
  Reporters never timestamp their own events; a compromised Fang
  must not backdate its misdeeds.
- `source` — layer + identity: which Fang, which Chain, which module,
  which thread
- `correlation` — session ID, IPC transaction ID where applicable,
  so the audit tool can reconstruct "everything session S did"
- `metadata` — typed fields per the registry: identities and counts,
  never content, keys, or device data
- `prev_hash` — the chain link

The registry itself is versioned, and registry changes are logged as
critical events.

**Two rules over everything:** metadata only, never content — if the
store is exfiltrated it yields patterns, not secrets. Volume
discipline — high-frequency facts are counters snapshotted
periodically; per-event logging is for security-relevant transitions
only. A log that can't be read for noise is as useless as no log.

## 7. Log pipeline (locked)

**Ingestion.** Every layer holds a send-only log channel to Hel —
a capability, so holding it *is* the right to log as that identity.
Core attests source identity at ingestion from the channel, not the
message: a Fang cannot forge another Fang's identity. Ingestion is
single-threaded on Hel's dedicated core — one queue, arrival order
*is* global_seq order. Per-source rate limits apply (a compromised
Fang flooding the log channel is trying to blind the watcher):
over-limit sources are throttled and the throttling is logged as a
warning *about* the source, via counter — logging each flood event
would join the flood. Log flooding is itself an attack signal;
patterns escalate to compromise response.

**Hash-chaining.** Per-severity chain; entry hash = SHAKE256-256 over
all fields including `prev_hash` (consistent with the system's PQ
suite). Segment rotation seals with an anchor hash committed into the
next segment's first entry — and each segment anchor is extended into
a TPM PCR. Offline tampering with the store then fails against the
PCR; the chain is verifiable without trusting the disk.

**Physical layout.** A dedicated log Fang with its own storage
partition — Hel shares no filesystem with the watched. Per severity:
segment files per time window, plus an index (by global_seq, source,
correlation ID) for the audit tool. The index is derived data,
rebuildable from the chain; its root is anchored in the chain
periodically.

**Full-store policy.** The store is partitioned: critical owns
reserved space that info/warning can never consume.

- Info fills → oldest info rotates out early; a warning records the
  early rotation.
- Warning fills → same, and a critical records "warning log under
  pressure."
- Critical fills → **halt.** The system will not operate without the
  ability to record critical events — an unlogged quarantine is an
  untrusted quarantine. This is the load-bearing principle applied
  to storage: there is no "keep running blind" mode.

## 8. Compromise response — the §7.8 phases (locked)

**Quarantine authority (settled 2026-11-23).** Hel institutes
quarantine on its own weighed evidence. No permission or sign-off
gate stands before a Hel quarantine — the operator reviews
afterward, in the audit record. Any reading of the phases below
that implies a gate before containment is superseded by this
ruling.

**Phase 0 — Detect.** Hel's analysis engine works the event stream:
warning patterns (ack-deadline clusters, log flooding, IPC
violations), threshold breaches, and explicit reports from components
(a Fang reporting suspicious behavior — reporters can lie, so Hel
corroborates). Detection yields a *suspicion*: a scope (which
Fang/thread/session) and a confidence. Low confidence → watch closer;
high confidence → Phase 1. The engine is rules and thresholds,
owner-tunable — not magic, and its tunings are logged.

**Phase 1 — Contain.** Hel orders Core: freeze the suspect threads
(deschedule immediately, hold state — freeze preserves evidence,
granting death destroys it), mask its interrupt sources, suspend its
sessions: no new work starts. State is snapshotted for forensics
before anything else changes.

**Phase 2 — Investigate.** Forensics on the frozen state plus the log
record: what did it do, what did it touch, what is the blast radius —
which sessions, which data, which components it spoke to. The
correlation IDs in every entry make this tractable. Verdict:
compromised, faulty, or false alarm.

**Phase 3 — Eradicate and recover.** Compromised: revoke all its
tokens (CRL published, 1-second bound, acknowledged receipt —
below), terminate, revoke dedication leases, fence cores until Hel
clears them. Faulty: restart or replace the component. False alarm:
unfreeze, resume, and log the false positive as tuning signal. A
compromised holder that fails re-verification gets no replacement
token — ever.

**Phase 4 — Post-incident.** The incident is logged whole as
critical; detection patterns update from what was learned; the owner
is briefed through the audit interface.

**CRL mechanics.** Hel signs the CRL with its identity key
(Dilithium5, from measured boot): revoked token IDs, reason codes,
Hel sequence number. Pushed over local IPC to every session-table
holder (Core, Chains): 1-second bound, acknowledged receipt. A
subscriber that doesn't ack is non-compliant — its sessions freeze
until it acks or is itself investigated. There is no silent
non-observance of revocation.

**Core's reflex vs. Hel's judgment.** For unambiguous violations —
a domain invoking a capability it doesn't hold, a vector conflict
attempt — Core takes immediate reflex containment (freeze the thread,
mask the source) and hands Hel the incident. Everything ambiguous
belongs to Hel. Reflex is not judgment.

**Expiry is not compromise.** The session_keys grace rule — in-motion
work may finish because it was legal when started — applies to
*expiry and rotation*, never to quarantine. A compromised component's
in-motion work is suspect work: it freezes in Phase 1.

**Quarantine consequences are tiered by dependency.** Quarantine
isolates totally — the component loses everything — so what happens
next depends on what the system loses with it:

- *Peripheral* (a Wi-Fi Fang, a USB Fang): the device goes dark,
  the system degrades gracefully and keeps running.
- *Important* (a GPU Fang): the system keeps running in a degraded
  mode with owner-visible notice — "display quarantined, running
  headless."
- *Existential* (the storage Fang, a Chain everything depends on):
  the system cannot operate without it, so quarantine enters the
  graceful halt protocol (item 4) — it does not crash, it parks.

A compromised storage stack is worse than a halted system: the halt
loses availability, the compromise loses integrity, and security
defines the space of acceptable solutions. The halt protocol must
therefore park state *without* assuming the quarantined component —
suspend-to-RAM style, state held in memory, resumed only after the
component is replaced, cleared, and re-verified.

**No silent security halts** (decided 2026-09-26). Every
quarantine-tier consequence produces a user notice over a Hel/Core-owned
trusted path — a minimal console bypassing the UI stack, independent of
any quarantinable component, so a compromised component can neither
forge an "all clear" nor suppress the alarm. Notices are tiered with
the quarantine tiers and written in plain language: what happened,
what it means, what happens next. False alarms get an "all clear."
The full notice UX (halt screen, ambient integrity indicator, details
view) is item 6's work.

**Trust floor.** Compromise response covers everything above Core.
Core's own integrity is the measured-boot anchor — there is no
in-system response to a compromised Core, only the anchor. Hel cannot
be quarantined by the process it decides; a compromised Hel is item
5's nightmare path, and its answer is the halt rule.

## 9. The halt protocol (locked)

Triggers, tiered by urgency: existential quarantine and critical-log
full halt *fast*; Hel loss halts *gracefully*. The steps:

1. **Close the gates.** Core admits no new sessions, threads, or
   work-starting IPC. Nothing new enters.
2. **Notice.** The trusted-path notice goes out immediately — reason
   in plain language. No silent halts.
3. **Drain, bounded.** Non-suspect in-motion work gets a bounded
   grace period to finish (default 5 s, owner-tunable). Suspect work
   is already frozen (Phase 1). The bound is enforced — a halt that
   waits forever is a hang wearing a trench coat.
4. **Park.** Suspend-to-RAM style: CPU and memory state preserved,
   devices quiesced — quarantined devices fenced, not asked
   politely. The parked state is integrity-anchored: by Hel if alive,
   by Core into the TPM if not. Parking never assumes the
   quarantined component.
5. **Sleep.** The system sleeps with state in RAM. Full power-off is
   the owner's choice from the halt screen.

**Resume** requires Hel alive, measured, and its chain verified —
including the gap itself, logged as "halted T→T′, no events
possible." Quarantined components are replaced with known-good copies
and re-verified before re-admission. The owner gets a resume report:
what halted, when, what was replaced, what verified clean.

**Hel-loss detection** is heartbeats between Core and Hel: 1 s
interval, 3 missed beats = lost (tunable). A slow-but-alive Hel
reports *degraded* instead of missing beats — only silence counts as
loss.

**Idempotent.** A halt trigger arriving mid-halt just records itself;
the protocol runs once. Core orchestrates and is the last thing to
sleep.

## 10. Component resolution: replace and re-verify (locked)

This is the missing Phase 3 detail — what "replaced, re-verified"
actually means. Two judgments, kept separate:

**The running instance is tainted — always discarded.** Freeze
preserves it for forensics; it never runs again. No state migrates
from a tainted instance, ever. (Chain caches are discardable by
design; a fresh Fang re-probes its hardware.)

**The binary is judged by measurement:**

- *Measures clean* (matches the measured-boot expectation): the
  compromise was runtime-only — an exploit, not persistence. A fresh
  instance of the same binary is loaded.
- *Fails measurement*: persistent tampering. The binary is replaced
  from a pristine source — install media or a signed Mimir package,
  signature-verified — and *that* is what loads. (Pristine-source
  mechanics belong to the install-model chapter; Hel defines the
  requirement.)

**Re-admission ceremony** (every step logged as critical):

1. Load from the measured store; verify measurement and signature.
2. Fresh protection domain, fresh HAT grants re-issued by Core per
   the system manifest, fresh tokens. Revoked tokens are never
   reissued — the CRL stands.
3. The component re-registers as if newly loaded: interrupt sources,
   Chain SAT entries, session tables.
4. Hel clears it. The audit log holds the whole chain: quarantine →
   verdict → replacement source → measurement → re-admission.

Measurement-clean re-admission is automatic. Replacement from a
pristine source is flagged prominently in the resume report — it
means something modified the binary on disk, and the owner should
know that.

**Data is separate.** Phase 2's blast radius identifies what the
component touched while suspect. Resolution covers the *component*;
suspect *data* is flagged for the owner with the evidence attached.
Data-level remediation is the filesystem chapter's problem — and
unverifiable data is the owner's call, never the system's silent
guess.

**Open threads — revisit before implementation (noted 2026-09-26).**
§10 assumes answers the install-model and filesystem chapters must
give: the disk/partition layout (where the measured store, the log
Fang's partition, and pristine sources live, and how much room each
gets), and the exact shape of the replace-and-readmit process
against that layout. Good start, not the last word.

## 11. Who watches Hel (locked)

The regress terminates deliberately. There is no Hel-2 — a second
watcher just moves the question. The chain bottoms out:

**TPM/measured boot anchors Core → Core structurally watches Hel →
Hel semantically watches everything above Core.**

Core never judges Hel's *decisions* — that would make Core the real
watcher and restart the regress. Core enforces *structure*:

1. **Liveness with teeth.** The heartbeat isn't a timer tick: Core
   watches Hel's ingestion queue drain. A Hel thread that's running
   but not consuming log entries is a Hel that's not watching —
   halt.
2. **Runtime re-measurement.** Core periodically re-measures Hel's
   code pages against the boot measurement. Modified text pages =
   compromised Hel = halt. Measured boot verifies Hel once; this
   verifies it continuously.
3. **IPC confinement.** Core mediates all capability IPC, so it sees
   every channel Hel holds. A Hel opening a channel outside its
   declared set (Core, log Fang, audit module) — say, to a network
   Fang — is a structural violation: halt.
4. **Domain integrity.** Core owns the MMU. Hel's protection-domain
   boundaries are Core-enforced, not Hel-asserted.

**Hel's self-checks** (chain self-verification, anchor checks) catch
*faults* — bit rot, bugs — not attackers. A compromised Hel can lie
about its own health; self-checks are defense in depth, and logged
like everything else.

**The owner closes the loop.** Every Hel decision — quarantines,
CRLs, tunings — is a critical event in the tamper-evident chain. A
semantically rogue Hel (valid code, lying judgment) cannot hide its
actions from the record. The design makes rogue-Hel *observable*
rather than claiming to make it *impossible* — the human is the top
of the trust chain.

**Independent verification, honestly scoped.** The audit tool
re-verifies chain hashes and TPM anchors without Hel's help. This
catches offline tampering with the stored log — not a Hel that lies
at write time. Stated plainly so nobody mistakes it for more.

**Recovery.** §10's ceremony applies to Hel itself, with Core as
executor: reboot, re-measure; a Hel binary that fails measurement is
replaced from pristine source before it ever runs.

**Backstop.** The platform hardware watchdog guards Core lockup:
reset into measured boot. Below Core there is only the anchor.

## 12. Audit interface (locked)

The audit capability grants read access to the log store. It goes to
owner-designated tooling: a manifest-declared Gate audit module,
granted by the user at enable time. The typical system has one; the
capability is never ambient.

**Ambient state: the integrity indicator.** The shell carries a
persistent security state — green (everything measured clean, no
open incidents), amber (warnings under review, something degraded),
red (active incident). The indicator is always present: it is a
necessary security feature, not a widget. Rendering is
owner-configurable — workspace border tint (the default; caught by
peripheral vision, costs no screen space, never covers content),
tray icon, or both — but it cannot be hidden or disabled. An
indicator that can be silenced is an indicator whose absence proves
nothing. State changes pulse once to catch the eye, then settle; the
indicator opens the incident view. (Rendering details belong to the
shell module system chapter; Hel defines the semantics.)

**Alerts — the Hel-exclusive channel.** Critical alerts never depend
on the UI stack — unconditionally, not "if the UI can't be
trusted." Hel owns a dedicated, secure alert channel to the user
that traverses only Core and hardware: no Chain, no Fang, no Gate
module sits on the path, and no other component can write to it.
The invariant: the alert channel depends on nothing that can be
quarantined — Core and Hel are outside quarantine's reach, hardware
isn't software.
The shell *may* mirror a critical alert for convenience, but the
mirror is never the authoritative signal. The alert is unmistakable
and unforgeable: a distinct trusted-path presentation carrying a
user-chosen trust sigil (picked at setup, rendered only by the
trusted path) — anything claiming to be Hel without the sigil is
not Hel. Warning → digest at an owner-tunable cadence through the
normal UI. Escalation rule: repeated warnings from one source become
a critical-channel alert — patterns outrank the digest. The owner
can pin sources: "always alert me on anything touching storage."
(Hardware hook: the trusted path needs a Core-owned minimal output
— reserved text console / firmware console / serial — that survives
a quarantined display Fang. The Fang chapter will define it.)

**Queries — how.** Three modes, one engine:

1. *Flags* — quick interactive queries from the terminal, the
   system-management instrument:
   `helq --severity critical --since 24h --source fang:nvme0`.
2. *TOML query documents* — complex or saved forensics. The query is
   a closed-schema TOML document (filters: severity, source, event
   type, time range, correlation ID, sequence range; ordering by
   global_seq). A query as a document is reproducible — and itself
   auditable.
3. *Incident view* — TUI browsing from an incident ID through the
   whole Phase 0–4 record: the audit trail of the audit trail.

Every result carries the segment and anchor it was read from, so a
result is re-verifiable later. Queries are read-only — the audit
capability grants no write — and counted as metadata per volume
discipline; exports remain critical events. Full queries run after
resume: the halt screen carries the incident ID and anchor, the
forensics waits for the system. (The full TOML query schema belongs
to the shell module system chapter; Hel defines the semantics.)

**Halt screen** (the no-silent-halts UX): trusted path, plain
language — what happened, what it means, what happens next — with
[Restart and verify] [Shut down] [Technical details]. Details carry
the incident ID and log anchor. False alarms get an "all clear" in
the same plain language.

**Resume report.** After a halt, before normal operation resumes:
what halted, when, what was replaced, what verified clean.

**Tuning.** Detection thresholds, digest cadence, pinned sources —
owner-tunable, and every tuning is itself a critical log event. The
watcher is watched through its own record.

**Export.** Segments can be exported for external analysis; the
export is logged as critical. The trail records who took a copy of
the trail.

## 13. The SystemAI relationship (settled 2026-11-24)

The SystemAI is the system's stability intelligence; Hel is
security. The two meet at a strict reporting protocol:

- **Flags are data, never verdicts.** When the SystemAI flags
  something, it reports all relevant information to Hel — the full
  picture as it sees it — and renders no verdict.
- **Hel re-derives and decides.** Hel does not take the SystemAI's
  word: it re-derives the judgment from the full data and decides
  itself. There is no SystemAI verdict for Hel to comply with.
- **Mutual monitoring.** Hel watches the SystemAI; the SystemAI
  watches Hel. Neither is the other's subordinate in the watching
  relation.
- **The regress terminates at a non-AI terminus.** Below both sits
  the measured-boot fingerprint and a dumb hardware watchdog —
  mechanisms with no judgment to corrupt. The operator is the
  judgment layer above both, closing the loop the same way §11's
  owner closes Hel's.

This section extends §11; it does not replace it. Core's structural
watch over Hel — liveness, re-measurement, IPC confinement, domain
integrity — stands as written.

## 14. Hel's self-set rules (mechanism settled 2026-11-24)

Hel can convert its own false-positive history into rules, by
deterministic bookkeeping — no AI backend, no model:

- Hel counts its own verdicts in the log. A pattern flagged
  repeatedly that resolved as a false flag each time becomes a
  rule, so the same proven-harmless pattern stops tripping
  quarantine.
- **Guardrail 1 — provenance.** A rule cites the log lines that
  justify it, and the rule's creation is itself a logged act.
- **Guardrail 2 — direction.** A rule can only recognize
  normality: de-escalate a pattern already proven harmless. A rule
  can never create permission — the token system alone decides
  what is allowed.

The threshold — how many repeated false flags make a rule — is
**open**. It is deliberately not fixed here: an example number
used in discussion was flagged at the time as probably too low,
and must not harden into spec.
