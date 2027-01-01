# Quarterly data-integrity review: 2027-01-01 (Friday)

Scheduled task `etf-starter-quarterly-review`, January 2027 run (fuller vintage pass). Verify and
propose only: no data file or template was changed. Figures were read from issuer pages, factsheets and
workbooks unless marked secondary.

**Summary.**

- All three manager vintages have moved. Three CMAs are more than 0.5pp from current evidence or from
  the rule that set them: `dev_bonds` (4.5 to 5.2), `asia_bonds` (5.8 to 6.2) and `dev_equity`
  (6.8 to 7.2). The other seven classes hold.
- One Learn-tab fact is out of date. MOM now states that the retirement age rises to 65 on
  1 January 2029; the page says "65 by 2030, not yet law".
- All 12 TERs agree with `curated.json`.
- Three YIELD FLAGs: two reflect special dividends, one is a bad Yahoo record.
- SGX shows 15 counter codes that the tool does not carry, and no delistings.

Price-refresh Action: green. The latest 65 runs, 1 Oct to 31 Dec 2026, all succeeded. `prices.json` is
as at 31 Dec 2026.

---

## Part 1: Yield-anchored CMA sanity

| Anchor | Value | As at | Source | Confidence |
|---|---|---|---|---|
| 3M compounded SORA | 1.57% | 30 Dec 2026 | ssbtbill.com and a second rate site, both citing MAS [1] | secondary, two sites; MAS table not read |
| SGS 2Y / 10Y | 2.08% / 2.29% | 31 Dec 2026 | MAS Daily SGS Prices [2] | primary |
| MBH weighted-average YTM | 3.06% (duration 5.82, A+) | 30 Nov 2026 | Amova factsheet [3] | primary |
| A35 weighted-average YTM | 2.33% (duration 8.48, AAA) | 30 Nov 2026 | Amova factsheet [4] | primary |
| AGGU average YTM, USD-hedged class | **5.18%** | 30 Dec 2026 | BlackRock UK product 291772 [5] | primary |
| AGGG average YTM, unhedged class | 4.34% | 30 Dec 2026 | BlackRock UK product 291773 [6] | primary |
| AGG YTM / 30-day SEC yield | 5.44% / 5.08% | 30 Dec 2026 | iShares US [7] | primary |
| ES3 distribution yield | 3.61% | page read 1 Jan 2027 | SSGA Singapore [8]; equals the pipeline's computed 3.61% | primary plus computed |
| Asia USD credit (N6M, JACI Core) YTM | 6.34% (6.16% on the December factsheet) | 30 Dec 2026 | BlackRock Singapore [9] | primary, one issuer |

**Correction to the 1 Oct 2026 review.** It compared `dev_bonds` with an AGGU factsheet yield of 4.07%.
That figure is the unhedged portfolio yield. AGGU is the USD-hedged class, and its own page shows
5.18%, against 4.34% for the unhedged class on the same day. On the correct basis the class was
probably already light in October. The current factsheet still prints 4.27% for AGGU, so the product
page is the figure to use.

| Class | CMA | Starting-yield read | Gap | Verdict |
|---|---|---|---|---|
| cash | 1.8 | 3M SORA 1.57 | -0.2 | Hold. BlackRock's SGD cash assumption is 2.32 (10-year), so 1.8 is at the low end. Watch. |
| sgd_bonds | 2.5 | A35 2.33, MBH 3.06, SGS 10Y 2.29 | about +0.1 to +0.2 on a blend | Hold. |
| dev_bonds | 4.5 | AGGU hedged 5.18; AGG 5.08 to 5.44 | **+0.6 to +0.9** | **Propose 5.2.** All three managers agree (Part 2). |
| sg_equity (yield block) | 3.2 | ES3 3.61 | +0.4 | Hold 6.5; refresh the wording. 3.6 plus 3 to 3.5 growth gives 6.6 to 7.1. BlackRock's Singapore equity figure is 6.10 (SGD, 10-year). |
| asia_bonds | 5.8 | N6M 6.34 | **+0.5** | **Propose 6.2.** N6M read 5.54 on 31 Aug, so part of this is recent spread widening. |

## Part 2: Manager vintages

All three are newer than the recorded `2026-H1`.

