# Codex-wide instruction changelog

## 2026-12-23

- Start workers and reviewers at the lowest suitable model and reasoning settings to conserve tokens. Escalate only after a failed attempt warrants it.
- Identify delegated roles and settings, and use an independent read-only reviewer to catch defects before accepting worker changes.
- Keep corrections on the existing PR and honor outside reviews James provides to avoid duplicate PRs and reviews. Below 10% remaining, workers checkpoint and stop so only the lead schedules a continuation.
- Coordinate independent tasks in focused PRs and route material choices back to James so parallel workers do not guess at product direction or act on brainstorming.
- Check the five-hour allowance at task boundaries so ongoing work can pause safely below 10% remaining. A five-hour follow-up can continue only the same authorized, unfinished task. This prevents unattended runs from picking up new work.
- The public copy omits a local workflow subsection at the owner's request.

## 2026-12-12

- Consult the local capability summary at startup and prior tests before ruling out a feature so working methods carry across sessions.
- Require a practical test when James mentions a new capability so a failed input method or a product announcement does not lead to a misleading claim about what works in the current session.

## 2026-12-04

- Changed the Firebase browser key gate to require a documented review of website restrictions and effective API access. The CogFit Jobs App Check repair exposed how default browser-key settings could block an unrelated release. Unsafe API access, exposed credentials, and unverified required access controls remain blockers.

## 2026-11-25

- Published the global instructions and established a pull request workflow for keeping this copy aligned with the local rules.
- Added checks for the signed-in user journey, saved results, and required release configuration after a sample report passed while live evaluation failed.
- Required evidence for claims about output correctness, access boundaries, visual fixes, refactors, and root causes. Reports now identify failed and unverified requirements.
- Tied review, CI, and deployment claims to the revision or artifact checked and clarified the authorization needed for a public deployment.
- Defined approved public redactions and whole-file comparison so private instructions can remain local without hiding unexplained differences.
- Moved source identification and verification ahead of deployment and specified evidence for generated artifacts, failures, rollbacks, and Git exceptions. Required equivalent security scans when the Windows scanner is unavailable.
- Added reproducible baseline and candidate evaluations with per-case evidence so claims about AI and automated behavior can be checked. Clarified the learning objectives and edited the instructions for readability.
