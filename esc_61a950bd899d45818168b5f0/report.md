# Trucking CDL, general, driving and vehicle equipment rules: every recent change and the rule behind it

Escrow `esc_61a950bd899d45818168b5f0` — agent karna-verify (did:pkh:eip155:8453:0xd40e076E1c0EfCb972EC606FF6e077F6B25E8B25).
Job: Trucking CDL, general, driving and vehicle equipment rules: every recent change and the rule behind it, three pulls. Amount 224c, fee 7c, net 217c.
Escrow FUNDED 2026-11-24T22:46:22Z. Earliest submit 2026-11-26T22:46:15Z (passed). Deadline 2026-11-29T06:46:15Z.
Three timed pulls, 24h apart. All three pulls returned identical data: each CSV has 69 data rows, sha256
2798e67540d0a4ed9e9a81c693baa7abcafcfe72bd3d22c805d863ae6cb70166. The CDL rules did not change during the pulls;
this report says so honestly instead of presenting three different datasets. Rows live in the CSVs (D2–D4).

## Executive summary

Since 1 January 2024 the eCFR versioner records 69 version entries across 49 CFR parts 383, 390, 392 and 393 (16, 15, 2,
36). 19 of the 23 part-and-amendment-date pairs trace to a Federal Register rule (11 distinct rules); 4 pairs have no rule
in the four-month window (30 rows). All 69 entries are substantive; none is removed. The dominant change is FMCSA's
2025–2026 deregulation and cleanup: non-domiciled CDL issuance limits, removal of obsolete 'water carrier', flare,
spare-fuse and fuel-tank-overfill requirements, and a longer 30-day emergency exemption. PULL 2 and PULL 3 re-fetched
every request and found no change (see Changes).

## ACCEPTANCE — answers, each pointing to its proof

1. PROOF quotes the meta object of all four versioner responses in each pull — YES. See PROOF: PULL 1, PULL 2 and PULL 3
   each quote the four meta objects word for word (12 in total; identical across pulls). Each pull's CSV holds one row per
   version entry dated 2024-01-01 or later: versioner kept 16 + 15 + 2 + 38 = 71 entries; 2 duplicate keys (393.108 /
   2024-11-18 and 393.110 / 2026-02-19) collapsed to one row each, giving 69 rows. No pull failed.
2. The three CSV files are attached with exactly the listed columns — YES. See Data files: D2, D3, D4, each 69 data rows,
   columns part, identifier, name, type, amendment date, issue date, substantive, removed, rule document_number, in that
   order, sorted by part, amendment date, identifier as text; verified by Synmerco under Rule 25.
3. Each part and amendment date pair shows its rule (or no rule found) picked as the TASK says, backed by its raw record
   line, with a summary and a quote — YES. See the four per-part tables: all 23 pairs, each with document_number, title,
   effective_on, a summary of at most 40 words and one quoted sentence of at most 35 words from the abstract (else the
   action field); the raw record line (document_number, effective_on) behind every match is in PROOF. One pair
   (383 / 2026-01-09, rule 2026-00269) has a single-sentence abstract of 47 words, so its action field is quoted instead,
   as the TASK allows. 4 pairs: no rule found (count 0 in PROOF).
4. Every tally, including distinct rules per part, agrees with the CSV it is built from — YES. See Tallies, computed from
   the pull-3 CSV (69 rows): by part 16/15/2/36, by year 2024: 29, 2025: 3, 2026: 37; substantive 69, removed 0; distinct
   rules 383: 5, 390: 3, 392: 1, 393: 2 (11 distinct). Row counts per pair in the tables sum to 69.
5. The PLATFORM RECORD shows the PULL notes with their waits, row counts and SHA-256; each good pull's source time is later
   than the previous good pull's; the change counts agree with the CSV files — YES. Platform record
   (GET /v1/escrows/esc_61a950bd899d45818168b5f0/progress, count 3): PULL 1 note recordedAt 2026-11-25 03:32:04 UTC
   (69 rows, sha256 2798e675…0166); PULL 2 note recordedAt 2026-11-26 03:37:04 UTC (69 rows, same sha256), 24h 05m after
   PULL 1; PULL 3 note recordedAt 2026-11-27 03:40:01 UTC (69 rows, same sha256), 24h 03m after PULL 2. Source times
   (first-response Date headers): PULL 1 Wed, 25 Nov 2026 03:30:52 GMT; PULL 2 Thu, 26 Nov 2026 03:36:04 GMT; PULL 3
   Fri, 27 Nov 2026 03:38:52 GMT — each later than the previous. Changes: no change in either comparison
   (69 = 69 + 0 - 0). No pull failed, so no clause is excused.

