# Fang Structure (complete — §§4–14 locked 2026-09-26)

**Status:** Complete. All eleven burn-down items resolved
2026-09-26; §§4–14 locked.

## 1. Premise

The Fang is the meat and potatoes of the system — where hardware
meets software, where every driver lives. Excluding Hel, it is the
most important structure in Trinity: get the Fang wrong and the
system fails, because every other chapter assumed a working Fang
without defining one.

## 2. Inherited constraints

- One device = one Fang, mechanically enforced through exclusive
  HAT ownership (`philosophy/non_negotiables.md`).
- Absolute layering: Gate → Chain → Fang → Core; no layer
  skipping, no Fang delegation/subdrivers, no Gate-to-Fang access
  (`os/chain_contract.md` §7).
- "Core routes; Fang handles": Core owns interrupt routing and
  acknowledgment plumbing; the Fang owns device logic
  (`os/interrupts.md` §1).
- A Fang is a protection domain: one page-table root, its code,
  data, granted MMIO/DMA windows, IPC buffers — nothing else
  (`os/memory_model.md` §§4–6).
- Nobody allocates on anyone else's behalf: the Fang allocates
  within its own Core-provisioned pool (`os/memory_model.md` §7).
- Dead-man deadlines per device class: network 10 ms, audio
  20 ms, storage 50 ms, input/display/default 100 ms
  (`os/interrupts.md` §4).
- Session keys: one session per token; the Koda VM performs
  handshakes transparently (`security/session_keys.md`).
- Compromise response and component resolution: freeze default,
  tainted instances never run again, fresh instances from
  measured binaries (`security/hel.md` §§8, 10).
- The install medium carries the broad Fang library; the
  installer installs only the Fangs the machine needs
  (`os/install_model.md`).

## 3. Open decisions (burn-down)

1. ~~What a Fang is: one device, one Fang, one protection domain —
   the driver and its domain, a library OS rather than a Core
   plugin.~~ — **RESOLVED (2026-09-26):** one device = one Fang =
   one domain; a library OS holding a HAT; the unavoidable path
   and the unreachable object (§4).
2. ~~The HAT in full: contents of the Hardware Access Token (MMIO
   ranges, IRQ vectors, DMA rights, device identity); exclusive
   ownership, mechanically enforced.~~ — **RESOLVED (2026-09-26):**
   the HAT names device, windows, and wires; Core's device
   registry enforces one live HAT per device; no sharing plumbing
   exists (§5).
3. ~~Fang lifecycle: load → bind → serve → suspend/resume → unload;
   hot-plug and device removal.~~ — **RESOLVED (2026-09-26):**
   two-phase init (no hardware before bind); suspend/resume for
   power management; quarantine unload snapshots before the tear;
   hot-plug is the lifecycle on demand (§6).
4. ~~Interrupt handling inside the Fang: handler thread, single-use
   reply capability acknowledgment, dead-man deadlines, what a
   deadline miss costs.~~ — **RESOLVED (2026-09-26):** exactly one
   ack per interrupt; Core distinguishes dead/slow/handled with
   no ack-of-ack — the capability is an observation mechanism;
   bottom-half discipline (§7).
5. ~~Fang threading model: how many threads, what kinds (IRQ thread,
   service threads), scheduling classes.~~ — **RESOLVED
   (2026-09-26):** three thread kinds (IRQ handler, service, IPC),
   all manifest-declared and Core-granted; the Chain sees only
   the IPC surface (§8).
6. ~~The Fang/Core interface: what the 12 syscalls mean for a Fang;
   what a Fang may ask Core for — and nothing else.~~ —
   **RESOLVED (2026-09-26):** closed request set of seven
   categories; everything else forbidden — if it isn't on the
   list, the syscall doesn't exist for the Fang (§9).
7. ~~The Fang/Chain interface: the service surface a Fang exposes
   upward; session-keyed IPC; the shape of a Fang's API.~~ —
   **RESOLVED (2026-09-26):** the Chain speaks to IPC threads in
   sessions about service, never hardware; the service ABI names
   no register — the silo made concrete (§10).
8. ~~Fault isolation and restart: a Fang crash must not take the
   system; restart semantics and state recovery.~~ — **RESOLVED
   (2026-09-26):** the fault is local, the consequence is tiered
   (per Hel §8) — a dead storage/graphics Fang is a global event
   in effect; restart is rebirth from the measured binary, the
   device is the truth (§11). *Corrected 2026-09-26:* the first
   draft called a dead Fang "a local event" without qualification.
