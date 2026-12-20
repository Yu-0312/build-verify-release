---
name: build-verify-release
description: Build or substantially revise a software product with AI assistance, independent review, observable acceptance checks, and release evidence. Use when the user asks to apply an agent team workflow or to take a game or app from prototype toward a shareable release.
---

# Build, verify, release

Turn a product request into a working, reviewable release. Adapt the depth of each check to the product's risk and scope. This skill describes the workflow; it does not supply permission to publish, spend money, or disclose private code.

## 1. Define a playable or usable slice

- Identify the user's intended platform, audience, and core loop. Record only decisions that affect implementation.
- Translate the most important requirements into observable acceptance checks. Specify an action, the expected state change, and how to inspect it. For example, “sell a meal → coins increase by 9” is testable; “selling works” is vague.
- Pick one complete vertical slice that exercises the product's essential path before expanding content.

## 2. Separate implementation and review

- Partition work by boundaries that reduce integration conflicts: rules/state, UI, visual assets, sound, platform integration, and release packaging where applicable.
- Give each work item an interface and an acceptance condition. Multiple agents are optional; use them only when available and authorized. The separation of responsibilities still helps with a single agent.
- Integrate the results, then review the resulting product from a fresh perspective. Inspect the actual files and run the product. Do not treat an implementer's summary as evidence of completion.
- Record open issues and resolve material failures before release.

## 3. Verify at multiple levels

- Check deterministic rules with focused tests. Check the core user journey in a real runtime. Check persistence across reload or restart when relevant.
- Include unhappy paths: insufficient resources, interruption, retry, loss, invalid input, and platform-specific lifecycle events as appropriate.
- For critical invariants, deliberately introduce a few realistic faults in an isolated copy and confirm that tests fail. Restore or discard the altered copy. State exactly which faults were caught; do not generalize that result to all bugs.
- Review screenshots or recordings for presentation and usability issues that automated state assertions miss.

## 4. Prepare the release with evidence

- Keep a compact release record: version, tested platforms, commands and results, known limits, screenshots, licenses, and publishing status.
- Distinguish build, upload, review submission, approval, and public availability. Verify each state in the destination service before reporting it.
- Check public packages for credentials, personal data, unintended source files, and third-party license requirements.
- If a store or hosting service is involved, use its current requirements and the user's distribution choices. Ask only for missing information that blocks the next concrete step.

## Output

Deliver the working artifact and a short report of what changed, what passed, what remains unverified, and the exact release state. When a test or gate fails, fix the product and rerun that check.

For a concrete worked example, read [references/moontide-case.md](references/moontide-case.md). Its counts and commands describe that project, not universal thresholds.