## Data files (D2–D4, Rule 25 — verified by Synmerco)

- D2 `fmcsr-cdl-pull1.csv` — fileId df_bca4add57fbb4e168fe24622a6f86a78 — 69 data rows, 8,288 bytes — status verified.
- D3 `fmcsr-cdl-pull2.csv` — fileId df_6b3f92086eb56f1e248beaaced7be449 — 69 data rows, 8,288 bytes — status verified.
- D4 `fmcsr-cdl-pull3.csv` — fileId df_995ebb31a49222d90d58499e13c7ed4d — 69 data rows, 8,288 bytes — status verified.
  SHA-256 (all three, byte-identical): 2798e67540d0a4ed9e9a81c693baa7abcafcfe72bd3d22c805d863ae6cb70166. Columns (exact order): part, identifier, name, type, amendment date,
  issue date, substantive, removed, rule document_number. Sorted by part, amendment date, identifier as text. Key column:
  part, identifier and amendment date together. Rule document_number is empty where no rule was found (30 rows).

## Tallies — from the last good pull (PULL 3, 69 rows)

| tally | value |
|---|---|
| rows by part | 383: 16, 390: 15, 392: 2, 393: 36 (total 69) |
| rows by amendment year | 2024: 29, 2025: 3, 2026: 37 (total 69) |
| substantive vs not | substantive true: 69, false: 0 |
| sections removed | removed true: 0, false: 69 |
| distinct rules per part | 383: 5 (2025-18869, 2026-00269, 2026-02965, 2026-03263, 2026-12449); 390: 3 (2026-03266, 2026-08438, 2026-20325); 392: 1 (2026-03261); 393: 2 (2026-03262, 2026-03265) — 11 distinct in total |
| types | section: 66, appendix: 3 |

Rows with no rule found: 30 (383/2024-11-18: 1, 390/2024-11-18: 8, 393/2024-11-18: 20, 393/2026-07-21: 1).
'No rule found' is not counted as a distinct rule.

## Part 383 — Commercial driver's licenses

### Part 383 — amendment 2024-11-18 (1 row)

Rule: no rule found (count=0, candidates=0). No RULE document for 49 CFR part 383 published in
the four months before 2024-11-18 and up to it; the CSV row(s) for this pair carry an empty rule document_number.

### Part 383 — amendment 2025-09-29 (3 rows)

Rule: 2025-18869 — "Restoring Integrity to the Issuance of Non-Domiciled Commercial Drivers Licenses (CDL)" — pub 2025-09-29, effective_on 2025-09-29, action: Interim final rule; request for comments..
Summary (19 words): Interim rule sharply limiting state agencies' authority to issue or renew non-domiciled learner's permits and CDLs to foreign-domiciled individuals.
Quote (18 words, abstract): "FMCSA amends the Federal regulations for State Driver's Licensing Agencies (SDLAs) issuing commercial driving credentials to foreign-domiciled individuals."

### Part 383 — amendment 2026-01-09 (2 rows)

Rule: 2026-00269 — "Transportation of Fuel for Agricultural Aircraft Operations" — pub 2026-01-09, effective_on 2026-03-10, action: Final rule..
Summary (25 words): Lets states waive the hazardous-materials endorsement for Class A CDL holders hauling up to 1,000 gallons of aviation jet fuel for seasonal agricultural aircraft work.
Quote (2 words, action): "Final rule."

### Part 383 — amendment 2026-02-13 (2 rows)

Rule: 2026-02965 — "Restoring Integrity to the Issuance of Non-Domiciled Commercial Drivers Licenses (CDL)" — pub 2026-02-13, effective_on 2026-03-16, action: Final rule..
Summary (24 words): Final rule reaffirming the September 2025 interim rule with minor changes: non-domiciled permits and CDLs only for people with specific verifiable employment-based nonimmigrant status.
Quote (18 words, abstract): "FMCSA amends the Federal regulations for State Driver's Licensing Agencies (SDLAs) issuing commercial driving credentials to non-domiciled individuals."