9. ~~The LibOS question: what runtime Fang code executes on —
   native Maia, Koda VM, or both; what the driver execution
   environment provides.~~ — **RESOLVED (2026-09-26):** the Fang
   *is* a LibOS written in Maia — unitary, one binary, one
   domain. No driver/framework split; shared code travels as
   Maia source via Mimir, never as a shared binary. Koda only
   in session handshakes (§12). *Corrected 2026-09-26:* the
   first draft described driver code "linked against the Fang
   LibOS library" — a framework monoculture the owner rejected.
10. ~~Fang manifests: device IDs, HAT requirements, pool sizing, IRQ
    needs; how the installer matches Fangs to hardware.~~ —
    **RESOLVED (2026-09-26):** the manifest is the Fang's declared
    self — everything Core needs, nothing discovered at runtime;
    the manifest is the ceiling (§13).
11. ~~The 12-syscall table: enumerate Core's ABI — cited three times
    as §6.1 but never written. Draft from the book's accumulated
    constraints; the Fang is its primary consumer. (May migrate to
    a Core chapter later.)~~ — **RESOLVED (2026-09-26):** twelve
    syscalls enumerated; map/unmap, IOMMU, and device registry
    are Core-internal, not syscalls; everything else rides IPC
    (§14).

## 4. What a Fang is (locked)

One device, one Fang, one protection domain. A Fang is the driver
*and its domain*: a measured binary Core launches into a fresh
protection domain, holding a HAT that is the complete and
exclusive description of its hardware rights. The Fang carries its
own runtime inside its pool — its allocator, its threads — making
it a **library OS**, not a plugin into Core. Core routes
interrupts, installs mappings, enforces boundaries; everything
else is the Fang's business. The Fang never asks Core to do
driver work, and Core never does any.

The thesis, in the owner's words: **the Fang is the unavoidable
path and the unreachable object.** Everything reaches hardware
through a Fang — no MMIO, DMA, or interrupt path exists that
bypasses one; Core doesn't drive hardware, Chains don't touch
registers, Gate never sees a device. And yet nothing has direct
access to a Fang: not even the Chain that bundles it reaches in.
The Chain holds SATs and speaks session-keyed IPC across a
protection-domain boundary; Core manages the Fang's domain but
never invokes driver logic. The Fang's threads, data structures,
and allocator state are visible to nobody.

That is the beauty of it: a single narrow waist for all hardware
access, and no hand that can reach through it.

## 5. The HAT in full (locked)

The HAT names the device, the windows, and the wires:

- **Device identity** — bus, vendor/device IDs: the physical
  device this token is bound to.
- **MMIO ranges** — the physical ranges Core will map into the
  Fang's domain (`os/memory_model.md` §5).
- **IRQ vectors** — the interrupt vectors Core will route to this
  Fang (`os/interrupts.md` §1).
- **DMA rights** — IOMMU scope and DMA buffer regions
  (`os/memory_model.md` §6).

The HAT is issued at Fang load and dies at unload or quarantine —
and when it dies, every mapping it ever created dies with it
(`os/memory_model.md` §8).

Exclusivity is a registry, not a rule. Core keeps a device
registry: one device, one live HAT. A bind request for an
already-bound device fails — there is no second token to steal,
race, or confuse. The Fang cannot share its device because there
is no mechanism to express sharing. The "no subdrivers" rule
isn't policy; it's the absence of plumbing.

## 6. Fang lifecycle (locked)

Load → init → bind → serve → suspend/resume → unload. The
ordering is the design:

- **Load.** Core verifies the binary (measurement), creates the
  protection domain, provisions the pool, installs code/data
  mappings. No hardware yet.
- **Init, phase 1.** The Fang builds data structures and starts
  its threads. It cannot touch the device — the device isn't
  mapped.
- **Bind.** Core issues the HAT, installs MMIO mappings, programs
  the IOMMU, routes IRQ vectors, marks the device bound in the
  registry.
- **Init, phase 2.** Now the driver probes and initializes the
  hardware. Only after the device answers correctly does the Fang
  report ready. A device that doesn't answer is a failed bind,
  not a running Fang.
- **Serve.** Normal operation: interrupts, Chain IPC, DMA.
- **Suspend/resume.** Power management: quiesce the device, mask
  its interrupts, park DMA; resume re-establishes it all. Hel's
  halt protocol leans on this when it parks healthy devices.
- **Unload.** Revoke the HAT, tear the mappings, tear down the
  IOMMU, unbind the registry, destroy the domain. A quarantine
  unload differs in exactly one way: freeze and snapshot for
  forensics *before* the tear.

Hot-plug is the lifecycle on demand: device arrival → Core
matches it against Fang manifests (§13) → load and bind. Surprise
removal is surprise unload: HAT revoked, mappings torn, the Fang
granted death, the Chain notified that its Fang vanished. The
Chain degrades per its contract — it doesn't crash with it.

## 7. Interrupt handling inside the Fang (locked)

