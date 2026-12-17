# Tire-runway interaction physics on wet and contaminated runways: equations, coefficients, defaults and validation data for a real-time simulator model

Scope note for the report writer. Status is as of 17 December 2026. Equations and coefficients below were read from the primary documents themselves (PDF text or page images) unless a line says otherwise. "Digitised by eye" means a value was read off a published figure and is approximate (about +/-0.01 in mu, +/-5 % in force). Numbers under "Inferences" are my own calculations from the cited formulas, not published values. Web search quota ran out late in the work, so a few secondary items (Airbus Safety First, Boeing Aero, textbooks, ESDU, SAE) could not be looked up and are listed under Gaps.

## 1. Braking friction coefficient versus ground speed for each surface state (certification curves, runway-condition-code coefficients, anti-skid efficiency factors)

### Takeaway
A complete, citable default set exists for transport aircraft: the 14 CFR/CS 25.109(c)-(d) polynomials for wet smooth and wet grooved/PFC runways (maximum tire-to-ground mu by tire pressure, multiplied by an anti-skid efficiency of 0.30 / 0.50 / 0.80), plus constant or speed-dependent wheel-braking coefficients per contaminant and runway condition code in FAA AC 25-31/25-32 and EASA AMC 25.1591/25.1592 (0.20 / 0.16 / 50 % of wet capped at 0.16 then 0.05 above 0.85 VP / ice 0.08 FAA versus 0.07 EASA). These are certification conventions, not physics: accident data show real wet runways in moderate or heavy rain often deliver about half the 25.109(c) value or less, and nothing equivalent exists for aircraft without anti-skid (light GA).

### Cited Findings