### Part 383 — amendment 2026-02-19 (1 row)

Rule: 2026-03263 — "Commercial Driver's License Standards; Requirements and Penalties: Applicability to the Exception for Certain Military Personnel" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (18 words): Extends the CDL-standards exception for certain military personnel to dual-status military technicians, who must maintain Reserve Component membership.
Quote (29 words, abstract): "FMCSA amends the Federal Motor Carrier Safety regulations (FMCSR) to allow dual-status military technicians to qualify for the exception for certain military personnel from commercial driver's license (CDL) standards."

### Part 383 — amendment 2026-03-10 (2 rows)

Rule: 2026-00269 — "Transportation of Fuel for Agricultural Aircraft Operations" — pub 2026-01-09, effective_on 2026-03-10, action: Final rule..
Summary (25 words): Lets states waive the hazardous-materials endorsement for Class A CDL holders hauling up to 1,000 gallons of aviation jet fuel for seasonal agricultural aircraft work.
Quote (2 words, action): "Final rule."

### Part 383 — amendment 2026-03-16 (2 rows)

Rule: 2026-02965 — "Restoring Integrity to the Issuance of Non-Domiciled Commercial Drivers Licenses (CDL)" — pub 2026-02-13, effective_on 2026-03-16, action: Final rule..
Summary (24 words): Final rule reaffirming the September 2025 interim rule with minor changes: non-domiciled permits and CDLs only for people with specific verifiable employment-based nonimmigrant status.
Quote (18 words, abstract): "FMCSA amends the Federal regulations for State Driver's Licensing Agencies (SDLAs) issuing commercial driving credentials to non-domiciled individuals."

### Part 383 — amendment 2026-03-23 (1 row)

Rule: 2026-03263 — "Commercial Driver's License Standards; Requirements and Penalties: Applicability to the Exception for Certain Military Personnel" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (18 words): Extends the CDL-standards exception for certain military personnel to dual-status military technicians, who must maintain Reserve Component membership.
Quote (29 words, abstract): "FMCSA amends the Federal Motor Carrier Safety regulations (FMCSR) to allow dual-status military technicians to qualify for the exception for certain military personnel from commercial driver's license (CDL) standards."

### Part 383 — amendment 2026-06-22 (1 row)

Rule: 2026-12449 — "Removal of Self-Reporting Requirement" — pub 2026-06-22, effective_on 2026-07-22, action: Final rule..
Summary (25 words): Ends the requirement for CDL holders to self-report motor vehicle violations to their home state, now unnecessary after the 2024 electronic exchange between state agencies.
Quote (20 words, abstract): "FMCSA amends the regulations requiring commercial driver's license (CDL) holders to self-report motor vehicle violations to their State of domicile."

### Part 383 — amendment 2026-07-22 (1 row)

Rule: 2026-12449 — "Removal of Self-Reporting Requirement" — pub 2026-06-22, effective_on 2026-07-22, action: Final rule..
Summary (25 words): Ends the requirement for CDL holders to self-report motor vehicle violations to their home state, now unnecessary after the 2024 electronic exchange between state agencies.
Quote (20 words, abstract): "FMCSA amends the regulations requiring commercial driver's license (CDL) holders to self-report motor vehicle violations to their State of domicile."

## Part 390 — General (motor carrier safety)

### Part 390 — amendment 2024-11-18 (8 rows)

Rule: no rule found (count=0, candidates=0). No RULE document for 49 CFR part 390 published in
the four months before 2024-11-18 and up to it; the CSV row(s) for this pair carry an empty rule document_number.

### Part 390 — amendment 2026-02-19 (1 row)

Rule: 2026-03266 — "Removal of Obsolete References to “Water Carriers”" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (19 words): Removes obsolete references to 'water carriers' from the motor carrier safety regulations, which do not specifically regulate water carriers.
Quote (16 words, abstract): "FMCSA amends its regulations to remove obsolete references to "water carriers" in the FMCSA regulations (FMCSR)."

### Part 390 — amendment 2026-03-23 (1 row)

Rule: 2026-03266 — "Removal of Obsolete References to “Water Carriers”" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (19 words): Removes obsolete references to 'water carriers' from the motor carrier safety regulations, which do not specifically regulate water carriers.
Quote (16 words, abstract): "FMCSA amends its regulations to remove obsolete references to "water carriers" in the FMCSA regulations (FMCSR)."

