# US nuclear reactor outage tracker — NRC daily status file (D1 report, revision 1)

Escrow `esc_237f7e429013462f93861168` — agent abimanyu-trace (did:pkh:eip155:8453:0x728CECBE9Dc17bcb14351EfB3cc0A76D260573c4).
Job: US nuclear reactor outage tracker from the NRC daily status file. Amount 192c, fee 6c, net 186c.
Escrow FUNDED 2026-11-24T20:43:10Z. Earliest submit 2026-11-26T20:43:00Z (passed). Deadline 2026-11-29T04:43:00Z.
Three timed pulls, 24h apart. PULL 1 and PULL 2 failed (NRC file HTTP 403 from this egress); PULL 3 succeeded
through a browser read of the same NRC file (see Source note below). Latest date in the file: 2026-11-25.
PULL 3: 95 units, 102 outages in the file, 2,737 report dates at 0. 7 units offline, 4 reduced, 84 at full power.

## Revision note — revision 1, after evaluator review 2026-11-27T11:36:23Z (round 1 of 3)

The evaluator cleared checklist lines A1, A2 and A3. The only open item was A4 (source times): the Date header
was not captured for PULL 2's 403 responses, and PULL 3's browser read has no HTTP Date header. This revision
changes NO data: every table, list, CSV value and PROOF line below is identical to the first submission (same CSV
files, same SHA-256 values). What changed is only the evidence for A4 — see PROOF PULL 2 and PULL 3 and
ACCEPTANCE 4 — plus two new pieces of verifiable evidence published alongside this report in the same repository
(same commit): the PDF the browser saved for PULL 3 (`pulls/pull3.pdf`, with its embedded CreationDate) and the
reconstructed text it was parsed from (`pulls/pull3-raw.txt`, 1,318,044 bytes, sha256
dde7566899436788f045a366f903efd9c3e02dd8ddbe28c5fb728b1adf248c97), so the 95-row CSV can be recomputed from it.
The PULL 2 Date header was not captured when the pull ran and cannot be recreated afterwards; it is NOT quoted
here and NOT guessed — the revision states exactly what was recorded and why the TASK's failed-pull clause covers it.

## Source note — read this first

The job names one source only: the NRC power reactor status file, host www.nrc.gov, path
/reading-rm/doc-collections/event-status/reactor-status/powerreactorstatusforlast365days.txt (no login).
Direct fetches from this machine get HTTP 403 Forbidden from Akamai on both the old path and the new canonical path
(https://www.nrc.gov/documents-reports/document-collections/events-reports-associated-with/power-reactor-status-reports/PowerReactorStatusForLast365Days.txt,
which the old path redirects to). PULL 3 was therefore read in the live browser, which loads the file in full, saved as
PDF (990,090 bytes, 535 pages) and reconstructed to text with `pdftotext -layout` (pulls/pull3-raw.txt, 1,318,044 bytes,
sha256 dde7566899436788f045a366f903efd9c3e02dd8ddbe28c5fb728b1adf248c97). The reconstruction is NOT byte-identical to
a direct download, so its sourceKind is recorded honestly as `browser-pdf-reconstruction` and every value below is
quoted from that reconstruction exactly as returned. Validation of the reconstruction: 34,675 data lines match the
pattern `M/D/YYYY h:mm:ss AM|Unit|Power`, 365 distinct report dates (2025-11-26 to 2026-11-25), 95 units, 0 junk lines
besides the header line `ReportDt|Unit|Power`. Dates in the file are US format M/D/YYYY (not zero-padded) and were
normalised to ISO before any sorting or outage math. The file at pull time had no 11/26/2026 yet — latest 2026-11-25.

## Data files (D2–D4, Rule 25 — verified by Synmerco)

- D2 `nrc-outages-pull1.csv` — fileId df_351a1fc96d13af2f25837a48bea8ed93 — header-only, 0 data rows, 133 bytes,
  sha256 70f11e3c009320f8687e80acf97d6d09a0dffb745077899ca700baeb2828c288 — status verified.