| Long-run return, USD | Ours | JPM 2027 (data 30 Sep 2026) [10] | BlackRock, Nov 2026 (data 30 Sep 2026), 10-year [11] | Vanguard VCMM (31 Oct 2026 run), 10-year median, 25th to 75th percentile [12] |
|---|---|---|---|---|
| Global / developed equity | 6.8 | 7.5 global (was 7.0); US large cap 7.5 (was 6.7) | World 9.42, ACWI 9.70 | US 6.0 (2.7 to 9.7); developed ex-US 6.4 (3.4 to 9.6) |
| EM equity | 7.4 | 7.1 (lower than last year) | 10.17 | 5.8 (1.8 to 10.1) |
| Aggregate bonds | 4.5 | Global aggregate 5.3 | Global aggregate hedged 5.38; US aggregate 5.73 | US aggregate 5.3 (4.7 to 5.9); global ex-US hedged 5.5 (4.7 to 6.3) |
| Gold | 5.0 | 5.5 (unchanged) | not published | not published |
| USD cash | 2.9 (anchor) | 3.2 expected; 3.0 cycle-neutral | 4.34 | 3.7 (3.0 to 4.4) |
| Listed REITs | 6.5 (SGD basis) | Asia-Pacific 7.9; global 8.2 | Developed 7.96 | US 4.9 (1.7 to 8.1) |

Basis:

- JPM figures are compound returns.
- BlackRock's web page says its component numbers are geometric. The workbook itself does not state a
  basis.
- Vanguard describes its output as geometric.
- Horizons differ: JPM 10 to 15 years, the other two 10 years.
- Earlier reviews quoted Vanguard's narrower one- or two-point band around the median, so those ranges
  are not comparable with the percentiles above.

JPM's equity, aggregate-bond and gold points are in its public press release. The cash and REIT points
come from the full report, which is marked for professional clients and was read from a third-party host.
The proposals below cite only the public points, except the optional cash note in P2.

Reading by class:

- **dev_bonds: change.** The three managers sit between 5.3 and 5.7, and the fund this class mainly
  serves yields 5.18 hedged. 5.2 is in line with the yield and just below every manager point.
- **dev_equity: change, with less conviction.** Our 6.8 was set 0.2 below JPM's global figure, which has
  risen 0.5. BlackRock's World figure is up from 8.3 to 9.4; Vanguard is little changed. 7.2 keeps us
  below JPM and above Vanguard. The case against is that JPM's upgrade rests on US profit margins above
  15% persisting. Holding 6.8 is defensible.
- **em_asia_equity: hold 7.4.** JPM cut its figure while BlackRock and Vanguard raised theirs. The
  spread is now 5.8 to 10.2. JPM ranks developed above emerging for the first time; our ordering does not.
- **thematic_equity: hold 6.5.** No manager publishes a matching class.
- **gold: hold 5.0.** JPM is unchanged at 5.5. No update to the World Gold Council's 5.2 was found.
- **reits: hold 6.5.** Published S-REIT forward yields are 5.8% (Sep 2026 sector report) and 6.3%
  (OCBC, Aug 2026), both from search summaries [13].

Effect of the three changes, run in a scratch copy of the pipeline (no other class moves):

| Fund | Net return now | Proposed | Score now | Proposed |
|---|---|---|---|---|
| CSPX | 6.55 | 6.95 | 92 | 95 |
| VWRA | 6.48 | 6.88 | 89 | 92 |
| AGGU | 4.37 | 5.07 | 83 | 89 |
| QL2 | 5.60 | 6.00 | 73 | 77 |
| O9P | 5.30 | 5.70 | 66 | 69 |

CSPX and VUAA would pass EIMI (93) at the top of the score table. Starter-plan blended returns and the
compounding illustrations would also rise.

## Part 3: SGX universe diff

SGX's public securities API was read on 1 Jan 2027: 111 ETF counters against 91 in the frozen CSV
(vintage 2026-07-09). **No CSV re-download is needed for the diff.** The API has no TER or manager
field, so fee changes cannot be diffed from it.

- **Delistings:** none. **Name changes:** none.
- **Already carried:** Q50, XUS, XND, XWR, EUS.
- **Not carried:** 15 codes, covering 12 funds.

