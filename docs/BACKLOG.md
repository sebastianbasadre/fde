# Backlog

**A product made from this template keeps every row and section about the skills in `plugins/`**, `The gate as a requirement` included: each is an open defect in a copy the product carries, and its trigger fires in the product. It drops this note, the waiver and the row about `docs/RELEASE.md`, which concern publishing the template, and moves what it keeps under one heading, `Inherited from the template`, in place of the three below, with each row's round written as `template 010` (the round-010 rows included) and its "why it waits" rewritten for the product; the product numbers its own rounds from 001.

Every deferral has a reason and a trigger that reopens it. Review rounds are numbered in one sequence for this repository; a round's findings are added here when its series closes. The severity is the coordinator's after checking the files; the reviewer's is in brackets where it differs.

**Waiver, `2026-11-24`, owner: "sí, publícalo con la excepción".** Commit `8e16f08` was published to GitHub although round 010 (Codex, `gpt-6.2-sol` at `high`) said hold. Rounds 001 to 010 were never clean. The owner saw the open findings of round 010 with both severities.

## Open from round 010, introduced, published under the waiver

| Item | Severity | Why it waits | Reopens when |
|---|---|---|---|
| `enforced-gate.md`: the artifact's signing authority must be outside anything that runs candidate code, and the drill must reject a signed artifact from an untrusted build | Low [High] | optional guide that says it is incomplete | a product adopts the gate, or the page is edited |
| `checklist.md` § 3: the base check does not serialize two operators; the ref update is not conditional on the old SHA; `go-live.md` step 3 does not name the first-release branch check | Low [High] | one operator; the public version had no such check | a second operator, or `checklist.md` § 3 is edited |
| `checklist.md` § 3: `ls-remote origin` reads the fetch URL, the push may use another | Low [High] | unusual configuration, same before | a product sets a separate push URL |

## Pre-existing, already public

| Item | From | Severity | Why it waits | Reopens when |
|---|---|---|---|---|
| Stage 7's first deploy relies on an unshared URL: a stranger can sign up while legal pages are placeholders | 001, 004 | Medium | no product; depends on the host | a plan reaches stage 7 |
| Production setup writes can precede the owner's explicit go (`domain-and-provider-access.md`, `go-live.md` step 1) | 005 | Medium [High] | `AGENTS.md` § 1.7 already requires the go | a plan reaches go-live, or either file is edited |
| Clerk: production billing apply is listed inside instance setup, without the paid-launch check or its own go | 006, 007 | Medium [High] | out of this change's scope; each fix opened another | a product bills, or the Clerk billing text is edited |
| Clerk: billing commands do not name the application, so they can reach another one in the account | 008, 009 | Medium [High] | same | same |
| Runtime check can report "current" after a deleted input, a glob import or a `tsconfig` change | 006, 007, 010 | Medium [High] | needs a digest comparison and a test | a product has a worker, or `checklist.md` § 4 is edited |
| `AGENTS.md` § 1.7–1.8 send readers to `docs/RELEASE.md` for review, preview and release commands and a release script; the file has none | 016 | Low | no script yet; § 1.7 says a procedure run twice becomes one | the next publication, or a release script is written |
| Package runbook: the release script commits after the review and the go | 010 | Medium [High] | no package ships from here | a product publishes a package |
| MCP companion repository: the recipe pushes before the approval step | 009 | Medium [High] | no MCP server here | a product adds one |
| Stage commits on a non-deploying branch of a public repository are public before review | 006 | Medium [High] | applies only where the owner made the code public | a product repository is public |
| The schema probe's 404 does not reach every changed query | 010 | Medium | needs a canary design | a product has a production database |
| A new build id can clear verification for the wrong commit | 008 | Medium | depends on the host | a release no served byte shows |

## The gate as a requirement

Rounds 001 to 005 reviewed a version required of every product and never converged, so it became optional. Reopen it when a real product is ready to build one.
