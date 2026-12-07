# Purging Light Tech — Organization Design

**Status: DESIGN SHEET.** This document describes the shape of
Purging Light Tech as an organization: what it is, how it governs
itself, how it handles money, and what is still undecided. Sections
marked **settled** are decisions already made. Sections marked
**open** are questions the design still holds — they are listed
deliberately, so a reader can see exactly where the shape is final
and where it is not.

Purging Light Tech is the organization behind Trinity. The software
design lives in the rest of this repository; this sheet is about the
organization that carries it.

## 1. Identity

- **Name:** Purging Light Tech.
- **Domain:** purginglight.tech
- **Motto:** *Lux sine tenebris non est lux omnino.*

## 2. What the organization is — settled

- **Freedom and open source are requirements, not choices.** Most
  projects treat openness as an option the maintainer can revisit.
  Purging Light Tech makes it a condition of the organization itself.
- **Total openness.** Everything is in the open — the designs, the
  full SoC firmware, the boot specifications — or nothing is. There
  is no closed layer exempted from that rule, because openness is the
  precondition of auditability: anyone can check any claim the
  organization makes against the source it came from. Don't trust the
  system; trust the source.
- **The organization is the permanent destination.** Purging Light
  Tech exists to hold the work permanently, under its own terms. It
  is not a vehicle toward an acquisition, a sponsor's roadmap, or an
  exit.
- **Design credit belongs to the organization**, never to a person.
  There is no founder figure at the center of the design; the work is
  attributed to Purging Light Tech as an org.

## 3. Credit, licensing, and provenance — settled

- **Attribution floor.** Anyone may use this technology. The minimum
  credit is the line: *Based on Trinity by Purging Light Tech* —
  greppable in the source, or present in the documentation when only
  a binary is distributed.
- **Licensing.** Purging Light Tech's own code is MIT, chosen for
  maximum flexibility: forcing a license choice on the user would
  contradict what open source means here. The license is part of the
  initial design step of every project, not an afterthought.
- **Provenance.** Where ideas came from is recorded openly, in a
  dedicated provenance record, separate from authorship. Credit is
  given for seeds and sources, in the open, where it can be checked.
- **IP boundary.** Ideas fenced by an employer's intellectual
  property are never used. What carries over from past work is the
  reaction — the knowledge of what failed and why — never the
  implementation.

## 4. Governance — settled

- **A board of the community.** The organization is governed by a
  board made up of members of its community.
- **Seats by domain.** The board holds at least one and at most two
  seats from each of four domains — **tech, user, dev, exec** — so no
  single constituency can outvote the others into a cage.
- **The board makes the organization decisions.**
- **Committees.** Each board member is, in time, the representative
  of their own committee: a living group in each domain that sends
  its representative up to the board. A seat answers to a constituency,
  not just a title.
- **Authority follows the domain, not a person's rank:**
  - **Commit** is a board-domain act of the **tech domain**.
  - **Sign-off** belongs to the core developer who maintains the
    subsystem being signed — the maintainer model used by the Linux
    kernel, where the maintainer of a subsystem is the authority for
    that subsystem. Nobody signs for code they do not maintain.
  - **Release certification** belongs to the **board as a whole**,
    because a release touches every domain.
  - **Spend execution** is handled by the core business side, at the
    executive level, as in a normal corporation.
  - **Legal signature authority is open** — see §7. It is the one
    piece of the authority design not yet decided, and it is left
    open deliberately rather than assumed.

## 5. Money — settled in design

- **Revenue.** The organization earns only from custom OS builds and
  hardware. There are no sponsors, and money is never in the code.
  Funders dictate what their funds may be used for; that is why
  outside funding stays out of the foundation of the work.
- **Support** follows the Arch model: community and documentation.
- **Hard budget cap.** The organization spends within a fixed cap.
- **The fair process.** Subcommittees submit an itemized budget for
  the next cycle, and the board determines how the money available is
  dispersed. Every spend must be justified in writing — justify the
  spend — under the same rules for every committee, every line judged
  on its written justification. Allocation is the board's; execution
  is the executive side's (see §4).

## 6. Assets — settled, conditional

The organization's assets — the domain, the GitHub organization, the
name itself, and future hardware — **move to the organization** once
its legal shape is decided. The move waits on that one decision, not
on further debate.

## 7. What is still open

These are open by design — recorded here so the shape of the
remaining work is visible, not hidden:

1. **Legal form.** The direction is a foundation-like structure. The
   open work is the form study: which legal form — nonprofit,
   cooperative, LLC, or another — matches an organization that owns
   its assets, has no owners who can sell it, and is run by a
   community board bound to a stated purpose. This decision gates
   most of the rest.
2. **Legal signature authority.** Who can sign for the organization.
   The rest of the authority design is settled (§4); this piece is
   not, and will not be filled in by assumption.
3. **Money mechanics.** Where money is held. (The budget design
   itself is settled — §5.)
4. **Membership.** Who is *in* the organization, as distinct from an
   outside contributor. The provenance record handles credit; it does
   not define membership.
5. **Continuity.** What happens to the organization if its people
   are unavailable or gone. The organization is designed, like the
   software, to survive its operators at their worst.
6. **The name.** Whether to trademark it, or leave it unregistered
   and rely on the openness record.
7. **Employer firewall.** The contract practice that protects the
   work today — amending "employer owns all work" clauses to carve
   out off-hours open-source work — should become structural in the
   org form, not negotiated per employer.
8. **Principle-change process.** A stated principle changes only when
   a strong case is made for the change, argued on evidence. Who may
   bring that case, and who rules on whether it is strong enough, is
   still to be defined.

## 8. Release and versioning — settled

- Work is released as soon as it is written; availability is
  immediate and open.
- The **alpha** label is separate and earned: a project stays at
  0.0.x until it has a stable ABI and a defined core API. Alpha means
  ready for general testing, against a surface that will not move
  under the testers.