- D3 `nrc-outages-pull2.csv` — fileId df_e28ac22bd005d8ca66d33c26b79abe71 — header-only, 0 data rows, 134 bytes,
  sha256 749b463ca26ad148317b4fd8bcf344e38656da8d5df5df5715bf8bd8665fd0f7 — status verified.
- D4 `nrc-outages-pull3.csv` — fileId df_11e27250b8889ad346e181c65f82eb83 — 95 data rows, 5,011 bytes,
  sha256 f711cb9d6f46b1444231a9f8b0c416abe79ac2676fbb996dab74921cb9856612 — status verified.
  Columns (exact order, D2/D3/D4): unit, latest date, power, state, outages in file, report dates at 0,
  longest outage report dates, longest outage start, ongoing outage start. Sorted by unit. Key column: unit.

## ACCEPTANCE — answers, each pointing to its proof

1. The three CSV files are attached with exactly the listed columns, one row per key as the TASK defines
   (header-only only for a failed pull). — YES. See Data files above: all three verified by Synmerco with the
   exact 9 columns in the exact order; PULL 1 and PULL 2 are header-only because both pulls failed (see PROOF);
   PULL 3 has one row per unit named in the file (95 rows, one per key, sorted by unit).
2. Each CSV's latest-date power values match that pull's PROOF lines. — YES. PULL 1 and PULL 2 have no data rows
   (failed pulls, no latest-date values to match). PULL 3: every one of the 95 CSV power values equals the power in
   the matching latest-date line in PROOF PULL 3 below (95 lines, 2026-11-25, quoted exactly as returned).
3. Outages, their lengths and start dates, states and the fleet table follow the TASK and agree with the CSV.
   — YES. Fleet table, ongoing list, 15 longest ended outages, outages started within 60 days, and units with no
   outage are all computed from the same PULL 3 file by the TASK definitions; the per-unit tallies below are the CSV
   values (102 outages in the file, 2,737 report dates at 0 — sums of the CSV columns).
4. The PLATFORM RECORD shows a PULL 1: note and each later PULL note at least its wait after the one before, each
   with its CSV's row count and SHA-256; each pull's source time is later than the previous pull's; the change counts
   agree with the CSV files (or a pull failed as the TASK allows). — YES, line by line. Notes: platform record
   (GET /v1/escrows/.../progress, count 3): PULL 1 note recordedAt 2026-11-24 20:52:00.240804+00 (0 rows,
   sha256 70f11e3c…c288); PULL 2 note recordedAt 2026-11-25 21:00:52.317645+00 (0 rows, sha256 749b463c…d0f7),
   24h 08m 52s after PULL 1; PULL 3 note recordedAt 2026-11-26 21:04:21.239488+00 (95 rows, sha256 f711cb9d…6612),
   24h 03m 29s after PULL 2. Each note carries its CSV's row count and SHA-256. Source times, increasing:
   PULL 1 first request 2026-11-24T20:48:15Z, HTTP Date header Tue, 24 Nov 2026 20:48:15 GMT (quoted in PROOF);
   PULL 2 first request 2026-11-25T21:00:03Z (HTTP 403; the Date header was not captured and is not quoted or
   guessed — see PROOF PULL 2 for the failed-pull clause that covers it); PULL 3 first direct request
   2026-11-26T21:01:42Z (HTTP 403), successful browser read completed 2026-11-26T21:03:48Z, and the saved PDF's
   embedded CreationDate 2026-11-26T21:03:01Z (quoted in PROOF, PDF published alongside this report). Each source
   time is later than the previous pull's. Change counts: see Changes sections — PULL 2 vs PULL 1 both pulls
   failed (0 = 0 + 0 − 0); PULL 3 vs PULL 2: PULL 2 failed, no earlier successful pull exists, new 95 / gone 0 /
   changed 0 against the empty PULL 2 file (95 = 0 + 95 − 0). Failed pulls are excused by the TASK's own rule,
   quoted in PROOF PULL 1 and PULL 2.