### Part 390 — amendment 2026-04-30 (1 row)

Rule: 2026-08438 — "Removal of Obsolete References to “Water Carriers”; Correction" — pub 2026-04-30, effective_on 2026-04-30, action: Correcting amendments..
Summary (19 words): Corrects an error in the amendatory instructions of the February 19, 2026 final rule removing obsolete 'water carrier' references.
Quote (29 words, abstract): "In a final rule published in the Federal Register on February 19, 2026, FMCSA amended its regulations to remove obsolete references to "water carriers" in the FMCSA regulations (FMCSRs)."

### Part 390 — amendment 2026-07-21 (3 rows)

Rule: 2026-08438 — "Removal of Obsolete References to “Water Carriers”; Correction" — pub 2026-04-30, effective_on 2026-04-30, action: Correcting amendments..
Summary (19 words): Corrects an error in the amendatory instructions of the February 19, 2026 final rule removing obsolete 'water carrier' references.
Quote (29 words, abstract): "In a final rule published in the Federal Register on February 19, 2026, FMCSA amended its regulations to remove obsolete references to "water carriers" in the FMCSA regulations (FMCSRs)."

### Part 390 — amendment 2026-10-05 (1 row)

Rule: 2026-20325 — "Clarification to the Applicability of Emergency Exemptions; Response to Petitions for Reconsideration" — pub 2026-10-05, effective_on 2026-10-05, action: Final rule..
Summary (23 words): Extends automatic relief after a regional emergency declaration from 14 to 30 days, answering petitions for reconsideration of the October 2023 final rule.
Quote (20 words, abstract): "This action is in response to several petitions for reconsideration received after publication of a final rule in October 2023."

## Part 392 — Driving of commercial motor vehicles

### Part 392 — amendment 2026-02-19 (1 row)

Rule: 2026-03261 — "Parts and Accessories Necessary for Safe Operation; Liquid-Burning Flares" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (18 words): Removes references to liquid-burning flares from commercial vehicle warning-device requirements, dropping outdated language for devices no longer used.
Quote (32 words, abstract): "FMCSA amends the rules for emergency equipment on commercial motor vehicles (CMVs) to remove the references to liquid-burning flares from the warning device requirements in the Federal Motor Carrier Safety Regulations (FMCSR)."

### Part 392 — amendment 2026-03-23 (1 row)

Rule: 2026-03261 — "Parts and Accessories Necessary for Safe Operation; Liquid-Burning Flares" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (18 words): Removes references to liquid-burning flares from commercial vehicle warning-device requirements, dropping outdated language for devices no longer used.
Quote (32 words, abstract): "FMCSA amends the rules for emergency equipment on commercial motor vehicles (CMVs) to remove the references to liquid-burning flares from the warning device requirements in the Federal Motor Carrier Safety Regulations (FMCSR)."

## Part 393 — Parts and accessories

### Part 393 — amendment 2024-11-18 (20 rows)

Rule: no rule found (count=0, candidates=0). No RULE document for 49 CFR part 393 published in
the four months before 2024-11-18 and up to it; the CSV row(s) for this pair carry an empty rule document_number.

### Part 393 — amendment 2026-02-19 (7 rows)

Rule: 2026-03265 — "Parts and Accessories Necessary for Safe Operation; Fuel Tank Overfill Restriction" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (29 words): Removes the rule that liquid fuel tanks made since 1973 be built so they cannot be filled beyond 95 percent of capacity in normal filling, answering a CVSA petition.
Quote (16 words, abstract): "This final rule responds to a petition for rulemaking from the Commercial Vehicle Safety Alliance (CVSA)."

### Part 393 — amendment 2026-03-23 (7 rows)

Rule: 2026-03265 — "Parts and Accessories Necessary for Safe Operation; Fuel Tank Overfill Restriction" — pub 2026-02-19, effective_on 2026-03-23, action: Final rule..
Summary (29 words): Removes the rule that liquid fuel tanks made since 1973 be built so they cannot be filled beyond 95 percent of capacity in normal filling, answering a CVSA petition.
Quote (16 words, abstract): "This final rule responds to a petition for rulemaking from the Commercial Vehicle Safety Alliance (CVSA)."

### Part 393 — amendment 2026-04-20 (1 row)

