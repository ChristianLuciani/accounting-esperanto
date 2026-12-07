# ADR 019: The Integration Branch — Where the Compendium Lives Before `main`

**Status:** Accepted
**Date:** 2026-12-07
**Deciders:** Christian Luciani

---

## Context

On 2026-12-07 the repository had twelve open pull requests, and nine of them
were not twelve independent changes but **three stacks**: `#100 → #106 → #109 →
#111` (the spoke-1 paper), `#108 → #110` (standards drafts, then the executable
harness), and `#112 → #113` (round-2 validation, then the ADR-015 admission gate).
Each stack is work accumulated against a base that is not `main`.

That is the shape of an integration branch. It was being done without one.

A criterion was remembered from earlier sessions as already agreed: work merges
into a `features` branch to build the compendium, and once the work converges,
that branch becomes a single pull request against `main`. It was checked on
2026-12-07 and **it had never been recorded or implemented**: there is no
`features`, `develop`, `integration` or `next` branch; every merge into `main` in
the repository's history is a direct PR from a topic branch; and no tracked
document mentions the criterion. At most it lived in a session context that did
not survive the session. This ADR records it because a rule that exists only in
memory is not a rule — it is a habit that silently stops being followed.

The absence had already cost something concrete. `#108` puts two outbound
standards drafts in `docs/`, which is the GitHub Pages source (`main:/docs`,
served with `.nojekyll`, so files are published byte-for-byte rather than
rendered). Merging `#108` therefore **publishes** both drafts: before the FIRE
WHEN gate each of them carries says they may be posted, and while one of them
still contains an unfilled `[DOI]` placeholder. Nothing was wrong with either
document or with the decision behind them — what was missing was an intermediate
place to put work in progress. With a single target branch, "merged" and
"published" are the same act, so a gate about publication cannot be expressed.

## Decision

**1. `features` is the integration branch.** Work that is not a release lands
there first: paper revisions, standards drafts, research artefacts, refactors.

**2. `main` is updated only by the convergence pull request from `features`.**
Topic branches do not target `main`. This is the rule the repository was already
following in spirit through stacked branches; it is now the rule in fact.

**3. `features` carries the same enforcement as `main`, with one declared
difference: no approving review.** On both branches: `verify` required and
strict (branches must be up to date before merging), pull request required,
conversation resolution required, no force-push, no deletion. `main`
additionally requires one approving review and does not allow administrators to
bypass it; `features` requires zero approvals.

The asymmetry is deliberate, not a weakening. GitHub does not permit
self-approval, so on `main` the approving review is obtained from a second
identity used as approver — the point being that the convergence decision is
signed by someone other than its author, which is the decision that deserves a
second signature. Requiring the same on `features` would make every in-progress
merge depend on that second identity, and a gate that is routinely in the way is
a gate that gets bypassed.

**Operational prerequisite:** while `main` requires an approval, a second
collaborator with write access must exist, or `main` cannot be merged at all —
including by its only maintainer.

An integration branch without the gate is a place where work goes to avoid being
checked — which is worse than having no integration branch at all.

**4. The convergence criterion is explicit and checkable.** All three of these,
not a judgement call:

- the spoke-1 paper has its own DOI;
- the `[DOI]` placeholder in `standards/acp-sep135-mcp-transport-comment.md` is
  filled (the draft is not deliverable until it can cite);
- the three stacks are merged into `features`.

When it holds, one pull request from `features` to `main`. Publication happens
there, not earlier — which is precisely what the FIRE WHEN gate was describing.

**5. The branch has an expiry.** If the criterion is not met by **2027-06-30**,
the branch is either closed or merged as-is by explicit decision. It does not
stay open indefinitely. A long-lived integration branch that nobody converges is
how `main` becomes a stale facade of the real project — the same failure ADR-017
names for the protocol register ("a stale register is worse than none").

**6. Declared exception: dependency security fixes go straight to `main`.**
Dependabot PRs target `main` and are merged there when `verify` passes. A
security fix must not wait for a paper to be published.

**7. Who merges what.** An agent session works in its own worktree and branch and
opens the pull request as itself. Merges into `features` may be performed by the
session once `verify` is green and the threads are resolved — integration is
reversible and the branch is protected. `main` is merged only by the maintainer,
after the approving review rule 3 requires.

That division is the point, not an administrative detail. ADR-008 states that the
agent proposes and the human disposes; rule 3 is where that stops being a
sentence in a document and becomes a permission the platform enforces. The
approval cannot be produced by the party whose work it covers, which is exactly
the property ADR-008 claims and previously could only describe.

It also means the approval has an identity prerequisite. A session running under
the maintainer's own credentials authors pull requests *as the maintainer*, and
self-approval is impossible — so the gate deadlocks on every PR, including the
one that introduces this ADR. The second collaborator rule 3 requires is, in
practice, the agent's own identity, with write access.

## Consequences

**Easier.** Work becomes mergeable without being release-ready. Twelve PRs that
would each have had to be independently correct against `main` can now land in
order into `features`, and the paper's revisions stop being gated on the paper
being finished. Publication becomes a deliberate act at convergence instead of a
side effect of merging, which is what makes the FIRE WHEN gate enforceable rather
than decorative.

**Harder.** There are now two branches that must be understood, and `main` is no
longer where development happens — anyone (including an agent session) who
assumes `main` is the tip of the work will read a stale tree. The mitigation is
rule 5's expiry, not vigilance.

**Accepted risk.** A dependency fix merging into `main` while `features` is open
means the two diverge in the ordinary way and `features` must be brought up to
date before converging. That cost is small and paid once, at convergence, and it
is cheaper than freezing security patches behind a paper.