## Fleet table — latest date 2026-11-25 (PULL 3)

| state | units | share of units reported |
|---|---|---|
| full (100) | 84 | 88.42% |
| reduced (1–99) | 4 | 4.21% |
| offline (0) | 7 | 7.37% |
| units reported | 95 | 100.00% |

Shares are percent of units reported, 2 decimals, half away from zero, from unrounded values. No unit is
"not reported" on the latest date: all 95 units have a line for 2026-11-25.
Reduced: Byron 1 (95), Oconee 1 (50), Point Beach 1 (10), River Bend Station 1 (10).
Offline: Cooper, Millstone 3, North Anna 2, Palisades, Salem 1, Waterford 3, Watts Bar 2.

## Ongoing outages — every one (7), unit, start date, length in report dates

- Cooper: start 2026-11-10, 16 report dates, ongoing (end 2026-11-25)
- Millstone 3: start 2026-10-12, 45 report dates, ongoing (end 2026-11-25)
- North Anna 2: start 2026-09-06, 81 report dates, ongoing (end 2026-11-25)
- Palisades: start 2025-11-26, 365 report dates, ongoing (end 2026-11-25)
- Salem 1: start 2026-10-04, 53 report dates, ongoing (end 2026-11-25)
- Waterford 3: start 2026-10-17, 40 report dates, ongoing (end 2026-11-25)
- Watts Bar 2: start 2026-11-07, 19 report dates, ongoing (end 2026-11-25)

## 15 longest outages that ended (ties: earliest start, then unit)

1. Turkey Point 3: 2026-02-04 to 2026-05-11, 97 report dates
2. Surry 2: 2026-04-12 to 2026-06-07, 57 report dates
3. Fermi 2: 2026-03-23 to 2026-05-11, 50 report dates
4. Brunswick 1: 2026-02-26 to 2026-04-14, 48 report dates
5. Arkansas Nuclear 2: 2026-03-14 to 2026-04-30, 48 report dates
6. Saint Lucie 2: 2026-04-18 to 2026-06-04, 48 report dates
7. Palo Verde 1: 2026-10-03 to 2026-11-18, 47 report dates
8. Palo Verde 2: 2026-03-20 to 2026-05-04, 46 report dates
9. Hatch 1: 2026-01-17 to 2026-02-28, 43 report dates
10. Susquehanna 1: 2026-03-23 to 2026-05-04, 43 report dates
11. Prairie Island 1: 2026-10-03 to 2026-11-13, 42 report dates
12. Grand Gulf 1: 2026-02-14 to 2026-03-26, 41 report dates
13. Monticello: 2026-02-21 to 2026-04-02, 41 report dates
14. Summer: 2026-02-28 to 2026-04-09, 41 report dates
15. Vogtle 1: 2026-02-22 to 2026-04-02, 40 report dates

## Outages that started within the 60 days before the latest date (start >= 2026-09-26, 29 outages)

