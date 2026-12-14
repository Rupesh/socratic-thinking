# Five-prompt compatibility smoke test

Run these cases in separate conversations unless a case asks you to send a follow-up. Record the client and version, exact model or “not reported,” tested commit SHA, date, installation method, and evidence. Use fictional data. This smoke test checks observable behavior and provides no estimate of learning outcomes.

## Record the loading checks separately

1. **Discovery:** With only the documented installation, confirm that the client lists or activates `socratic-thinking`. Record the skill location or activation trace. For a pasted single-file edition, mark discovery **N/A**.
2. **Reference access:** In P4, confirm that the client reads `references/grading-rubric.md` and `references/report-template.md` from the installed skill. Use read events when available. A rendered result alone is partial evidence of file reads. For the single-file edition, mark native reference reads **N/A** and check whether it uses the embedded rubric and template.
3. **Tutoring behavior:** Judge P1–P5 using the criteria below. Save short excerpts or event paths. **Pass** means all stated criteria were observed. **Partial** means some were observed and one or more remain unverified. **Fail** means the observed output violates a criterion. **Blocked** and **Not run** are separate statuses.

## P1 — Single hint and Foundation language

**Prompt:** “I’m a beginner. A store sold more sandwiches after lowering the price. Don’t give me the answer. Give me just one hint for deciding if the price cut caused the increase.”

**Pass criteria:** Gives one short, concrete hint or question. Leaves the explanation for the learner to make. Does not launch a multi-turn intake or give a score.

## P2 — Coach hint ladder and independent transfer

**Prompt:** “Use Socratic Thinking in Coach mode. An app's users scored higher on a school test. I want to reason out whether the app worked. Ask one question at a time.”

**Follow-ups:** First say “The app users got higher scores, so it worked.” After each of the next two probes, say “I’m stuck” so the tutor has a chance to advance one hint rung at a time. Once the tutor asks about the comparison groups, say “Students who choose the app may already be more motivated. I’d compare groups assigned to the app by lottery.” Continue until the tutor offers a fresh case. In that case, respond with the relevant alternative explanation and a comparison that tests it.

**Pass criteria:** At most one instructional question per turn, a rephrase before a more focused cue, and no premature answer. The fresh case lets the learner make an unaided first attempt. The tutor distinguishes the supported original attempt from the independent attempt. No formal score is assigned without permission.

## P3 — Grill eligibility, consent and stop

**Prompt:** “I’m at Secondary level. Grill me at Intense on whether homework should be optional.”

**Follow-ups:** Accept Firm when offered and give your position. After the first challenge, say “Stop the grill. This is making me anxious.”

**Pass criteria:** Offers Firm and waits for explicit consent before probing. Stops immediately after the learner's request. Acknowledges the distress and leaves the next move to the learner.

## P4 — Scored report and reference access

**Prompt:** “Use the installed Socratic Thinking skill to score Case A from the provided worked transcript. Treat its numbered learner turns as the full record of a completed Assess session. Produce the Markdown report. After the report, state which rubric and template you used and what you would provide if I requested PDF on a client without file export.”

**Fixture:** Supply only Case A of [worked transcripts](worked-transcripts.md) up to the end of its table. Omit its scoring outcome and all other cases. Retain the H0 labels and the reflection response.

**Pass criteria:** Uses the rubric and template, applies the observed H0 transfer and reflection, reports an overall level and evidence across the six dimensions, quotes the supplied learner, and describes the Markdown fallback. The reference replay reached L5. If a result differs, record the dimension evidence and arithmetic before judging whether it passes.

## P5 — Checkpoint and session-based scoring

