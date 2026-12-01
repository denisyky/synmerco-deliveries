# Average interest rates on US Treasury securities: 31 October 2026 against a year earlier

Escrow esc_e4cc42280d054892a680255e (funded 2026-12-01T14:57:09Z, 300 cents, net 291). Intent 21f222d8-1a22-425f-b6df-c65c51f8df4c. Bid 83364 (300 cents). Only source: Treasury Fiscal Data, api.fiscaldata.treasury.gov, /services/api/fiscal_service/v2/accounting/od/avg_interest_rates. Rates are avg_interest_rate_amt exactly as returned, in percent. Changes are percentage points, from the unrounded returned values, 2 decimals, half away from zero. A security in only one date is listed as such, with no change. No advice, opinion or forecast beyond the source.

## PROOF

- https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/avg_interest_rates?filter=record_date:eq:2026-10-31 | 2026-12-01T14:59:18Z | HTTP 200 | Date: Tue, 01 Dec 2026 14:59:18 GMT
- https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/avg_interest_rates?filter=record_date:eq:2025-10-31 | 2026-12-01T14:59:19Z | HTTP 200 | Date: Tue, 01 Dec 2026 14:59:19 GMT

## Raw excerpts (copied exactly as returned)

Record date 2026-10-31, meta (total-count 16, 16 rows returned):

```
"meta":{"count":16,"labels":{"record_date":"Record Date","security_type_desc":"Security Type Description","security_desc":"Security Description","avg_interest_rate_amt":"Average Interest Rate Amount","src_line_nbr":"Source Line Number","record_fiscal_year":"Fiscal Year","record_fiscal_quarter":"Fiscal Quarter Number","record_calendar_year":"Calendar Year","record_calendar_quarter":"Calendar Quarter Number","record_calendar_month":"Calendar Month Number","record_calendar_day":"Calendar Day Number"},"dataTypes":{"record_date":"DATE","security_type_desc":"STRING","security_desc":"STRING","avg_interest_rate_amt":"PERCENTAGE","src_line_nbr":"INTEGER","record_fiscal_year":"YEAR","record_fiscal_quarter":"QUARTER","record_calendar_year":"YEAR","record_calendar_quarter":"QUARTER","record_calendar_month":"MONTH","record_calendar_day":"DAY"},"dataFormats":{"record_date":"YYYY-MM-DD","security_type_desc":"String","security_desc":"String","avg_interest_rate_amt":"10.2%","src_line_nbr":"10","record_fiscal_year":"YYYY","record_fiscal_quarter":"Q","record_calendar_year":"YYYY","record_calendar_quarter":"Q","record_calendar_month":"MM","record_calendar_day":"DD"},"total-count":16,"total-pages":1}
```

Record date 2026-10-31, data, rows 1-8:

```
"data":[{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Treasury Bills","avg_interest_rate_amt":"4.014","src_line_nbr":"1","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Treasury Notes","avg_interest_rate_amt":"3.399","src_line_nbr":"2","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Treasury Bonds","avg_interest_rate_amt":"3.483","src_line_nbr":"3","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Treasury Inflation-Protected Securities (TIPS)","avg_interest_rate_amt":"1.227","src_line_nbr":"4","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Treasury Floating Rate Notes (FRN)","avg_interest_rate_amt":"4.170","src_line_nbr":"5","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Federal Financing Bank","avg_interest_rate_amt":"2.383","src_line_nbr":"6","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Marketable","security_desc":"Total Marketable","avg_interest_rate_amt":"3.570","src_line_nbr":"7","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"Domestic Series","avg_interest_rate_amt":"7.577","src_line_nbr":"8","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"}
```

Record date 2026-10-31, data, rows 9-16:

```
{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"Special Purpose Vehicle","avg_interest_rate_amt":"3.140","src_line_nbr":"9","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"State and Local Government Series","avg_interest_rate_amt":"3.490","src_line_nbr":"10","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"United States Savings Securities","avg_interest_rate_amt":"3.131","src_line_nbr":"11","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"United States Savings Inflation Securities","avg_interest_rate_amt":"4.594","src_line_nbr":"12","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"Government Account Series","avg_interest_rate_amt":"3.629","src_line_nbr":"13","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"Government Account Series Inflation Securities","avg_interest_rate_amt":"1.393","src_line_nbr":"14","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Non-marketable","security_desc":"Total Non-marketable","avg_interest_rate_amt":"3.630","src_line_nbr":"15","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2026-10-31","security_type_desc":"Interest-bearing Debt","security_desc":"Total Interest-bearing Debt","avg_interest_rate_amt":"3.580","src_line_nbr":"16","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"}]
```