The handler thread does the urgent minimum and gets out. Device
raises IRQ → Core routes it to the Fang's dedicated handler
thread, delivering a **single-use reply capability** → the thread
services the hardware (reads status, captures data, kicks DMA) →
consumes the reply capability to acknowledge → Core issues the
EOI.

Three properties fall out of that shape:

- **Exactly one ack per interrupt.** The capability is
  single-use: the Fang can't ack twice, can't ack someone else's
  interrupt, and if the handler is granted death without acking,
  the capability dies with it.
- **No ack-of-ack, because there's nothing to disambiguate.**
  Invoking the capability is a syscall, not a network packet —
  the Fang either made it or it didn't, and Core can see which.
  Capability consumed in time: handled, EOI issued. Not
  consumed and the thread dead: the handler died — mask the
  IRQ, log to Hel, escalate. Not consumed, thread alive,
  deadline passed: the handler is too slow — mask the IRQ, log,
  pattern escalates to quarantine. Three states, zero extra
  messages. The capability is an observation mechanism, not
  just an ack mechanism.
- **Dead-man deadlines are the Fang's heartbeat.** The handler
  must ack within its class deadline (network 10 ms, audio
  20 ms, storage 50 ms, input/display/default 100 ms). A miss is
  a Fang fault: Hel logs it, the device's interrupts get masked
  to stop the storm, and a pattern escalates to quarantine.
  Slow drivers don't get to wedge the system quietly.

**Bottom-half discipline:** the handler captures hardware state
and queues work; everything heavy goes to service threads (§8).
The handler never does work that could miss its own deadline.

## 8. Fang threading model (locked)

Three thread kinds, all in the Fang's domain, all
manifest-declared. The manifest states how many threads and what
classes; Core grants them — class is granted, not claimed — so a
Fang cannot spawn an unbounded thread army:

- **IRQ handler thread** — one per Fang (per vector group, if the
  device has several). High scheduling class; isochronous for
  audio-class Fangs whose deadlines are about streaming, not just
  latency. Does the urgent minimum (§7).
- **Service threads** — the bottom half: process packets, manage
  DMA descriptor rings, run device state machines. Normal class;
  high where the device's latency demands it.
- **IPC threads** — serve the Chain's session-keyed requests.
  This is the Fang's voice upward: the Chain never sees the
  handler or the service threads, only this surface.

The shape of the guarantee: the Chain cannot stampede the
hardware — it talks to IPC threads, which queue to service
threads, which are the only threads that touch the device
alongside the handler. And the Fang cannot stampede the
scheduler — its thread count and classes were granted up front,
from its manifest.

## 9. The Fang/Core interface (locked)

A Fang may ask Core for exactly seven things — the closed request
set. If it isn't on this list, the syscall doesn't exist for the
Fang:

1. **Interrupt wait** — block until an IRQ arrives on its
   vectors; delivery carries the single-use reply capability.
2. **Interrupt acknowledge** — consume the reply capability (§7).
3. **IPC send/receive** — on its session-keyed channels to its
   Chain, and nothing else.
4. **Thread spawn/exit** — within its granted count and classes
   (§8); to exit is to be granted death.
5. **Yield/sleep** — voluntary deschedule, timer sleep.
6. **High-resolution time** — capability-granted
   (`os/scheduler.md` §10). **LOCKED (2026-10-03):** coarse timer
   is the default; high-resolution time is granted only on
   explicit request with demonstrated need, subject to audit
   during Fang certification — "because I can" is not
   justification. This limits the side-channel attack surface.
7. **Lifecycle signals** — report ready (init phase 2 → serve),
   report fault.

And explicitly never: map/unmap (Core installs mappings from the
HAT, unasked and unaskable), IOMMU programming, device registry
access, threads beyond grant, IPC to anyone but its Chain. The
Fang never asks Core to do driver work, and there is no syscall
by which it could.

## 10. The Fang/Chain interface (locked)

The Chain speaks to IPC threads, in sessions, about service —
never about hardware. The Fang exposes a **service ABI**: a
closed set of operations per device class, declared in its spec —
storage reads/writes/flushes, network sends/receives, and so on.
Every call arrives on a session-keyed IPC channel built from a
SAT; no session, no service. Bulk data moves through
Core-provisioned shared windows (`os/memory_model.md` §11), not
through the messages.

