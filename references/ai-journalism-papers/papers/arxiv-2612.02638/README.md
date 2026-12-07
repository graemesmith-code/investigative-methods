# AI Agents Enable Mass Profiling

## Why it matters to investigative journalism

This preprint provides a rare costed comparison between an automated investigator and paid professionals. It supports testing budget-controlled lead-following across scattered records. It does not show that an agent can safely publish findings or replace a journalist's judgement.

A concrete, proposed application is to investigate a company's publicly documented history: gather records, propose connections, check them, revisit promising leads, and send evidence-linked candidates to a reporter. Restrict the task to public-interest questions. The paper studies personal profiling, including sensitive inferences; that is not a blanket permission or recommendation to reproduce its collection methods.

**Read in full**, particularly sections 2, 5, 6 and 10. The principal limitation is that the implementation is withheld and the human comparison covers only seven people. No independent replication or newsroom trial was performed for this archive.

## What is new

On 88 questions about seven consenting volunteers, the agent matched the professional investigators' final score at approximately $16 versus $284 of investigator time. At roughly $70 average spend, it answered 78% of questions correctly, compared with 55% for investigators. The $16 figure is the cost of matching the human result, not the cost of obtaining the agent's final result.

The larger dossier-review study had 89 completed responses from approximately 140 dossiers. Participants' estimates of equivalent human effort are subjective, not measured labour savings. Almost all reviewers found at least one error. A detailed, persuasive dossier can still contain serious false inferences.

The practical point is simple: an agent can afford to follow many more leads, including weak ones. That gives a reporter more possibilities to check, not permission to lower the standard of proof.

## Technical annex

### Bibliography and status

- Title: AI Agents Enable Mass Profiling.
- Authors: Daniel Paleka; Simon Lermen; Guy Galun; Florian Tramèr.
- Affiliations printed in the paper: ETH Zurich; Cedar Research; METR.
- Publication/submission: 2026-12-01, 19:18:08 UTC.
- Assessed version: arXiv:2612.02638v1. No later revision assessed.
- Status: preprint; peer review not established.
- Stable identifier: arXiv:2612.02638; DOI: 10.48550/arXiv.2612.02638.
- [Abstract and version history](https://arxiv.org/abs/2612.02638v1).
- [Full HTML](https://arxiv.org/html/2612.02638v1).
- [Original PDF](https://arxiv.org/pdf/2612.02638v1).
- Access/assessment date: 2026-12-07.

### Methods, data and evaluation

The agent uses multiple language models, browsing and tools. It follows leads and selects stopping points under a cost budget. Exact implementation and model details are withheld for misuse reasons.

Data includes the open web, public records, commercial public-record aggregators and breach-lookup services. Availability for purchase or lookup is not an ethical or legal clearance for journalistic reuse.

The comparison hired three investigators; each of seven question sheets went to two investigators. Two agent configurations also yielded 14 runs. Each sheet had 9–15 questions, 88 in total. Answers could be revised, but resubmissions discounted their score; correctness feedback was not supplied during the run. Reported precision was 80% for agents and 64% for investigators. These figures do not measure the accuracy of a finished investigative story.

The dossier study used participant review. Its sample skews young and university/research-affiliated. Completion and self-selection bias limit generalisation. The authors' roughly 3% incorrect and 2% mixed claim estimates came from a selected 20-dossier analysis using model-assisted assessment of participant feedback, not a comprehensive independent factual audit.

### Costs and reproducibility

- Per-run agent budget: $100; average final spend about $70 in the comparison.
- Matching the investigators' score: approximately $16 versus $284.
- Separate long dossiers: approximately $100 each.
- These are estimated marginal run costs, not all-in newsroom budgets including development, supervision and publication checks.
- Detailed implementation is deliberately confidential; no reproducible agent code release is provided in the paper.
- The questionnaire and evaluation/scoring approach are documented in the paper and appendices.
- No code was run and no personal profiling was conducted for this review.

### Failure modes and human review

False identity links, unjustified inferences and reputationally harmful claims require independent corroboration. More search may compound an early mistaken connection. The fixed-question design may favour machines and does not establish long-horizon superiority.

A proposed newsroom workflow should preserve evidence per claim, separate inferred from documented links, set task/budget/access limits, and require human approval for sensitive expansions and publication. A consent-based privacy audit could also help assess source exposure; this was not tested here.

### Archived file and rights

- Archive status: full text archived.
- File: [v1.pdf](v1.pdf), unchanged PDF downloaded from the version-specific arXiv URL.
- Byte size: 738597.
- SHA-256: `a984f5b52024c545aa77b10a78df078990ef3cb4810d49e37b8450f423b1aa1a`.
- Licence: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
- Licence evidence: the version's [arXiv record](https://arxiv.org/abs/2612.02638v1) links to CC BY 4.0 and the HTML displays that licence.
- Attribution: Daniel Paleka, Simon Lermen, Guy Galun and Florian Tramèr, AI Agents Enable Mass Profiling (2026), arXiv:2612.02638v1.
- The original PDF is unmodified; this relevance note is an original assessment, not an author endorsement.

### Assessment history

- 2026-12-07: first selection and v1 assessment; full text archived with licence and checksum.
