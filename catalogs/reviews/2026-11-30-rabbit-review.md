# Rabbit review — 30 November 2026

## Publication update — 30 November 2026

After the review, the owner approved all five changes. All five are now accepted in Rabbit. The GitHub listing is new; two patent notes update existing records; the two New South Wales decisions reconcile the queue with geographic corrections already applied on 20 November. No source was duplicated and no collection route was enabled.

The complete queue was reread after publication: 150 submissions across three pages, `can_review=true` on every page, zero pending or needs_info. Rabbit now reports **1,679 sources and 2,652 access methods**, an increase of one source and its access method.

The patent export decision includes the warning that loading beyond 20,000 results drops older matches, so searches should be split before export. Documentation remains distinct from a checked data sample; no export, sign-in flow or direct patent PDF response was tested.

### Publication audit

| Proposal | Result | Published (UTC) |
| --- | --- | --- |
| PROP-1f4114d2-170f-43e5-89df-f16ea3c08354 | Accepted | 2026-11-30T12:31:08.760Z |
| PROP-d1843548-5754-4928-a64f-f0c00c2032c8 | Accepted — existing record correction | 2026-11-30T12:30:54.748Z |
| PROP-dd8e824f-7cd3-4625-b042-82c58d6354cb | Accepted — existing record correction | 2026-11-30T12:30:38.796Z |
| PROP-b3c8c34f-d8f4-4d9a-8e60-d11b2db028ba | Accepted — existing record correction | 2026-11-30T12:30:25.714Z |
| PROP-b902ebaa-76e1-490c-9473-02496014f6a7 | Accepted — existing record correction | 2026-11-30T12:30:08.519Z |

New GitHub records: `SYS-ADD-1f4114d2-170f-43e5-89df-f16ea3c08354` and `AP-ADD-1f4114d2-170f-43e5-89df-f16ea3c08354`. Accepted decisions use the existing publication controls, version checks and content fingerprints; private authorization references were not copied to public catalog descriptions.

The public update headlines were edited to describe the GitHub addition, the 4 December patent-login condition, the export buffer limit, and the two Australian reconciliations. The existing public-notice checks and production build passed. Site source commit: `0d2085d9f2b792d254d264468004ab2c0ebedb24`. Version 32 deployed successfully. The live page at https://graemesmith.com/rabbit/ was checked after deployment: all three latest headlines, their timestamps and the updated totals are visible.

---

## Original review before approval

Five proposals await review: one new source and four corrections, including one correction to an existing access method. No new access-route proposals are pending.

Recommendations: **ACCEPT 3; MERGE 2; HOLD 0; DECLINE 0.** These are recommendations, not decisions. No Rabbit proposals, records or collection settings were changed.

The urgent item is the patent office's announced login requirement from 4 December. The GitHub proposal offers a useful public-document discovery route. Two Australian corrections are already implemented but remain in the queue; that is an administrative mismatch, not unfinished source verification.

## New source

### ACCEPT — GitHub public repositories and activity
Proposal: PROP-1f4114d2-170f-43e5-89df-f16ea3c08354.

GitHub documents public repositories, file histories, issues and proposed code changes, plus a public events interface capped at 300 events within the preceding 30 days. Events may lag; it is not a comprehensive historical activity archive. Documentation supports catalog inclusion. No live event response or search export was sampled in this review.

The automatic matches largely share github.com as a host. For example, SYS-0166 / AP-0167 / AP-0354 contain building footprints; RAB-PATENTS-20261109-11 describes hosted patent tables. Neither is a catalog of public software-project activity. Focused searches found no equivalent source.

Next action: add a documentation-backed source listing, retain rate limits and private-activity exclusions, and check a small public response before describing a collector as tested. Public access does not imply a blanket licence to republish every repository's contents. Dates in a code history do not establish identity or working hours.