#### Wet smooth runway: 14 CFR 25.109(c)
- Formula (maximum tire-to-ground wet braking coefficient, V = true ground speed in knots, tire pressure = maximum airplane operating tire pressure in psi, linear interpolation between pressures allowed) — [14 CFR 25.109, 2025 edition](https://www.govinfo.gov/content/pkg/CFR-2025-title14-vol1/pdf/CFR-2025-title14-vol1-sec25-109.pdf):

```
mu_t/gMAX = a3 (V/100)^3 + a2 (V/100)^2 + a1 (V/100) + a0
Tire pressure     a3        a2       a1       a0
 50 psi        -0.0350    0.306   -0.851    0.883
100 psi        -0.0437    0.320   -0.805    0.804
200 psi        -0.0331    0.252   -0.658    0.692
300 psi        -0.0401    0.263   -0.611    0.614
```
- The curve must be multiplied by an anti-skid efficiency, either flight-test derived or the default by system type: on-off 0.30, quasi-modulating 0.50, fully modulating 0.80 — [14 CFR 25.109](https://www.govinfo.gov/content/pkg/CFR-2025-title14-vol1/pdf/CFR-2025-title14-vol1-sec25-109.pdf)
- Rule history: paragraphs (c) and (d) came in with Amdt 25-92 (63 FR 8318, 18 Feb 1998) and the section shows no later amendment — [14 CFR 25.109](https://www.govinfo.gov/content/pkg/CFR-2025-title14-vol1/pdf/CFR-2025-title14-vol1-sec25-109.pdf)
- Basis and validity: the curves were derived from ESDU 71026; they assume 2 mm tread depth, a runway texture midway between ESDU categories B and C (most ungrooved runways are category C; category A is under 0.004 in average texture depth) and a "well-soaked runway, but with no significant areas of standing water"; lower tire pressure improves wet stopping — [FAA AC 25-7D, para 4.3.7.2](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- The wet braking force may never exceed the dry-runway brake force; neither the dry torque limit nor the dry friction limit may be exceeded, and the force acts only on the load carried by braked wheels at the most adverse CG — [FAA AC 25-7D, paras 4.3.7.1 and 4.3.7.8](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- A flight-test-derived efficiency is capped in practice: "92 percent ... is considered to be the maximum efficiency on a wet runway normally achievable with fully modulating digital anti-skid systems" — [FAA AC 25-7D, para 4.3.7.6.1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Dispatch with anti-skid inoperative uses an efficiency no higher than the on-off value (0.30) — [FAA AC 25-7D, para 4.3.7.7](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Cross-check of the polynomial: NTSB quotes, for 200 psi with the 80 % efficiency included, 0.17 at 120 kt and 0.30 at 60 kt — [NTSB AIR-26-04, footnote 10](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)

#### Wet grooved or porous friction course runway: 14 CFR 25.109(d)
- Optional higher credit: either 70 % of the dry-runway braking coefficient, or the following fifth-order curve times the anti-skid efficiency — [14 CFR 25.109](https://www.govinfo.gov/content/pkg/CFR-2025-title14-vol1/pdf/CFR-2025-title14-vol1-sec25-109.pdf):

```
mu_t/gMAX = b5 (V/100)^5 + b4 (V/100)^4 + b3 (V/100)^3 + b2 (V/100)^2 + b1 (V/100) + b0
Tire pressure    b5       b4      b3      b2       b1        b0
 50 psi        0.1470  -1.050   2.673  -2.683   0.403     0.859
100 psi        0.1106  -0.813   2.130  -2.200   0.317     0.807
200 psi        0.0498  -0.398   1.140  -1.285   0.140     0.701
300 psi        0.0314  -0.247   0.703  -0.779  -0.00954   0.614
```
- A flat factor on dry is acceptable for grooved/PFC because braking coefficient varies much less with speed there; on smooth wet runways it varies too strongly with speed for a flat factor — [FAA AC 25-7D, para 4.3.7.9.3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)

#### FAA wheel-braking coefficients per runway condition (AC 25-31 take-off, AC 25-32 landing)
- Table (values assume a fully modulating anti-skid; multiply by 0.625 for quasi-modulating and 0.375 for on-off; "Airplanes without anti-skid systems will need to be addressed separately on a case-by-case basis") — [FAA AC 25-32, Table 2](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf) and [FAA AC 25-31, Table 2](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf):

| RWYCC | Runway surface condition | Pilot braking action | Wheel braking coefficient |
|---|---|---|---|
| 6 | Dry | - | 90 % of the certified 25.125 value (100 % if tested on rubber- and paint-contaminated surface) |
| 5 | Frost; wet (damp to 1/8 in / 3 mm water); 3 mm or less of slush, dry snow or wet snow | Good | per 25.109(c) |
| 4 | Compacted snow at -15 C OAT or colder | Good to medium | 0.20 |
| 3 | Slippery when wet; dry or wet snow of any depth over compacted snow; more than 3 mm dry snow or wet snow; compacted snow warmer than -15 C | Medium | 0.16 |
| 2 | More than 3 mm water or slush | Medium to poor | below 85 % of VP: 50 % of the 25.109(c) wheel braking coefficient but no greater than 0.16; at and above 85 % of VP: 0.05 |
| 1 | Ice | Poor | 0.08 |
| 0 | Wet ice; water on compacted snow; dry or wet snow over ice | Nil | not applicable (no operations) |

- Hydroplaning speed for the table: VP = 9 sqrt(P), VP ground speed in knots, P tire pressure in lb/in2 — [FAA AC 25-32, Table 2 footnote 4](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf)
- Provenance: values were set by the TALPA ARC Part 25 working group from experience and EASA-accepted levels and "verified to the greatest degree possible" against the Joint Winter Runway Friction Program (1995-2004) — [FAA AC 25-31, para 7.5 note](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf)
- Definitions: wet = more than 25 % of the surface covered by visible dampness or water 3 mm deep or less (damp counts as wet); contaminated = more than 25 % covered by frost, ice or any depth of snow, slush or water deeper than 3 mm — [FAA AC 25-31, section 5](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf)
- RWYCC 2 was "a compromise level"; using 50 % of 25.109(c) gave about the same wheel braking as EASA's slush/standing-water curve, with the 0.16 and 0.05 bounds added to keep it between Medium and Poor — [FAA Aircraft Braking Performance Technical Working Group report, July 2019](https://www.faa.gov/sites/faa.gov/files/2022-05/508.2019_07_18_ABTWG_WhitePaperFINAL-FAA_HE_PG_7-22-2019.pdf)

#### EASA AMC 25.1591 (take-off) and AMC 25.1592 (landing) defaults
- Standing water and slush polynomial, V = ground speed in knots — [EASA CS-25 Amendment 2 change information, AMC 25.1591 Table 2](https://www.easa.europa.eu/en/downloads/1565/en):

```
mu = -0.0632 (V/100)^3 + 0.2683 (V/100)^2 - 0.4321 (V/100) + 0.3485
```
- Original 2006 table (now superseded): wet snow 0.17, dry snow 0.17, compacted snow 0.20, ice 0.05, and mu = 0.05 above the aquaplaning speed; values were "the effective braking coefficient of an anti-skid controlled braked wheel/tyre" — [EASA CS-25 Amendment 2 change information](https://www.easa.europa.eu/en/downloads/1565/en)
- Current table after Amendment 27 (ED Decision 2021/015/R), "maximum effective wheel-braking coefficient of a fully modulating anti-skid controlled braked wheel/tyre", times 0.625 quasi-modulating or 0.375 on-off — [EASA CS-25 Amendment 27 change information, AMC 25.1591 para 7.3.1](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf):

| Contaminant | Default wheel-braking coefficient |
|---|---|
| Standing water and slush | polynomial above; 0.05 constant for V greater than 85 % of VP; RWYCC 2 model of AMC 25.1592 may be used instead |
| Wet snow above 3 mm | 0.16 |
| Dry snow above 3 mm | 0.16 |
| Wet snow over compacted snow | 0.16 |
| Dry snow over compacted snow | 0.16 |
| Compacted snow below -15 C OAT | 0.20 |
| Compacted snow above -15 C OAT | 0.16 |
| Ice (cold and dry) | 0.07 |
| Slippery wet | 0.16 |
| Specially prepared winter runway | no default; applicant may assume no more than 0.20 |

- In that change document tracked deletions and insertions are merged in the extracted text ("0.167" = old 0.17 replaced by 0.16; "0.075" = old 0.05 replaced by 0.07); my reading agrees with the separate RWYCC table in AMC 25.1592, which lists ICE as 0.07 — [EASA CS-25 Amendment 27 change information, AMC 25.1592 Table 1](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- AMC 25.1592 Table 1 otherwise mirrors the FAA table: RWYCC 6 = 90 % of the certified CS 25.125 value; 5 = per CS 25.109(c); 4 = 0.20; 3 = 0.16; 2 = 50 % of CS 25.109(c) capped at 0.16 below 85 % of VP and 0.05 at or above; 1 = 0.07; 0 = no operations — [EASA CS-25 Amendment 27 change information](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- FAA and EASA disagree on ice: 0.08 in [FAA AC 25-32](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf) against 0.07 in [EASA AMC 25.1592](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Tire wear for non-default data: assume 20 % of the permitted wear range remaining where wear matters — [EASA CS-25 Amendment 2 change information, AMC 25.1591 para 7.3.2](https://www.easa.europa.eu/en/downloads/1565/en)
- Since Amendment 27 the AMC treats loose contaminant of 3 mm or less (and thin frost) as wet; CS 25.1591 now covers take-off only and landing moved to CS 25.1592 — [EASA CS-25 Amendment 27 change information](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Latest adopted CS-25 is Amendment 28 (ED Decision 2023/021/R, 19 Dec 2023; file reissued 20 Nov 2025 with a correction on page 1171) — [EASA CS-25 Amendment 28 page](https://www.easa.europa.eu/en/document-library/certification-specifications/cs-25-amendment-28); a further proposal, NPA 2026-03, was open in 2026 — [EASA NPA 2026-03](https://www.easa.europa.eu/en/document-library/notices-of-proposed-amendment/npa-2026-03)

#### Other published levels useful as defaults or sanity checks
- Boeing (2006) assumed airplane braking coefficients: about 0.4 "approximates dry runway (friction-limited certification values)", 0.20 good (wet runway; JAR compact snow), 0.10 medium/fair (ice, compacted snow), 0.05 poor/nil (wet ice, slush, melting compacted snow, standing water); Boeing does not correlate friction-vehicle readings to airplane braking coefficient — [AIBN report SL 2011/10, Appendix G figures 5-6 and table 2](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- Airbus legacy rule for older types: mu_wet = mu_dry/2 (limited to 0.4), mu_contaminated = mu_dry/4, snow 0.2, ice 0.05; later types use the ESDU-based 25.109 method — [Airbus, Getting to Grips with Aircraft Performance (2002), section 5.5.2.1](https://www.skybrary.aero/sites/default/files/bookshelf/2263.pdf)
- ICAO generic magnitudes: rolling friction 1-2 % of apparent weight; dry mu_max above 0.6 with little speed effect; wet mu_max typically 0.2-0.3 at 100 kt, about half its 20 kt value; loose contaminants below half of wet; snow fairly constant with speed while slush and water are strongly speed dependent; wet ice as low as 0.05 — [ICAO Circular 329, chapter 6](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Measured dry reference values: Citation II effective braking mu about 0.48 below 120 kt — [NLR 2017 flooded-runway flight tests](https://reports.nlr.nl/handle/10921/1452); DC-9 main tire maximum mu about 0.71 at 40 kt falling to 0.66 at 100 kt, with 0.78 predicted at very low speed (digitised by eye) — [NASA TN D-8332, figure 19](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Shortfall on real wet runways: 30-40 % more stopping distance may be needed when a wet runway becomes contaminated by rain — [FAA SAFO 19003 (cancelled 2023)](https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO19003.pdf); actual wet braking "can be as low as 50 %" of current model values — [FAA working group report 2019](https://www.faa.gov/sites/faa.gov/files/2022-05/508.2019_07_18_ABTWG_WhitePaperFINAL-FAA_HE_PG_7-22-2019.pdf); in 10 of 11 wet-runway overruns (2008-2022) the attained wheel braking coefficient was below the 25.109(c) RWYCC 5 value — [NTSB AIR-26-04, 12 May 2026](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- Part 23 aircraft have no FAA equivalent of AC 25-32; manufacturers "may consider" its recommendations — [FAA SAFO 19001 (cancelled 2023)](https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO19001.pdf)

#### Superseded or changed items to flag
- SAFO 19001 and SAFO 19003 were cancelled on 28 Aug 2023 by AC 91-79B, which also cancelled AC 91-79A and carries the landing distance factor table forward — [FAA AC 91-79B, para 1.4](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf)
- AC 25-31 and AC 25-32 (22 Dec 2015) still point to AC 25-7C for anti-skid classification; the FAA now lists "25-7D ... Including Change 1" (base date 4 May 2018) — [FAA AC 25-7 document page](https://www.faa.gov/regulations_policies/advisory_circulars/index.cfm/go/document.current/documentNumber/25-7); NTSB states AC 25-7D "was issued on September 16, 2025" — [NTSB AIR-26-04, footnote 19](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- NTSB recommended on 12 May 2026 that the FAA update the RCAM codes for wet runways (A-26-61), add rainfall intensity descriptors (A-26-62) and put them in the RCAM (A-26-63); these were recommendations only at that date — [NTSB AIR-26-04](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)

### Inferences
- Values computed from the cited polynomials (tire-to-ground maximum / with 0.80 efficiency):

| V (kt) | Wet smooth 50 psi | Wet smooth 100 psi | Wet smooth 200 psi | Grooved 200 psi | EASA water-slush poly | RWYCC 2 at 200 psi |
|---|---|---|---|---|---|---|
| 20 | 0.725 / 0.580 | 0.655 / 0.524 | 0.570 / 0.456 | 0.686 / 0.549 | 0.272 | 0.160 |
| 40 | 0.589 / 0.471 | 0.530 / 0.424 | 0.467 / 0.374 | 0.615 / 0.492 | 0.215 | 0.160 |
| 60 | 0.475 / 0.380 | 0.427 / 0.341 | 0.381 / 0.305 | 0.521 / 0.417 | 0.172 | 0.152 |
| 80 | 0.380 / 0.304 | 0.342 / 0.274 | 0.310 / 0.248 | 0.428 / 0.342 | 0.142 | 0.124 |
| 100 | 0.303 / 0.242 | 0.275 / 0.220 | 0.253 / 0.202 | 0.348 / 0.278 | 0.121 | 0.101 |
| 120 | 0.242 / 0.194 | 0.223 / 0.179 | 0.208 / 0.166 | 0.287 / 0.230 | 0.107 | 0.050 (above 0.85 VP = 108 kt) |
| 140 | 0.195 / 0.156 | 0.184 / 0.147 | 0.174 / 0.139 | 0.245 / 0.196 | 0.096 | 0.050 |

- The 200 psi column reproduces the NTSB spot values (0.30 at 60 kt, 0.17 at 120 kt), which confirms the coefficients were transcribed correctly.
- Suggested state-to-model mapping for the add-on (regulatory basis in brackets): dry = aircraft dry mu, about 0.4 airplane-level or 0.6-0.8 tire-level; wet smooth = 25.109(c); wet grooved/PFC = 25.109(d) or 0.7 x dry; slippery wet = 0.16; standing water and slush over 3 mm = RWYCC 2 model or the EASA polynomial, 0.05 above 0.85 VP; wet snow and dry snow over 3 mm = 0.16; compacted snow = 0.20 at or below -15 C, 0.16 warmer; ice = 0.07-0.08; wet ice = 0.05 or less (no certified value exists because RWYCC 0 means no operations).
- Typical numbers by class. Narrow-body jet, about 200 psi, fully modulating: wet 0.30 at 60 kt, 0.20 at 100 kt, 0.14 at 140 kt. Regional turboprop, about 100-125 psi, fully modulating: wet 0.34 at 60 kt, 0.22 at 100 kt. Light piston, 25-50 psi, no anti-skid: the 50 psi curve is the lowest tabulated (0.47 at 60 kt, 0.59 at 40 kt tire-to-ground) and the regulation gives no factor for unassisted braking; the only regulatory hint is the 0.30 on-off efficiency used when anti-skid is inoperative, so an attainable mu of roughly 0.3-0.5 times mu_max for an average pilot is an assumption, not a sourced value.
- Because all contaminant coefficients are defined for fully modulating anti-skid, a general-purpose add-on should store tire-to-ground maxima (table value / 0.80) and apply its own brake-control efficiency per aircraft: 0.80 modern airliner, 0.50 older quasi-modulating types, 0.30 on-off or failed.
- The 25.109(c) curve should be treated as the best case for "wet"; to reproduce accident-level conditions scale it by 0.5-0.7 in moderate or heavy rain, or slide toward the RWYCC 2 model as water depth approaches 3 mm (see sections 6 and 7).

### Gaps
- The consolidated CS-25 Amendment 28 text could not be opened (EASA site challenge; PDF above the fetch size limit). The EASA wording above is assembled from the Amendment 2 and Amendment 27 change documents, and the unchanged paragraphs are assumed still current.
- CS 25.109 was not read separately from EASA; it is assumed to carry the same polynomials as 14 CFR 25.109 (the EASA AMC text refers to "CS 25.109(c)" in exactly the same role).
- ESDU 71025/71026 (the source of the 25.109 curves) are paywalled and were not read; the texture-category and water-depth bands they contain are therefore not reproduced.
- The content and date of AC 25-7D Change 1 (and whether Change 2 is final) were not resolved; the wet-runway text quoted is from the 2018 base document.
- No primary source was found for braking friction of aircraft without anti-skid on wet or contaminated surfaces, nor for tire pressures below 50 psi in the 25.109 framework.
- Wet ice has no assigned coefficient in the FAA/EASA tables; 0.05 comes from ICAO Circular 329 and Boeing's poor/nil level.

## 2. Hydroplaning: critical speeds, depth and texture conditions, viscous and reverted-rubber types, decay of braking and side force, partial-hydroplaning modelling

### Takeaway
Dynamic hydroplaning onset is still certified as VP = 9 sqrt(p) (knots, psi) with braking cut to 0.05 above 0.85 VP, but NASA's own later figure for a non-rotating wheel is 7.7 sqrt(p), and NLR full-scale data put modern tires lower again (about 8.5 for modern bias, 7.5 for H-type, 6.9 for radial). It needs roughly 2.5-10 mm of fluid depending on tread and texture; viscous hydroplaning needs only a thin film on smooth or rubber-coated surfaces and reverted-rubber skids give wet-ice friction down to about 20 kt. Measured braking and side force fall progressively to near zero as V approaches VP, so a continuous decay function is better supported than the regulatory step.

### Cited Findings

#### Critical speed
- Derivation: hydrodynamic lift L = 0.5 rho V^2 S C_Lh; total hydroplaning when L/S equals tire bearing pressure, approximated by inflation pressure, so VP = sqrt(2 p / (C_Lh rho)); with C_Lh = 0.7 and water this gives VP = 9 sqrt(p) knots (p in psi) or 10.35 sqrt(p) mph — [NASA TN D-2056, eqs 2-5](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf) and [NLR-TP-2001-242, eqs 1-3](https://reports.nlr.nl/handle/10921/761)
- Validity stated by NASA: smooth or closed-pattern tread, or rib tread when fluid depth exceeds groove depth; three assumptions (bearing pressure = inflation pressure, fluid density near water, C_L = 0.7) — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Two NASA values for an unbraked tire on a flooded surface: spin-down (rotating tire) 9 sqrt(p) and spin-up (non-rotating tire, as at touchdown) 7.7 sqrt(p); "the lower hydroplaning spin-up speed ... represents the actual tire situation for aircraft touchdown on flooded runways" — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf)
- The 7.7 figure corresponds to C_Lh about 0.95 for a sliding tire against 0.7 for a rolling tire — [NLR-TP-2001-242](https://reports.nlr.nl/handle/10921/761)
- Footprint aspect ratio matters: VP = lambda sqrt(L_f/W_f) sqrt(p/rho), so short wide footprints hydroplane earlier; theoretical estimates for a 40x14 tire at 40 000 N were about 8 sqrt(p) bias-ply, 6.4 sqrt(p) radial-belted and 6 sqrt(p) type-H — [NLR-TP-2001-242, eq 6 and figure 1](https://reports.nlr.nl/handle/10921/761)
- Later NLR statement from full-scale data: modern bias ply about 8.5 sqrt(p), H-type about 7.5 sqrt(p), radial about 6.9 sqrt(p), "for a first estimation of the spin-down dynamic hydroplaning speed" — [NLR 2017 flooded-runway flight tests](https://reports.nlr.nl/handle/10921/1452)
- The two NLR sets disagree (6.4 against 6.9 for radial; 6 against 7.5 for H-type); the first is theory for one tire and load, the second a fit to test data — [NLR-TP-2001-242](https://reports.nlr.nl/handle/10921/761) and [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- Measured cases: Citation II, 22x8 type VII bias tires at 115 psi, 16.7 mm water, full hydroplaning at about 90 kt = 8.4 sqrt(p) — [NLR 2017](https://reports.nlr.nl/handle/10921/1452); business and commuter aircraft hydroplaned up to 20 % below 9 sqrt(p) — [NLR Giesberts 2001](https://reports.nlr.nl/handle/10921/788); Falcon-family maximum-drag speed 20-30 % below the formula, and wheel-speed-derived aquaplaning about 7 % below the maximum-drag speed, itself 10 % below theory (Saab 2000) — [CONTAMRUNWAY final report](https://trimis.ec.europa.eu/system/files/project/documents/contamrunway1.pdf)
- Regulatory use: VP = 9 sqrt(P) for contaminant drag, times 0.85 for the effect on wheel-to-ground friction; not a function of contaminant density because slush is compressed to act like a dense fluid — [EASA CS-25 Amendment 27 change information, AMC 25.1591 para 7.1.1](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Conflicting older Airbus formula with density: V_aquaplaning (kt) = 34 sqrt(P_T / sigma), P_T in kg/cm2, sigma = specific gravity — [Airbus, Getting to Grips with Aircraft Performance](https://www.skybrary.aero/sites/default/files/bookshelf/2263.pdf); flight tests found maximum-drag speed is not a function of specific gravity down to 0.5 — [CONTAMRUNWAY final report](https://trimis.ec.europa.eu/system/files/project/documents/contamrunway1.pdf)
- General-aviation handbook value: minimum dynamic hydroplaning speed = 8.6 sqrt(psi); 24 psi gives about 42 kt — [FAA Airplane Flying Handbook, chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf)
- Airliner order of magnitude: dynamic aquaplaning above 110-130 kt ground speed — [ICAO Circular 329, para 6.8.5](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)

#### Depth, tread and texture conditions
- Critical minimum fluid depth about 0.1 to 0.4 in (2.5-10 mm): smooth tread on smooth pavement needs least, rib tread on open-textured or transversely grooved pavement most; smooth belt tests hydroplaned at 0.02-0.09 in; a Meteor needed 0.17 in on smooth and 0.42 in on grooved runway; no upper depth limit found (still hydroplaning in 2 in) — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Handbook threshold: film "at least one-tenth of an inch deep" — [FAA Airplane Flying Handbook, chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf)
- The 1/8 in (3 mm) wet/contaminated boundary "is based on possibility of dynamic hydroplaning" — [FAA SAFO 19003](https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO19003.pdf)
- With enough macrotexture or deep circumferential grooves, complete dynamic hydroplaning normally does not occur unless depth exceeds what grooves and texture can drain — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- Hysteresis: wheels spin up again as much as 13 kt below the speed at which spin-down began, making landings and rejected take-offs worse than take-offs — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf); once started it "may remain a factor down to speeds significantly lower than that necessary to trigger it" — [ICAO Circular 329](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Tandem gear: front wheels spin down while rear wheels do not, because the front wheels reduce the depth the rear wheels meet — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Working definition in flight test: total dynamic hydroplaning when wheel speed is under 50 % of the dry value; other signs are bow-wave suppression and a peak in fluid drag — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)

#### Viscous and reverted-rubber hydroplaning
- Viscous (thin-film) hydroplaning needs a film estimated at under 0.01 in, matters for smooth tread on smooth pavement or rib tread on very smooth pavement, and can separate tire and pavement at speeds at least 35 % below the dynamic value — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Handbook wording: a film "no more than one-thousandth of an inch" on smooth asphalt or a rubber-coated touchdown area, which "can have the same friction coefficient as wet ice" — [FAA Airplane Flying Handbook, chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf)
- Damp smooth concrete gave traction "essentially as low as those obtained on wet ice" down to very low speed, while textured pavement removed most of the loss — [NASA TN D-4406](https://ntrs.nasa.gov/api/citations/19680010151/downloads/19680010151.pdf)
- Structure of the wet friction curve: the slope with speed is set by macrotexture and the magnitude by microtexture; smooth microtexture is believed responsible for most slippery wet runways (wear, invisible rubber build-up, fog seal) — [NLR 2025 micro-texture summary](https://reports.nlr.nl/handle/10921/1856)
- Reverted rubber: after a prolonged locked-wheel skid steam and reverted tread seal the footprint; very low friction "persists down to very low speeds", and with a non-rotating tire loss of cornering may matter more than loss of braking — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf)
- Locked-wheel track tests developed reversion and "extremely low friction coefficients ... down to speeds as low as 25 knots"; the condition "tends to make all runway surfaces smooth acting" — [NASA TN D-4406](https://ntrs.nasa.gov/api/citations/19680010151/downloads/19680010151.pdf)
- It often follows dynamic hydroplaning with brakes locked and can persist to 20 kt or less; the remedy is to release brakes and let the wheels spin up — [FAA Airplane Flying Handbook, chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf)

#### How braking and side force decay toward VP
- Three-zone footprint: zone 1 bulk water (dynamic), zone 2 thin film (viscous), zone 3 dry contact; "friction force is approximately equal to the dry runway friction force times the ratio of the contact area in zone 3 and the overall tyre-ground contact area" — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- DC-9 tire, 10 mm flood, new tread, track tests (digitised by eye): maximum braking mu about 0.36 at 40 kt, about 0.2 at 75 kt, near zero at the predicted 106 kt spin-down speed; damp surface 0.39 at 45 kt to 0.29 at 105 kt; natural rain 0.35 at 40 kt to 0.17 at 110 kt — [NASA TN D-8332, figure 19](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Same tests, maximum unbraked side-force coefficient on the flooded surface: about 0.15 at 48 kt, 0.09 at 75 kt, about zero at 100 kt (3 degree yaw); the 6 degree values were slightly lower, so the peak lay between 3 and 6 degrees — [NASA TN D-8332, figure 22](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Citation II on 16.7 mm water (digitised by eye): effective braking mu 0.23 at 49 kt, 0.20 at 54, 0.16 at 57, 0.12 at 60, 0.06-0.07 at 70-72, 0.04-0.05 at 73-75, 0.03 at 78, 0.04 at 81, 0.01 at 90, 0.03 at 93 kt; the same aircraft on a 0.4-1.3 mm wet runway gave about 0.38-0.46 at 14-58 kt and 0.24-0.36 at 76-112 kt; "above 80 kt only very low friction levels are found, similar to an icy runway" — [NLR 2017, figures 20-21](https://reports.nlr.nl/handle/10921/1452)
- Under hydroplaning the cornering capability "is very small and can be exceeded by the side forces produced ... by cross winds of as little as 9 knots" — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Standing water can degrade braking "in a matter of seconds, resulting in up to a 77-percent decrease in braking force", and cornering with it — [FAA AC 91-79B, para 3.6](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf)
- Above VP braked wheels locked immediately and stayed locked until pedal release; the locked-wheel crossover protection (dumps a wheel 50 % slower than its pair, active above 40 kt) did not help because both wheels spun down together — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)

### Inferences
- Hydroplaning speeds computed from the cited factors (knots):

| Tire pressure | 9 sqrt(p) | 0.85 x 9 sqrt(p) | 8.6 sqrt(p) | 7.7 sqrt(p) | 6.9 sqrt(p) radial |
|---|---|---|---|---|---|
| 24 psi (handbook light aircraft) | 44 | 37 | 42 | 38 | 34 |
| 29-35 psi (assumed light piston range) | 48-53 | 41-45 | 46-51 | 41-46 | 37-41 |
| 115 psi (Citation II) | 97 | 82 | 92 | 83 | 74 |
| 155 psi (B737-100 test aircraft) | 112 | 95 | 107 | 96 | 86 |
| 200 psi (narrow-body) | 127 | 108 | 122 | 109 | 98 |
| 225 psi (Falcon 2000) | 135 | 115 | 129 | 116 | 104 |

- A light piston aircraft touches down at or above its hydroplaning speed (about 40-50 kt); a regional turboprop at 80-125 psi is inside the band for most of the high-speed roll; a narrow-body on radial tires may be at or above 6.9 sqrt(p) = 98 kt for the first third of the roll even though the certified cut-off is 108 kt.
- A simple real-time representation consistent with the data: (1) gate on depth, no dynamic effect below about 2.5 mm on smooth surfaces or below about 3 mm plus effective groove/texture depth otherwise, full effect by about 10 mm; (2) pick VP per wheel = k sqrt(p), with k = 9 (old bias, rolling), 8.5 modern bias, 6.9 radial, and 7.7 or lower for a wheel that is not yet spinning; (3) scale wet friction by a decay factor of V/VP; (4) add hysteresis of about 13 kt before recovery; (5) below VP keep a floor of 0.03-0.05.
- Decay shape. The NASA track data at 10 mm are close to linear in speed: mu_brake about 0.58 (1 - V/VP) and mu_side about 0.29 (1 - V/VP) with VP = 106 kt. The NLR aircraft data at 16.7 mm are steeper: mu about mu_wet(V) (1 - (V/VP)^2)^2 with VP = 90 kt and a 0.03 floor reproduces the digitised points within about 0.03. These are my own fits, not published formulas.
- The certified RWYCC 2 model applied to the Citation II case (115 psi: 0.16 up to about 60 kt, 0.13-0.15 from 70 to 82 kt, then 0.05) overstates the measured friction by a factor of 2 to 3 between 60 and 82 kt; the test depth (16.7 mm) was above the 13-15 mm certification limit, so this is a worst-case comparison.
- Viscous hydroplaning can be represented without a depth threshold as a microtexture multiplier on the wet curve (1.0 sharp, about 0.5 for "slippery wet", toward wet-ice levels of 0.05-0.1 for rubber-coated or polished patches when wet), and reverted rubber as a latched state entered after a wheel has been locked for a few seconds above roughly 40-50 kt on a wet surface, giving mu about 0.05 and zero side force until the wheel is released and spins up.

### Gaps
- Horne's 1984/1986 aspect-ratio paper (ASTM STP 929) and the ESDU hydroplaning items were not available; the truck-tire formula often quoted from them is therefore not included.
- No primary source gives a quantitative friction value for reverted-rubber skids (only "extremely low", "as low as wet ice"), nor the lock duration needed to start it.
- No source was found that states a hydroplaning factor specifically for light-aircraft tires (6.00-6 class); the 8.6 handbook value is generic.
- The time needed for water pressure to build or collapse (dynamics of onset) was not found; hysteresis is documented only as a 13 kt speed offset.
- The digitised figure values should be re-read from the originals if used as formal validation targets.

## 3. Contaminant drag: displacement, spray impingement, dry-snow compression, specific gravities, depth limits, worked magnitudes

### Takeaway
EASA AMC 25.1591 (accepted by the FAA) gives a fully specified drag model: per-tire displacement drag 0.75 x 0.5 rho V^2 x b x d with a geometric tire-width expression, multipliers of 2.0 / 4 / 4.2 for dual, four-wheel bogie and six-wheel bogie units, a skin-friction spray term C_D = 8 L 0.0025 on the nose-wheel area, a roll-off above VP reaching zero at 1.6 VP, and separate compression-plus-displacement formulas for dry snow. Flight tests on small jets and commuters found real drag 10-50 % higher than this model at low and medium speed and the peak-drag speed 10-30 % lower.

### Cited Findings

#### Fluid contaminants (standing water, slush, wet snow)
- Total drag = displacement by tires + airframe impingement of spray — [EASA CS-25 Amendment 2 change information, AMC 25.1591 para 7.1](https://www.easa.europa.eu/en/downloads/1565/en)
- Single-wheel displacement drag, consistent units (rho = contaminant density, V = ground speed, d = depth, W = maximum tire width, delta = tire deflection from manufacturer load-deflection curves) — [AMC 25.1591 para 7.1.2.a](https://www.easa.europa.eu/en/downloads/1565/en):

```
D = C_D * 0.5 * rho * V^2 * S          S = b * d
b = 2 W [ (delta + d)/W - ((delta + d)/W)^2 ]^(1/2)
C_D = 0.75 for an isolated tyre below the aquaplaning speed VP
```
- The width expression applies for (delta + d)/W up to 0.5, and C_D for most aircraft tires lies between 0.70 and 0.80 — [NLR 2017 flooded-runway flight tests](https://reports.nlr.nl/handle/10921/1452); for (delta + d)/W of 0.5 or more the effective width equals the maximum tire width — [NLR-TP-99240](https://reports.nlr.nl/handle/10921/1131)
- Multiple wheels: typical dual-wheel unit 2.0 times single-wheel drag including interference; four-wheel bogie 4 times; six-wheel bogie 4.2 times (conservative); these factors include centre-spray impingement on gear structure below wheel height — [AMC 25.1591 para 7.1.2.b](https://www.easa.europa.eu/en/downloads/1565/en)
- Spray geometry: plumes generally rise at 10 to 20 degrees, varying considerably with speed and depth; a forward bow wave may matter if it strikes the airframe — [AMC 25.1591 para 7.1.3.a](https://www.easa.europa.eu/en/downloads/1565/en)
- Spray skin-friction drag as an equivalent displacement coefficient: C_D,spray = 8 x L x 0.0025, applied to the total nose-wheel displacement area (b x d x number of wheels), L = wetted fuselage length in feet behind the point where the top of the plume reaches the bottom of the fuselage; also usable for main-wheel spray on the rear fuselage with half of one main wheel's area per unit — [AMC 25.1591 para 7.1.3.b.2](https://www.easa.europa.eu/en/downloads/1565/en)
- Direct-impact drag must be added where spray hits structure at a normal angle; for small jets with wing-to-ground height under 2 m "the methods ... may not be conservative" — [AMC 25.1591 para 7.1.3.b](https://www.easa.europa.eu/en/downloads/1565/en)
- Above VP the drag falls to zero at lift-off; Figure 1 gives a factor on both displacement and spray coefficients versus V/VP: 1.0 up to about 1.0, then roughly 0.83 at 1.1, 0.58 at 1.2, 0.38 at 1.3, 0.23 at 1.4, 0.10 at 1.5 and 0 at 1.6 (digitised by eye) — [AMC 25.1591 para 7.1.4 and figure 1](https://www.easa.europa.eu/en/downloads/1565/en)
- Assumed specific gravities: water 1.0, slush 0.85, wet snow 0.5, dry snow 0.2 — [FAA AC 25-31, Table 3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf) and [EASA AMC 25.1592 Table 2](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Depth ranges to be covered (current EASA): water and slush more than 3 up to 15 mm; wet snow more than 3 up to 5 mm with drag ignored and more than 5 up to 30 mm with slush-type drag at 0.5; dry snow more than 3 up to 10 mm with drag ignored and more than 10 up to 130 mm — [EASA CS-25 Amendment 27 change information, AMC 25.1591 Table 1](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- FAA recommended maximum for slush and water is 1/2 in (13 mm) for take-off and landing because of spray impingement damage, engine ingestion and acceleration effects — [FAA AC 25-31, para 6.3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf) and [FAA AC 25-32, para 9.3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf)
- The FAA accepts the AMC 25.1591 drag methods; it recommends 50 % of reported depth for accelerate-stop, and for landing either no contaminant drag credit or at most the drag of 50 % of reported depth — [FAA AC 25-31, section 8](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf) and [FAA AC 25-32, section 9](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf)
- Origin of the coefficient: NASA track tests of a 32x8.8 tire at 59-104 kt found a parabolic rise with speed, near-linear rise with depth and agreement using drag coefficients of 0.70 to 0.75 — [NASA TN D-552](https://ntrs.nasa.gov/api/citations/20010057773/downloads/20010057773.pdf)
- ESDU items named as worked methods: 83042 (spray patterns), 98001 (skin-friction drag from spray), 90035 (fluid drag forces, withdrawn), Memoranda 95, 96 and 97 (97 withdrawn), 72008 (planing, withdrawn), plus NASA TP-2718 and ICAO Doc 10064 — [EASA CS-25 Amendment 27 change information, AMC 25.1591 section 9](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)

#### Dry snow (NLR method as adopted in AMC 25.1591, specific gravity 0.2)
- Per tire D = D_C + D_D, in newtons with d = snow depth (m), b = tire width at the surface (m, same expression as above), V_g = ground speed (m/s), R = tire radius (m) — [AMC 25.1591 para 7.2.1](https://www.easa.europa.eu/en/downloads/1565/en):

```
Tyre pressure > 100 psi:        D_C = 74000 b d      D_D = (56/R + 9/d) b d^2 V_g^2
Tyre pressure 50 to 100 psi:    D_C = 56000 b d      D_D = (52/R + 8/d) b d^2 V_g^2
```
- Dual tires simply add (no interference); on a bogie only the leading tires count; snow spray impingement is neglected — [AMC 25.1591 paras 7.2.2-7.2.4](https://www.easa.europa.eu/en/downloads/1565/en)
- General form for other densities: compressive strength sigma = sigma_i exp(-lambda r^2) with sigma_i = 1e6 N/m2, void ratio r = rho_i/rho - 1, rho_i = 920 kg/m3, lambda = 1.5 for natural snow (range 1-2); D_c = (b sigma_i rho_o h_o)/(rho_i sqrt(lambda)) x integral from u_f to u_o of exp(-u^2) du with u = sqrt(lambda)(rho_i/rho - 1); final depth h_f = h_o rho_o/rho_f — [NLR-TP-99240, eqs 4-7](https://reports.nlr.nl/handle/10921/1131)
- Final (compacted) snow density by tire pressure: under 150 kPa 450 kg/m3; 150-211 kPa 500; 211-350 kPa 550; 351-700 kPa 600; over 700 kPa 650 — [NLR-TP-99240, table 1](https://reports.nlr.nl/handle/10921/1131)
- Dynamic term: D_d = (b/2) h_o rho_o V_g^2 [ (1 - cos^2 a1 - (2/R) h_f cos a1 - h_f^2/R^2) ln(h_o/h_f) + (h_o - h_f)((2/R) cos a1 + 2 h_f/R^2) - (h_o^2 - h_f^2)/(2 R^2) ] — [NLR-TP-99240, eq 9](https://reports.nlr.nl/handle/10921/1131)
- Limits: snow depth not above tire radius; natural (not processed or blown) dry snow only; dynamic resistance peaks near 200 kg/m3 and compression resistance near 420 kg/m3 — [NLR-TP-99240](https://reports.nlr.nl/handle/10921/1131)
- The old AMJ 25X1591 treated snow like slush and gave almost no drag at low speed, which tests contradicted — [NLR-TP-99240](https://reports.nlr.nl/handle/10921/1131)

#### Validation against flight test
- Citation II, main wheels only, unbraked, 16.7 mm water (digitised by eye): about 3.2 kN at 54-60 kt, 4.7-5.1 kN at 71-74 kt, 6.0 kN at 82 kt, 6.4 kN at 90 kt, 6.1 kN at 93 kt; the AMC displacement model gives about 2.3 kN at 60 kt, 4.0 kN at 80 kt and a 5.1 kN peak at 90-95 kt; earlier tests at 11.3 mm gave 2.4 kN at 44 kt, 3.3 kN at 62 kt, 4.5 kN at 80 kt, 5.1 kN at 91 kt and 4.0 kN at 100 kt — [NLR 2017, figure 22](https://reports.nlr.nl/handle/10921/1452)
- The model under-predicts because impingement, especially the bow wave striking the wing, is not in it — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- Business and commuter aircraft: total measured precipitation drag 15-40 % above AMJ 25X1591; main-gear-only drag about 50 % above; flap setting and closing wheel wells made no significant difference — [NLR Giesberts 2001](https://reports.nlr.nl/handle/10921/788)
- Project conclusion: the AMJ "is not applicable as it is to small and commuter aircraft"; it underestimates drag at low speed and overestimates it at high speed; flight tests 10-30 % above the AMJ; drag is not linear in depth for the Saab 2000 but linear up to 20 mm for Falcons; the equivalent-water-depth idea holds down to specific gravity 0.5 — [CONTAMRUNWAY final report](https://trimis.ec.europa.eu/system/files/project/documents/contamrunway1.pdf)
- Dry snow, Citation II, 40 mm at 120-125 kg/m3 (digitised by eye): about 1.15 kN at 21 kt, 1.25-1.5 kN at 37 kt, 1.8 kN at 67 kt, 1.8-2.0 kN at 86-88 kt; the NLR method gives 0.93 kN at rest rising to 2.4 kN at 110 kt — [NLR-TP-99240, figure 8](https://reports.nlr.nl/handle/10921/1131)
- Snow conclusions: drag is substantial at low speed, rises less with speed than in water, no hydroplaning occurs in dry snow and the spray stays near the ground — [NLR Giesberts 2001](https://reports.nlr.nl/handle/10921/788)

### Inferences
- Worked slush magnitudes (my calculation; AMC 7.1.2, 7.1.3.b.2 and Figure 1; slush 850 kg/m3; C_D 0.75; tire deflection assumed 32 % of section height; spray term on nose wheels only; assumed tire sizes: light piston 6.00-6 mains and 5.00-5 nose at 29 psi; turboprop dual 34x10 mains and 450x190 nose at 115 psi; narrow-body dual 46x17 mains and 30x8.8 nose at 200 psi; wetted lengths 16, 66 and 80 ft). Total drag in newtons and as deceleration:

| Aircraft (mass) | Depth | 60 kt | 100 kt | 140 kt |
|---|---|---|---|---|
| Light piston (1 100 kg, VP 48 kt) | 6 mm | 430 N, 0.040 g | beyond 1.6 VP, zero | zero |
| Light piston | 13 mm | 970 N, 0.090 g | zero | zero |
| Regional turboprop (21 500 kg, VP 97 kt) | 6 mm | 3 500 N, 0.016 g | 9 100 N, 0.043 g | 3 100 N, 0.015 g |
| Regional turboprop | 13 mm | 7 700 N, 0.037 g | 20 100 N, 0.096 g | 6 900 N, 0.033 g |
| Narrow-body jet (64 500 kg, VP 127 kt) | 6 mm | 5 100 N, 0.008 g | 14 200 N, 0.022 g | 23 000 N, 0.036 g |
| Narrow-body jet | 13 mm | 11 300 N, 0.018 g | 31 400 N, 0.050 g | 51 100 N, 0.081 g |

- For the narrow-body at 13 mm and 100 kt the split is about 16.9 kN main displacement, 4.6 kN nose displacement and 9.9 kN nose spray skin friction; spray is therefore roughly a third of the total and cannot be dropped.
- Below hydroplaning speed the light aircraft values are larger than they look: at 40 kt in 13 mm slush the same formula gives roughly 0.07-0.08 g, a large fraction of a light piston's take-off acceleration.
- Worked dry-snow magnitudes from the AMC formulas (leading tires only): narrow-body 3.9-5.3 kN (0.006-0.008 g) in 25 mm and 8.2-11.8 kN (0.013-0.019 g) in 50 mm between 30 and 100 kt; turboprop 2.6-3.7 kN (0.012-0.018 g) and 5.4-8.3 kN (0.026-0.039 g); light piston about 0.7-1.0 kN (0.06-0.10 g) in 25 mm and 1.4-2.5 kN (0.13-0.23 g) in 50 mm. The light-aircraft numbers use the 50-100 psi coefficients below their stated pressure range, so they are indicative only.
- Check of my implementation: with two 22x8 tires, 32 % deflection and 16.7 mm water the displacement formula gives 4.0 kN at 80 kt, matching NLR's own calculated curve, so the assumed deflection is reasonable.
- To match flight test rather than certification, multiply the modelled drag by about 1.3-1.5 below VP for small aircraft and place the drag peak at 0.7-0.9 of 9 sqrt(p).
- Real-time simplification: precompute per gear unit K = C_D x factor x b(d) x d and evaluate D = 0.5 rho V^2 K f_H(V/VP); b changes by only a few per cent between 6 and 13 mm, so drag is nearly linear in depth and in specific gravity.

### Gaps
- ESDU 83042, 90035, 98001, 05011 and 10015 are paywalled; their spray-angle and drag charts were not read, so plume height and width versus speed (needed for a visual spray model) are not given here.
- The angle a1 in the NLR dynamic snow term is defined only in a figure; I read it as the half-footprint angle (sin a1 = footprint length / 2R), which should be confirmed against the AIAA Journal of Aircraft paper.
- No tire load-deflection data were retrieved; the 32 % deflection and all tire sizes and pressures in the worked table are assumptions.
- No drag model or data were found for wet snow distinct from slush, or for slush with specific gravity below 0.5.
- The direct-impact spray drag term has no closed form in the AMC and is not included in the worked numbers.

## 4. Lateral behaviour: cornering force versus yaw angle, combined slip, cornering versus braking mu, nose-wheel steering, weathervaning and reverse thrust, crosswind limits

### Takeaway
A verified empirical tire law exists for side force: F = mu F_z (phi - 4/27 phi^3) with phi = N psi / (mu F_z), saturating at phi = 1.5, where the cornering power N comes from a NACA formula in tire width, diameter, deflection and pressure. On wet and flooded surfaces the available side-force coefficient falls with speed like braking mu and reaches zero at the hydroplaning speed; braking consumes it (down 25-50 % at peak braking, 75 % at slip 0.3 on dry, about 100 % on flooded, zero at lock). Crosswind guidelines per runway condition are not certified values but come from manufacturer simulation and operator practice, for example 40 / 40 / 20 / 35 / 17 kt for a 737 on dry / wet / standing water or slush / snow / ice.

### Cited Findings

#### Side force versus yaw angle
- Empirical law for vertical deflections up to about rated deflection, psi = yaw angle, N = cornering power, mu_psi = yawed-rolling friction coefficient, F_z = vertical load — [NACA TN-4110, eqs 79-81](https://ntrs.nasa.gov/api/citations/19930084870/downloads/19930084870.pdf):

```
F_psi / (mu_psi F_z) = phi - (4/27) phi^3     for phi <= 1.5
F_psi / (mu_psi F_z) = 1                      for phi >= 1.5
phi = N psi / (mu_psi F_z)
F_y = F_psi cos(psi)   (force normal to the direction of motion)
```
- Cornering power for type I, III and VII tires, p = inflation pressure, p_r = rated pressure, w = tire width, d = outside diameter, delta = vertical deflection — [NACA TN-4110, eq 82](https://ntrs.nasa.gov/api/citations/19930084870/downloads/19930084870.pdf):

```
N / [C_c (p + 0.44 p_r) w^2] = 1.2 (delta/d) - 8.8 (delta/d)^2     for delta/d <= 0.0875
N / [C_c (p + 0.44 p_r) w^2] = 0.0674 - 0.34 (delta/d)             for delta/d >= 0.0875
C_c per radian (per degree): type I 63 (1.1), type III 69 (1.2), type VII 57 (1.0)
```
- Accuracy of the cornering-power fit is about 20 % for type VII tires and poorer for types I and III; cornering power rises with deflection to a maximum then falls, and rises about linearly with pressure — [NACA TN-4110](https://ntrs.nasa.gov/api/citations/19930084870/downloads/19930084870.pdf)
- Measured maximum unbraked side-force coefficients, DC-9 40x14 main tire, new tread, 50 to 100 kt (digitised by eye): dry 0.32 to 0.29 at 3 degrees and 0.43 to 0.40 at 6 degrees; damp 0.25 to 0.21 and 0.37 to 0.35; flooded (10 mm) 0.15 at 48 kt, 0.09 at 75 kt and zero near 100 kt at 3 degrees, 0.13 / 0.07 / zero at 6 degrees — [NASA TN D-8332, figure 22](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Worn tread makes the side-force coefficient fall faster with speed on wet surfaces — [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Free-rolling side-force coefficient on a wet surface was about equal to dry at 8.7 kt and about half of dry at 26 kt (smooth automobile tire, 30 psi); the maximum free-rolling side-force coefficient equalled the maximum drag-force coefficient — [NASA TN D-4602](https://ntrs.nasa.gov/api/citations/19680015841/downloads/19680015841.pdf)
- Order of magnitude: on wet and contaminated runways tire side forces "can be reduced by 50-90 %" compared with dry — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)
- On snow and ice the friction-speed gradient of braked or yawed rolling tires is about zero, and tire size, load and pressure effects are minimal — [Horne 1990, reproduced in AIBN SL 2011/10 Appendix G figure 7](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)

#### Combined braking and cornering
- At the slip giving maximum braking, the side-force coefficient was still at least about 75 % of its free-rolling value on dry and about 50 % on wet; it then dropped rapidly to about zero at full skid — [NASA TN D-4602](https://ntrs.nasa.gov/api/citations/19680015841/downloads/19680015841.pdf)
- Under anti-skid braking at 75 kt and 6 degrees yaw: maximum drag coefficient slightly over 0.55 dry and never above 0.2 flooded; side coefficient about 0.4 dry and 0.2 flooded; braking cut the side-force coefficient by about 75 % at slip ratio 0.3 on dry and to a negligible value at that slip on the flooded surface — [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Yaw reduces available braking: on dry the maximum drag coefficient dropped from about 0.7 unyawed to about 0.6 at 45 kt and 0.45 at 75-100 kt with 6 degrees yaw; the drop was smaller on damp and not significant on flooded (digitised by eye) — [NASA TN D-8332, figure 20](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Boeing simulation for the NTSB: on a wet runway an 8 degree drift angle reduces the maximum braking friction coefficient by about 24 % — [NTSB final report DCA19MA143](https://data.ntsb.gov/carol-repgen/api/Aviation/ReportMain/GenerateNewestReport/99367/pdf)
- Friction-circle statement: any increase in cornering friction is gained at the expense of longitudinal braking friction; with poor braking action a pilot holding the centreline in crosswind has little left for braking — [AIBN SL 2011/10, Appendix J](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- "Tire cornering limitations can reduce wheel braking capability. As a result, crosswind limits can become a dominant factor" — [FAA AC 91-79B, para 3.10](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf)

#### Steering, weathervaning and reverse thrust
- Rudder pedals steer the nose wheel to about 7-10 degrees; large abrupt inputs can skid the nose wheel and reduce grip — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)
- For certification a wet runway "may be simulated by using a nose wheel free to caster on a dry runway"; the applicant must show no exceptional skill is needed to keep directional control on a wet runway with a 10 kt crosswind from the most adverse direction, with symmetric braking and without modulating brakes or reversers — [FAA AC 25-7D, para 4.3.7.10.6](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Reverse thrust mechanism: when the aircraft weathervanes into wind the reverse-thrust component perpendicular to the centreline adds to the crosswind force and pulls the aircraft downwind; tire side forces are too low to resist, and recovery needs brakes released, reverse deselected or even forward thrust — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)
- In a crosswind with hydroplaning the aircraft simultaneously weathervanes into the wind and slides downwind — [FAA Airplane Flying Handbook, chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf)
- Reverse thrust can also disturb airflow over the rudder and fin and "may even reduce directional controllability in combinations of crosswinds and low friction conditions"; procedures may set a speed to reduce reverse to idle — [FAA AC 25-31, para 9.6](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf)
- Asymmetric reverse (one reverser inoperative) yawed a 737-800 on a flooded runway, with drift angles up to 8 degrees — [NTSB final report DCA19MA143](https://data.ntsb.gov/carol-repgen/api/Aviation/ReportMain/GenerateNewestReport/99367/pdf)
- Anti-skid can become erratic below about 10 kt and affect directional control — [ICAO Circular 329, para 6.24](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)

#### Crosswind limits by runway condition
- Only a demonstrated crosswind on a dry runway is required; wet and contaminated values are advisory, so operators differ — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)
- Boeing landing crosswind guidelines (knots, derived from piloted simulation in the 757 engineering simulator and analysis, not flight test) — [NLR-TP-2001-217, table 3](https://reports.nlr.nl/handle/10921/759):

| Runway condition | 737 | 747 | 757 | 767 | 777 |
|---|---|---|---|---|---|
| Dry | 40 | 36 | 40 | 40 | 45 |
| Wet | 40 | 32 | 40 | 40 | 40 |
| Standing water / slush | 20 | 20 | 20 | 20 | 20 |
| Snow, no melting | 35 | 25 | 35 | 35 | 35 |
| Ice, no melting | 17 | 15 | 17 | 17 | 17 |

- NLR doubted such simulator-derived values because simulator ground models are usually not good enough and results are optimistic in most cases — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)
- Operator example (737, 2004, gusts included; read from a rotated scan, so treat as approximate): dry 35 kt; wet 30 kt; contaminated with braking action good (0.40 or more) 30 kt; medium (0.30) 17.5 kt; poor (0.20) 5 kt — [AIBN SL 2011/10, Appendix H](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- A diagonal-braked vehicle stopping-distance ratio was shown to permit "realistic calculation of crosswind limitations"; the USAF publishes crosswind limits against runway condition reading in every flight manual — [NASA TN D-6098](https://ntrs.nasa.gov/api/citations/19710002760/downloads/19710002760.pdf)
- Manufacturers are asked to give maximum recommended crosswinds for each runway condition code and may derive them by simulation — [EASA CS-25 Amendment 27 change information, AMC 25.1592 para 6.3](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Statistics: crosswind accidents in the ground roll were 3.5 times more likely on wet or contaminated runways; ICAO's 15 kt noise-preferential-runway crosswind limit has no documented derivation — [NLR-TP-2001-217](https://reports.nlr.nl/handle/10921/759)

### Inferences
- Per-wheel lateral model for 30-60 Hz: compute slip angle from wheel-plane velocity, phi = N psi / (mu_y F_z), F_y = mu_y F_z (phi - 4 phi^3 / 27) clipped at phi = 1.5; take mu_y = k_y x (tire-to-ground braking maximum for the surface and speed), with k_y about 1.0 on dry and damp (NASA: side maximum about equal to drag maximum) and about 0.5 on flooded surfaces (0.15 against 0.31 at 48 kt in the DC-9 data), going to zero at VP.
- Implied dry cornering stiffness from the DC-9 data is about 0.1 per degree of yaw at 3 degrees (0.32 / 3), so saturation on dry needs roughly 8-12 degrees; on ice (mu 0.07) saturation is reached at under 1 degree, which is why directional control collapses.
- Combining with braking: the strict ellipse F_y,avail = F_y,max sqrt(1 - (F_x/F_x,max)^2) is consistent with the Boeing figure (24 % braking loss at 8 degrees drift implies about 65 % of side capacity in use) but understates what is left at peak braking (50-75 % measured). A slip-based reduction fits the track data better: multiply F_y by about (1 - s/s_lock)^n with the wet curve steeper than the dry one, 0.25 remaining at s = 0.3 on dry, about zero at s = 0.3 on flooded, zero at lock. This is my fit.
- Crosswind limits can be generated inside the simulator rather than tabulated: the limit is where required lateral tire force (aerodynamic side force and yawing moment at the crab or drift angle, plus the sideways reverse-thrust component, plus asymmetric braking) equals the available combined-slip side force on main and nose wheels. The Boeing and operator tables then serve as plausibility checks (roughly 35-40 kt at mu about 0.4, 17-20 kt at 0.1, 5-17 kt at 0.05-0.07).
- Nose-wheel steering should lose authority in proportion to nose-gear load times mu_y; treating the nose wheel as free-castering on RWYCC 3 and below matches the certification convention.
- Typical side capacity at 60 kt, as side force / weight on wheels: dry 0.4-0.6 for all classes; wet smooth about 0.3 (jet) to 0.4 (low-pressure tires); flooded 0.1 or less and zero above VP, which for a light piston is already the case at touchdown speed; ice 0.05-0.08.

### Gaps
- No published aircraft-tire side-force data on snow or ice were retrieved (only the Horne statement that it behaves like braking friction and is speed independent).
- NACA TN-4110 covers 1950s bias tires; radial-tire cornering data (NASA TM-2003-212415, SAE papers) could not be located in the report server search, so the cornering-power formula is unverified for modern radials.
- Airbus crosswind recommendations per runway condition code and the Airbus Safety First articles on lateral excursions and reverse thrust were not retrieved (search quota exhausted).
- No quantitative source was found for the magnitude of the reverse-thrust side-force component or rudder blanking; these must come from each aircraft's thrust and geometry.
- ESDU cornering items and ICAO Doc 10064's crosswind chapter were not accessible.

## 5. Tire and brake modelling for a per-frame real-time implementation: mu-slip curves, torque-limited versus friction-limited braking, wheel spin-up, anti-skid cycling

### Takeaway
The FAA flight test guide itself publishes a normalised mu-slip relation (rising cubic to the optimal slip, then linear to 50 % at lock), which with a surface-dependent mu_max, a brake torque limit and one wheel-inertia state per wheel is enough for a credible model. Anti-skid can be represented either by the efficiency factors (0.30 / 0.50 / 0.80, up to 0.92) or by explicit cycling; measured systems achieved 0.83 of available friction on dry and 0.65 on wet. Wheel spin-up at touchdown on flooded runways is delayed until speed falls to about 7.7 sqrt(p), which stalls spoiler, reverser and brake logic that depends on wheel speed.

### Cited Findings

#### Mu-slip relation
- Wheel slip ratio WSR = 1 - wheel speed / ground speed; with OPS the optimal slip ratio, instantaneous efficiency (fraction of maximum friction) is — [FAA AC 25-7D, figure 4-9](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf):

```
WSR < OPS:   efficiency = 1.5 (WSR/OPS) - 0.5 (WSR/OPS)^3
WSR = OPS:   efficiency = 1.0
WSR > OPS:   efficiency = 0.5 [ 1 + (1 - WSR)/(1 - OPS) ]
```
- The optimal slip varies during a stop and must be substantiated from brake-force and slip time histories; sampling of at least 16 per second for wheel and ground speed gives acceptable fidelity — [FAA AC 25-7D, para 4.3.7.6.11](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Brake force from torque: F_b = (T_b + alpha I)/R_tire, with T_b brake torque, alpha wheel angular acceleration, I wheel and tire inertia — [FAA AC 25-7D, para 4.3.7.6.10](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Example slip magnitude: a slip of 0.15 at 50 kt is a sliding velocity of 7.5 kt — [AIBN SL 2011/10, Appendix J](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- Burckhardt form used in an aircraft braking-control study (Piaggio P180 class): mu(s) = b1 (1 - exp(-b2 s)) - b3 s, with dry asphalt (1.2801, 23.99, 0.52), wet asphalt (0.857, 33.822, 0.347), snow (0.1946, 94.129, 0.0646); optimal slip on the wet curve 0.13; wheel dynamics J d(omega)/dt = r F_x - T_b — [arXiv 2211.10336](https://arxiv.org/pdf/2211.10336)
- For small slip the braking force rises linearly with slip ratio — [NACA TN-4110](https://ntrs.nasa.gov/api/citations/19930084870/downloads/19930084870.pdf)

#### Torque-limited versus friction-limited braking
- When wheel load is high on a good surface the tire-ground friction force exceeds what maximum brake torque can produce, so braking is torque limited; when load or mu_max falls the friction force drops below torque capability and full pressure would lock the wheel, which is what anti-skid prevents — [ICAO Circular 329, paras 6.20-6.21](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Maximum torque depends on disc number and diameter and applied pressure, and varies with brake temperature and speed — [ICAO Circular 329, para 6.19.1](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- An on-off system on a dry runway can become torque limited late in the stop and stop cycling — [FAA AC 25-7D, para 4.3.7.4.6](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Brake fade from heat can lower derived braking coefficients by 30-40 % and is unrelated to the runway — [NLR 2024 AIAA review](https://reports.nlr.nl/handle/10921/1737)
- Airplane braking coefficient is defined as stopping force from wheel brakes divided by (weight minus lift) and is always lower than the main-wheel coefficient because unbraked nose wheels carry load; the two converge on slippery surfaces — [NLR 2024 AIAA review](https://reports.nlr.nl/handle/10921/1737)

#### Anti-skid behaviour
- On-off: full metered pressure until lock is sensed, then full release until spin-up; deep, frequent skids, more so on wet. Quasi-modulating: pressure released when wheel deceleration exceeds a preset value, reapplied lower and ramped; performs well on dry but can behave like on-off on wet. Fully modulating: pressure change proportional to the rate of going into or out of the skid, small variations about a high average — [FAA AC 25-7D, para 4.3.7.4](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- The classification and the 0.3 / 0.5 / 0.8 values come from SAE AIR1739 — [FAA AC 25-7D, para 4.3.7.4.1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Efficiency ranges from 0.3 for on-off to around 0.9 for modern digital systems — [ICAO Circular 329, para 6.23](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf); fully modulated systems can exceed 90 % even on flooded runways, 92 % being the regulatory ceiling — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- Measured on a DC-9 velocity-rate system: ratio of achieved to available friction 0.75-0.95 (mean 0.83) on dry and 0.4-0.8 (mean 0.65) on damp, flooded and rain-wet surfaces; stopping power on dry more than twice that on wet — [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- A 1970s analog system (Hydro-Aire Mark III) is within 5 % of newer digital systems — [FAA working group report 2019](https://www.faa.gov/sites/faa.gov/files/2022-05/508.2019_07_18_ABTWG_WhitePaperFINAL-FAA_HE_PG_7-22-2019.pdf)
- Cycling rates seen on a C-141A: about 0.5 cycle per second on a dry porous friction course and about 3.5 cycles per second on a wet, low-friction concrete runway — [NASA TN D-6098, figure 6](https://ntrs.nasa.gov/api/citations/19710002760/downloads/19710002760.pdf)
- Transition from dry to flooded pavement produced locked-wheel skids until the system responded — [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Anti-skid only relieves pilot-metered pressure; under severe hydroplaning it can lose its reference speed and the wheels stay locked until pedals are released; some aircraft use inertial ground speed or the rear bogie wheels as reference — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- "Anti-skid systems are effective only if wheel spin exists" — [ICAO Circular 329, para 6.25](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Brake application before full spin-up gives the system a wrong ground-speed reference and degrades control — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf)

#### Wheel spin-up and dependent system logic
- On a flooded track surface a non-rotating tire did not spin up after touchdown until carriage speed fell to about 93 kt — [NASA TM-85652, figure 7 text](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf)
- A320 logic as documented in 1993: ground spoilers extend if both main gear oleos are compressed (6 300 kg needed per strut) or wheel speed exceeds 72 kt on both main gears; reversers need both struts compressed; brakes are available once wheel speed on both gears exceeds 0.8 of the reference speed — [Warsaw A320 accident report, section 1.6.3](https://rvs-bi.de/publications/Incidents/DOCS/ComAndRep/Warsaw/warsaw-report.html)
- In that accident spoilers and reversers were delayed about 9 seconds after first touchdown and wheel brakes a further 4 seconds or so, on a water-covered runway — [Warsaw A320 accident report](https://rvs-bi.de/publications/Incidents/DOCS/ComAndRep/Warsaw/warsaw-report.html)
- 737-800 example: unarmed speedbrakes deployed about 4 seconds after touchdown, triggered by moving a thrust lever into reverse idle after main-gear tire spin-up, about 3 seconds later than armed deployment — [NTSB final report DCA19MA143](https://data.ntsb.gov/carol-repgen/api/Aviation/ReportMain/GenerateNewestReport/99367/pdf)
- 737-700 normal case: spoilers deployed and autobrakes applied within about 1.2 seconds of touchdown — [NTSB AAR-07/06](https://www.ntsb.gov/investigations/AccidentReports/Reports/AAR0706.pdf)
- Certification timing allowances: at least 1 second per pilot action after nose-gear touchdown, demonstrated time with no added delay for automatic devices; air distance 7 seconds at 98 % of approach speed with touchdown at 96 % — [FAA AC 25-32, paras 8.2.4 and 8.3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf)

### Inferences
- Minimal per-wheel model: state omega; ground force F_x = mu_max(surface, V, p) x eta(WSR, OPS) x F_z using the AC 25-7D relation; wheel equation I d(omega)/dt = F_x R - T_brake - rolling terms; T_brake = min(commanded, torque limit). Torque-limited and friction-limited regimes then emerge naturally, as does lock-up when the pilot or a crude controller over-brakes.
- At 30-60 Hz the wheel-speed state is stiff near peak friction. Two workable simplifications: sub-step the wheel equation a few times per frame, or skip wheel dynamics for anti-skid aircraft and apply F_x = min(torque-limited force, efficiency x mu_max x F_z) with efficiency by system type, reserving explicit slip only for touchdown spin-up and for aircraft without anti-skid.
- Peak-slip values implied by the Burckhardt sets: about 0.17 dry, 0.13 wet, 0.06 snow, with locked-wheel friction about 65 % of peak (0.76 / 1.17 dry; 0.51 / 0.80 wet; 0.13 / 0.19 snow). These are road-vehicle parameters reused in an aircraft study; only their shape should be reused, rescaled to the aircraft mu_max of section 1. The AC 25-7D relation fixes locked-wheel friction at 50 % of peak.
- Spin-up on touchdown: use a spin-up friction that goes to zero when V exceeds about 7.7 sqrt(p) (or lower for radials) on water deeper than about 3 mm, so wheels stay stopped until the aircraft slows. For 200 psi this is 109 kt, below a typical 130-140 kt touchdown ground speed, so spoiler logic keyed to wheel speed (72 kt class thresholds) must wait for weight-on-wheels instead; for a light piston at 30 psi it is about 42 kt.
- For GA aircraft with no anti-skid, pilot braking beyond peak slip should lock the wheel, drop friction to the sliding value and remove side force; on wet surfaces this is also the entry into the reverted-rubber state of section 2.
- Typical parameters still needed per class (not sourced here): wheel and tire inertia, maximum brake torque, rolling radius. Rolling resistance can default to 0.01-0.02 of load.

### Gaps
- No published Pacejka Magic Formula parameter set for an aircraft tire was verified. Leads that could not be opened (access refused): Wood, Blundell and Sharma's low-parameter aircraft tire model and the Bristol/GARTEUR ground-manoeuvre tire model with load-dependent F_y,max and optimal slip angle.
- Brush-model treatments and textbook material (Pacejka, Wong, Gillespie, Currey) were not consulted; nothing in these notes depends on them.
- SAE AIR1739 is paywalled; anti-skid classification is taken from AC 25-7D's summary of it.
- No primary data were found for optimal slip ratio of aircraft tires on ice or snow, or for spin-up time on dry runways.
- Current A320 and 737 ground-spoiler and autobrake logic was not checked against manufacturer manuals; the A320 logic quoted is the 1993 standard and was changed after that accident.

## 6. Validation data: flight-test braking coefficients, CRFI, landing-distance factors, ground-device correlation, quantified overruns

### Takeaway
There is enough published data to build regression tests: aircraft braking coefficients on wet and flooded surfaces (NLR Citation II, NASA DC-9 tire), on snow and ice (NASA 737/727: 0.21-0.12 compacted snow, 0.055-0.010 ice), the Canadian relation mu_recommended = 0.40 CRFI + 0.02 with CRFI ranges per surface, the FAA landing distance factors per runway condition code, and several accidents with reconstructed friction (wheel braking coefficient 0.04-0.09 for a 737-800 on a flooded ungrooved runway). Authorities agree that ground friction devices do not predict aircraft braking reliably outside compacted snow and ice.

### Cited Findings

#### Flight and track test results
- Citation II wet, flooded and dry values and DC-9 tire values are listed in sections 1 and 2 — [NLR 2017](https://reports.nlr.nl/handle/10921/1452) and [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Worn tread (0.5 mm grooves) against new on the DC-9 tire (digitised by eye): no change on dry; damp 0.37 at 50 kt, 0.23 at 75 kt, 0.16 at 100 kt against a new-tread line of 0.39 to 0.30; flooded 0.21 at 50 kt, 0.07-0.10 at 75 kt, 0.08 at 100 kt — [NASA TN D-8332, figure 21](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- 737 and 727 effective friction coefficients: compacted snow 0.21 (excellent braking action level) to 0.12 (poor); ice 0.055 to 0.010; ground-vehicle estimates were within 0.1 of aircraft values on wet (except some rain-wet data), snow and ice — [NASA TP-2917](https://ntrs.nasa.gov/api/citations/19900006586/downloads/19900006586.pdf)
- C-141A stopping-distance ratio relative to dry: packed dry snow 3.71; glazed ice and dry snow 3.51; packed snow and ice 3.31, 3.20 and 2.25 at three bases; dry packed snow and ice 2.82; patchy ice and snow 2.39; patchy packed snow and ice 2.27; patchy snow and ice 1.84; patchy slush 1.75 — [NASA TN D-6098, table II](https://ntrs.nasa.gov/api/citations/19710002760/downloads/19710002760.pdf)
- 737-100 test configuration for the winter programme: 40x14 type VII mains at 155 psi, 24x7.7 nose tires at 135 psi, 75 000-85 000 lb, brake application from 110 kt down to 25 kt; speed mattered less on snow and ice than on wet — [NASA TM-110482](https://ntrs.nasa.gov/api/citations/19970000907/downloads/19970000907.pdf)
- Other test tire pressures: Citation 550 mains 115 psi, Falcon 2000 mains 225 psi — [NLR 2024 AIAA review](https://reports.nlr.nl/handle/10921/1737)
- In winter programme tests the airplane braking coefficient was about constant with ground speed on winter contaminants — [AIBN SL 2011/10, Appendix G](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)

#### Canadian Runway Friction Index
- CRFI is the averaged reading of an electronic recording decelerometer in a vehicle braked to lock-up from 50 km/h; it is not reported for wet-only surfaces, slush alone or loose snow deeper than 25 mm — [ICAO Circular 329, Appendix on CRFI](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Minimum recommended aircraft braking coefficient: Mu_rec = 0.40 x CRFI + 0.02, drawn below at least 95 % of 275 aircraft test runs — [ICAO Circular 329](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Correlation of mean aircraft braking coefficient with CRFI: R = 0.94 (R2 = 0.89), though the Norwegian investigators doubted its general applicability — [AIBN SL 2011/10, Appendix G](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- Tables were built from Falcon 20 and Dash 8 data and considered applicable to jets and turboprops generally; a better anti-skid does better, and "an aircraft without an anti-skid system would exceed the CRFI table predictions" — [ICAO Circular 329](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Worked example: unfactored dry landing distance 3 000 ft becomes 5 910 ft without reversers and 5 340 ft with reversers at CRFI 0.40, and 6 860 ft and 5 950 ft at CRFI 0.27 — [ICAO Circular 329](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- CRFI ranges by surface (95 % interval): bare ice 0.07-0.22; sanded ice 0.19-0.35; bare packed snow 0.12-0.31; sanded packed snow 0.23-0.47; loose snow on pavement 0.16-0.76 at 3 mm or less and 0.21-0.39 at 3-25 mm; loose snow on ice 0.08-0.27 and 0.12-0.25; loose snow on packed snow 0.12-0.31 and 0.19-0.37 — [NTSB AAR-07/06, figure 7 (from Transport Canada)](https://www.ntsb.gov/investigations/AccidentReports/Reports/AAR0706.pdf)
- Horne's snow and ice correlation: aircraft effective mu = 0.2 mu_T + 0.7143 mu_T^2, mu_T = friction tester or decelerometer reading — [AIBN SL 2011/10, Appendix G figure 7](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)

#### Ground devices versus aircraft
- FAA position: friction-measuring equipment values are no longer used for reporting "because joint industry and multi-national government tests have not established a reliable correlation" with airplane braking — [FAA SAFO 19001](https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO19001.pdf)
- EASA position: there is no correlation at present between aircraft stopping capability and ground friction measuring devices — [EASA CS-25 Amendment 27 change information, AMC 25.1591 para 7.3.3](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Legacy ICAO scale: measured 0.40 and above good; 0.39-0.36 medium to good; 0.35-0.30 medium; 0.29-0.26 medium to poor; 0.25 and below poor — [NTSB AAR-07/06, table 4](https://www.ntsb.gov/investigations/AccidentReports/Reports/AAR0706.pdf)
- A conservative Norwegian mapping: device reading 0.40 = airplane coefficient 0.20; 0.30 = 0.10 jet, 0.15-0.17 propeller; 0.20 = 0.05 jet, 0.10-0.12 propeller — [AIBN SL 2011/10, Appendix G table 4](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)

#### Landing distance factors by runway condition code
- Multipliers on unfactored dry flight-manual landing distance, including a 15 % margin — [FAA AC 91-79B, table 3-1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf):

| | 6 dry | 5 grooved/PFC | 5 smooth | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|---|---|
| Turbojet, no reverse | 1.67 | 2.3 | 2.6 | 2.8 | 3.2 | 4.0 | 5.1 |
| Turbojet, with reverse | 1.67 | 1.92 | 2.2 | 2.3 | 2.5 | 2.9 | 3.4 |
| Turboprop (ground-idle credit) | 1.67 | 1.92 | 2.0 | 2.2 | 2.4 | 2.7 | 2.9 |
| Reciprocating | 1.67 | 2.3 | 2.6 | 2.8 | 3.2 | 4.0 | 5.1 |

- The same factors first appeared in the now-cancelled SAFO 19001 — [FAA SAFO 19001](https://www.faa.gov/sites/faa.gov/files/other_visit/aviation_industry/airline_operators/airline_safety/SAFO19001.pdf)

#### Overruns with quantified friction (candidate test cases)
- Miami Air 293, 737-800, NAS Jacksonville, 3 May 2019: ungrooved runway, 8 006 ft available; touchdown 1 580 ft in at 180 kt ground speed with 7-10 kt tailwind; rainfall 0.6-2.4 in/h; wheel braking coefficient about 0.05 five seconds after touchdown, 0.04 ten seconds later, 0.08, 0.05, then 0.09 at pavement exit, against 0.02 for unbraked rolling; lower than the TALPA and AMC 25.1591 flooded models; classed as viscous hydroplaning because tire marks and lateral load showed contact; with "good" wet braking it would have stopped with 17 % of the runway left — [NTSB final report DCA19MA143](https://data.ntsb.gov/carol-repgen/api/Aviation/ReportMain/GenerateNewestReport/99367/pdf)
- Southwest 1248, 737-700, Chicago Midway, 8 Dec 2005: grooved concrete, 5 826 ft usable; 118 280 lb; touchdown 1 250 ft in at 131 kt ground speed with 8-9 kt tailwind; reversers not deployed until 18 s; left the runway at 53 kt; braking ability "about five times worse than ... a bare and dry runway"; friction tester readings .59/.45/.37 and .72/.59/.68 before and .41/.40/.38 after; simulation stops 271 ft short of the end with maximum reverse from 2 s — [NTSB AAR-07/06](https://www.ntsb.gov/investigations/AccidentReports/Reports/AAR0706.pdf)
- Lufthansa 2904, A320, Warsaw, 14 Sep 1993: 172 kt ground speed at 50 ft; first gear contact 770 m in, second gear 9 s later at 1 525 m and 154 kt ground speed; left the runway end at 72 kt; deceleration fell about 30 % over the last 180 m; fully developed aquaplaning with locked wheels on the final concrete section — [Warsaw A320 accident report](https://rvs-bi.de/publications/Incidents/DOCS/ComAndRep/Warsaw/warsaw-report.html)
- NTSB set of 11 wet-runway overruns with rainfall rates: Owatonna 2008 (BAe 125, 0.27 in/h); Kingston 2009 (737-800, 0.49); Ottawa 2010 (EMB-145, 0.31); Midway 2011 (737-700, 0.60); Conroe 2014 (EMB-505, 0.24-0.30+); Sugar Land 2014 (EMB-500, 0.12) and 2016 (EMB-505, 4.2-6.0); Burbank 2018 (737-700, 1.00); Jacksonville 2019; Banner Elk 2021 (EMB-505, 0.20-0.40); Pittsburgh 2022 (HA-420, slush). Only Burbank reached the 25.109(c) level — [NTSB AIR-26-04, appendix A](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- Probability context: operations on wet and contaminated runways carry about a four-fold increase in accident probability — [NLR-TP-99240, citing NLR's 1998 study](https://reports.nlr.nl/handle/10921/1131)

### Inferences
- A regression suite could check: (a) Citation II wet and flooded mu against speed at 115 psi; (b) DC-9 tire dry, damp and flooded braking and side-force lines at 140 psi; (c) a 737-class landing at RWYCC 5 to 1 reproducing the AC 91-79B factor ratios (for example code 1 / code 5 smooth = 5.1 / 2.6 without reverse and 3.4 / 2.2 with reverse); (d) the Jacksonville roll with wheel braking 0.04-0.09 and one reverser; (e) Midway with late reversers.
- The landing-distance factors imply how much reverse thrust is worth as friction falls: 15 % at code 5 (2.6 to 2.2), 28 % at code 2 and 33 % at code 1, a useful check on the reverse-thrust model.
- Using Mu_rec = 0.40 CRFI + 0.02, the CRFI ranges map to aircraft braking coefficients of about 0.05-0.11 bare ice, 0.10-0.16 sanded ice, 0.07-0.14 bare packed snow and 0.11-0.21 sanded packed snow. These bracket the certification constants (0.07-0.08 ice, 0.16-0.20 compacted snow) and give a defensible random spread for a simulator.
- Jacksonville shows the "flooded but tires in contact" regime: about 0.05 held from 180 kt down to low speed, well below the EASA polynomial at the same speeds (0.12-0.2 below 100 kt). A realistic model therefore needs a rain-rate or depth-driven path to about 0.05 that does not depend on being above VP.

### Gaps
- The Transport Canada AIM tables (CRFI recommended landing distances and crosswind chart) and the JWRFMP technical reports could not be retrieved (access refused or rate-limited); only the example values quoted by ICAO are given.
- The numeric airplane braking coefficient for Southwest 1248 is in the NTSB performance study in the docket, not in the main report text that was read.
- The TSB Air France 358 report (A05H0002), the Kingston and Ottawa reports and the NTSB performance studies for the other AIR-26-04 events were not retrieved, so their friction values are missing.
- O'Callaghan's 2023 ISASI paper "Wet-Runway Overruns: Still a Slippery Problem", which holds the detailed friction-versus-rainfall analysis behind AIR-26-04, was not retrieved.
- No flight-test braking data for piston singles or regional turboprops on contaminated surfaces were found beyond the statement that the Dash 8 was part of the CRFI data set.

## 7. Secondary effects and their size: spray and ingestion, acceleration loss, crosswind water asymmetry, tire pressure, load and wear sensitivity, rubber deposits, grooving and texture, patchy contamination

### Takeaway
The secondary effects with the best quantitative backing are rainfall-rate dependence of wet friction (NTSB's illustrative mapping from in/h to runway condition code), tread wear (wet friction down by a third to a half when worn), grooving (about 0.06-0.11 higher effective mu between 60 and 140 kt in the certification curves, and about 2.5 times the water depth before hydroplaning in one test), rubber deposits and smooth microtexture (wet friction toward wet-ice levels), and contaminant drag on take-off (several per cent of g). Spray ingestion and structural impingement are the reason for the 13-15 mm depth limits; crosswind changes both where spray goes and how water drains.

### Cited Findings
- Depth limits exist because of "potential structural damage from spray impingement, engine ingestion, and significant effects on acceleration capability" — [FAA AC 25-31, para 6.3](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf)
- Maximum contaminant depth may be bounded by the depth for which engine intakes were shown free of hazardous water ingestion under CS 25.1091(d)(2) — [EASA CS-25 Amendment 2 change information, AMC 25.1591 section 2](https://www.easa.europa.eu/en/downloads/1565/en)
- Crosswind can drive nose- or main-gear spray into engines and "may lead to high engine water ingestion rates, exceeding ingestion limits", with thrust loss, surge, stall or flame-out at excessive quantities; the spray depends on pool depth, wind, geometry, tire pressure and weight — [NLR-TP-2013-201](https://reports.nlr.nl/handle/10921/920)
- Spray observations: considerable vertical spray at low speed at both gears; propeller efficiency not affected by the nose-wheel plume; flap setting has no influence on hydrodynamic drag; snow spray stays near the ground — [NLR Giesberts 2001](https://reports.nlr.nl/handle/10921/788) and [CONTAMRUNWAY final report](https://trimis.ec.europa.eu/system/files/project/documents/contamrunway1.pdf)
- Take-off: contaminant drag impedes acceleration and assists deceleration; operators should allow for different contaminant in the high-speed portion — [FAA AC 25-31, section 8](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-31.pdf) and [EASA CS-25 Amendment 2 change information, AMC 25.1591 section 2](https://www.easa.europa.eu/en/downloads/1565/en)
- Water depth drivers: rainfall intensity, macrotexture, cross slope and "to some extent, the magnitude and direction of surface winds", which change drainage path lengths; flooding means water covering the tops of the asperities; shallow macrotexture such as rubber-coated touchdown areas floods at low rain rates — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf)
- With high surface winds the critical depth for hydroplaning is reached at lower precipitation rates — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Practical scale of wind on standing water: "high winds can make it difficult to maintain consistent water levels"; pond tests were limited to 12 kt wind and a metal ring was needed around the depth gauge; a figure shows the pond in 8 kt wind — [NLR 2017](https://reports.nlr.nl/handle/10921/1452)
- Grooving also raises the depth needed to hydroplane: 0.17 in on a smooth runway against 0.42 in on a grooved one for the same aircraft — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Rainfall classes: light up to 0.10 in/h, moderate 0.11-0.30, heavy above 0.30; overruns occurred at 1.3 to 20 times the heavy threshold — [NTSB AIR-26-04, table 1](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- Illustrative rainfall-to-code mapping proposed by NTSB (not adopted): up to 0.1 in/h code 5; 0.1-0.3 code 4; 0.3-0.5 code 3; 0.5-1.0 code 2; 1.0-2.0 code 1; above 2.0 code 0; with a reduced effective intensity for grooved runways — [NTSB AIR-26-04, table 2](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- Operational rule of thumb: assume more than 3 mm of water (code 2) in moderate or heavy rain on a smooth runway and in heavy rain on a grooved or PFC runway — [FAA AC 91-79B, para 3.5.2](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf)
- Wet friction decreases progressively with water depth even below 3 mm; 25.109(c) ignores depth, surface material and texture, rubber deposits, tire wear and runway temperature — [NTSB AIR-26-04](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2604.pdf)
- Tire pressure: built into 25.109 (higher pressure, lower wet mu, higher hydroplaning speed) — [14 CFR 25.109](https://www.govinfo.gov/content/pkg/CFR-2025-title14-vol1/pdf/CFR-2025-title14-vol1-sec25-109.pdf); on snow and ice pressure, load and tire size have minimal effect — [Horne 1990 in AIBN SL 2011/10](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- Tread wear: certification curves assume 2 mm tread on all wheels; groove benefit diminishes with wear — [ICAO Circular 329, para 6.17.1](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf); measured worn-tire values are in section 6 — [NASA TN D-8332](https://ntrs.nasa.gov/api/citations/19770013135/downloads/19770013135.pdf)
- Grooving: on a CV-990 transverse grooves gave substantially higher wet braking than ungrooved concrete with either tread, and tread wear became secondary to grooving — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf); grooved and PFC surfaces gave the highest wet friction and low-macrotexture ungrooved concrete the lowest — [NASA TP-2917](https://ntrs.nasa.gov/api/citations/19900006586/downloads/19900006586.pdf)
- Wet shortfalls nonetheless occurred "on both grooved and ungrooved runways" — [FAA AC 91-79B, para 3.5](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_91-79B_FAA.pdf)
- Rubber deposits: rubber from tire spin-up in the touchdown zone reduces texture and further increased wet stopping distance of a diagonal-braked vehicle — [NASA TM-85652](https://ntrs.nasa.gov/api/citations/19830019708/downloads/19830019708.pdf); even the dry coefficient is taken at 90 % of the certified value unless tested on rubber- and paint-contaminated surface — [FAA AC 25-32, Table 2 note 1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-32.pdf)
- Compacted snow near or above 0 C becomes much more slippery; ice friction varies with temperature and roughness — [ICAO Circular 329, paras 6.8.7-6.8.8](https://skybrary.aero/sites/default/files/bookshelf/3841.pdf)
- Humidity rule: with dew point within about 3 K of air temperature, compacted snow or ice may be slippery — [AIBN SL 2011/10, chapter 9](https://skybrary.aero/sites/default/files/bookshelf/1494.pdf)
- Patchy contamination: reporting starts at 25 % coverage per runway third, so significant depth may cover under 10 % of the runway; reported depth is the maximum found — [EASA CS-25 Amendment 27 change information, AMC 25.1592 section 7](https://www.easa.europa.eu/sites/default/files/dfu/change_information_-_cs-25_amendment_27.pdf)
- Anti-skid tuning must let the aircraft track "essentially straight, even though runway seams, water puddles, and wetter patches may not be uniformly distributed" — [FAA AC 25-7D, para 4.3.7.5.7](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-7D.pdf)
- Asymmetric thrust or drag on a slippery runway "will be difficult to control" — [NASA TN D-2056](https://ntrs.nasa.gov/api/citations/19640000612/downloads/19640000612.pdf)
- Brake and surface temperature: brake fade can cost 30-40 % of derived friction in repeated stops; surface temperature effect on wet friction is listed as an open issue — [NLR 2024 AIAA review](https://reports.nlr.nl/handle/10921/1737) and [NLR 2025 micro-texture summary](https://reports.nlr.nl/handle/10921/1856)

### Inferences
- Approximate size of each effect, for prioritising implementation: rain rate or depth on wet friction, factor 0.5 to 0.2 of the 25.109(c) level (largest); surface texture and rubber (slippery wet 0.16 against 0.2-0.35), factor about 0.5-0.7; worn tread on damp or flooded surfaces, factor about 0.35-0.7 at 50-100 kt; grooving, plus 0.11 at 60 kt, 0.08 at 100 kt and 0.06 at 140 kt in effective mu from the two 25.109 curves at 200 psi with 0.80 efficiency; tire pressure 50 to 200 psi, minus 20 % at 60 kt; contaminant drag at 13 mm slush, 0.02-0.10 g depending on class and speed; dry-runway rubber, minus 10 %.
- Take-off acceleration loss: at 13 mm slush the modelled drag at 100 kt is about 31 kN for a narrow-body, of the order of 15 % of twin-engine take-off thrust at that speed (assuming roughly 200 kN), and proportionally larger for turboprops (20 kN on a 21.5 t aircraft) and light pistons (about 0.07-0.09 g at 40-60 kt against a take-off acceleration assumed to be roughly 0.2 g).
- Crosswind-driven asymmetry can be approximated by adding a fraction of depth on the downwind half and removing it upwind as crosswind rises through roughly 8-12 kt, since winds of that order were enough to make 15 mm pond depths hard to hold; the size of the shift is not sourced. Different depth under left and right gear then yields a yawing moment through both drag (linear in depth) and braking (hydroplaning onset).
- Yaw from patchy contamination: moment = track half-width x (difference in left and right braking plus contaminant drag force). For a narrow-body with 40 % of weight per main gear, one gear at mu 0.30 and the other at 0.05 gives a force difference of about 0.1 of aircraft weight, roughly 63 kN x 3.8 m (assumed half-track) = 240 kN m, which must be met by rudder, nose-wheel side force or differential braking.
- NTSB's rainfall table can serve directly as a default rain-to-friction rule: map the simulator's precipitation rate to a runway condition code, shift by one or two codes for grooved or PFC runways, and use the coefficients of section 1.

### Gaps
- No formula for water-film depth from rain rate, texture, slope and drainage length was verified in this work stream (the Texas Transportation Institute relation is only referenced by NASA TM-85652); wind terms for depth are qualitative only.
- No quantified data were found on thrust loss or ingestion thresholds versus depth and crosswind, on structural spray loads (ESDU Memorandum 95), or on spray plume geometry (NASA TP-2718 was downloaded but its results were not extracted).
- Friction levels for rubber-contaminated wet pavement and FAA/ICAO maintenance friction thresholds (AC 150/5320-12, Annex 14) were not retrieved.
- Tire load sensitivity of wet friction has no source here beyond its absence from 25.109; ESDU 05011/10015, which model load, pressure, texture and depth together, are paywalled.
- Typical tire sizes, pressures and deflections for a light piston single, a regional turboprop and a narrow-body jet used in the worked examples are assumptions and should be replaced with type data.