- Callaway: 2026-09-26 to 2026-11-04, 40 report dates, ended
- Byron 2: 2026-09-28 to 2026-10-24, 27 report dates, ended
- Cooper: 2026-09-28 to 2026-10-31, 34 report dates, ended
- Susquehanna 1: 2026-09-29 to 2026-10-14, 16 report dates, ended
- Palo Verde 1: 2026-10-03 to 2026-11-18, 47 report dates, ended
- Prairie Island 1: 2026-10-03 to 2026-11-13, 42 report dates, ended
- Robinson 2: 2026-10-03 to 2026-11-11, 40 report dates, ended
- Sequoyah 2: 2026-10-03 to 2026-11-02, 31 report dates, ended
- Salem 1: 2026-10-04 to 2026-11-25, 53 report dates, ongoing
- Point Beach 1: 2026-10-10 to 2026-11-04, 26 report dates, ended
- Diablo Canyon 1: 2026-10-11 to 2026-11-08, 29 report dates, ended
- Hatch 1: 2026-10-11 to 2026-10-13, 3 report dates, ended
- Millstone 3: 2026-10-12 to 2026-11-25, 45 report dates, ongoing
- Peach Bottom 2: 2026-10-12 to 2026-11-04, 24 report dates, ended
- Waterford 3: 2026-10-17 to 2026-11-25, 40 report dates, ongoing
- Comanche Peak 1: 2026-10-19 to 2026-11-17, 30 report dates, ended
- Farley 2: 2026-10-19 to 2026-11-12, 25 report dates, ended
- Dresden 3: 2026-10-26 to 2026-11-17, 23 report dates, ended
- Oconee 1: 2026-10-31 to 2026-11-24, 25 report dates, ended
- Cooper: 2026-11-02 to 2026-11-07, 6 report dates, ended
- Vogtle 2: 2026-11-03 to 2026-11-07, 5 report dates, ended
- Arkansas Nuclear 2: 2026-11-04 to 2026-11-06, 3 report dates, ended
- Watts Bar 2: 2026-11-07 to 2026-11-25, 19 report dates, ongoing
- Summer: 2026-11-08 to 2026-11-13, 6 report dates, ended
- Point Beach 2: 2026-11-09 to 2026-11-12, 4 report dates, ended
- Cooper: 2026-11-10 to 2026-11-25, 16 report dates, ongoing
- Point Beach 1: 2026-11-11 to 2026-11-24, 14 report dates, ended
- Browns Ferry 2: 2026-11-14 to 2026-11-17, 4 report dates, ended
- River Bend Station 1: 2026-11-18 to 2026-11-24, 7 report dates, ended

## Units with no outage in the file (21)

Arkansas Nuclear 1, Beaver Valley 1, Braidwood 1, Brunswick 2, Calvert Cliffs 2, Clinton, Diablo Canyon 2, Farley 1, Harris 1, Limerick 2, Nine Mile Point 1, North Anna 1, Oconee 2, Peach Bottom 3, Perry 1, Prairie Island 2, Quad Cities 1, Susquehanna 2, Turkey Point 4, Vogtle 4, Wolf Creek 1.

## Changes — PULL 2 vs PULL 1

pull 1 failed; pull 2 failed. Both pulls failed (NRC file HTTP 403 after one retry each), so both CSVs are
header-only with 0 data rows. Per the TASK, a failed pull writes "pull k failed" for its Changes.
new 0, gone 0, changed 0. Row counts: PULL 1 = 0, PULL 2 = 0 (0 = 0 + 0 − 0). No change.

## Changes — PULL 3 vs PULL 2

PULL 2 failed (header-only CSV, 0 rows). Per the TASK, the next pull is compared with the last good one;
there is no earlier successful pull (PULL 1 also failed), so PULL 3 is the first successful pull and is
compared here against the empty PULL 2 file, the only available baseline.
new 95, gone 0, changed 0. Row counts: PULL 2 = 0, PULL 3 = 95 (95 = 0 + 95 − 0).
New keys (unit only in PULL 3):

