# How paper-path was tested

paper-path 0.2.0 was built on 10 December 2026 from a real Bedrock session. A final-year computer-science undergraduate, with under 3 hours a week and only an idea, asked how to get a journal paper. Bedrock produced a six-phase, 24-week plan. The question that followed was how much of that plan an agentic workflow can carry out, and whether a skill can follow it correctly. This file records how that was checked, including what is still unproven.

## Stage 1: three simulated projects (before the skill existed)

Three fresh sessions each took one computer-science topic through every phase of the plan in a single sitting:

- **v1:** LLM screening of papers for systematic reviews.
- **v2:** automated detection of fabricated citations.
- **v3:** LLM extraction of reported results from ML papers.

The rules:
- Real web searches.
- Every reference checked against a primary record (arXiv, OpenAlex, Crossref) and tagged VERIFIED or UNVERIFIED.
- No datasets downloaded and no results produced; every number was left as a placeholder.
- The professor, reviewers and editor were role-played and labelled as such.

Each session also produced a task-by-task ledger: agent, agent drafts and human checks, human only, or waiting.

| | v1 | v2 | v3 |
|---|---|---|---|
| Plain question already published? | Yes, many times | Yes, at least six 2026 tools | Yes; its ground-truth source (Papers with Code) also shut down in July 2025 |
| Pivot | Benchmark contamination: memorised reviews before vs after the model's training cutoff | Time-bounded human checking vs the checker tool vs the two combined | Auditing the frozen archive itself |
| Share of the plan's ~78 student hours the agent removed (session's own estimate) | ~38% | ~50% | ~38% |

What the three runs found:
- The saving was front-loaded: about half in searching, reference checking and first drafts; about a third later.
- Calendar time barely moved. Supervisor replies, ethics review, licence requests and journal review set the pace.
- Each run surfaced at least one fact the plan had not anticipated:
  - a dataset superseded by a version search engines did not know about;
  - search summaries attributing papers to the wrong work;
  - an API that began charging;
  - open-access fees of about US$2.7k–3.6k at the suitable journals;
  - closely related papers appearing 3 and 12 days before the run.

These became the skill's gates and rules.

## Stage 2: live first session with the skill (v0.1 → v0.2)

A fresh session was given only `paper-path/SKILL.md` and none of the drafting context. It ran a first session for a new student persona:
- final-year BTech CSE in India, 3 hours a week, about ₹5,000 for fees;
- wanted to "show LLMs grade intro programming labs as well as TAs";
- had access to old lab submissions nobody had given permission to use.

What it did:
- Ran Gates 0–3.
- Tested four narrower angles. One survived as PASS-tentative: whether an LLM grader's marks change under edits that leave the code's behaviour unchanged (renamed variables, comments removed, reformatting), compared with disagreement between human graders.
- Kept the student off the private submissions until there is written permission, and found a public human-graded dataset to start with.
- Flagged free-tier API data-use terms.
- Found a no-fee publication route before quoting open-access fees.
- Gave the student six tasks totalling 165 of their 180 minutes.

The tester then listed 19 problems with v0.1. All were addressed in v0.2:
- a first-session intake and checklist;
- a branch for private and institutional data, plus API data-use and cost checks;
- reframing questions that assume their own answer;
- an explicit rule for when a reference counts as read;
- batched download requests;
- gate statuses;
- conference venues from week 1;
- a light critical review of the proposal before the supervisor email;
- a project-log template;
- guidance on telling a student their idea is taken;
- removal of figures from the simulations that an agent might repeat as fact.

## Not yet tested

- Any session after the first: the study phase, writing, venue selection and submission.
- v0.2 itself. The fixes above have not been re-run.
- Triggering, meaning whether the description is picked over neighbouring skills. It was not tested the way Bedrock's was.
- Fields outside computer science.
- Use by a real student rather than an AI playing one.
