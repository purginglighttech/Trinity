# The Chain Contract

**Status:** v0.2 (2026-09-26) — §6 routing and caching resolved; no open items
**Parent doc:** Trinity Platform Design Document — §6.3 (Chain — Service API), §7 (Token Chain Security Model)
**Book path:** `os/chain_contract.md`
**November additions (folded in 2026-11-29):** §8 quarantine semantics
(resolved 2026-11-24); §9 log-entry format (candidate, not settled)

## 1. The Rule

> **The Chain is the front-facing interface for the Fang. It translates,
> routes, and enforces — it never reimplements.**

### 1.1 Why the Chain layer exists

Most microkernel designs have no equivalent of the Chain — clients talk to
servers directly. Trinity inserts it as a deliberate extra layer of
security: the Chain stands between Gate and Fang so that a misbehaving or
compromised Gate module can damage at most the Chain it talks to, never
the Fang behind it. The Chain absorbs the blast — it validates, translates,
and enforces, and the Fang only ever sees well-formed, authorized requests
arriving through the SATs it issued. A Gate module that messes with a
Chain cannot reach past it to the hardware. This is the silo wall made
structural.

## 2. What the Chain Does

| Duty | Description | Example |
|------|-------------|---------|
| **Translate** | Converts Gate's service-level API calls into the proper Fang's ABI | `vfs_open("/etc/config")` → `nvme_read(lba, count, buffer, sat)` |
| **Route** | Determines which Fang serves a request | path → volume → NVMe Fang; socket → interface → IGC Fang |
| **Enforce** | The policy boundary. Validates AATs, path restrictions, rate limits | A Gate app cannot reach a device the Chain does not expose — overreach dies here |
| **Shape** | Service-level data processing in flight | Assembling Fang block reads into a file stream; framing TCP segments |

Mount tables, namespace resolution, and interface tables live in the Chain.
They are service state, not device logic.

## 3. What the Chain Never Does

- No MMIO, no DMA, no device registers. Ever.
- No reimplementation of Fang logic, no copies of driver code paths.
- The Chain knows *which* Fang to call and *how to ask* — never *how the
  device works*.

```toml
# /platform/os/chain_contract.toml
[chain]
role = "front_facing_interface_for_fangs"
reimplements_fang = false
touches_hardware = false

[chain.duties]
translate = "service API -> fang ABI"
route = "request -> owning fang"
enforce = "AAT validation, path sandbox, rate limits"
shape = "service-level data assembly, no device logic"

[chain.prohibitions]
mmio = false
dma = false
device_registers = false
copied_driver_logic = false
```

## 4. Refined Call Flow

```
Gate:  vfs_open("/etc/config", O_RDONLY) + AAT
  |
Chain: validate AAT (§7.5 checklist); check path against sandbox policy
  |
Chain: resolve path -> volume -> NVMe Fang; translate to nvme_read(lba, …)
  |
Fang:  validate SAT; execute via MMIO/DMA (Core memory_map as needed)
  |
Fang:  return blocks via IPC
  |
Chain: assemble stream; return to app
  |
App:   never saw the Fang, the hardware, or the kernel
```

Note the Fang "further processes" the request toward Core exactly as before —
the Chain→Fang→Core pipeline is unchanged. What this section adds is the
contract governing the Chain's middle position.

## 5. Enforcement as a Security Property

The Chain is the **confinement boundary** for Gate. Even a malicious app
holding a valid AAT can only invoke the Chain APIs its token grants, and the
Chain maps those to the minimal Fang operations required. Consequences:

- There is no path from Gate to Fang that bypasses the Chain.
- There is no path from Chain to hardware that bypasses the Fang's HAT.
- A compromised Chain can misuse its Fangs' SATs but cannot touch hardware
  directly, forge HATs, or reach Fangs outside its bundle — which bounds the
  blast radius and is exactly what the §7.8 compromise response assumes.

## 6. Routing Structures and Caching — RESOLVED (2026-09-26)

### 6.1 Routing structures (delegated with contract requirements)

Per-Chain routing structures (VFS mount tables, TCP/IP interface tables,
etc.) are specified in the individual Chain specs — routing is service
state, and its shape is service-specific.

The Chain's Fang set is fixed at initialization: the Chain receives its
bundle of SATs at load, and that bundle never grows at runtime. Routing is
therefore selection *within* the initialized bundle — which of my Fangs
serves this request — never discovery. A Chain cannot probe a Fang it
holds no SAT for; without the token there is no path, so this is impossible
by construction, not merely forbidden by policy.

The contract requires of every routing Chain spec:

- The table's structure and lookup semantics.
- How a Gate request maps to a (Fang, SAT) pair — the routing decision,
  stated as a pure function of the request and the table, ranging only
  over the initialization bundle.
- Behavior on routing miss: a clean error to Gate. A miss is not a license
  to go looking.
- Deterministic, auditable decisions: Hel must be able to reconstruct why
  a request was routed where it was.

*The silo model:* the Chain is the silo — the true containment unit of the
system. Fangs are the grain that fills it: device capabilities held as
SATs, fixed at initialization. Gate applications are the consumers that
draw from the silos. Grain never leaves the silo except through the
Chain's service interface; consumers never reach past the silo walls.