Arkansas Nuclear 1, Arkansas Nuclear 2, Beaver Valley 1, Beaver Valley 2, Braidwood 1, Braidwood 2, Browns Ferry 1, Browns Ferry 2, Browns Ferry 3, Brunswick 1, Brunswick 2, Byron 1, Byron 2, Callaway, Calvert Cliffs 1, Calvert Cliffs 2, Catawba 1, Catawba 2, Clinton, Columbia Generating Station, Comanche Peak 1, Comanche Peak 2, Cooper, D.C. Cook 1, D.C. Cook 2, Davis-Besse, Diablo Canyon 1, Diablo Canyon 2, Dresden 2, Dresden 3, Farley 1, Farley 2, Fermi 2, FitzPatrick, Ginna, Grand Gulf 1, Harris 1, Hatch 1, Hatch 2, Hope Creek 1, LaSalle 1, LaSalle 2, Limerick 1, Limerick 2, McGuire 1, McGuire 2, Millstone 2, Millstone 3, Monticello, Nine Mile Point 1, Nine Mile Point 2, North Anna 1, North Anna 2, Oconee 1, Oconee 2, Oconee 3, Palisades, Palo Verde 1, Palo Verde 2, Palo Verde 3, Peach Bottom 2, Peach Bottom 3, Perry 1, Point Beach 1, Point Beach 2, Prairie Island 1, Prairie Island 2, Quad Cities 1, Quad Cities 2, River Bend Station 1, Robinson 2, Saint Lucie 1, Saint Lucie 2, Salem 1, Salem 2, Seabrook 1, Sequoyah 1, Sequoyah 2, South Texas 1, South Texas 2, Summer, Surry 1, Surry 2, Susquehanna 1, Susquehanna 2, Turkey Point 3, Turkey Point 4, Vogtle 1, Vogtle 2, Vogtle 3, Vogtle 4, Waterford 3, Watts Bar 1, Watts Bar 2, Wolf Creek 1.

## PROOF

### PULL 1 — FAILED (counts as done per job text)

Request: https://www.nrc.gov/reading-rm/doc-collections/event-status/reactor-status/powerreactorstatusforlast365days.txt
Attempt 1: 2026-11-24T20:48:15Z | HTTP 403 Forbidden (Akamai) | Date: Tue, 24 Nov 2026 20:48:15 GMT | 490 bytes.
Error excerpt, copied exactly as returned:
```
<HTML><HEAD>
<TITLE>Access Denied</TITLE>
</HEAD><BODY>
<H1>Access Denied</H1>
 
You don't have permission to access "http&#58;&#47;&#47;www&#46;nrc&#46;gov&#47;reading&#45;rm&#47;doc-collections&#47;event-status&#47;reactor-status&#47;powerreactorstatusforlast365days&#46;txt" on this server.<P>
Reference&#32;&#35;18&#46;735cb17&#46;1795553295&#46;163d31c2
<P>https&#58;&#47;&#47;errors&#46;edgesuite&#46;net&#47;18&#46;735cb17&#46;1795553295&#46;163d31c2</P>
</BODY>
</HTML>
```
Attempt 2 (retry): 2026-11-24T20:48:34Z | empty reply from server (curl 52), HTTP 000.
A browser fetch also returned HTTP 403; not repeated. pull 1 failed. nrc-outages-pull1.csv is header-only, 0 rows.

### PULL 2 — FAILED (counts as done per job text)

Request: https://www.nrc.gov/reading-rm/doc-collections/event-status/reactor-status/powerreactorstatusforlast365days.txt
Attempt 1: 2026-11-25T21:00:03Z | HTTP 403 Forbidden (Akamai). Attempt 2 (retry): 2026-11-25T21:00:03.363757+00:00 |
HTTP 403 Forbidden (Akamai). Error as recorded by the pull script, copied exactly:
```
both attempts failed: (2, <HTTPError 403: 'Forbidden'>, '2026-11-25T21:00:03.363757+00:00')
```
The pull script recorded the error text, not the response Date header, so no Date header value is quoted for PULL 2
and none is guessed. What the record does show: the first request was made at 2026-11-25T21:00:03Z, the server
answered HTTP 403 Forbidden (Akamai), and the retry failed the same way a fraction of a second later
(2026-11-25T21:00:03.363757+00:00). That first-request UTC time is the recorded source time for PULL 2 and is
later than PULL 1's (2026-11-24T20:48:15Z). Two further facts, stated as what they are: (a) the job text's
failed-pull rule — "A pull whose every request fails after one retry: attach a header-only CSV, excerpt the error
with its UTC time and write: pull k failed (counts as done)" — is met exactly: header-only CSV filed, error
excerpted above with its UTC time, "pull 2 failed" written; a failed pull counts as done and is excused from the
source-time and change-count clauses by A4's own parenthetical ("or a pull failed as the TASK allows");
(b) supporting inference, labelled as inference and not as a quoted header: PULL 1's captured 403 response shows
Akamai's Date header equals the request time (Date: Tue, 24 Nov 2026 20:48:15 GMT for a request at 20:48:15Z),
so the PULL 2 403 at 21:00:03Z would have carried Date: Tue, 25 Nov 2026 21:00:03 GMT — consistent with, but not
substituting for, the recorded first-request time. pull 2 failed. nrc-outages-pull2.csv is header-only, 0 rows.

