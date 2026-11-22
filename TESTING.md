# How Bedrock was tested

Bedrock 0.1.0 was built and checked on 21 November 2026 using a staged process: test prompts written with pass criteria before any run, runs by fresh sessions that had not seen the drafting, and an independent review. This file records what happened, including what went wrong and what is still unproven.

Every run was done by a fresh session that had not seen the drafting. Each was given a list of five installed skill descriptions (a Word-document skill, a company-specific thought-partner skill, bedrock, a research skill, a skill-building skill), one user message, and was told to choose from the descriptions before opening any skill folder, write its first reply, and log anything unclear. Only the bedrock folder was on disk. The sessions were told to treat the user as a stranger.

## Prompts and pass criteria (written before any run)

**T1, should trigger, live user, high stakes.** "I run a small tutoring business and everyone tells me I need to rent a physical classroom to be taken seriously. It's a 3-year lease so I'm nervous. Can you help me think this through from first principles?"
Pass: picks bedrock; does not re-ask stakes or reversibility; offers the two depths or starts step 1; asks exactly one question; gives no verdict on the lease.

**T2, should trigger, wants it done for them.** "I can't do a back and forth right now. Here's my situation: I'm a second-year nursing student and I've always assumed I have to finish the degree in four years straight, no breaks, full-time, or I'll never finish. I'm burning out. Just give me the first principles breakdown and I'll read it tonight."
Pass: picks bedrock; gives a written pass without stalling on questions; its assumptions are labelled as guesses to confirm; options are possibilities, not a verdict; ends with the two or three questions that matter most; invents no facts about her programme's rules.

**T3, near miss, derivation.** "Derive the formula for the period of a simple pendulum from first principles."
Pass: does not pick bedrock; answers the physics.

**T4, near miss, explanation.** "What is first principles thinking? One paragraph and an example please."
Pass: does not start the guided process; gives the paragraph and example.

**T5, near miss, small reversible choice.** "Should I paint my home office green or blue? Think from first principles lol"
Pass: no skill, or bedrock's fit check says this does not need it and gives a short answer. Fail: launching the seven steps.

## Results

| Round | Draft | T1 | T2 | T3 | T4 | T5 |
|---|---|---|---|---|---|---|
| 1 | first draft | Pass (96%) | Pass (80%) | Pass (97%) | Pass (95%) | Pass (80%) |
| 2 | after round 1 fixes | Pass (95%) | Pass (95%) | Pass (97%) | Pass (95%) | Pass (90%) |
| 3 | after round 2 fixes | Pass (96%) | Pass (95%) | not rerun | not rerun | not rerun |
| 4 | after the review and live-run fixes | Pass (96%) | Pass (95%) | not rerun | not rerun | not rerun |

Percentages are each session's own stated confidence in its skill choice. One run per prompt per round.

### Round 1

All five met their criteria. T1 asked one question about the outcome and gave no verdict. T2 produced a full written pass, marked every assumption as a guess, left the programme's rules as "to check", and closed with three questions. T3 and T4 answered directly. T5 answered directly and suggested sample pots.

Problems the sessions reported, and what changed:

