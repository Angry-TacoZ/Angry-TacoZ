# Codex-wide instruction changelog

## 2026-12-26

- Added a reviewer-panel framing rule: panels must be briefed outside the lead's frame, with the raw request, exact changes, and live evidence, and must be free to challenge scope decisions and settled-seeming limitations. This follows a review panel that inherited the lead's scope assumptions and missed defects visible in live use.
- Synced local sections added since the November publication: coordinating multiple tasks (including the new reviewer rule) and short instructions carrying their full intent.
- Replaced the Firebase browser-key verified-exception wording with review-based wording: assess restrictions, allowlists, and access controls before deployment, and document the review with the deployment evidence.
- Kept two harness-specific sections local-only (five-hour usage checks and capability verification) because they depend on specific tools and local capability files. A whole-file comparison confirms these are the only differences between the local and public copies.
- Added a how-to-explain section: build a mental model in plain language first, define terms before use, connect concepts to concrete project examples, and only then attach technical terms.

## 2026-11-25

- Published the global instructions and established a pull request workflow for keeping this copy aligned with the local rules.
- Added checks for the signed-in user journey, saved results, and required release configuration after a sample report passed while live evaluation failed.
- Required evidence for claims about output correctness, access boundaries, visual fixes, refactors, and root causes. Reports now identify failed and unverified requirements.
- Tied review, CI, and deployment claims to the revision or artifact checked and clarified the authorization needed for a public deployment.
- Defined approved public redactions and whole-file comparison so private instructions can remain local without hiding unexplained differences.
- Moved source identification and verification ahead of deployment and specified evidence for generated artifacts, failures, rollbacks, and Git exceptions. Required equivalent security scans when the Windows scanner is unavailable.
- Added reproducible baseline and candidate evaluations with per-case evidence so claims about AI and automated behavior can be checked. Clarified the learning objectives and edited the instructions for readability.
