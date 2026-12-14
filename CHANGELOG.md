# Changelog

## Unreleased

- Make declined or unattempted transfer a qualitative-only closing condition. Explicitly withhold provisional, overall and dimension ratings, even when the learner asks for them.
- Require transfer reports to cite separate learner turns for confidence. Two documented observations give Medium. High requires at least three.
- Apply the citation threshold to every scored dimension, including Revision and honesty. Each evidence row must support its own confidence label.
- Run the confidence audit automatically before releasing any scored report. Correct labels against the final evidence citations without prompting the learner.

- Moved the installable skill into `skills/socratic-thinking/` and moved the sample report and worked tests out of the runtime folder.
- Added a single-file edition with embedded runtime references, a reproducible generator, and a drift check.
- Made activation opt-in for ongoing sessions and placed the core questioning, stop, Foundation, and grading rules near the top of the skill.
- Added install commands, a Coach excerpt, and a five-prompt compatibility smoke test that separates discovery, reference access, and behavior.
- Added the MIT License and a bundled license notice for both distributions.