The need-to-know line, stated hard: the Fang never exposes
registers, DMA descriptors, interrupt state, or internal data
structures upward. The Chain asks for *service* ("write these
blocks") and receives *results* ("written" / error) — it learns
nothing about *how*. A compromised Chain can abuse the service
ABI, but it cannot reach through it: no operation in the ABI
names a register.

This is the silo concept made concrete: the service ABI is the
silo wall. Everything the Chain needs crosses it; nothing else
can.

## 11. Fault isolation and restart (locked)

The fault is local; the consequence is tiered. A dead Fang
corrupts nothing outside its domain — its mappings tear, its
IRQs mask, its IOMMU windows come down, and the rot spreads
nowhere. The silo holds. But losing the Fang means losing the
device, and the device's importance decides what the system
does: peripheral goes dark, important degrades with notice,
existential halts (`security/hel.md` §8). A dead storage or
graphics Fang is a global event in *effect* even though it is a
local event in *cause*. The Chain is notified, its sessions die
with the token, and it degrades per its contract.

Restart is rebirth, not revival. The replacement is a fresh
instance from the measured binary (`security/hel.md` §10): new
domain, new HAT via registry re-bind, fresh sessions. It
inherits nothing from the dead instance's memory — init phase 2
re-probes the hardware and rebuilds driver state from the device
itself. In-flight operations report failed; upper layers retry.
This is safe because of no-queued-success-fiction
(`os/chain_contract.md` §7): the Fang never reported success for
work it hadn't committed to the device, so there is nothing to
contradict. The device is the truth; the driver's memory was
always expendable.

## 12. The LibOS question (locked)

A Fang *is* a LibOS, written in Maia. Driver logic and OS
personality are authored together — allocator over the Fang's
pool, thread structure, IPC handling, HAT awareness, the service
ABI — and compiled to one native binary running in one
protection domain. There is no driver/framework split: no
prebuilt "Fang LibOS library" that driver code links against,
because a shared framework binary would be a monoculture — one
bug in it, every Fang bleeds, and that is a silo violation in
spirit.

Shared code still exists, but it travels as Maia *source*
modules via Mimir and compiles into each Fang individually. Two
Fangs may share ancestry; they never share a binary, and they
never share fate.

Koda's involvement ends where the owner drew it: the Koda VM
performs session-key handshakes transparently in the IPC path
(`security/session_keys.md`), and nothing else. The driver runs
native; the handshakes happen beneath it, unseen.

Writing a Fang means writing Maia: one language, one binary, one
domain, one device.

## 13. Fang manifests (locked)

The manifest is the Fang's declared self. Everything Core needs
to launch, bind, and police the Fang comes from it — nothing is
discovered at runtime, probed, or negotiated:

- **Device identity** — bus, vendor/device IDs, compatible
  strings: the hardware this Fang drives. This is what Core
  matches at hot-plug.
- **HAT requirements** — MMIO ranges, IRQ vectors, DMA scope:
  the exact hardware rights the Fang needs, so Core can build
  the HAT and install the mappings.
- **Pool sizing** — the physical RAM Core provisions: code,
  data, DMA buffers, IPC rings.
- **Thread declaration** — how many threads, what classes: the
  basis for Core's grant (§8).
- **Service ABI version** — what the Fang exposes upward, so
  Chains can match (§10).
- **Measurement** — the expected binary hash, verified before
  launch (§6).

The manifest is the ceiling: Core provisions to it, grants to
it, and polices to it. A Fang cannot want more at runtime than
it declared at rest. Anything undeclared doesn't exist.

## 14. The 12-syscall table (locked)

Cited three times as §6.1, never written — until now. Core's
complete ABI, drafted from the book's accumulated constraints:

| # | Syscall | Purpose |
|---|---------|---------|
| 1 | `thread_spawn` | Create a thread in a domain — within granted count and classes |
| 2 | `thread_exit` | Terminate self — to exit is to be granted death |
| 3 | `thread_yield` | Voluntary deschedule |
| 4 | `thread_sleep` | Sleep until timer or IPC arrival |
| 5 | `ipc_send` | Send a message on a capability channel |
| 6 | `ipc_recv` | Block for / receive a message — interrupt wait rides here |
| 7 | `ipc_reply` | Consume the single-use reply capability — interrupt ack rides here; no new syscall |
| 8 | `domain_create` | Create a protection domain — capability-gated |
| 9 | `domain_destroy` | Destroy a domain — unload, quarantine |
| 10 | `time_now` | High-resolution time — capability-gated |
| 11 | `token_issue` | Mint a capability token — narrowing only; derivation recorded for Hel |
| 12 | `share_window` | Request a Core-provisioned shared memory window between domains |

Deliberately *not* syscalls: map/unmap, IOMMU programming,
device registry access, HAT issuance at bind. Those are
Core-internal operations driven by the HAT lifecycle — there is
no syscall by which a domain could invoke them. Lifecycle
signals (report ready, report fault) ride `ipc_send` to Core,
the same way the interrupt ack rides `ipc_reply`.

The philosophy of the table: the twelve are the complete
surface. Everything else rides IPC. (May migrate to a Core
chapter if one is ever written; the Fang is its primary
consumer, so it lives here for now.)