### 6.2 Chain-level caching (resolved)

Caching is service-level shaping — a Chain duty, permitted in principle.
The Fang is the source of truth; Chain caches are hints, always
discardable, never shared between Chains, never placed in the Fang.

Contract rules:

1. **No early acknowledgment, ever.** A Chain never reports success for an
   operation the Fang has not completed. Data queued but uncommitted,
   presented as "done," is a source of system instability — crashes,
   revocations, and flush-ordering bugs turn phantom acknowledgments into
   corruption or silent data loss. There is no write-back. There is no
   dirty cache.
2. **Write-through always.** The cache is updated only after the Fang
   accepts the write. Gate never observes a write the Fang hasn't accepted.
3. **Blocking is per-operation, not per-cache.** Waiting for Fang status
   blocks the caller only for critical operations — metadata commits,
   security-relevant writes, anything whose next step depends on
   durability. Non-critical operations complete asynchronously: the Chain
   returns a pending handle and delivers completion later. Completion still
   means the Fang acknowledged; "done" is never reported early, blocking
   or not.
4. **Declared policy.** Every caching Chain's spec states: cache scope,
   invalidation mechanism, and worst-case staleness bound. No bound, no
   cache.
5. **Invalidation mechanisms** (at least one per cached scope):
   - *Fang generation counters* — where the Fang exposes a monotonic
     generation per region, cached entries carry the generation at fetch
     and revalidate before serving;
   - *TTL* — entries expire after a declared bound, stated in the spec;
   - *Write invalidation* — any write through the Chain invalidates
     overlapping entries before ack.
6. **Revocation drops cache.** On Hel revocation/compromise events
   affecting a SAT, the Chain drops every entry fetched under that SAT.
   With no dirty cache, dropping is always safe — nothing acknowledged is
   ever lost.

### 6.3 Prior open items (history)

- ~~Per-Chain routing table structures — specified in the individual Chain
  specs.~~ Resolved as delegated with contract requirements, §6.1.
- ~~Chain-level caching — coherence and invalidation policy need design.~~
  Resolved, §6.2.
- ~~Chain-to-Chain communication — undecided.~~ **RESOLVED (2026-09-18):
  Chains never call Chains. See §7.**

## 7. Composition Model — RESOLVED (2026-09-18)

**Chains never call Chains.** Composition happens in exactly two places:

1. **Inside the bundle.** If a Chain needs a capability that lives in another
   Fang (e.g., the TCP/IP Chain needs certificates from storage), it bundles
   that Fang itself. A Fang may issue differently-scoped SATs to different
   Chains — the NVMe Fang can grant the VFS Chain broad filesystem access
   while granting the TCP/IP Chain a narrow read-only SAT scoped to the
   certificate store. Least privilege between Chains, using the existing
   token machinery (§7.3), no new primitives.
2. **At the Gate layer.** A Gate app links every Chain it needs and holds a
   separate AAT (and session) per Chain — VFS + TCP/IP + …. Composition of
   services happens in the app, not between Chains. This is what keeps Chains
   from bloating into mega-services.

**Application-optimized bundles (2026-09-27):** because the Chain sits
between Gate and Fang, APIs from multiple drivers can be bundled into a
specialized Chain shaped for a specific application — e.g. storage + GPU +
audio Fangs composed into one bundle tuned for a video editor's access
patterns. The gatekeeper position is what makes this possible: the bundle
is an optimization surface the Fang layer alone could never offer, and the
app gets hardware efficiency without ever touching a driver directly.

**Invariant (absolute):** Gate never touches a Fang directly. Every hardware
touch flows Gate → Chain → Fang → Core. No skipping layers, no lateral calls.

## 8. Quarantine Semantics on Chain Calls — RESOLVED (2026-11-24)

Quarantine reaches Chain calls as a state of the caller, not a
property of the call:

- **Quarantine is a state the src is in.** While a source is
  quarantined, its log entries carry a `(quarantine)` flag, so a
  single line shows the actor's standing.
- **Release is its own act.** A release from quarantine logs its
  own line, with state Success or Denied — it is never a silent
  side effect of another act.
- **Most Chain-call quarantines are Hel pause-and-verify.** The act
  looks off; Hel quarantines the source immediately, then checks
  whether the source's token actually covers the act. Verification
  follows containment, not the other way round.
- **Cost, stated plainly.** A quarantined call may wait seconds at
  most. That overhead is accepted for the security it buys, and is
  expected to shrink as Hel's picture of "odd" sharpens.

## 9. Chain Log-Entry Format — CANDIDATE (proposed 2026-11-24, NOT settled)

Proposed format for the flat log line recording a cross-boundary act:

`src :: tgt :: date/time :: state :: token id`

- One flat `::`-separated line per act; no payload field.
- `state` ∈ {Denied, Quarantine, Success}.
- The token id is always the original grant — tokens are never
  re-granted or delegated narrower (settled separately,
  2026-11-23/24).

This format is a candidate under consideration. It is recorded here
so the proposal is not lost; it is not part of the locked contract
above.