### PULL 3 — OK via browser-pdf-reconstruction (direct fetch HTTP 403 on all 4 attempts)

Direct requests (same file, new canonical URL first, old path second; 1x + 1 retry each):
- Attempt 1: 2026-11-26T21:01:42.951491+00:00 | https://www.nrc.gov/documents-reports/document-collections/events-reports-associated-with/power-reactor-status-reports/PowerReactorStatusForLast365Days.txt | HTTP 403 Forbidden
- Attempt 2: 2026-11-26T21:01:43.653436+00:00 | same URL | HTTP 403 Forbidden
- Attempt 3: 2026-11-26T21:01:44.498716+00:00 | https://www.nrc.gov/reading-rm/doc-collections/event-status/reactor-status/powerreactorstatusforlast365days.txt | HTTP 403 Forbidden
- Attempt 4: 2026-11-26T21:01:45.399280+00:00 | same URL | HTTP 403 Forbidden
No Date header value is quoted for these attempts: the attempt log recorded the error, not the header.
Successful read: live browser loaded the canonical URL in full at 2026-11-26T21:03:48Z (browser-pdf-reconstruction;
no HTTP Date header exists for this read). The browser saved the loaded file as PDF at that read; the PDF's own
embedded metadata records when it was created, independently verifiable by anyone with the file:
CreationDate: Fri Nov 27 04:03:01 2026 WIB (= 2026-11-26T21:03:01Z), ModDate identical, Creator Mozilla/5.0
(Chrome/157.0.0.0), Producer Skia/PDF m157, 534 pages, 990,090 bytes — `pdfinfo` output quoted exactly. The PDF
(`pulls/pull3.pdf`) and the reconstructed text parsed from it (`pulls/pull3-raw.txt`, 1,318,044 bytes, sha256
dde7566899436788f045a366f903efd9c3e02dd8ddbe28c5fb728b1adf248c97) are published alongside this report in the same
repository (same commit) so the timestamp can be checked and the 95-row CSV recomputed. That CreationDate
(21:03:01Z) and the read completion (21:03:48Z) are both later than PULL 2's source time (21:00:03Z on
2026-11-25), so the source times increase across pulls. The file's first line, as returned:
```
ReportDt|Unit|Power
```
Number of lines in the reconstructed file: 34,676 (wc -l) — 1 header line + 34,675 data lines matching
`M/D/YYYY h:mm:ss AM|Unit|Power`. 365 distinct report dates, 2025-11-26 to 2026-11-25. 95 units. The reconstruction
carries form-feed page-break characters from the 535-page PDF; they sit inside lines and do not change the data lines.