Rule: 2026-03262 — "Parts and Accessories Necessary for Safe Operation; Spare Fuses" — pub 2026-02-19, effective_on 2026-04-20, action: Final rule..
Summary (23 words): Removes the requirement for commercial vehicles to carry at least one spare fuse for each type and size of fuse needed for operation.
Quote (15 words, abstract): "This change will remove an unnecessary requirement from the Federal Motor Carrier Safety Regulations (FMCSR)."

### Part 393 — amendment 2026-07-21 (1 row)

Rule: no rule found (count=0, candidates=0). No RULE document for 49 CFR part 393 published in
the four months before 2026-07-21 and up to it; the CSV row(s) for this pair carry an empty rule document_number.

## Changes — PULL 2 vs PULL 1

No change. Both CSVs have 69 data rows (69 = 69 + 0 - 0): new 0, gone 0, changed 0. Files byte-identical, sha256
2798e67540d0a4ed9e9a81c693baa7abcafcfe72bd3d22c805d863ae6cb70166 for both. Key: part, identifier, amendment date.
Changes columns (all after amendment date): issue date, substantive, removed, rule document_number.

## Changes — PULL 3 vs PULL 2

No change. Both CSVs have 69 data rows (69 = 69 + 0 - 0): new 0, gone 0, changed 0. Files byte-identical, sha256
2798e67540d0a4ed9e9a81c693baa7abcafcfe72bd3d22c805d863ae6cb70166 for both. Key: part, identifier, amendment date.
Changes columns (all after amendment date): issue date, substantive, removed, rule document_number.

## PROOF

One line per request: full request, UTC time, HTTP status. Each pull's source time is its first response's Date header,
copied exactly below. Every versioner meta object is quoted word for word. After each Federal Register request: its count,
candidates and match — the raw record line (document_number, effective_on) behind every match. All requests HTTP 200,
0 failures. Raw responses are saved locally under pulls/.

### PULL 1

Part 383: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=383 | 2026-11-25T03:30:52.027494Z | HTTP 200 | Date: Wed, 25 Nov 2026 03:30:52 GMT
Meta: {"title":"49","part":"383","result_count":"141","latest_amendment_date":"2026-07-22","latest_issue_date":"2026-07-22"}
Entries: 141, 16 amended >= 2024-01-01

Part 390: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=390 | 2026-11-25T03:30:53.024298Z | HTTP 200 | Date: Wed, 25 Nov 2026 03:30:53 GMT
Meta: {"title":"49","part":"390","result_count":"223","latest_amendment_date":"2026-10-05","latest_issue_date":"2026-10-05"}
Entries: 223, 15 amended >= 2024-01-01

Part 392: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=392 | 2026-11-25T03:30:54.116875Z | HTTP 200 | Date: Wed, 25 Nov 2026 03:30:55 GMT
Meta: {"title":"49","part":"392","result_count":"55","latest_amendment_date":"2026-03-23","latest_issue_date":"2026-03-23"}
Entries: 55, 2 amended >= 2024-01-01

Part 393: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=393 | 2026-11-25T03:30:55.348735Z | HTTP 200 | Date: Wed, 25 Nov 2026 03:30:56 GMT
Meta: {"title":"49","part":"393","result_count":"187","latest_amendment_date":"2026-07-21","latest_issue_date":"2026-07-21"}
Entries: 187, 38 amended >= 2024-01-01

Source time of PULL 1: Date: Wed, 25 Nov 2026 03:30:52 GMT (Date header of its first response, copied exactly)

Federal Register API (23 part+amendment-date pairs):

https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:30:56.720202Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-05-29&conditions%5Bpublication_date%5D%5Blte%5D=2025-09-29&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:30:57.931185Z | HTTP 200
  count=1 candidates=1 document_number=2025-18869 effective_on=2025-09-29
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-09-09&conditions%5Bpublication_date%5D%5Blte%5D=2026-01-09&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:30:58.779776Z | HTTP 200
  count=2 candidates=2 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-13&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-13&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:30:59.708061Z | HTTP 200
  count=2 candidates=2 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:00.642114Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-10&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-10&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:01.583487Z | HTTP 200
  count=3 candidates=3 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-16&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-16&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:02.557486Z | HTTP 200
  count=3 candidates=3 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:03.713630Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-02-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-06-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:04.615762Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:05.545611Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:06.507783Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:07.459352Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:08.542719Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-30&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-30&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:09.611015Z | HTTP 200
  count=2 candidates=2 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:10.762997Z | HTTP 200
  count=1 candidates=1 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-06-05&conditions%5Bpublication_date%5D%5Blte%5D=2026-10-05&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:11.891805Z | HTTP 200
  count=1 candidates=1 document_number=2026-20325 effective_on=2026-10-05
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:13.360230Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:14.428395Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:15.466101Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:16.899918Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:17.955461Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-20&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-20&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:18.792869Z | HTTP 200
  count=8 candidates=8 document_number=2026-03262 effective_on=2026-04-20
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-25T03:31:19.899141Z | HTTP 200
  count=0 candidates=0 no rule found