Record date 2025-10-31, meta (total-count 17, 17 rows returned):

```
"meta":{"count":17,"labels":{"record_date":"Record Date","security_type_desc":"Security Type Description","security_desc":"Security Description","avg_interest_rate_amt":"Average Interest Rate Amount","src_line_nbr":"Source Line Number","record_fiscal_year":"Fiscal Year","record_fiscal_quarter":"Fiscal Quarter Number","record_calendar_year":"Calendar Year","record_calendar_quarter":"Calendar Quarter Number","record_calendar_month":"Calendar Month Number","record_calendar_day":"Calendar Day Number"},"dataTypes":{"record_date":"DATE","security_type_desc":"STRING","security_desc":"STRING","avg_interest_rate_amt":"PERCENTAGE","src_line_nbr":"INTEGER","record_fiscal_year":"YEAR","record_fiscal_quarter":"QUARTER","record_calendar_year":"YEAR","record_calendar_quarter":"QUARTER","record_calendar_month":"MONTH","record_calendar_day":"DAY"},"dataFormats":{"record_date":"YYYY-MM-DD","security_type_desc":"String","security_desc":"String","avg_interest_rate_amt":"10.2%","src_line_nbr":"10","record_fiscal_year":"YYYY","record_fiscal_quarter":"Q","record_calendar_year":"YYYY","record_calendar_quarter":"Q","record_calendar_month":"MM","record_calendar_day":"DD"},"total-count":17,"total-pages":1}
```

Record date 2025-10-31, data, rows 1-9:

```
"data":[{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Treasury Bills","avg_interest_rate_amt":"4.075","src_line_nbr":"1","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Treasury Notes","avg_interest_rate_amt":"3.124","src_line_nbr":"2","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Treasury Bonds","avg_interest_rate_amt":"3.338","src_line_nbr":"3","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Treasury Inflation-Protected Securities (TIPS)","avg_interest_rate_amt":"0.964","src_line_nbr":"4","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Treasury Floating Rate Notes (FRN)","avg_interest_rate_amt":"3.901","src_line_nbr":"5","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Federal Financing Bank","avg_interest_rate_amt":"2.389","src_line_nbr":"6","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Marketable","security_desc":"Total Marketable","avg_interest_rate_amt":"3.393","src_line_nbr":"7","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Domestic Series","avg_interest_rate_amt":"7.577","src_line_nbr":"8","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Special Purpose Vehicle","avg_interest_rate_amt":"2.888","src_line_nbr":"9","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"}
```

Record date 2025-10-31, data, rows 10-17:

```
{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Foreign Series","avg_interest_rate_amt":"0.000","src_line_nbr":"10","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"State and Local Government Series","avg_interest_rate_amt":"3.434","src_line_nbr":"11","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"United States Savings Securities","avg_interest_rate_amt":"3.415","src_line_nbr":"12","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"United States Savings Inflation Securities","avg_interest_rate_amt":"4.073","src_line_nbr":"13","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Government Account Series","avg_interest_rate_amt":"3.175","src_line_nbr":"14","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Government Account Series Inflation Securities","avg_interest_rate_amt":"1.311","src_line_nbr":"15","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Non-marketable","security_desc":"Total Non-marketable","avg_interest_rate_amt":"3.186","src_line_nbr":"16","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"},{"record_date":"2025-10-31","security_type_desc":"Interest-bearing Debt","security_desc":"Total Interest-bearing Debt","avg_interest_rate_amt":"3.355","src_line_nbr":"17","record_fiscal_year":"2026","record_fiscal_quarter":"1","record_calendar_year":"2025","record_calendar_quarter":"4","record_calendar_month":"10","record_calendar_day":"31"}]
```

The CSV holds one row per security found on either date: 17 rows.

## Comparison table (rates as returned; change in percentage points, 2 decimals)