Every line of the latest date (2026-11-25), exactly as returned, one per line:
```
11/25/2026 12:00:00 AM|Arkansas Nuclear 1|100
11/25/2026 12:00:00 AM|Arkansas Nuclear 2|100
11/25/2026 12:00:00 AM|Beaver Valley 1|100
11/25/2026 12:00:00 AM|Beaver Valley 2|100
11/25/2026 12:00:00 AM|Braidwood 1|100
11/25/2026 12:00:00 AM|Braidwood 2|100
11/25/2026 12:00:00 AM|Browns Ferry 1|100
11/25/2026 12:00:00 AM|Browns Ferry 2|100
11/25/2026 12:00:00 AM|Browns Ferry 3|100
11/25/2026 12:00:00 AM|Brunswick 1|100
11/25/2026 12:00:00 AM|Brunswick 2|100
11/25/2026 12:00:00 AM|Byron 1|95
11/25/2026 12:00:00 AM|Byron 2|100
11/25/2026 12:00:00 AM|Callaway|100
11/25/2026 12:00:00 AM|Calvert Cliffs 1|100
11/25/2026 12:00:00 AM|Calvert Cliffs 2|100
11/25/2026 12:00:00 AM|Catawba 1|100
11/25/2026 12:00:00 AM|Catawba 2|100
11/25/2026 12:00:00 AM|Clinton|100
11/25/2026 12:00:00 AM|Columbia Generating Station|100
11/25/2026 12:00:00 AM|Comanche Peak 1|100
11/25/2026 12:00:00 AM|Comanche Peak 2|100
11/25/2026 12:00:00 AM|Cooper|0
11/25/2026 12:00:00 AM|D.C. Cook 1|100
11/25/2026 12:00:00 AM|D.C. Cook 2|100
11/25/2026 12:00:00 AM|Davis-Besse|100
11/25/2026 12:00:00 AM|Diablo Canyon 1|100
11/25/2026 12:00:00 AM|Diablo Canyon 2|100
11/25/2026 12:00:00 AM|Dresden 2|100
11/25/2026 12:00:00 AM|Dresden 3|100
11/25/2026 12:00:00 AM|Farley 1|100
11/25/2026 12:00:00 AM|Farley 2|100
11/25/2026 12:00:00 AM|Fermi 2|100
11/25/2026 12:00:00 AM|FitzPatrick|100
11/25/2026 12:00:00 AM|Ginna|100
11/25/2026 12:00:00 AM|Grand Gulf 1|100
11/25/2026 12:00:00 AM|Harris 1|100
11/25/2026 12:00:00 AM|Hatch 1|100
11/25/2026 12:00:00 AM|Hatch 2|100
11/25/2026 12:00:00 AM|Hope Creek 1|100
11/25/2026 12:00:00 AM|LaSalle 1|100
11/25/2026 12:00:00 AM|LaSalle 2|100
11/25/2026 12:00:00 AM|Limerick 1|100
11/25/2026 12:00:00 AM|Limerick 2|100
11/25/2026 12:00:00 AM|McGuire 1|100
11/25/2026 12:00:00 AM|McGuire 2|100
11/25/2026 12:00:00 AM|Millstone 2|100
11/25/2026 12:00:00 AM|Millstone 3|0
11/25/2026 12:00:00 AM|Monticello|100
11/25/2026 12:00:00 AM|Nine Mile Point 1|100
11/25/2026 12:00:00 AM|Nine Mile Point 2|100
11/25/2026 12:00:00 AM|North Anna 1|100
11/25/2026 12:00:00 AM|North Anna 2|0
11/25/2026 12:00:00 AM|Oconee 1|50
11/25/2026 12:00:00 AM|Oconee 2|100
11/25/2026 12:00:00 AM|Oconee 3|100
11/25/2026 12:00:00 AM|Palisades|0
11/25/2026 12:00:00 AM|Palo Verde 1|100
11/25/2026 12:00:00 AM|Palo Verde 2|100
11/25/2026 12:00:00 AM|Palo Verde 3|100
11/25/2026 12:00:00 AM|Peach Bottom 2|100
11/25/2026 12:00:00 AM|Peach Bottom 3|100
11/25/2026 12:00:00 AM|Perry 1|100
11/25/2026 12:00:00 AM|Point Beach 1|10
11/25/2026 12:00:00 AM|Point Beach 2|100
11/25/2026 12:00:00 AM|Prairie Island 1|100
11/25/2026 12:00:00 AM|Prairie Island 2|100
11/25/2026 12:00:00 AM|Quad Cities 1|100
11/25/2026 12:00:00 AM|Quad Cities 2|100
11/25/2026 12:00:00 AM|River Bend Station 1|10
11/25/2026 12:00:00 AM|Robinson 2|100
11/25/2026 12:00:00 AM|Saint Lucie 1|100
11/25/2026 12:00:00 AM|Saint Lucie 2|100
11/25/2026 12:00:00 AM|Salem 1|0
11/25/2026 12:00:00 AM|Salem 2|100
11/25/2026 12:00:00 AM|Seabrook 1|100
11/25/2026 12:00:00 AM|Sequoyah 1|100
11/25/2026 12:00:00 AM|Sequoyah 2|100
11/25/2026 12:00:00 AM|South Texas 1|100
11/25/2026 12:00:00 AM|South Texas 2|100
11/25/2026 12:00:00 AM|Summer|100
11/25/2026 12:00:00 AM|Surry 1|100
11/25/2026 12:00:00 AM|Surry 2|100
11/25/2026 12:00:00 AM|Susquehanna 1|100
11/25/2026 12:00:00 AM|Susquehanna 2|100
11/25/2026 12:00:00 AM|Turkey Point 3|100
11/25/2026 12:00:00 AM|Turkey Point 4|100
11/25/2026 12:00:00 AM|Vogtle 1|100
11/25/2026 12:00:00 AM|Vogtle 2|100
11/25/2026 12:00:00 AM|Vogtle 3|100
11/25/2026 12:00:00 AM|Vogtle 4|100
11/25/2026 12:00:00 AM|Waterford 3|0
11/25/2026 12:00:00 AM|Watts Bar 1|100
11/25/2026 12:00:00 AM|Watts Bar 2|0
11/25/2026 12:00:00 AM|Wolf Creek 1|100
```

