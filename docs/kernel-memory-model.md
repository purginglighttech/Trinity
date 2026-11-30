# Memory Model (complete — §§4–11 locked 2026-09-26)

**Status:** Complete. All eight burn-down items resolved 2026-09-26;
§§4–11 locked.

## 1. Premise

A large share of modern system failures — crashes, exploits,
instability — trace to how memory is mapped, allocated, and accessed.
Trinity designs its memory model explicitly instead of inheriting
one. This chapter specifies all three, per layer.

Design rule carried in: need-to-know applies to address spaces. A
layer that cannot name a reason to see a page doesn't get the page
mapped.

## 2. Inherited constraints

- Need-to-know layering: no layer sees memory it wasn't granted
  (`philosophy/non_negotiables.md`).
- Core owns the MMU and enforces protection-domain boundaries
  (`security/hel.md` §11).
- One protection domain per thread (`os/scheduler.md` §4).
- Fang hardware access (MMIO ranges, DMA) arrives via HAT; only
  Core installs mappings (`os/interrupts.md` §1).
- Chains never touch device memory; Gate never touches Fang memory
  — absolute layering (`os/chain_contract.md` §7).
- CPU exceptions (page fault, GPF, …) are Core-owned and specified
  here (`os/interrupts.md` §7).
- TLB shootdown protocol deferred here (`os/interrupts.md` §7.2).
- Hel's log store lives behind a dedicated log Fang on its own
  partition; Hel shares no filesystem with watched components
  (`security/hel.md` §7).
- Quarantine fences cores and revokes grants — mappings must tear
  with revocation (`security/hel.md` §8, `security/session_keys.md`
  §5).

## 3. Open decisions (burn-down)

1. ~~Address spaces: what each layer's domain sees — Core's own space,
   Fang domains (code, MMIO windows, DMA windows), Chain domains,
   Gate domains. Separate page tables per domain.~~ — **RESOLVED
   (2026-09-26):** one page-table root per protection domain; Core
   never mapped into domains; a domain sees exactly its code, data,
   granted windows, and IPC/shared buffers (§4).
2. ~~MMIO windows: HAT-declared ranges become Core-installed mappings;
   a Fang cannot widen its own window. Caching policy for device
   memory.~~ — **RESOLVED (2026-09-26):** Core maps exactly the
   HAT-declared ranges at load; UC default, WC only as a
   HAT-declared attribute (§5).
3. ~~DMA and the IOMMU: all device-initiated access through the IOMMU;
   per-device DMA windows scoped by HAT; who programs the IOMMU;
   bounce-buffer rules.~~ — **RESOLVED (2026-09-26):** IOMMU
   mandatory, no exceptions; Core programs per-device windows at
   load; DMA buffers are Core-designated, dual-mapped; bounce only
   where hardware forces it, copied in the Fang's domain (§6).
4. ~~Allocation: who allocates where — Core's allocator(s),
   Fang-local allocation, Chain service memory, Gate module memory;
   policies per layer.~~ — **RESOLVED (2026-09-26):** nobody
   allocates on anyone else's behalf; Core provisions per-domain
   pools at load, each domain allocates within its own; per-layer
   policies (§7).
5. ~~Mapping lifecycle and revocation: capability-mediated map, grant,
   and unmap; revocation and quarantine tear mappings so
   use-after-revoke is impossible by construction.~~ — **RESOLVED
   (2026-09-26):** mappings are born from live grants and die with
   them; freeze → unmap → investigate; unmap isn't done until the
   TLBs forget (§8, depends on §10).
6. ~~Fault handling: Core's page-fault policy — what is fatal, what
   may grow (stacks?), copy-on-write for module loading.~~ —
   **RESOLVED (2026-09-26):** faults are never silently resolved;
   the default is granted death; declared exceptions are stack
   growth and COW module code; W^X throughout (§9).