| Code | Fund | What is known | Status |
|---|---|---|---|
| B95 / B96 | Amova Asia Credit Index ETF (SGD-hedged / USD) | Singapore VCC, listed 1 Oct 2026. TER **capped at 0.35%** in the Product Highlights Sheet and on the issuer page [14] | Candidate for `asia_bonds`, `ter_conf: med` (a cap, as for A93 and CFA) |
| NIF / NIU | UTI India Nifty 50 Index ETF (SGD / USD) | Singapore feeder, listed 12 Nov 2026, expense ratio capped at 0.43% [15] | Candidate. QK9 and G1N, the India funds carried now, cost 0.65% and 0.85% |
| JPY / KOR / TWD / XBG | iFAST Xtrackers Nikkei 225 / MSCI Korea / MSCI Taiwan / AI & Big Data | Singapore feeders into Xtrackers UCITS, listed 22 Oct 2026. Overall TER 0.43 / 0.67 / 0.77 / 0.63% [16] | One secondary source; needs the prospectus |
| SMC / RBZ | iFAST ChinaAMC Semiconductor / Robot | Singapore feeders, listed 7 Dec 2026. Management fee 0.20%, expected TER 0.64% [17] | Secondary; narrow themes |
| OBR / OBU | CGS-ICBC-CFETS Belt and Road Bond (SGD / RMB) | Fee and listing date not found | **CGS International product: owner decision, as with Q50** |
| CZY | CGS YH Inno Drugs | No price on the API; nothing found | Possibly not yet trading. **CGS International product** |
| VHA | IFF VP High Conviction | No price on the API; nothing found | Possibly not yet trading |
| SMH | IFF VanEck Semi | No price on the API; nothing found | Possibly not yet trading |

## Part 4: TER spot-check and yield flags

No drift.

