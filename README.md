# Bedrock: a first principles thinking skill

Version 0.1.0

Bedrock is a skill for Claude that walks you through first principles thinking on an idea, problem, decision or plan of your own. It is a questioning partner: Claude asks, you reason. It is for anyone, students and working professionals alike, and assumes no background.

What a session does:

1. **Frame** the real problem, not the solution you walked in with.
2. **Surface** the assumptions underneath it.
3. **Tag and examine** them: is each one a Law, a Fact, a Convention, something Borrowed from others, or a Guess?
4. **Reduce** to bedrock: the short list you would bet on.
5. **Rebuild** options from that list alone.
6. **Stress test** the one you like: if this failed in a year, why?
7. **Test cheaply:** the smallest experiment on the belief you are least sure of.

You leave with a one-page summary. There is a quick pass of fifteen to twenty exchanges and a deep dive of about thirty. If you cannot go back and forth, ask for the breakdown in one go and Claude will write it out, marking its guesses about your situation as guesses.

Bedrock will tell you when a question does not need this. First principles thinking is slow; for small or easily undone choices, copying what works is usually the right call.

## Install

The skill is the `bedrock/` folder in this repository.

**Claude (web or desktop app)**

1. Download this repository and zip the `bedrock` folder itself, so the archive contains `bedrock/SKILL.md` and not a bare `SKILL.md`. On macOS or Linux, from the repository folder: `zip -r bedrock.zip bedrock/`
2. In Claude, go to **Customize > Skills**, add a skill, and upload `bedrock.zip`.
3. Turn the skill on.

**Claude Code**

Copy the folder into your personal skills directory, so the file sits at `~/.claude/skills/bedrock/SKILL.md`:

```bash
git clone https://github.com/amoluparab-prog/bedrock-skill.git
cp -r bedrock-skill/bedrock ~/.claude/skills/
```

Install steps were checked against [Create custom skills](https://claude.com/docs/skills/how-to) on 21 November 2026.

## Example

> I run a small tutoring business and everyone tells me I need to rent a physical classroom to be taken seriously. It's a 3-year lease so I'm nervous. Can you help me think this through from first principles?

Bedrock agrees a three-year lease is worth slowing down for, notes that "everyone tells me" is so far other people's belief and not something checked, and asks one question: if the classroom did its job perfectly, what would be different in your business a year from now? From there it works through your assumptions, what you actually know, and what else would get you the same outcome, and ends with a cheap test you can run before signing anything.

## Also here: paper-path

`paper-path/` is a second skill, version 0.2.0. It picks up where Bedrock often ends: a student has decided to publish a research paper and now has a plan to carry out. It runs that plan over many sessions, and works without a Bedrock session too. Claude searches, checks and drafts. The student owns the question, the data, the judgement and the writing, and sends, submits and pays for everything.

It is built around checks that decide whether a project survives:
- the data can still be used;
- the question is new, with a loop for finding a narrower angle when it is not;
- the one fact the design cannot survive without, settled early;
- licence, ethics and fees, settled at proposal time;
- a critical review before anything runs;
- every number traces to a logged run.

A project log carries the state between sessions. It is not for writing coursework, theses or results for anyone.

Install it the same way as Bedrock, using the `paper-path` folder; it includes a `references/` folder. How it was tested, and what has not been tested yet, is in [paper-path/TESTING.md](paper-path/TESTING.md).

## How this skill was tested

The test prompts, the results of every round, three full simulated conversations, the independent review scores and the known limits are in [TESTING.md](TESTING.md).

## Other first principles skills

This is not the only one. Several first principles skills are already published, a number of them aimed at coding agents or at producing a written analysis. Bedrock's angle is a guided conversation for non-technical people in which the person does the reasoning. None of those skills was read or used in writing this one.

## Sources and credits

Bedrock's wording, its seven-step sequence, the five tags and the worked example are original. The ideas it draws on are old and public:

- First principles as the basis from which a thing is known: Aristotle; rebuilding from what cannot be doubted: Descartes. See [First principle](https://en.wikipedia.org/wiki/First_principle).
- The contrast with reasoning by analogy, and the use of Socratic questions: summarised in Sahil Bloom, [First Principles Thinking](https://sahilbloom.substack.com/p/first-principles-thinking); question types after Richard Paul, *Critical Thinking* (1990), via [Saint Mary's University](https://studio.smu.ca/socratic-questions).
- The warning against chasing a single chain of "why": criticisms collected at [Five whys](https://en.wikipedia.org/wiki/Five_whys).
- Finding out why a practice exists before removing it: G. K. Chesterton, *The Thing* (1929); see Farnam Street, [Chesterton's Fence](https://fs.blog/chestertons-fence/).
- Assuming the plan has failed and asking why: Gary Klein, "Performing a Project Premortem", *Harvard Business Review* (2007); see [Pre-mortem](https://en.wikipedia.org/wiki/Premortem).
- "What would have to be true?" is widely attributed to Roger Martin, and sorting decisions by whether they can be undone to Jeff Bezos. These two are credited from general knowledge and were not checked against a source.

Nothing here comes from an employer, a client or any confidential material.

## Contact

Questions or ideas: reach Amol Parab on [LinkedIn](https://www.linkedin.com/in/amoluparab).

## Licence

MIT. See [LICENSE](LICENSE).
