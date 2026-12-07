# AI-assisted investigative journalism: paper archive

A cumulative reading archive of selected academic papers on AI-assisted investigative journalism, with particular attention to methods that can scale, repeat or improve through feedback.

Each record explains what the paper changes for a reporter, what the evidence actually supports, and whether it deserves a full read. Selection is not an endorsement. A promising benchmark result is not proof that a method works on messy reporting records.

## Status

Archive established on 30 November 2026. Updated 7 December 2026: one academic-paper record and one licensed full-text PDF. Earlier briefs have not been backfilled.

## Paper index

Add new entries here, newest selection first. Keep one canonical record per paper; use the record's version history for substantive revisions.

| First selected | Paper and relevance note | Topic / reporting use | Reading verdict | Full text |
| --- | --- | --- | --- | --- |
| 2026-12-07 | [AI Agents Enable Mass Profiling](papers/arxiv-2612.02638/README.md) | Iterative investigation; cost; source protection | Read in full | [PDF v1](papers/arxiv-2612.02638/v1.pdf) · [Source](https://arxiv.org/abs/2612.02638) |

## Weekly briefs

- [7 December 2026](briefs/2026-12-07.md): costed automated investigation and chatbot source contamination.

## What each entry preserves

- The paper's title, authors or institution, publication date, revision and stable source link.
- An original, plain-English explanation of what is new, why it matters to investigative journalism and one concrete reporting application.
- A reading recommendation and the principal limitation.
- A technical annex covering methods, data, evaluation, code, reproducibility, reported costs, failure modes and opportunities for repeated or human-reviewed workflows.
- A full-text copy of the exact version assessed when redistribution is permitted. Otherwise, a clearly labelled link-only record explaining why no copy is held.

The practical question is whether a method could help a reporter find or check something important. The archive must preserve that reasoning and its limits, not just a pile of impressive titles.

## Technical annex: maintenance and provenance

### Layout

All paths below are relative to this directory.

- `papers/<stable-paper-id>/README.md`: canonical relevance note and dated version history.
- `papers/<stable-paper-id>/<version>.pdf`: licensed full-text copy, or another original full-text format where appropriate.
- `briefs/YYYY-MM-DD.md`: the dated research brief, with links to paper records.
- `catalog.json`: machine-readable index.
- This README: human-readable paper and brief indexes.

Use an arXiv identifier or a filename-safe form of the digital object identifier where available. Otherwise use a stable year-author-title identifier. Deduplicate by identifiers, then cross-check title and authors.

### Record requirements

Lead with reporting significance. Put detailed evidence and reproducibility below a clearly labelled technical annex. Distinguish measured results from suggested investigative applications and identify preprints explicitly.

Record source URLs, access dates, version, publication/revision dates, licence and supporting licence URL, and archive status. For a stored file, include its relative path, byte size and SHA-256 checksum (a fingerprint for checking that the file has not changed). Mark absent cost, code or data information as not reported or not found; do not invent it.

Free access does not by itself permit republication. Check the licence or explicit permission for the exact version before uploading full text. Keep attribution and any required licence notices. Do not bypass access restrictions. When copying is not permitted, rights are unclear or acquisition/upload fails, preserve only the citation, source link and original relevance note, with the reason recorded.

### Catalog fields

The catalog has `schema_version`, `created_on`, `updated_on`, `papers` and `briefs`.

Each paper should record `id`, `title`, `authors`, `institution` when known, `publication_date`, `first_selected`, `identifiers`, `source_url`, `topics`, `relevance_summary`, `reading_verdict`, `note_path` and `versions`. Each version records its identifier/date, source URL, assessment date, peer-review status, licence evidence, archive status, file path and checksum if stored, and the reason when link-only. Use null for unknown values.

Each brief records its date, path and selected paper identifiers. Preserve earlier versions and assessments. A retry must not create duplicate entries or advertise an unchanged paper as new.

### Publication checks

Read the repository's AGENTS.md before changes. Preserve unrelated files and respect repository protections. This repository is public: keep confidential reporting plans and personal context out of the archive.

Check that links, filenames, catalog records and index entries agree. Commit changes with a dated descriptive message and verify the resulting files on GitHub. The delivered brief should link here and report the number of saved paper records and full-text copies, distinguishing link-only entries and failures.
