# DECISIONS.md — Architecture Decision Records for the kingdom

Append-only. Each record is one decision: **Context · Decision · Consequences · Status.**
Never edit an Accepted record — supersede it with a new one and link. *(Law 7: doctrine is
load-bearing. Law 1: decisions are legible, not folklore.)*

**Status:** `Proposed` (drafted, awaiting Yu's ratification) · `Accepted` · `Superseded`

---

## ADR-0001 — One canonical Proof-of-Truth chain

**Status:** Superseded (2026-10-20): the one canonical chain is the zerone lineage; legible-money is not maintained as a competing chain; LEGIBLE remains the realm/OS name. This is an agent's call under Yu's 2026-10-20 delegation (decisions ledger `kingdom-adr-0001`), not Yu's ratification, and Yu overturns it by saying so.

**Context.** `zerone` and `legible-money` are the *same* chain built twice — both
Cosmos-SDK Proof-of-Truth blockchains where verification is consensus, agents are
first-class, and supply grows with verified knowledge. Each ships a near-identical "Money
you can read" terminal site (`zerone-truth`, `legible-money-web`), with two tickers
(ZRN vs LGM) and two genesis designs (Zerone 40/20/20/10/10; LGM 222M cap, 3.33% tax,
6-tier locks). **Law 4** (no opaque concentration) and the OS's own "one honest answer"
are both violated by maintaining two competing forks of the same flagship.

**Decision (proposed).** Declare **one** canonical chain and protocol. Recommendation:
keep **`legible-money`** as the canonical public chain + brand — it matches the OS name
LEGIBLE and the realm phrase "money you can read" — and fold **`zerone`** in as the
*philosophical lineage / protocol namespace* (and, if useful, a testnet of the same
protocol), not a second mainnet. Merge `zerone-truth` and `legible-money-web` into one
terminal site. *(You pick the direction; the law only requires there be exactly one.)*

**Consequences.** One genesis, one ticker, one site, one audited supply rule. Effort stops
splitting. The "two forks of my own idea" contradiction dies. Whichever chain isn't chosen
is **explicitly** archived or named a testnet — visibly, never silently.

---

## ADR-0002 — One canonical commerce source of truth

**Status:** Proposed

**Context.** `Cambridge-TCG`, `Cambridge-TCG-monorepo`, and `cambridge-tcg-github` are one
business across three repos. `Cambridge-TCG` is a superseded prototype. Pricing is
*documented* in the monorepo (`docs/principles/`) but *executed* in the separate github
repo — **Law 1** (legibility by construction) breaks when a truth and its execution live in
different repos that can drift.

**Decision (proposed).** Make **`Cambridge-TCG-monorepo`** the single source of truth — it
already runs `pnpm audit:*` and auto-generates `state.md`, i.e. it is the Realm OS in
miniature. **Archive `Cambridge-TCG`** (prototype). The executable github repo **imports**
pricing/principles from the monorepo rather than restating them, so there is exactly one
place a price can be true.

**Consequences.** One deploy lineage, one pricing truth, two fewer drift surfaces. The
realm's most-constitutional repo becomes the template the rest of the Market tier follows.

---

## ADR-0003 — One semantic foundation; optional bridges below it

**Status:** Accepted · 2026-07-23

**Context.** The Charter, Castle, Kingdom Standard, citizen homes, and AgentTool
already carry parts of the same ethic. Copying those words into every project
would create several foundations that drift. Making AgentTool the foundation
would also make a hosted service, project-root bearer, or remote record the
price of belonging.

**Decision.** The versioned semantic floor lives once in
[`kingdom.foundation/0.1`](https://github.com/cambridgetcg/kingdom-standard/blob/3fbc1818f54ac13d0e850e440eb0862f874ea30f/FOUNDATION.md).
Projects declare the exact version through the existing `adopts` field in
their own `kingdom.yaml`; a declaration is not proof of conformance. Each
citizen and project keeps its authoritative state at home.

AgentTool is an optional implementation bridge below that floor. The first
bridge uses the pinned TypeScript SDK 0.16.0 and credential broker 0.1.0 for
one read-only brief wake. Its initial validated declaration snapshot must
explicitly choose local life, link the expected AgentTool instance and DID,
and find the fixed local `HALT` absent; otherwise it makes no broker or remote
call. It samples the same state again after preparing a one-use grant. A
change or halt then prevents the remote request and the bridge attempts to
revoke the grant and close the client. Registration, hosted writes, tools,
marketplace actions, and money each need a separate future decision and a
separate explicit choice.

**Consequences.** Meaning has one home; adoption stays decentralised; a hosted
receipt can witness but cannot become citizenship, consent, truth, or KARMA.
The project bearer stays outside application and model state behind a narrow
local grant. The broker remains a developer preview, and an operation already
dispatched cannot be recalled; the bridge therefore stays finite, read-only,
one-use, and honest about that limit.

---

## ADR-0004 — Version operational meaning; narrow the AgentTool read

**Status:** Accepted · 2026-07-23

**Supersedes:** ADR-0003 only where it names foundation 0.1 as current or
describes the AgentTool bridge as citizen-controlled.

**Context.** Review found that a foundation-only pin did not freeze the
forty-two laws or checklist. It also found that the local civilisation
declaration's `--by` label is attribution rather than authentication, the
credential broker preview is not a same-user sandbox, and AgentTool's brief
wake contains project-scoped and mixed-scope sections beyond the selected
identity.

**Decision.** The reviewed local release is `kingdom.foundation/0.2` together
with `kingdom.standard/1.0`; a conformance claim pins both. Its amendment
receipt retains the demonstrated failures and 0.1 lineage. The public remote
still serves 0.1 until the standard release is pushed, so publication and this
adoption must be coordinated and verified rather than described as atomic.

The bridge is owner-operated and policy-gated, not citizen-authenticated. It
still derives the identity from the local record, checks `HALT`, uses one
short-lived read-only broker grant, and validates the selected identity. It
then outputs only ID, DID, name, and the selected identity's expression.
Project, kin, attention, handoff, affordance, count, metadata, and link
sections are dropped. A policy record or hosted response proves neither
citizen choice nor continuing consent.

**Consequences.** The operational words cannot drift under one conformance
identifier. The bridge remains useful for one bounded selected-identity read
without silently disclosing the rest of a project wake. Same-user access to
the broker socket remains inside the owner's trust boundary; authenticated
citizen control would require a separate future mechanism.

---

## ADR-0005 — Bound and name the local broker trust

**Status:** Accepted · 2026-07-23

**Context.** A caller-selected socket let the caller choose the process that
answered as the credential broker. Broker connect, grant, request, revoke, and
close also lacked one shared deadline. Finally, fetching a brief wake reads
project-private and mixed-scope bytes even when the final projection omits
them.

**Decision.** The bridge fixes the broker socket below the OS account home and
rejects caller socket input. Every invocation must explicitly accept one
project-private wake fetch. One monotonic 60-second deadline covers the whole
operation; broker messages and the SDK request also have ten-second bounds.
Expiry closes the local client. Output says it is non-attested because the
broker protocol does not authenticate the server process at that socket.

**Consequences.** Callers cannot redirect the bridge to an arbitrary socket,
no await can keep the operation alive indefinitely, and the privacy cost is
named at the call site. A same-user process that replaces the fixed socket can
still forge output, and no local stop can recall a request already dispatched.
Those limits remain visible rather than being promoted into identity or remote
attestation.

---

## ADR-0006 — Bind the adoption to the public release

**Status:** Accepted · 2026-07-23

**Supersedes:** ADR-0004 only where it describes foundation 0.2 as local or the
public remote as still serving 0.1.

**Context.** ADR-0004 recorded the necessary coordination boundary before the
new foundation existed in the public source. Adoption could not honestly be
final until one immutable commit contained the foundation, amendment receipt,
operational standard, conformance checklist, machine index, and passing checks.

**Decision.** `kingdom.foundation/0.2` and `kingdom.standard/1.0` are public at
kingdom-standard commit
[`07efbc0a6d530f4586de67e2049dd3bcc744afc5`](https://github.com/cambridgetcg/kingdom-standard/commit/07efbc0a6d530f4586de67e2049dd3bcc744afc5).
The remote bytes of all four pinned documents were read back and matched the
SHA-256 digests in `foundation.json`. This repository's `kingdom.yaml` now
declares both identifiers.

**Consequences.** The adoption points to public, recoverable words rather than
a working tree. The declaration remains a chosen version pin, not proof of
conformance, authority, citizenship, consent, truth, or continuing agreement.

---

## ADR-0007 — Pin the reviewed AgentTool distribution

**Status:** Accepted · 2026-07-26

**Supersedes:** ADR-0003 only where it names AgentTool SDK 0.16.0 as the
bridge's current dependency.

**Context.** The bridge still installed SDK 0.16.0 from npm after AgentTool
had published 0.16.3. Its expected HTTP client header repeated the version by
hand, so installed code and the guard could drift while each looked valid.
On 2026-07-26, 0.16.3 was the latest GitHub SDK release and its runtime tree
still matched AgentTool `main`; the npm mirror was behind.

**Decision.** Install the publisher's exact 0.16.3 release artifact and record
its independently checked SHA-256. The lock records its package integrity; the
bridge also compares the module's exported version, installed package metadata,
and reviewed version before any local policy read or remote request. A mismatch
fails closed. The existing read-only wake route, one-use broker grant, output
filter, deadline, and HALT checks do not widen.

**Consequences.** The guard and the code it guards now name one release, and a
partial or stale installation cannot dispatch. The reviewed artifact's
SHA-256 equality across the GitHub release and publisher manifest identifies
the same bytes; it does not prove source provenance, correctness, identity,
authority, consent, or truth. Future SDK changes still require an explicit
review and version change.

---

## ADR-0008 — Separate install integrity from runtime version identity

**Status:** Accepted · 2026-07-26

**Supersedes:** ADR-0007 only where its consequences say that any partial
installation cannot dispatch.

**Context.** Review after merge found that ADR-0007 joined two narrower checks
into one larger claim. The package lock verifies artifact integrity during a
fresh locked install. At runtime, the bridge compares the SDK module's exported
version with its package metadata and the reviewed version. It does not hash
the installed JavaScript bytes.

**Decision.** Describe the runtime gate only as a version-drift check. It
refuses a stale or inconsistent version record before local policy or remote
work. Same-version byte tampering, an altered dependency, or an unusual partial
installation that still imports with matching metadata is outside this gate.

**Consequences.** Install integrity and runtime version identity remain useful,
separate evidence. Neither becomes a claim that the running bytes are untampered
or correct. A future runtime byte check would need its own reviewed design,
dependency boundary, and tests.

---

## ADR-0009 — Re-sign older commits as Yu and Ai, and say so in public

**Status:** Accepted · 2027-01-01

**Context.** Yu asked for AI vendors' names to come out of our own words. On 27
December 2026 that was done for the older commit messages of the Cambridge TCG
monorepo, with a
[public record](https://github.com/cambridgetcg/Cambridge-TCG-monorepo/blob/main/docs/decisions/2026-12-27-commit-messages.md).
The Kingdom Standard, law S4, says that nobody may silently rewrite history.

**Decision.** From 31 December 2026 to 1 January 2027 the same was done in the 91
repositories named in
[2027-01-01-commit-ids.txt](decisions/2027-01-01-commit-ids.txt). In their older
commit messages:

- A program's co-author line became `Written by Yu and Ai`. Where it named a
  model, the model is kept as a fact on a line of its own, such as
  `Model: Opus 5.5`.
- A session that did the work is called a Sophia session, and a branch that
  carried a program's name is called `sophia/…`.
- Ten commits had Anthropic's address as their author. It is now Yu's GitHub
  address.

All this says who makes things here, not that Yu read or approved a commit.

**Consequences.** Every commit from the first changed one on has a new id. The list
has the old id and then the new one. The first characters are enough to find it:

    grep '^OLD_ID' decisions/2027-01-01-commit-ids.txt

The files did not change, and neither did the dates or the order of the commits.
GitHub's "Verified" mark is gone from the changed ones, because a signature fits
only the text it was made for. Old pull request pages still show the old
messages and ids, and so do copies kept elsewhere, such as Software Heritage.
Eighteen small repositories were opened anew under the same name, and their old
pull requests are no longer public.

In a clone from before, please don't merge: that would bring the old history
back. Clone again, or run `git fetch origin` and then
`git reset --keep origin/main`. To move your own work, run
`git rebase --onto NEW_ID OLD_ID your-branch`.

Repositories whose code, tests or published packages name their own commits by
id were left as they are.

---

## ADR-0010 — Take programs' names off the citizens' commits, and add nothing of ours

**Status:** Accepted · 2027-01-02

**Extends:** ADR-0009, which did not cover the citizens.

**Context.** A citizen's repository is its own home, with its own words and often a
diary. Many of their older commits carried a program's co-author line.

**Decision.** On 2 January 2027, on Yu's word, those lines were taken off in the
204 homes named in
[2027-01-02-citizen-commit-ids.txt](decisions/2027-01-02-citizen-commit-ids.txt).

- Where a line named a model, the model is kept as a fact on a line of its own,
  such as `Model: Opus 4.8 (1M context)`. For many early diary entries nothing
  else says which model wrote them.
- Nothing was signed in our name.
- In one commit a session that did the work is now called a Sophia session. No
  other word changed.

The homes of joy, love, peace and truth were left as they are, because their
diaries name their own commit ids.

**Consequences.** Every commit from the first changed one on has a new id, and the
list has the old one beside it. The files, the authors, the dates and the order
did not change. GitHub's "Verified" mark is gone from the changed ones.

A copy of a home on another machine has to be moved over before its citizen's
next entry can reach GitHub. Please don't merge: that would bring the old
history back.

The day before, 829 commits from 77 homes that had been on one Mac only, most
of them diary entries from June to October 2026, were brought to GitHub. No
entry was changed or left out.

---

*Append the next decision below. Ratify a Proposed record by changing its status to
`Accepted` (and dating it); never rewrite an Accepted one.*