7. ~~TLB shootdown: the Core-to-Core invalidation protocol.~~ —
   **RESOLVED (2026-09-26):** third Core IPI (TLB_INVALIDATE);
   INVLPG the range, wait for all acks; not bound by the
   general-pool IPI rule (§10).
8. ~~Bulk-data IPC: how Gate → Chain → Fang move data without copying
   the world and without breaking need-to-know — shared windows via
   capabilities.~~ — **RESOLVED (2026-09-26):** Core-provisioned
   per-session shared windows, SPSC, producer RW / consumer RO;
   the same region may be IOMMU-mapped for zero-copy DMA (§11).

## 4. Address spaces (locked)

One page-table root per protection domain. Core lives in its own
address space and is never mapped into any domain — a domain switch
is a page-table root switch.

A domain sees exactly four things: its code, its data, its granted
MMIO/DMA windows, and its IPC/shared buffers. Nothing else. No Fang
sees another Fang's memory; no Chain sees device registers; Gate
sees only what its AATs granted.

The rationale is structural, not policy: the mapping that doesn't
exist can't be attacked. Speculative or malicious reads from a
domain reach only what is mapped — and Core's pages, like every
other domain's pages, are simply not present.

Cost posture (accepted 2026-09-26): a separate Core address space
means every IPC and syscall switches page-table roots — slightly
more expensive per crossing than a shared higher half. Accepted
without hesitation, in the owner's words: *slightly more expensive
beats slightly less secure, every time.*

## 5. MMIO windows (locked)

HAT-declared MMIO ranges become Core-installed mappings. At Fang
load, Core reads the ranges from the HAT grant and maps exactly
those into the Fang's page tables — the Fang cannot widen its own
window because it cannot write page tables, full stop.

Device memory maps **uncacheable (UC)** by default.
**Write-combining (WC)** is available for streaming regions such as
framebuffers, but only as a HAT-declared attribute Core approves at
load — never claimed at runtime.

The guarantee, stated plainly: a Fang's view of hardware is exactly
its HAT grant rendered as page tables. No grant, no mapping; no
mapping, no touch.

## 6. DMA and the IOMMU (locked)

All device-initiated memory access goes through the IOMMU — no
exceptions. A device that can DMA around the IOMMU is a device
that can write any domain's memory, and that ends here.

At Fang load, Core programs the IOMMU tables for the device's
requester ID so the device can reach *only* the Fang's designated
DMA buffers. The window is scoped by the HAT, exactly like MMIO.
The Fang never touches IOMMU tables; Core installs them with the
Fang's lifecycle and tears them down with it.

DMA buffers are Core-designated regions, mapped twice by Core:
once into the Fang's address space (so the driver builds
descriptors) and once into the IOMMU (so the device reaches them).
One region, two mappings, both from Core.

Bounce buffers exist only where the hardware forces them — a
device whose addressable range can't cover the window. The bounce
copy happens inside the Fang's domain, never in Core; Core doesn't
touch data.

The guarantee: a compromised or faulty device can corrupt at most
its Fang's DMA buffers. It has no path to any other domain's
memory, because the IOMMU tables say so.

## 7. Allocation (locked)

Nobody allocates on anyone else's behalf. Core provisions physical
pages to each domain at load — sized from the manifest (Gate),
the HAT (Fang), or the Chain spec — and each domain allocates
within its own pool using its own allocator. Core never reaches
into a domain's pool; a domain never reaches into Core's, and
never into another domain's. Allocation is local; provisioning is
Core's.

A Chain bundled with Fangs gets its own pool from Core. What it
receives from the bundle is capability tokens (SATs), not memory.
Bulk sharing between domains is always an explicit Core-built
window (§10), never one domain spending another's pool.

Policies per layer:

- **Core:** bump + slab for fixed structures (page tables,
  capability tables) — deterministic, no fragmentation games
  inside the TCB.
- **Fang:** the driver's own choice within its pool — driver code,
  driver business, in a memory-safe language.
- **Chain:** slab for fixed-size service objects (sessions, cache
  entries, table nodes).
