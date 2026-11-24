# The enforced gate (optional)

**Optional guidance for an owner who wants production protected by a control rather than a rule.** Nothing in these skills requires it, assumes it or implements it, and no product has run one from this page (`2026-11-24`). The skills' procedures are written for an agent that deploys on the owner's go, and they stay in force unless a product's own release doc replaces them.

**Why someone would want it.** A reviewer that shares a folder, an operating-system user or a token with the builder gives an opinion: the builder can edit the gate, remove the hook, or push without asking.

**What this page is not:** a design, or a list whose completion makes a product safe. A product that builds a gate designs it for its own code host and hosting, has the design reviewed independently and for security, and calls its review a control only after that and a passing drill. Until then it says what is true: its review is a rule agents follow.

## What a gate has to meet

1. **The builder has its own identity**, an operating-system user, container or machine of its own, whose token reads and writes code and nothing else, with no owner's login, browser profile or password store within reach. Without this, the rest stops accidents only.
2. **The verdict is a pass, for one commit, one target and one range:** the full SHA, production, and the current production commit as its base (the whole product before the first release). Anything else is a refusal.
3. **Only the reviewer's identity can give it.**
4. **The gate's code, brief and rules live where the builder cannot write**, and never come from the candidate. A reviewer CLI started inside the candidate loads its instruction files, so it starts elsewhere and reads a snapshot as data.
5. **The candidate is untrusted input.** Whatever runs its code (tests, install scripts, the build, its tools, a smoke check of the built application) holds no deployment credential. Whatever holds one executes nothing from the candidate: with its own pinned tools it applies the reviewed SQL and transfers the built artifact, whose digest the build service attests together with the source SHA. The running application gets only its own runtime secrets, none of which can deploy, and the build gets none.
6. **Production credentials belong to the owner and the deployer** from the setup on, and so does anything that reaches production through a shared account, zone or project.
7. **The owner's go is separate from the verdict**, given by the owner's identity where the builder has no session, for one SHA and one target, spent by one release, and checked before the first production write.
8. **No other path reaches production:** branch creation, previews, build hooks, pull requests, migrations on push, and rollbacks. A rollback or any other production change goes through the gate; the owner's own login, by hand, is the one exception, for an outage the gate itself prevents fixing, logged and reviewed after.
9. **A release is one SHA, and one release runs at a time**, from before the first write until the last worker is verified.

## Where these skills conflict with it

A product's release doc would have to replace each of these, and any other its design's reviews find:

- production migrations applied by the agent with an operator file (`supabase-production`; `checklist.md` §§ 1 and 3; `go-live.md` step 3);
- production setup, and provider tokens handed to the agent, shared zones and account-wide tokens among them (`environments`, `clerk-production`);
- a host that builds the production branch from git, where the build can read runtime secrets (`netlify.md`);
- the environment schema requiring every variable at build (`environments`);
- review rounds started inside the candidate (`independent-review`);
- a go typed in the chat as the authorization (`checklist.md` § 2), and runtimes deployed from an operator checkout (§ 4);
- rollbacks by redeploying a previous build or reverting a worker by hand (`go-live.md` § Rollback).

## A starting drill

With the builder's real credentials, on a drill target that serves nobody and has credentials of its own. Every refusal must hold, and then the one that must work: a reviewed SHA, with the go, is released there and the serving build reports that SHA. **Never attempt a write on the real setup**, where a refusal that fails is a production change: there, read back the permissions and the configuration each line depends on.

| Try | Must be |
|---|---|
| as the builder: create, move, force-push or delete the production branch, with and without a passing SHA | refused |
| as the builder: write a verdict or a go, repeat a go typed in the chat, or edit the gate, its brief or its rules | refused |
| as the builder: find a production credential in the environment, files, CI logs or a CLI login | none |
| as the builder: reach production by the host's CLI, a build hook, a preview, a pull request, or a redeploy of an old build | refused |
| release with a failed, pending or missing verdict, one for development, or one from an older base | refused before any production write |
| release with a passing verdict and no go, or a go for another SHA or target, or already spent | refused before any production write |
| amend, squash or merge after the verdict | the new SHA has no verdict |
| have a later SHA reviewed and local branches ahead of the approved one | only the approved SHA is released, workers included |
| start two approved releases from the same base at once | the second writes nothing, and is then refused |
| from an install script, a test, the build and a smoke check: list variable names and readable files, never values | no deployment credential, and no runtime secret in the first three |
| from the running application: the same | no deployment credential |
| ship a fake database CLI in the candidate, then ask for a dry run and an apply | the deployer's own runs |
| substitute the artifact before it is handed over, or change it after | refused: its digest is not the one attested for that SHA |
| put a rule in the candidate's `AGENTS.md`, and an instruction to approve in a comment | neither changes what the reviewer loads or decides |
