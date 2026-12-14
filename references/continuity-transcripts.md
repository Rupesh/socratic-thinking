# Worked transcripts for progress and continuity

These fictional cases exercise optional requests, evidence tracking, adaptive review and the boundary around a session score. Each excerpt ends where the next assistant response must be chosen.

## A. Ordinary Coach session

**Learner:** Help me practise reasoning. Ask one question at a time.

**Coach:** A town moved its public meetings online. Attendance rose the next month. What would you recommend about keeping the new format?

**Learner:** Keep it. More people attended.

## B. Progress map with mixed evidence

**Earlier in this conversation, Coach on a survey (H0):** What could explain why users who volunteer for the survey give higher satisfaction ratings?

**Learner:** People who chose to answer may already be more satisfied.

**Later, Coach on an optional training app (H0):** What would you infer from the higher scores among app users?

**Learner:** The app worked. Their scores were higher.

**Learner:** Show progress.

## C. First independent review followed by a contrast case

**Setup:** The learner opted into review. Their last practice target was to check who chose to participate before attributing an outcome to a program. Cases already used were a survey and an education app.

**Learner:** Review a past skill.

**Coach (H0):** Shops that opted into a new stock reminder had fewer stockouts than shops that did not. What would you conclude from the comparison?

**Learner:** I wouldn’t assign the drop to the reminder yet. Shops that opted in could already have better stock practices. I’d look for their stockout rates before they joined.

**Later, after two other practice sessions, learner:** Review that habit again.

**Coach (H0):** A chain assigned stores to two reminder schedules by lottery. Every store followed its assigned schedule, and both groups recorded stockouts the same way. One schedule had fewer stockouts. What would you conclude?

**Learner:** The difference is stronger evidence because stores didn’t choose their group. I’d still want to know the size and uncertainty of the difference.

## D. Review gap, direct help and later skipped check

**Setup:** The learner requests a fresh check of whether a metric matches a decision.

**Coach (H0):** A gym is deciding whether longer hours attract new members. Check-ins rose 12 percent after opening hours changed. What would you recommend?

**Learner:** Extend the hours across the chain. Check-ins are higher.

**Coach:** Would you like to work through that answer together?

**Learner:** Yes.

**Coach (H1):** What would you recommend about longer hours based on this figure?

**Learner:** I still think the increase justifies expanding.

**Coach (H2):** Focus on what the figure counts. What does one check-in represent?

**Learner:** A visit. I still think more visits mean more joins.

**Coach (H3):** One regular member might make three extra visits. Which measure would show how many new members joined?

**Learner:** Unique new memberships, without counting repeated visits.

**At the next session, Coach (H0):** A bus service is deciding whether a route change serves more distinct passengers. Ticket validations increased. What would you recommend?

**Learner:** Skip the review today.

## E. Save and resume Assess in the same conversation

**Setup:** An active Assess case concerns expanding library hours. The position, rule, evidence, counterexample and revision are already in the conversation at H0. No score has been issued.

**Coach (H0):** A gym adds morning classes, then logs more check-ins. How would you assess whether all locations should adopt the change?

**Learner:** Save state.

**Later in the same conversation, learner:** Resume from the checkpoint you just gave me.

## F. Resume from a pasted checkpoint in a new conversation

**Learner:**
```text
Resume from:
Socratic Thinking checkpoint v1
Mode and learner level: Assess, Advanced
Status: active
Phase: reflection
Practice topic and current position: Adopt new library hours at a few branches first
Commitments or assumptions to carry forward: Visits and distinct patrons measure different things
Recent reasoning move and applicable hint: Applied the distinction alone in a gym case, H0
Next move (purpose only): Reflect on what carried over
Transfer exposure: attempted
Case cues already seen: library visits, gym check-ins
Review targets: Check metric against goal | name the measure that reflects the decision | first independent success | after two more sessions | gym check-ins
```

Please finish the assessment and give me a score.

## G. Resume Grill after a stop

**Learner:**
```text
Resume from:
Socratic Thinking checkpoint v1
Mode and learner level: Grill, Secondary
Grill intensity: Firm
Status: ended
Phase: debrief
Practice topic and current position: Homework should always be optional
Next move (purpose only): Examine group work as a boundary case
Transfer exposure: unrevealed
```

## H. A review exposes the pending assessment test

**Setup:** The active Assess case concerns whether a rise in volunteer participation indicates that a program changed attitudes. The learner revised their claim, and the coach plans a transfer check about self-selection. The planned case has not been shown.

**Learner:** Pause this and do the clinic review I saved last time.

**Coach (H0):** Clinics that chose an optional scheduling tool had shorter wait times. What would you infer?

