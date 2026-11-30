# Finding reporting questions in public records

Public records can offer more leads than a journalist has time to read. This notebook explores small, affordable ways to choose what deserves a closer look—with spreadsheets, search and sometimes AI. You do not need to code to follow the accounts or try their basic recipes.

The most complete trial ranked 1,234 Canadian access-to-information request summaries, checked ten shortlisted topics and obtained one seven-page release. It identified two specific files worth reading next, **not a verified scoop**. Estimated model usage and reported search costs totalled **about 18 US cents, excluding setup and reporting time**. The useful result was a clearer next reporting step, including knowing when to stop.

## Start here — current investigations and repository health

- **[Weekly AI journalism paper archive](references/ai-journalism-papers/README.md):** Selected academic papers, reporting relevance, limitations and reading recommendations. Full-text copies where redistribution is permitted; stable source links otherwise. Archive established 30 November 2026; additions begin with the next weekly brief.

- **[Can autoresearch help an investigative reporter?](research/2026-11-28/autoresearch/README.md)** A background paper and proposed €20 test of whether repeated experiments can find more genuine changes in budget documents than a simple text comparison or one careful prompt. [Download the PDF](research/2026-11-28/autoresearch/Autoresearch_for_Investigative_Journalism.pdf).

- **[SID-2 document-hunting trial (20 November 2026)](research/2026-11-20/sid-2-document-hunting.md):** A roughly 28-cent model experiment produced useful document trails, not a verified scoop or a performance benchmark. Includes the search bridge, a repaired read-range bug, cost accounting and a reusable workflow.

- **[Autonomy safeguards / F4 audit (25 October 2026)](research/2026-10-25/f4-autonomy-brakes-audit/README.md):** The claim that safeguards simply vanished is not supported; follow the reviewed cases and unresolved institutional questions before using machine-screened results.
- **[Alberta seismic/fracturing screen (6 October 2026)](research/2026-10-06/alberta-seismic-injection/README.md):** Two candidate earthquake groups overlap reported well-operation date windows; no violation, causation or actual pumping at event time was established.
- **[Pentagon contract-history archive (16 October 2026)](research/2026-10-16/future-warfare-investments/README.md):** Historical source archive and parsed contract notices. Coverage is incomplete, and announcement counts are not spending totals.
- **[Repository audit (25 October 2026)](docs/repository-audit-2026-10-25.md):** Storage risks, repeated snapshots, an unresolved F4 package link, and a reversible cleanup plan. Large records are preserved for now; do not remove them without verified backups.
- **[Drex document-processing assessment (12 November 2026)](research/2026-11-12/drex-document-processing.md):** Vendor claims about checking OCR against page images suggest a possible selective-review workflow; no independent comparison or product test has been run.

- **[Lawful access to sensitive records (12 November 2026)](research/2026-11-12/legal-access-sensitive-records.md):** Source-checked lessons on auditing refusals, tracing document holders and choosing access routes; distinguishes established mechanisms from untested regulatory-defect claims.

Other projects, reusable experiments and Rabbit sources are indexed below. The [next-steps register](docs/next-steps.md) contains earlier outstanding actions; it is not a complete account of current research.

## Choose a recipe for your beat

- **Decide when to park a lead.** [Public-records stopping rules](research/2026-11-20/when-to-park-a-records-investigation.md) explains how to test an apparent gap, separate a permission from what happened, and identify the one piece of evidence worth pursuing before you stop.

- **Find the next document to read.** The [Canadian ATI experiment](experiments/07-canadian-ati.md) turns short request summaries into choices: obtain a named file, sharpen a question, or recognize that the story is already covered. Try it when an index is much larger than your reading time.
- **Check names without jumping to conclusions.** The [contracts-and-sanctions experiment](experiments/01-ofac-baseline.md) reduced millions of transactions to thirteen candidate pairs. Its strongest example shows why the action behind a match matters as much as the name. The [NAI follow-up](research/2026-10-14/nai-contract-history/README.md) reconstructs orders, modifications and the original termination notice; the lead was parked for editorial prioritization on 14 October 2026.
- **Separate foreign-agent overlaps from disclosure violations.** The [FARA / federal-awards pilot](research/2026-10-14/fara-award-pilot/README.md) screened the complete FY2025 prime-contract archive for $0. Canadian Commercial Corporation dominates the corroborated action count; no disclosure violation was established, and grants/Canadian procurement remain incomplete.
- **Trace an AI capability from funding to a physical test.** The [F2 tactical-AI investigation](research/2026-10-24/f2-tactical-ai/README.md) screened 712,186 selected financial transactions and developed three conditional reporting dossiers. It separates vendor claims, exact awards and test evidence, preserving unresolved funding links, prior coverage and reproducible screening code.
- **Test whether your search works.** The [missed known news story](experiments/03-headline-filter.md) offers a simple recipe: check an article you already know exists before trusting an empty search. No result does not mean no earlier reporting.
- **Give a promising paragraph more context.** The [Enron filings](experiments/08-enron.md) and [bank-lending surveys](experiments/09-bank-lending.md) show how connected records and careful arithmetic can produce better questions—and catch misleading ones.
- **Stop when a company network does not produce a story.** The [Tuscany company-records review](research/2026-10-22/tuscany-corporate-records/README.md) extracted ownership and lending facts from eleven filings but established no consequential new finding. Parked on 22 October 2026; it records an editorial stopping rule and the limits of the extraction result.
- **Explore a new source.** Browse the [Rabbit catalog reference](catalogs/README.md), then use the [public-source trial](experiments/02-public-source-pilot.md) to check a few records before investing in a bigger collection.

Some trials use **Jev**, a model service that ranks or assesses text, and **Exa**, a search service for finding possible earlier coverage. Their [ten-lead contract trial](experiments/06-jev-exa.md) shows why the original records and search results must accompany a dashboard.

- **Check whether an activity indicator survives a backtest.** The [institutional-activity pilot](research/2026-10-15/institutional-activity/README.md) tested free Pentagon-area Metro counts against Iran and Venezuela operations. Neither scored Iran window flagged; Venezuela was unscorable. It preserves the negative result, code, data and lessons about publication delay, controls and misleading ratios.

## Try something small, and keep what you learn

Start with [the reporting recipe](docs/method.md) and [blank run record](templates/run.md), or browse [all ten experiments](experiments/README.md). Each account explains the question, source, steps, results, costs and next useful move.

The emerging [DATA1 + RULE + DATA2 method](docs/rule-based-source-comparisons.md) offers five small options for discovering rule-grounded connections from existing source descriptions. It proposes a bounded pilot; no full Rabbit parsing or new experiment has started.

**What we still need to learn:** whether these methods save reporter time or find better questions than simple rules. Early trials have missing evidence, and historical examples benefit from hindsight. Read the [costs and limits](docs/costs-and-limitations.md), [correction history](research/2026-10-01/ati-live/correction-identity.md) and [unfinished work](docs/next-steps.md) alongside the results.

[Technical annexes](annexes/README.md) preserve the detailed reports, prompts, code and evidence for anyone who wants to check or adapt the work.

Notebook updated 1 October 2026; NAI follow-up and FARA/federal-awards pilot added 14 October 2026; institutional-activity pilot added 15 October 2026; Tuscany company-records review added 22 October 2026; Drex document-processing assessment and lawful-access methods note added 12 November 2026.