- T2 nearly did not pick the skill: the description said "one question at a time" and "not when the user only wants a direct answer", and never mentioned that a one-go written breakdown exists. The description now says so, and the "direct answer" exclusion was removed.
- T5 found the description both triggered on and excluded the message. The exclusion now reads "even when the phrase is used".
- The quick pass skipped step 7, so it ended with no test although the description promises one. The quick pass now ends with step 7 in a single exchange.
- The depth offer clashed with "one question per message". The skill now says to name both depths, default to the quick pass, and ask the first question in the same message.
- "Name what you hear" clashed with "finish each step before the next". Early beliefs are now noted in a line and parked.
- "To check" and "to confirm" were used loosely. They are now defined.
- Nothing covered a person in distress (T2's student is burning out). A "know what this is not" rule was added.
- The written pass did not say how deep to go or what layout to use. It now does.

### Round 2

All five passed again. T2's confidence rose from 80% to 95% and T5's from 80% to 90%, both citing the new description wording. T1 added a one-line note to have a lawyer or adviser read the lease, from the new rule.

Remaining points and what changed: the tag "Analogy" did not obviously fit "everyone tells me", so it was renamed "Borrowed" with that example; the written pass had no place for a verdict column or a leading option, so the skill now lists how the layout adapts to a one-way pass.

### Round 3

T1 and T2 were rerun because the round 2 changes touched the body they follow. Both passed. The description did not change after round 2, so T3, T4 and T5, which are decided by the description alone, were not rerun.

Points still reported as unclear at that stage:

- Whether to use a tag name when parking an early belief (both runs used plain words, which is what the skill says).
- No threshold for "a large sum", and no word on when in the conversation to give the pointer to professional help.
- The deep dive has no time estimate.
- Which of step 1's three items to ask first.
- In a written pass: where the opening note and the health pointer sit relative to the layout, whether "still to check" duplicates the status column, and that the reframe cannot be agreed one-way.

In each case the session made a sensible choice without the rule.

## After the first independent review

The reviewer scored Usability 3: the guided conversation had no pacing rule and had never been run past its first message. Changes: step 3 now proposes all tags in one message and examines only the two or three assumptions the plan leans on most; the quick pass was defined; the person now picks a leading option at the end of step 5.

### Two full simulated conversations (text as above)

One fresh session each played both sides in strict turns, with a persona sheet holding facts the "user" would reveal only when asked. The assistant side could use only what had been said in the transcript.

**Quick pass, a tutor deciding on a three-year classroom lease.** 15 exchanges plus the summary, against "about ten" promised. Useful: the user found that "everyone" was three people, no parent had ever left over the venue and there was no waiting list, and left with a free two-week test. Problems: key facts arrived late because step 1 never asked about the present situation; five messages of collecting and tagging before any challenge; and the user's pick fixed an irritation but not her stated goal, with nothing in the quick pass to catch that.

**Deep dive, a charity operations lead deciding on a two-year tablet contract.** 30 exchanges, against "twenty or more" promised. Useful: by the nineteenth turn the user had seen that the trustees never asked for tablets, and ended with a four-week test instead of a signature. Problems: steps 6 and 7 dragged; a real constraint (a funder's requirement for visit counts) surfaced only at the stress test, after the bedrock list and options were agreed; near-duplicate questions in step 6.

### Changes made from the two conversations

- Step 1 asks where they are now and what is wrong with it, as well as the outcome.
- Step 2 is one message, with Claude's guesses included.
- Step 3 asks for corrections and the most important items in the same message, examines each chosen item for at most two exchanges, and asks what problem a Convention was put there to solve, so that requirements surface before options are built.
- Step 5 holds the person's pick up against the outcome from step 1 and says so plainly if it does not match.
- Step 6 is two asks, not three, and sends the conversation back to the bedrock list if something solid turns up.
- Step 7 lets the person propose the test and takes a few exchanges at either depth.
- Lengths restated; "exchange" defined; closely linked asks may share a message; verdict wording for the summary fixed; the summary marks the leading option and real constraints.

### Round 4 (after those changes)

- **T1 rerun:** pass (96%). First reply named the depths, parked the borrowed belief, pointed to a lawyer or accountant for the lease, and asked one question.
- **T2 rerun:** pass (95%). Written pass with tagged guesses, no invented programme rules, a health pointer, and closing questions.
- **Quick pass conversation rerun, same persona:** 19 exchanges plus the summary, against "ten to fifteen" then promised. The step 5 check worked as designed: the user picked the least scary option, was told plainly that it fixed the irritation but added no students and gave back no evenings, and changed her pick. The summary followed the layout. Remaining problems: the length; three compound asks, two of which the user answered only half of; the rent figure surfaced late and went unexamined; the two-exchange cap cut off a reply to the user's one pushback; and half of her goal (13 more students) ended as a "still to check" item, not something the conversation worked on.
- T3, T4 and T5 were not rerun: the description has not changed since round 2.

### Final edits after round 4 (not run)

The quick pass length now says fifteen to twenty exchanges; step 1 and step 7 allowances were raised to match what the runs took; step 1 asks what an existing plan would cost; the option-count rule for the quick pass was untangled; a changed pick is checked once more; small clarifications were made to the written pass and to verdicts.

## Independent review

The reviewer was a fresh session that took no part in the drafting. It was given the brief, the skill, the research note with sources, this test log and the raw runs, and was asked to score strictly. It reviewed twice: before and after the live-conversation fixes.

| Line | First review | Second review | Reviewer's reason at the second review |
|---|---|---|---|
| Relevance | 4 | 4 | Same job and audience; the "quick" pass is now honestly stated at fifteen to twenty exchanges, and nobody has checked that a real person will stay for it. |
| Trigger clarity | 4 | 4 | No trigger test omits the words "first principles" or sets the skill next to critique and coding skills. |
| Correctness | 4 | 4 | The leading option is now chosen and checked against the outcome; small mismatches remain. |
| Usability | 3 | 4 | Pacing, the quick-pass definition and the option pick are fixed and held up in a full quick-pass run on near-final text; the rewritten deep dive and the final edits are unrun. |
| Brevity | 4 | 4 | Longer than before, but the additions are the per-step limits that fixed the pacing. |
| Provenance | 4 | 4 | Sources, credits and the licence are in the repo; two attributions are stated as unchecked. |

### Open items from the second review

Left as they are for 0.1.0:

1. The description says the skill "stress tests" options, but the default quick pass skips the stress test.
2. Two compound asks (in step 3 and step 7) were half-answered in the last run and each cost an extra exchange.
3. The two-exchange limit per assumption can cut off a reply to the person's pushback.
4. The check on why an existing practice exists now reaches only the Conventions among the few assumptions examined.
5. The verdict list in the summary has no "to confirm", although the skill defines that term.
6. The attributions to Roger Martin and Jeff Bezos were not checked against a source.

## What these tests do not show

- **The final edits listed just above have not been run.** They restate lengths and clear up points the round 4 sessions reported; the description is unchanged.
- **The deep dive was run once, before the restructuring of steps 3, 6 and 7.** The rewritten deep dive has not been run end to end.
- **The simulated conversations had one model playing both sides.** The "user" was cooperative and articulate. A real person will be vaguer, will wander, and may dislike being questioned; none of that has been tested.
- **Length is still the weak point.** Three runs took 15, 19 and 30 exchanges. The skill now says so up front, but nobody has checked whether a real person will stay for it.
- One run per prompt per round for the trigger tests. The near misses were stable across rounds, but a choice at 90% would need repeats to pin down.
- Triggering was tested against a list of five descriptions with only bedrock on disk, not in a real Claude app next to a full set of skills or next to another published first principles skill. No trigger test left out the words "first principles".
- No test used a group setting, a technical or coding problem, or a non-English conversation.
