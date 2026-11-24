# Closing a stage or a phase

Moved from `AGENTS.md` §§ 1.6 and 1.7 on `2026-11-23`, unchanged, to leave room for Section 2.

## Review and phase end

- **Default: an independent review before every push to a branch that deploys and at every promotion, however small the change.** Group stages into phases; the coordinator chooses the split and cadence and names them with rough builder-hour estimates in the plan message. A fresh session that never saw the build reads the phase's diff or unreleased range plus the working tree, unsteered. Fix what the bar names, rerun the tests each fix touches yourself, and review again until no INTRODUCED finding above Low and no High or Critical of any age. At phase end run the full gate, coordinator exploration and applicable `ui-design` checks, then `document-app` check mode before the series. Fix visuals before review. Run the full gate again on the cleared state when a fix followed its last full run, before that state is pushed (`test-harness` § The gate). The session that wrote the code never clears it: apply the `independent-review` skill.

## Stage completion and owner previews

- **Judge stage completion from its done-when and your own evidence.** Run touched and new tests, read the diff, confirm changed journeys' end-to-end specs and corrected docs, and briefly check running screens. Use phone and desktop widths and both themes when two exist; this coordinator look never delegates to the builder. Record evidence or what keeps the stage open. Phase checks and previews follow `independent-review` and `release-gate`; no full gate, fresh review or docs check is mandatory at each stage end.
- **Keep owner previews from blocking work on the next phase.** Track whether the owner tried each visible phase and name untried phases in the release go message. Feedback becomes stages of the phase in flight. Only exclusive owner decisions wait: design direction and artboards, options, legal text and release go. Explicit owner-only done-whens still hold.