| Fund | Recorded | Issuer | Second source |
|---|---|---|---|
| CSPX | 0.07 | 0.07 (factsheet, Dec 2026) | justETF 0.07 |
| VUAA | 0.07 | 0.07 (Vanguard UK; closes last quarter's gap) | justETF 0.07 |
| VWRA | 0.14 | 0.14 (factsheet, 30 Nov 2026) | justETF 0.14 |
| IWDA | 0.20 | 0.20 (factsheet, Dec 2026) | justETF 0.20 |
| EIMI | 0.18 | 0.18 (product page) | justETF 0.18 |
| AGGU | 0.10 | 0.10 (factsheet and product page) | justETF 0.10 |
| SGLN | 0.12 | 0.12 (factsheet, Dec 2026) | justETF 0.12 |
| ES3 | 0.28 | 0.28 (audited, FY Jun 2026) | not rechecked |
| G3B | 0.24 | **not re-verified**: no expense ratio found in the 30 Nov 2026 factsheet | not rechecked |
| CLR | 0.60 | 0.60 (audited, FYE Dec 2025) | not rechecked |
| GSD | 0.40 | 0.40 (SSGA, GLD) | not rechecked |
| CFA | 0.55 (med, cap) | "capped at 0.55%" (Amova) | not rechecked |

CLR, GSD and CFA were the most-traded satellites by value on SGX's latest session, excluding ES3, G3B
and the new Xtrackers lines. XUS (0.03) and XWR (0.12) also match justETF. G3B's FY Jun 2026 audited TER
should be lower after the October 2025 fee cut; look for the annual report next quarter.

**AGGU listing notice.** BlackRock's page says one listing line of the fund would be delisted on
15 December 2026. The London USD line (`AGGU`) is still on the issuer's listing table and had a price on
31 Dec 2026. No action for the tool.

**Yield flags (three):**

| Fund | Curated | Computed | Finding | Proposal |
|---|---|---|---|---|
| ESG | 5.0 | 8.27 | Includes a S$0.03 special dividend paid 30 Oct 2026, confirmed by the manager's post [18]. Without it: 0.0719 / 1.248 = 5.8% | Curated 5.8 |
| YLD | 4.5 | 7.57 | Includes a S$0.03 special, ex-date 19 Oct 2026 [19]. Without it: 0.0761 / 1.407 = 5.4%. The manager targets about 5% of NAV | Curated 5.4 |
| HD9 | 0.0 | 106.54 | Yahoo lists a US$36.38 "dividend" on 3 Dec 2026, about one full unit price, on an accumulating class. The price did not fall to match | Keep 0.0; bad record |

The ESG and YLD flags will keep printing until the specials leave the 12-month window in October 2027.
The page shows the curated figures, so none of the inflated yields is live.

## Part 5: SRS / CPF-OA facts

| Fact | Status | Source |
|---|---|---|
| SRS caps S$15,300 / S$35,700; S$80,000 relief cap | Confirmed | IRAS SRS contributions (updated 14 Aug 2026) [20] |
| Retirement age 64 from 1 Jul 2026; SRS age fixed at first contribution | Confirmed | MOM retirement page (updated 14 Dec 2026) [21]; IRAS SRS withdrawals [22] |
| 63 from 1 Jul 2022, 62 before | Confirmed; now tabulated in a primary source | Tripartite Workgroup report, p. 53 [23] |
| "65 by 2030, not yet law" | **Changed** | MOM: "The retirement age will be raised to 65 years from 1 January 2029." The Government accepted the recommendation (report published 26 Oct 2026). No amending legislation was found |
| Early withdrawal: 5% penalty, fully taxable; otherwise 50% taxable over up to 10 years | Confirmed | IRAS [20][22] |
| OA 2.5%; extra 1% on the first S$20,000 of OA | Confirmed for 1 Jan to 31 Mar 2027 | CPF interest page (updated 7 Dec 2026) [24] |
| S$20,000 OA set-aside; 35% stock and 10% gold limits | Confirmed | CPF CPFIS options page; CPFIS products PDF (Sep 2025) |
| ETFs outside the 35% limit | Not separately re-read this quarter; the products PDF is the same September 2025 edition checked in October | CPFIS products PDF |
| CPFIS ETF list: ES3, G3B, A35, MBH, CFA and SPDR Gold Shares; CLR absent | Confirmed. Now dated **28 February 2026**; the page cites 17 Sep 2025 | CPF Board ETF list [25] |
| CLR: cash and SRS only | Confirmed | Lion Global product page |
| New CPF scheme, first half of 2028 | Not rechecked | n/a |

The old MOF SRS address and the old CPF List A address both return 404. Use [20], [22] and [25].

---

## PROPOSED CHANGES (none applied; owner approval required)

### P1. `template.html`: retirement age and CPF list date (recommended first)

Line 1011:

```diff
-64 if you start on/after 1 July 2026 (63 if you first contributed between July 2022 and June 2026; 62 before that).
+64 if you start between 1 July 2026 and 31 December 2028 (63 if you first contributed between July 2022 and June 2026; 62 before that). The Government plans to raise it to 65 on 1 January 2029.
```

Line 1018:

```diff
-even S$1 opens the account at today&rsquo;s age before it rises again (announced intent: 65 by 2030, not yet law).
+even S$1 opens the account at today&rsquo;s age before it rises again (MOM says to 65 on 1 January 2029).
```

Line 1021:

```diff
-none is on CPF Board&rsquo;s included-ETF list (updated 17 Sep 2025).
+none is on CPF Board&rsquo;s included-ETF list (updated 28 February 2026).
```

Line 1031:

```diff
-Figures verified July 2026 against the MOF SRS page, CPF Board rate/limit pages
+Figures verified January 2027 against the IRAS SRS pages, CPF Board rate/limit pages
```

Sources: [20] to [25].

### P2. `data/cma.json`: three return figures, notes and vintage

```diff
-    "vintage": "2026-H1",
+    "vintage": "2026-H2",
```
```diff
-"dev_equity": {... "ret": 6.8, ...
-  "informed_by": "Verified points (10yr+, USD): JPM 2026 global equity 7.0% (US large cap 6.7%, EAFE 7.5%); BlackRock World 8.3%; Vanguard ranges US 4.9-6.9% / DM ex-US 5.0-7.0%. A wide spread — we sit near the JPM point, below BlackRock, above Vanguard."
+"dev_equity": {... "ret": 7.2, ...
+  "informed_by": "Verified points (10yr+, USD): JPM 2027 global equity 7.5% (US large cap 7.5%); BlackRock World 9.4% (data 30 Sep 2026); Vanguard medians US 6.0% / DM ex-US 6.4% (31 Oct 2026 run). A wide spread — we sit below JPM and BlackRock, above Vanguard."
```
```diff
-"dev_bonds": {... "ret": 4.5, ...
-  "informed_by": "Starting yields (verified): BlackRock global aggregate (hedged) 4.5% / US aggregate 4.8%; Vanguard US agg 4.2-5.2%; JPM US aggregate 4.8% and Treasuries 4.0% (intermediate) to 4.6% (10-year) bracket the figure."
+"dev_bonds": {... "ret": 5.2, ...
+  "informed_by": "Starting yields (30 Dec 2026): AGGU USD-hedged YTM 5.18%, AGG YTM 5.44%. Manager points: JPM 2027 global aggregate 5.3%; BlackRock global aggregate (hedged) 5.4% / US aggregate 5.7%; Vanguard medians US aggregate 5.3% / global ex-US hedged 5.5%. We sit on the hedged yield, just below the manager points."
```
```diff
-"asia_bonds": {... "ret": 5.8, ...
-  "informed_by": "Current Asia USD credit yields ~6.1-6.6% (KHYB SEC yield 6.12%, Jul 2026; O9P weighted coupon 6.64%); JPM 2026 US HY 6.1%, US IG 5.2%. A regional govt/IG/HY blend nets slightly below the HY points."
+"asia_bonds": {... "ret": 6.2, ...
+  "informed_by": "Asia USD credit YTM 6.34% (N6M, JACI Core, 30 Dec 2026; 5.54% on 31 Aug 2026). BlackRock US high yield 7.2% and USD EM debt 6.8%; Vanguard medians US high yield 5.8% and EM sovereign 6.7%. Set slightly below the starting yield for credit losses."
```
```diff
-"sg_equity" informed_by: "STI dividend yield ~3.2% (ES3, Jul 2026 — compressed by the 2025-26 rally) plus ~3-3.5% long-run nominal earnings and dividend growth; SGD basis."
+"sg_equity" informed_by: "STI dividend yield ~3.6% (ES3, Dec 2026) plus ~3% long-run nominal earnings and dividend growth; BlackRock Singapore equity 6.1% (SGD, 10yr); SGD basis."
```
```diff
-"em_asia_equity" informed_by: "Verified points: JPM 2026 EM 7.8%; BlackRock EM 7.3%; Vanguard EM 3.6-5.6% — the widest provider disagreement of any class. We sit with the JPM/BlackRock pair."
+"em_asia_equity" informed_by: "Verified points: JPM 2027 EM 7.1%; BlackRock EM 10.2%; Vanguard EM median 5.8% — the widest provider disagreement of any class. We sit near JPM, between the other two."
```

Append to `_meta.revision_log`, with the approval date in place of `<DATE>`:

```text
 <DATE> pass 4 (vintage refresh: JPM 2027 LTCMA, BlackRock Nov 2026, Vanguard VCMM 31 Oct 2026): dev_equity 6.8->7.2, dev_bonds 4.5->5.2, asia_bonds 5.8->6.2; all other returns held. dev_bonds is now anchored to AGGU's USD-hedged YTM (5.18%), not the unhedged portfolio yield used in the 2026-10-01 review. Sources in reviews/quarterly_2027-01-01.md.
```

Four follow-through points:

- `_meta.verified`, and the gold, cash, sgd_bonds and REIT notes, still cite the earlier vintage and need
  a wording refresh in the same edit.
- `assumed_div_yield_by_class` (dev_bonds 3.5, asia_bonds 4.5) is a distribution yield and is not
  proposed for change.
- **Optional:** `risk_free_pct` 2.9 to 3.0. The 2.9 was JPM's 2026 cycle-neutral cash yield, and the 2027
  figure is 3.0. It affects Sharpe only, not the score.
- Rebuild with `python scripts/pipeline.py`, then run the mobile check before pushing.

### P3. `data/curated.json`: two yields

```diff
   "ESG": {...
-          "yield": 5.0,
+          "yield": 5.8,
           ...
-          "yield_note": "Trailing 12m distributions 0.0719 on ~1.43 (stockanalysis; issuer shows no history), ~5% for two years; may include capital. Quarterly review 2026-10-01."
+          "yield_note": "Trailing 12m distributions 0.0719 on 1.248 (31 Dec 2026), excluding the S$0.03 special paid 30 Oct 2026; may include capital. Quarterly review 2027-01-01."
   "YLD": {...
-          "yield": 4.5,
+          "yield": 5.4, "yield_note": "Trailing 12m distributions 0.0761 on 1.407 (31 Dec 2026), excluding the S$0.03 special (ex 19 Oct 2026). Manager targets ~5% of NAV. Quarterly review 2027-01-01.",
```

### P4. Pipeline guard (optional)

`apply_yahoo_yields()` would publish a corrupt Yahoo dividend for any paying fund that has no curated
yield. Rejecting a single distribution above, say, 25% of price would close that. HD9 is protected only
because its curated yield is 0.0.

### P5. Universe candidates

B95/B96 and NIF/NIU are the two worth adding. Each needs a domicile entry, a `curated.json` row marked
as a cap, and a rebuild. The iFAST feeders need prospectus TERs first.

## Owner decisions

1. Approve P1.
2. Approve P2 in full, or the two bond changes only.
3. Approve P3.
4. Decide whether the CGS International products (OBR/OBU, CZY) belong in the tool.
5. Still open from October: the Learn tab links to theenoughpoint.com (now lines 982 and 1021).

No manual CSV re-download is needed.

## No action needed

Price refresh; the recorded TERs; CMA returns for cash, sgd_bonds, sg_equity, em_asia_equity,
thematic_equity, gold and reits; SRS caps and tax treatment; CPF-OA rate; CPFIS limits and ETF
membership; SGX delistings and renames.

## Sources

Read on 1 January 2027.

1. https://ssbtbill.com/en/sora-rate/ ; https://numbers.sg/rates/sora/ (search summaries; they disagree on some mid-December dates)
2. https://eservices.mas.gov.sg/statistics/fdanet/SgsBenchmarkIssuePrices.aspx
3. https://sg.amova-am.com/general/funds/detail/amova-sgd-investment-grade-corporate-bond-index-etf (factsheet PDF)
4. https://sg.amova-am.com/general/funds/detail/abf-singapore-bond-index-fund (factsheet PDF)
5. https://www.blackrock.com/uk/individual/products/291772/ishares-core-global-aggregate-bond-ucits-etf
6. https://www.blackrock.com/uk/individual/products/291773/ishares-core-global-aggregate-bond-ucits-etf
7. https://www.ishares.com/us/products/239458/ishares-core-total-us-bond-market-etf
8. https://www.ssga.com/sg/en/intermediary/etfs/spdr-straits-times-index-etf-es3
9. https://www.blackrock.com/sg/en/products/251825/ishares-jp-morgan-usd-asia-credit-bond-index-etf
10. https://am.jpmorgan.com/us/en/asset-management/institutional/about-us/media/press-releases/jp-morgan-releases-2027-long-term-capital-market-assumptions/ (19 Oct 2026); full report: https://www.institutional-money.com/content/im/pdf/JPMAM_LTCMA_2027_Full_Report.pdf
11. https://www.blackrock.com/blk-inst-c-assets/images/tools/blackrock-investment-institute/cma/blackrock-capital-market-assumptions.xlsx ; https://www.blackrock.com/institutions/en-us/insights/thought-leadership/capital-market-assumptions
12. https://corporate.vanguard.com/content/corporatesite/us/en/corp/vemo/vemo-return-forecasts.html (15 Dec 2026, table view)
13. https://api2.sgx.com/sites/default/files/2026-09/29.%2009092026_Sector%20Report_Beansprout_Singapore_REITs_Sector_Cycle%203.pdf ; https://www.minichart.com.sg/2026/08/21/singapore-reits-in-focus-ocbc-flags-4-top-picks-keeps-buy-on-capitaland-ascendas-reit/ (search summaries, documents not opened)
14. https://www.poems.com.sg/wp-content/uploads/2026/09/phs_amova-asia-credit-index-etf.pdf
15. https://www.poems.com.sg/uti-india-nifty-50-index-etf-vcc/ ; https://fsm.global/sg/stocks/ipo-factsheet/1159/UTI-INDIA-NIFTY-50-INDEX-ETF-VCC (search summaries)
16. https://growbeansprout.com/4-new-sgx-etfs-ai-ifast
17. https://www.sgx.com/listing-ceremony/ifast-semicon-robotics-etf ; https://growbeansprout.com/ifast-china-semiconductor-robotics-etfs (search summaries)
18. https://www.moomoo.com/community/feed/lion-ocbc-securities-singapore-low-carbon-etf-2026-special-dividend-117438026219526
19. https://www.moomoo.com/community/feed/lion-ocbc-securities-apac-financials-dividend-plus-etf-2026-special-117425455235078 ; https://stockanalysis.com/quote/sgx/YLD/ (search summaries; amounts match Yahoo)
20. https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/special-tax-schemes/srs-contributions
21. https://www.mom.gov.sg/employment-practices/retirement
22. https://www.iras.gov.sg/taxes/individual-income-tax/basics-of-individual-income-tax/special-tax-schemes/tax-on-srs-withdrawals
23. https://www.mom.gov.sg/-/media/mom/documents/press-releases/2026/annex---twg-se-report.pdf
24. https://www.cpf.gov.sg/member/growing-your-savings/earning-higher-returns/earning-attractive-interest
25. https://www.cpf.gov.sg/content/dam/web/member/business-partners/documents/RCSETF.pdf

Weekdays were checked with Python `datetime`.