Evidence: [events](https://docs.github.com/en/rest/activity/events), [repository visibility and contents](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), [rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api).

## Source correction

### ACCEPT — Patent search login requirement
Proposal: PROP-dd8e824f-7cd3-4625-b042-82c58d6354cb.
Target: SYS-0772; related access method AP-1720.

The patent office's notice, dated 23 November, announces registration from 4 December 2026. Existing account holders are already registered. This adds a dated condition missing from the current source note; it is not a new source. Related trademark and assignment systems SYS-0773 and SYS-0774, and PatentsView candidate RAB-PATENTS-20261109-02, are different services.

Next action: publish the announced future requirement with its effective date. Do not imply the post-change sign-in flow has been tested. Existing direct PDF links after the change remain unverified. The separate Open Data Portal notice has a different effective date, 18 June 2026.

Evidence: [December notice](https://www.uspto.gov/about-us/news-updates/patent-public-search-require-registration-access-beginning-dec-4-2026), [June portal notice](https://www.uspto.gov/subscription-center/2026/uspto-open-data-portal-require-registration-access-beginning-june-18-2026).

## Existing access-method correction

### ACCEPT — Patent result export instructions, with a small clarification
Proposal: PROP-d1843548-5754-4928-a64f-f0c00c2032c8.
Target: AP-1720, parent SYS-0772.

The official FAQ supports 500-result loading batches, exports containing up to 10,000 documents, a 20,000-document results buffer and expansion of family rows before export. The automatic HOLD concerns acknowledged uncertainty about future PDF access; that uncertainty does not invalidate the documented manual-export instructions.

Next action: retain the untested-PDF warning and add the FAQ's warning that loading beyond 20,000 drops older results in batches of 500. Use bounded search slices rather than telling readers to load an unlimited result set before exporting. Apply alongside the source correction, preserving the parent/child link. These are documented instructions, not a tested export or permission for automated collection.

Evidence: [official FAQ](https://www.uspto.gov/patents/search/patent-public-search/faqs), especially Search results / Export.

## Jurisdiction corrections

### MERGE — New South Wales property sales
Proposal: PROP-b902ebaa-76e1-490c-9473-02496014f6a7.
Records: SYS-1416, AP-2368, MAP-01573 and MAP-01574.

Current records already show Australia — New South Wales and JUR-AU-NSW through release nsw-jurisdictions-20261120. The original import is preserved and historical PARTIAL verification remains. Official NSW documentation confirms jurisdiction and advertises bulk sales since 1990 with non-commercial reuse restrictions. No data payload was tested.

Next action: reconcile the pending proposal with that release, without repeating the edit. Remaining uncertainty concerns queue resolution, not geography.
Evidence: [NSW property-sales documentation](https://www.nsw.gov.au/housing-and-construction/land-values-nsw/how-to-find-property-sales-information).

### MERGE — New South Wales custody data
Proposal: PROP-b3c8c34f-d8f4-4d9a-8e60-d11b2db028ba.
Records: SYS-1299, AP-2247 and MAP-01434.

The same release already corrects these records. The publisher explicitly identifies all of NSW as coverage for monthly custody population, receptions and discharges. No workbook contents were sampled.

Next action: reconcile the pending proposal with the release, preserving historical verification. The automatic source-is-evidence warning is resolved for the jurisdiction claim by the publisher's explicit geographic description.
Evidence: [custody documentation](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/custody-data.html).

## Technical annex

Initial queue read: 150 submissions, pages at offsets 0, 50 and 100, limit 50, terminal next_offset=null. can_review=true on every page. Five pending; no needs_info. Automatic checks were read for each pending proposal.

Record reads covered SYS-0772, AP-1720, SYS-1416, SYS-1299, SYS-0166 and the relevant patent candidates. Targeted searches compared sources, methods and candidates. Broad GitHub text searches also match imported provenance links, so their thousands of results were not treated as evidence of duplication or exhaustively read; narrower organization, repositories, events and named-archive searches were used. No exact equivalent to the GitHub proposal was identified.

Primary documentation was retrieved on 30 November 2026. No large datasets, paid access, sign-in tests, patent downloads or live events samples were collected. Recommendations concern catalog descriptions, not certification of working collection endpoints. No legal status of an individual patent or permission for a specific reuse is asserted.

Lesson: duplicate checks based on hostnames overflag shared platforms, while name-based checks can miss corrections already applied through a separate release. Compare record contents and current field overlays before deciding.