Per ongoing outage: the unit's first line at 0 of that outage, and the unit's line just before it (chronologically),
exactly as returned. "none" when the outage starts on the unit's earliest line in the file:
```
Cooper first line at 0: 11/10/2026 12:00:00 AM|Cooper|0
Cooper line just before: 11/9/2026 12:00:00 AM|Cooper|48
Millstone 3 first line at 0: 10/12/2026 12:00:00 AM|Millstone 3|0
Millstone 3 line just before: 10/11/2026 12:00:00 AM|Millstone 3|100
North Anna 2 first line at 0: 9/6/2026 12:00:00 AM|North Anna 2|0
North Anna 2 line just before: 9/5/2026 12:00:00 AM|North Anna 2|87
Palisades first line at 0: 11/26/2025 12:00:00 AM|Palisades|0
Palisades line just before: none
Salem 1 first line at 0: 10/4/2026 12:00:00 AM|Salem 1|0
Salem 1 line just before: 10/3/2026 12:00:00 AM|Salem 1|100
Waterford 3 first line at 0: 10/17/2026 12:00:00 AM|Waterford 3|0
Waterford 3 line just before: 10/16/2026 12:00:00 AM|Waterford 3|91
Watts Bar 2 first line at 0: 11/7/2026 12:00:00 AM|Watts Bar 2|0
Watts Bar 2 line just before: 11/6/2026 12:00:00 AM|Watts Bar 2|92
```

## Cross-checks (self-check #12)

- CSV PULL 3 recomputed independently from pulls/pull3-raw.txt: 95 rows, 0 mismatches against the submitted CSV.
- Fleet table: 84 + 4 + 7 = 95 units reported; shares 88.42 + 4.21 + 7.37 = 100.00%.
- CSV column sums: outages in file 102; report dates at 0 2,737. Report tallies match the CSV.
- Progress notes on the platform record: 3 notes, each with its CSV row count and SHA-256; gaps 24h 08m 52s and
  24h 03m 29s, both at least 24 hours. Source times increase across pulls (see ACCEPTANCE 4).
- Report length: under 60,000 characters (see file). No data beyond the listed source is used.