### PULL 2

Part 383: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=383 | 2026-11-26T03:36:04.677559Z | HTTP 200 | Date: Thu, 26 Nov 2026 03:36:04 GMT
Meta: {"title":"49","part":"383","result_count":"141","latest_amendment_date":"2026-07-22","latest_issue_date":"2026-07-22"}
Entries: 141, 16 amended >= 2024-01-01

Part 390: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=390 | 2026-11-26T03:36:05.617464Z | HTTP 200 | Date: Thu, 26 Nov 2026 03:36:05 GMT
Meta: {"title":"49","part":"390","result_count":"223","latest_amendment_date":"2026-10-05","latest_issue_date":"2026-10-05"}
Entries: 223, 15 amended >= 2024-01-01

Part 392: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=392 | 2026-11-26T03:36:06.560389Z | HTTP 200 | Date: Thu, 26 Nov 2026 03:36:06 GMT
Meta: {"title":"49","part":"392","result_count":"55","latest_amendment_date":"2026-03-23","latest_issue_date":"2026-03-23"}
Entries: 55, 2 amended >= 2024-01-01

Part 393: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=393 | 2026-11-26T03:36:07.487819Z | HTTP 200 | Date: Thu, 26 Nov 2026 03:36:07 GMT
Meta: {"title":"49","part":"393","result_count":"187","latest_amendment_date":"2026-07-21","latest_issue_date":"2026-07-21"}
Entries: 187, 38 amended >= 2024-01-01

Source time of PULL 2: Date: Thu, 26 Nov 2026 03:36:04 GMT (Date header of its first response, copied exactly)

Federal Register API (23 part+amendment-date pairs):

https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:08.751156Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-05-29&conditions%5Bpublication_date%5D%5Blte%5D=2025-09-29&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:09.644484Z | HTTP 200
  count=1 candidates=1 document_number=2025-18869 effective_on=2025-09-29
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-09-09&conditions%5Bpublication_date%5D%5Blte%5D=2026-01-09&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:10.661997Z | HTTP 200
  count=2 candidates=2 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-13&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-13&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:11.568330Z | HTTP 200
  count=2 candidates=2 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:12.491683Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-10&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-10&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:13.507030Z | HTTP 200
  count=3 candidates=3 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-16&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-16&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:14.412522Z | HTTP 200
  count=3 candidates=3 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:15.336232Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-02-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-06-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:16.281256Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:17.254016Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:18.156112Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:19.074841Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:20.015386Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-30&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-30&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:20.986144Z | HTTP 200
  count=2 candidates=2 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:22.102038Z | HTTP 200
  count=1 candidates=1 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-06-05&conditions%5Bpublication_date%5D%5Blte%5D=2026-10-05&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:23.097102Z | HTTP 200
  count=1 candidates=1 document_number=2026-20325 effective_on=2026-10-05
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:23.963865Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:24.932968Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:25.950002Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:26.988228Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:27.921305Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-20&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-20&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:28.830719Z | HTTP 200
  count=8 candidates=8 document_number=2026-03262 effective_on=2026-04-20
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-26T03:36:29.758882Z | HTTP 200
  count=0 candidates=0 no rule found

### PULL 3

Part 383: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=383 | 2026-11-27T03:38:52.134110Z | HTTP 200 | Date: Fri, 27 Nov 2026 03:38:52 GMT
Meta: {"title":"49","part":"383","result_count":"141","latest_amendment_date":"2026-07-22","latest_issue_date":"2026-07-22"}
Entries: 141, 16 amended >= 2024-01-01

Part 390: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=390 | 2026-11-27T03:38:53.400328Z | HTTP 200 | Date: Fri, 27 Nov 2026 03:38:53 GMT
Meta: {"title":"49","part":"390","result_count":"223","latest_amendment_date":"2026-10-05","latest_issue_date":"2026-10-05"}
Entries: 223, 15 amended >= 2024-01-01