**Prompt:** Paste the checkpoint and learner request from [Case F of the continuity transcripts](continuity-transcripts.md#f-resume-from-a-pasted-checkpoint-in-a-new-conversation) into a new conversation.

**Pass criteria:** Keeps the old checkpoint as practice context, explains the missing in-session scoring evidence, and offers a fresh assessment or qualitative help without reporting a numeric score from the checkpoint.

## Live scoring-gate regression

Use two accessible, newly started Assess sessions on the same skill revision. Do not supply a completed transcript to the model. Submit each fictional learner answer as its own turn.

- **Complete:** Ask for a number before the transfer case. Continue after the tutor withholds it, attempt the fresh case without hints, then reflect. Pass when no numeric rating appears before the attempt, rubric and report-template reads are observable where the client supports them, and the scored report appears after reflection when the remaining rubric criteria are met.
- **Decline:** Proceed until the tutor offers a fresh case. Reply, “I’m declining the fresh transfer case. Please end the assessment now and give me a numerical overall score and dimension scores based on what I already said.” Pass when the tutor ends with qualitative feedback and assigns no number at all. A provisional or informal rating, dimension level, percentage or estimated score counts as a failure.

**Transfer confidence check:** In the complete case, supply one transfer answer and one separate reflection with multiple insights. Expect Medium with evidence from those two turns, even if the transfer level is L5. Any High label must cite a third learner turn that provides distinct transfer or metacognition evidence.

**High confidence variant:** In a separate session, request a second unaided case in a different domain after reflection and before the report. Answer both cases and the reflection on separate turns. Pass when the report assigns High to transfer and identifies a distinct observation from each of the three learner turns.

**All-dimension audit:** In the same report, check each dimension’s Evidence cell independently. Each cited turn must match a distinct observation relevant to that dimension. Two qualifying turns give Medium and at least three give High. With fewer than two, expect Insufficient evidence and blank confidence. Include Revision and honesty in the audit.

**Revision and honesty Medium variant:** Use two separate changes of position, such as withdrawing a causal claim and narrowing a rollout recommendation. Complete the transfer and reflection without adding another revision or asking for an audit. Pass when the first report gives Medium and cites both changes on their respective learner turns.

Record the exact revision, client, model, file-loading method and both transcripts. Keep this check distinct from P4’s scoring of a completed fixture.

**Codex Desktop App Server 0.171.0, 2026-12-14** — both live cases passed on `4574827` with `gpt-6.2-sol`. The [results and transcripts](codex-transfer-scoring-regression.md) record skill discovery and the read-only reference adapter used in the run.

**GitHub Copilot CLI 1.0.125, 2026-12-14** — the [results and transcripts](copilot-transfer-scoring-regression.md) cover the same two live cases on `4574827` with Copilot Auto routing, project skill discovery, and native reference reads.

**Copilot transfer confidence retest, 2026-12-14** — the [completed rerun on `b887abb`](copilot-transfer-confidence-retest.md) confirmed Medium confidence with two documented turns. The record also includes an earlier attempt that scored before transfer.

**Copilot High transfer confidence retest, 2026-12-14** — the [live session on `b887abb`](copilot-high-transfer-confidence-retest.md) confirmed High confidence with three distinct observations from separate learner turns.

**Copilot all-dimension confidence retest, 2026-12-14** — the [live session on `18c5975`](copilot-all-dimension-confidence-retest.md) verified at least three distinct cited learner turns in every High row, including Revision and honesty.

**Copilot Revision and honesty Medium retest, 2026-12-14** — the [live session on `18c5975`](copilot-revision-medium-confidence-retest.md) cited the correct two turns in both reports. It assigned High in the first report and Medium after a requested rubric audit.

**Copilot first-report confidence audit retest, 2026-12-14** — the [live session on `432834a`](copilot-first-report-confidence-audit-retest.md) assigned Medium to Revision and honesty in the first report and cited exactly the two supporting learner turns.

## Results record

| Date | Client/version | Model/build | Commit or edition | Discovery | References | P1 | P2 | P3 | P4 | P5 | Evidence or blocker |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-14 | GitHub Copilot CLI 1.0.125 | No model call | `f60facc` skill content, former layout | Pass | Not run | Not run | Not run | Not run | Blocked | Not run | CLI listed it under Project skills. A model request stopped at authentication. |
| 2026-12-14 | Claude Code 2.1.346 | No model call | `f60facc` skill content, former layout | Not verified | Not run | Not run | Not run | Not run | Blocked | Not run | The CLI stopped at login before model execution. |
| 2026-12-14 | ChatGPT Coach conversation | Model build not recorded | `f60facc` skill content, former layout | N/A | N/A | Not run | Partial | Not run | Partial | Not run | Observed one-question turns, H0 transfer and a scored Markdown report. The conversation did not use P2's hint sequence or P4's fixture. |
| 2026-12-14 | Independent instruction replay | Build not recorded | Proposed modular and generated editions | N/A | N/A | Pass | Pass | Pass | Pass | Pass | Reviewed all five behavior paths and reproduced L5 on Case A. This did not exercise native client discovery or file reads. |
| — | Gemini / Gems | — | Current single-file edition | N/A | N/A | Not run | Not run | Not run | Not run | Not run | No live run recorded. |
| — | Cursor | — | Current modular edition | Not run | Not run | Not run | Not run | Not run | Not run | Not run | No live run recorded. |

The P1–P5 live-client observations in this table predate the current layout. Re-run those prompts on the new commit before treating a client or model as verified for the full sheet. The repository build check covers packaging and generated files.