- **Gate:** the module runtime's allocator within the module's
  pool.

The shape of it: a runaway allocator can exhaust only its own
domain's pool. It cannot eat Core's page tables or another
domain's buffers. Exhaustion is a per-domain fault, logged to
Hel — not a system-wide event.

## 8. Mapping lifecycle and revocation (locked)

Mappings are born from grants and die with them. Core creates a
mapping only from a live capability grant — HAT, SAT, AAT, or an
explicit share grant. When the grant dies (CRL revocation,
quarantine), Core tears every page-table entry *and* IOMMU entry
derived from it. There is no path to re-derive the mapping without
the grant, and the grant is dead. Use-after-revoke is impossible by
construction, not by discipline.

Ordering with containment: the suspect is frozen first —
descheduled, unable to run — then Core unmaps while it can't act,
then investigation proceeds. This is §8's compromise response with
the memory dimension made explicit.

One dependency, stated plainly: an unmap isn't done until the TLBs
forget. A stale TLB entry is a mapping that outlived its
revocation — so this section leans on the shootdown protocol (§10).

## 9. Fault handling (locked)

Core owns page faults, and the policy is simple: **faults are never
silently resolved.** The default for a null deref, a wild write, or
an execute-never violation is that the faulting thread is granted
death. We don't kill anything in this system — death is granted,
through the same grant language as everything else. Hel logs the
grant; a pattern of faults from one domain escalates toward
compromise response, because faults are forensic evidence.

Two exceptions, both declared up front and never improvised:

- **Stack growth.** Stacks are provisioned with guard pages; Core
  extends the stack mapping on a guard-page fault, up to the
  manifest-declared limit. Past the limit, death like anything
  else.
- **Copy-on-write module code.** Gate module code pages are
  measured, read-only, and shared between instances of the same
  module version; private data starts copy-on-write. Memory saved,
  security unspent — the pages cannot change.

And throughout: **W^X.** Data pages are never executable; code
pages are never writable. The hardware enforces it; a violation
fault is just another grant of death.

## 10. TLB shootdown (locked)

A third Core-to-Core IPI joins `RESCHEDULE` and `WAKE`:
**`TLB_INVALIDATE`.** When Core unmaps a range — revocation,
quarantine, domain teardown — it shoots down every core that ran
the domain's threads. Each target invalidates the range (`INVLPG`
per page) and acknowledges; the initiator waits for every ack
before the unmap counts as complete. No ack, no completion — a
core that won't acknowledge a shootdown is a hung core, which is
watchdog territory, not a condition to ride out.

Explicit carve-out: unlike scheduler IPIs, shootdown is *not*
bound by the general-pool rule. It must reach every core holding
stale entries, including dedicated cores running the revoked
domain's threads. (Hel's core never runs other domains' threads,
so it never has anything to forget.)

This is the mechanism §8 depends on: an unmap isn't done until
the TLBs forget, and now there's a protocol that makes "forget"
verifiable.

## 11. Bulk-data IPC (locked)

Gate → Chain → Fang must move bulk data — file blocks, packets —
without copying at every layer and without breaking need-to-know.
The answer is Core-provisioned shared windows, one per session.

At channel setup, Core maps a shared region into both domains:
producer side read-write, consumer side read-only, sized from the
manifest. Neither side can remap or widen it. Traffic flows as
single-producer/single-consumer rings — the same lock-free shape
as isochronous IPC (`os/scheduler.md` §8). The window dies with
the session's token: born from grants, die with them (§8).

The convergence the whole chapter was building toward: the same
region may be installed in the IOMMU for the Fang's device. One
region, mapped into the producer's domain, the consumer's domain,
*and* the device's DMA window — the device DMAs straight into the
buffer the Gate module filled. Zero copies, zero new trust: every
mapping in that chain was installed by Core from a live grant.

Need-to-know holds because the window is per-session, never a
global shared heap. Sessions cannot see each other's windows, and
a window's pages are exactly the pages its token allows.