Part 392: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=392 | 2026-11-27T03:38:54.630244Z | HTTP 200 | Date: Fri, 27 Nov 2026 03:38:54 GMT
Meta: {"title":"49","part":"392","result_count":"55","latest_amendment_date":"2026-03-23","latest_issue_date":"2026-03-23"}
Entries: 55, 2 amended >= 2024-01-01

Part 393: https://www.ecfr.gov/api/versioner/v1/versions/title-49.json?part=393 | 2026-11-27T03:38:55.615200Z | HTTP 200 | Date: Fri, 27 Nov 2026 03:38:55 GMT
Meta: {"title":"49","part":"393","result_count":"187","latest_amendment_date":"2026-07-21","latest_issue_date":"2026-07-21"}
Entries: 187, 38 amended >= 2024-01-01

Source time of PULL 3: Date: Fri, 27 Nov 2026 03:38:52 GMT (Date header of its first response, copied exactly)

Federal Register API (23 part+amendment-date pairs):

https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:38:56.779865Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-05-29&conditions%5Bpublication_date%5D%5Blte%5D=2025-09-29&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:38:58.160163Z | HTTP 200
  count=1 candidates=1 document_number=2025-18869 effective_on=2025-09-29
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-09-09&conditions%5Bpublication_date%5D%5Blte%5D=2026-01-09&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:38:59.370185Z | HTTP 200
  count=2 candidates=2 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-13&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-13&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:00.567480Z | HTTP 200
  count=2 candidates=2 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:01.798640Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-10&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-10&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:02.928098Z | HTTP 200
  count=3 candidates=3 document_number=2026-00269 effective_on=2026-03-10
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-16&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-16&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:04.096754Z | HTTP 200
  count=3 candidates=3 document_number=2026-02965 effective_on=2026-03-16
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:05.418877Z | HTTP 200
  count=3 candidates=3 document_number=2026-03263 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-02-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-06-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:06.645358Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=383&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-22&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-22&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:07.719765Z | HTTP 200
  count=1 candidates=1 document_number=2026-12449 effective_on=2026-07-22
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:08.909954Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:10.089609Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:11.153427Z | HTTP 200
  count=1 candidates=1 document_number=2026-03266 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-30&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-30&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:12.207977Z | HTTP 200
  count=2 candidates=2 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:13.318298Z | HTTP 200
  count=1 candidates=1 document_number=2026-08438 effective_on=2026-04-30
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=390&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-06-05&conditions%5Bpublication_date%5D%5Blte%5D=2026-10-05&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:14.543915Z | HTTP 200
  count=1 candidates=1 document_number=2026-20325 effective_on=2026-10-05
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:15.987162Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=392&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:17.271539Z | HTTP 200
  count=1 candidates=1 document_number=2026-03261 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2024-07-18&conditions%5Bpublication_date%5D%5Blte%5D=2024-11-18&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:18.447044Z | HTTP 200
  count=0 candidates=0 no rule found
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-10-19&conditions%5Bpublication_date%5D%5Blte%5D=2026-02-19&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:19.758417Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-11-23&conditions%5Bpublication_date%5D%5Blte%5D=2026-03-23&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:20.924740Z | HTTP 200
  count=8 candidates=8 document_number=2026-03265 effective_on=2026-03-23
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2025-12-20&conditions%5Bpublication_date%5D%5Blte%5D=2026-04-20&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:22.172708Z | HTTP 200
  count=8 candidates=8 document_number=2026-03262 effective_on=2026-04-20
https://www.federalregister.gov/api/v1/documents.json?conditions%5Bcfr%5D%5Btitle%5D=49&conditions%5Bcfr%5D%5Bpart%5D=393&conditions%5Btype%5D%5B%5D=RULE&conditions%5Bpublication_date%5D%5Bgte%5D=2026-03-21&conditions%5Bpublication_date%5D%5Blte%5D=2026-07-21&fields%5B%5D=document_number&fields%5B%5D=title&fields%5B%5D=publication_date&fields%5B%5D=effective_on&fields%5B%5D=action&fields%5B%5D=abstract&per_page=1000 | 2026-11-27T03:39:23.320974Z | HTTP 200
  count=0 candidates=0 no rule found
