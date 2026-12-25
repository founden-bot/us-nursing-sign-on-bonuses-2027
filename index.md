# 2027 US Nursing Sign-On Bonuses, Specialty Pay & Hospital Clawback Dataset

Open, verified US nursing compensation and contract dataset built by [NursingJobs.Now](https://nursingjobs.now/sign-on-bonus-comparison?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) for **Q1 2027 NCLEX new-grad RNs & LPNs** and **high-demand specialty nurses (ICU, ER, OR, Psychiatric RN, PMHNP, L&D, and Telemetry)**.

Every row combines official Bureau of Labor Statistics OEWS wages (May 2025), IRS Publication 15 supplemental withholding math (22% federal + 7.65% FICA), **40 real named US hospital sign-on & residency repayment contracts**, **29 state & federal statutory stay-or-pay rules** (including California AB 692 covering contracts signed from January 1, 2027 and New York S4982), and **88 upcoming 2027 hospital nurse residency application windows**.

- **Interactive Side-by-Side Bonus & Clawback Calculator:** [nursingjobs.now/sign-on-bonus-comparison](https://nursingjobs.now/sign-on-bonus-comparison?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- **Travel Contract vs. Staff Nursing Pay by State (37,823 Contracts vs. 5,691 Bonus Roles):** [nursingjobs.now/travel-or-staff](https://nursingjobs.now/travel-or-staff?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) ([RNs & LPNs](https://nursingjobs.now/travel-or-staff/nurses?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) · [NPs & CRNAs](https://nursingjobs.now/travel-or-staff/nurse-practitioners?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) · [CNAs](https://nursingjobs.now/travel-or-staff/nursing-assistants?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027))
- **Live Verified Bonus Postings (4,500+ RN/LPN roles):** [nursingjobs.now/sign-on-bonus-jobs](https://nursingjobs.now/sign-on-bonus-jobs?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- **Q1 2027 NCLEX New-Grad RN & LPN Hub:** [nursingjobs.now/2027/q1-2027-nclex-new-grad-rn-lpn-jobs](https://nursingjobs.now/2027/q1-2027-nclex-new-grad-rn-lpn-jobs?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- **Psychiatric NP (PMHNP) Pay & Insurance Credentialing Hub:** [nursingjobs.now/2027/psychiatric-np-pmhnp-pay-2027](https://nursingjobs.now/2027/psychiatric-np-pmhnp-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- **Public MCP Server (17 Free Read-Only Tools, including `compare_nursing_sign_on_bonuses`):** `https://nursingjobs.now/api/mcp`

## 2027 Specialty Sign-On Bonus & Net Pay Benchmarks

| Nursing Track | BLS US Median | Typical 2-Yr Bonus | Est. Net Cash (22% Fed + 7.65% FICA) | Effective Hourly Lift | Owed Back at 12 Mo (Prorated) | Live 2027 Hub |
|---|---:|---:|---:|---:|---:|---|
| [Q1 2027 NCLEX New-Grad RN](https://nursingjobs.now/sign-on-bonus-comparison?track=new-grad-rn&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $10,000 (24 mo) | ~$7,035 | +$2.67/hr | $5,000 | [2027 Hub](https://nursingjobs.now/2027/q1-2027-nclex-new-grad-rn-lpn-jobs?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [Q1 2027 NCLEX New-Grad LPN / LVN](https://nursingjobs.now/sign-on-bonus-comparison?track=new-grad-lpn&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $30.96/hr | $7,500 (24 mo) | ~$5,276 | +$2.00/hr | $3,750 | [2027 Hub](https://nursingjobs.now/2027/lpn-rn-sign-on-bonus-jobs?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [ICU / Critical Care RN](https://nursingjobs.now/sign-on-bonus-comparison?track=icu-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $20,000 (24 mo) | ~$14,070 | +$5.34/hr | $10,000 | [2027 Hub](https://nursingjobs.now/2027/icu-travel-rn-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [ER / Emergency Department RN](https://nursingjobs.now/sign-on-bonus-comparison?track=er-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $15,000 (24 mo) | ~$10,552 | +$4.01/hr | $7,500 | [2027 Hub](https://nursingjobs.now/2027/er-travel-rn-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [OR / Operating Room RN](https://nursingjobs.now/sign-on-bonus-comparison?track=or-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $20,000 (24 mo) | ~$14,070 | +$4.81/hr | $10,000 | [2027 Hub](https://nursingjobs.now/2027/or-travel-rn-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [Psychiatric / Behavioral Health RN](https://nursingjobs.now/sign-on-bonus-comparison?track=psychiatric-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $15,000 (24 mo) | ~$10,552 | +$4.01/hr | $7,500 | [2027 Hub](https://nursingjobs.now/2027/psychiatric-rn-behavioral-health-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [Psychiatric Nurse Practitioner (PMHNP)](https://nursingjobs.now/sign-on-bonus-comparison?track=psychiatric-nurse-practitioner&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $63.61/hr | $20,000 (24 mo) | ~$14,070 | +$4.81/hr | $10,000 | [2027 Hub](https://nursingjobs.now/2027/psychiatric-np-pmhnp-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [Labor & Delivery (L&D) RN](https://nursingjobs.now/sign-on-bonus-comparison?track=labor-and-delivery-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $15,000 (24 mo) | ~$10,552 | +$4.01/hr | $7,500 | [2027 Hub](https://nursingjobs.now/2027/labor-and-delivery-travel-rn-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |
| [Telemetry / Med-Surg RN](https://nursingjobs.now/sign-on-bonus-comparison?track=telemetry-nurse&utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) | $46.90/hr | $15,000 (24 mo) | ~$10,552 | +$4.01/hr | $7,500 | [2027 Hub](https://nursingjobs.now/2027/telemetry-travel-rn-pay-2027?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027) |

## Upcoming Q1 2027 Hospital Nurse Residency Deadlines (Sample)

Full table in `q1-2027-nurse-residency-deadlines.csv` and live calendar at [nursingjobs.now/nurse-residency-programs](https://nursingjobs.now/nurse-residency-programs?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027).

| Health System | Location | Application Window | Cohort Start |
|---|---|---|---|
| VA Altoona | Altoona, PA | Apply by Dec 31, 2026 | March 1, 2027 |
| VA Southern Nevada | Las Vegas, NV | Apply by Dec 31, 2026 | late July 2027 |
| VA Salt Lake City | Salt Lake City, UT | Apply by Jan 29, 2027 | March 22, 2027 |
| AdventHealth | Daytona Beach area and Tavares, FL | Open now, apply by Feb 5, 2027 | January or March 2027 |
| AdventHealth | Ocala, FL | Open now, apply by Feb 5, 2027 | February or March 2027 |
| VA Madison | Madison, WI | Apply by Feb 19, 2027 | August 23, 2027 |
| VA Boise | Boise, ID | Apply by Feb 26, 2027 | July 25, 2027 |
| AdventHealth | Tampa Bay area and west Florida | Open now, apply by Mar 15, 2027 | April 19, May 17 or June 28, 2027 |
| VA Boston | Boston, MA | Apply by Apr 1, 2027 | September 7, 2027 |
| VA Southern Arizona | Tucson, AZ | Apply by Apr 1, 2027 | August 2027 |
| AdventHealth | Ocala, FL | Open now, apply by May 14, 2027 | April to June 2027 |
| VA Montana | Montana | Apply by May 21, 2027 | October 11, 2027 |

## Files Included

1. `specialty-sign-on-bonus-benchmarks-2027.csv` (459 rows): 9 nursing tracks across all 50 US states + DC, with BLS OEWS hourly & annual medians, Nurse Licensure Compact (NLC) status, endorsement fees, state stay-or-pay statute flags, net bonus math, and deep links to live job pages.
2. `hospital-sign-on-clawback-contracts-2027.csv` (40 rows): Real named US hospital and agency repayment agreements, showing max asked, commitment length, and exact dollar amounts owed if leaving after 6, 12, 18, and 24 months.
3. `state-nursing-clawback-laws-2027.csv` (29 rows): Statutory rules restricting nurse sign-on bonus and training repayment agreements (TRAPs), with legal citations and plain-English summaries.
4. `q1-2027-nurse-residency-deadlines.csv` (88 rows): Upcoming 2027 hospital nurse residency application windows read from hospital career pages.
5. `nursing-sign-on-bonuses-2027.json`: Combined structured JSON for scripts, notebooks, and AI assistants.

## Related Open Nursing Tools & Datasets

- [Compare 2,833 US Hospitals Side by Side (RN Wages, CMS Stars, PSLF)](https://nursingjobs.now/compare-hospitals?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- [January 2027 Travel Nurse Offer Verifier (vs Live Agency Pay & FY2027 GSA Caps)](https://nursingjobs.now/travel-nurse-offer-check?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- [51-State RN/LPN License Reactivation & Refresher Guide](https://nursingjobs.now/reactivate-nursing-license?utm_source=github&utm_medium=open-data&utm_campaign=sign-on-bonuses-2027)
- [Daily 2027 New-Grad Nurse Jobs & Residencies List on GitHub](https://github.com/founden-bot/2027-New-Grad-Nurse-Jobs)
- [US Nurse Contract Laws Open Dataset on GitHub](https://github.com/founden-bot/us-nurse-contract-laws)

## License & Disclaimer

Published under **CC BY 4.0** by [NursingJobs.Now](https://nursingjobs.now) (built 2026-12-25). Information is for educational and career-comparison purposes only, not legal or tax advice. Verify current terms directly in your offer letter and state statutes.