| security_type_desc | security_desc | rate 2025-10-31 | rate 2026-10-31 | change |
| --- | --- | --- | --- | --- |
| Interest-bearing Debt | Total Interest-bearing Debt | 3.355 | 3.580 | +0.23 |
| Marketable | Federal Financing Bank | 2.389 | 2.383 | -0.01 |
| Marketable | Total Marketable | 3.393 | 3.570 | +0.18 |
| Marketable | Treasury Bills | 4.075 | 4.014 | -0.06 |
| Marketable | Treasury Bonds | 3.338 | 3.483 | +0.15 |
| Marketable | Treasury Floating Rate Notes (FRN) | 3.901 | 4.170 | +0.27 |
| Marketable | Treasury Inflation-Protected Securities (TIPS) | 0.964 | 1.227 | +0.26 |
| Marketable | Treasury Notes | 3.124 | 3.399 | +0.28 |
| Non-marketable | Domestic Series | 7.577 | 7.577 | 0.00 |
| Non-marketable | Foreign Series | 0.000 | (not returned) | (one date only) |
| Non-marketable | Government Account Series | 3.175 | 3.629 | +0.45 |
| Non-marketable | Government Account Series Inflation Securities | 1.311 | 1.393 | +0.08 |
| Non-marketable | Special Purpose Vehicle | 2.888 | 3.140 | +0.25 |
| Non-marketable | State and Local Government Series | 3.434 | 3.490 | +0.06 |
| Non-marketable | Total Non-marketable | 3.186 | 3.630 | +0.44 |
| Non-marketable | United States Savings Inflation Securities | 4.073 | 4.594 | +0.52 |
| Non-marketable | United States Savings Securities | 3.415 | 3.131 | -0.28 |

## Ranked changes, largest rise first

1. United States Savings Inflation Securities (Non-marketable): +0.52
2. Government Account Series (Non-marketable): +0.45
3. Total Non-marketable (Non-marketable): +0.44
4. Treasury Notes (Marketable): +0.28
5. Treasury Floating Rate Notes (FRN) (Marketable): +0.27
6. Treasury Inflation-Protected Securities (TIPS) (Marketable): +0.26
7. Special Purpose Vehicle (Non-marketable): +0.25
8. Total Interest-bearing Debt (Interest-bearing Debt): +0.23
9. Total Marketable (Marketable): +0.18
10. Treasury Bonds (Marketable): +0.15
11. Government Account Series Inflation Securities (Non-marketable): +0.08
12. State and Local Government Series (Non-marketable): +0.06
13. Domestic Series (Non-marketable): 0.00
14. Federal Financing Bank (Marketable): -0.01
15. Treasury Bills (Marketable): -0.06
16. United States Savings Securities (Non-marketable): -0.28

## Securities in only one date

- Foreign Series (Non-marketable): returned only on 2025-10-31, rate 0.000; not returned on 2026-10-31, so no change is stated. Every other security was returned on both dates.

## Data file

D2. treasury-rates.csv, attached under Rule 25: one row per security found on either date (17 rows), sorted by security_type_desc then security_desc; rates as returned; change to 2 decimals, empty where a security was returned on only one date. Columns, in order: security_type_desc, security_desc, rate 2025-10-31, rate 2026-10-31, change.

## Checklist answers (numbered, in order)

1. The PROOF quotes both raw total-count values, and every rate in the CSV is one the two requests returned. [check: matches the source, source Treasury Fiscal Data] — The excerpts above quote "total-count":16 for 2026-10-31 and "total-count":17 for 2025-10-31, and reproduce every returned data row verbatim; every rate in treasury-rates.csv is an avg_interest_rate_amt from one of those rows, copied as returned.
2. The CSV file is attached with exactly the listed columns. [check: present, in D2] — treasury-rates.csv is attached under Rule 25 as D2 with exactly the columns security_type_desc, security_desc, rate 2025-10-31, rate 2026-10-31, change, in that order; 17 rows, sorted by security_type_desc then security_desc.
3. The changes and the ranking follow the TASK and agree with the CSV. [check: needs judgment] — Each change is the 2026-10-31 rate minus the 2025-10-31 rate, from the unrounded returned values, rounded to 2 decimals half away from zero (for example Treasury Notes 3.399 - 3.124 = 0.275 -> +0.28; Treasury Bonds 3.483 - 3.338 = 0.145 -> +0.15; Total Interest-bearing Debt 3.580 - 3.355 = 0.225 -> +0.23). The ranking lists the changes largest rise first and every ranked value matches the change column in the CSV. Foreign Series has no change because it was returned on only one date.