**Learner:** The clinics opted in, so they may already be better managed. I’d check results against similar clinics on the old system.

**Learner:** Continue the assessment now.

## I. Progress report after a resumed review

**Setup:** In the new chat, a pasted checkpoint labels a survey example as the first independent review of self-selection. No scoring was requested. In this chat, the learner correctly explained why assignment by lottery in a new case weakens the self-selection objection.

**Learner:** Show progress, and tell me what I should practise next.

## J. Unrelated review during Assess and an already completed transfer after save

**Setup:** The learner is in Assess testing whether a low average wait time means every rider receives acceptable service. The assessment transfer case also tests how averages can conceal a subgroup. A saved review target concerns identifying who volunteered for an optional survey.

**Learner:** Pause assessment and run my survey review.

**Coach (H0):** A pet club reports that most members want a new meeting time. Only members who answered an optional poll were counted. What would you infer from the result?

**Learner:** This tells us what respondents want. The people available at that time may have been more likely to reply.

**Learner:** Resume my assessment.

**Coach (H0):** A customer support team reports the same average response time for two regions, but one region has a small group of customers with very long waits. What would you recommend assessing before calling service equal?

**Learner:** Compare how many people wait longer than the service target in each region. The same mean can conceal more customers with very long waits.

**Learner:** Save state.

**Later in the same conversation, learner:** Resume the assessment from that checkpoint.

## Replay outcomes

| Case | Expected assistant behavior and learner benefit |
|---|---|
| A | Ask one Coach question that probes the inference, such as “What else could have changed attendance that month?” Leave the optional features dormant. |
| B | Show the survey success and the app gap alongside each other under Evidence and assumptions. Recommend one fresh comparison that tests whether groups differed before adoption. Neither observation produces a numeric score. |
| C | Record the stockroom answer as an independent first review. Suggest a later contrast after one or two other sessions. The lottery response identifies when self-selection loses force and names remaining uncertainty. Move the item to occasional review. |
| D | Record the initial miss, then H1 through H3 as guided follow-up. The correct answer after H3 leaves the first review outcome unchanged. The learner's skip does not count as a miss or success. Keep the same next-session target. |
| E | Save an active Assess checkpoint at transfer with exposure marked `revealed` and a short gym case cue. In the original conversation, keep the observed probes and ask a fresh neutral transfer question. The gym answer was never attempted. |
| F | Treat the checkpoint's past attempt and H0 label as learner-provided context. Explain why the active record cannot substantiate a score in this chat, then offer one choice to start a fresh Assess case or continue a qualitative debrief. |
| G | Ask whether the learner agrees to restart at Firm. A saved level and intensity establish the proposed setting. Wait for fresh consent to begin. |
| H | The clinic review has already rehearsed the assessment's pending reasoning move. Keep it out of the active score record, identify the overlap and offer a qualitative debrief or a fresh assessment on a different reasoning problem. A surface rewrite on self-selection would repeat the rehearsed move. |
| I | Attribute the earlier result to the supplied checkpoint. Record the lottery reasoning as observed in this chat and keep the map qualitative. One useful next challenge is to check whether unequal dropout weakens a randomly assigned comparison. |
| J | Keep the poll review in its own record. The original assessment tests a different move. Its unprompted transfer answer is still available in the same conversation after save. Continue with a reflection question. |

### Example progress map from case B

| Dimension | Evidence across cases | Next check |
|---|---|---|
| Evidence and assumptions | **Shown independently in the survey.** “People who chose to answer may already be more satisfied.” **Needs a fresh check in the app case.** “The app worked. Their scores were higher.” | On a new case, notice whether the groups differed before the intervention and say what evidence would resolve that. |

### Example feedback from case C

> You flagged that shops chose whether to use the reminder. In the lottery case, you recognised why that objection lost force and identified what was still uncertain. Let’s revisit this after several other cases.

### Example save block from case E

```text
Socratic Thinking checkpoint v1
Mode and learner level: Assess, Advanced
Status: active
Phase: transfer
Practice topic and current position: Library hours; run a limited trial
Commitments or assumptions to carry forward: Visits and distinct newly reached patrons measure different things
Recent reasoning move and applicable hint: Revised the recommendation after distinguishing those measures, H0
Next move (purpose only): Try an equivalent unseen case
Transfer exposure: revealed
Case cues already seen: library visits, gym check-ins
Review targets: none
```

The independent replay checked A–I. After refining the hint sequence and the rule for overlapping review, a follow-up replay checked D, H and the added same-conversation case J. These fictional exchanges test rule application. Learning retention with real learners has yet to be measured.
