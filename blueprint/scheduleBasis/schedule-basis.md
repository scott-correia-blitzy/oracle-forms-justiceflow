# Schedule basis

This record shows the arithmetic behind the Implementation plan and the questions that affect it. All durations run from notice to proceed.

## Benchmark inputs

The [benchmark input ledger](data/benchmark.csv) holds all 68 inputs, shown here in ledger order. Each cell of the four ledgers appears in this record. Shown cells differ from the files only by thousands separators and the \~ on rounded or approximate person-hours.

### Codebase and data estate

| Input | Value | Unit | Source |
| --- | --- | --- | --- |
| Codebase lines | 27,854 | lines | Schedule inputs of the request |
| Code files | 69 | files | Schedule inputs of the request |
| FormModules | 15 | modules | Schedule inputs of the request |
| MenuModules | 1 | modules | Schedule inputs of the request |
| Shared PL/SQL libraries | 1 | libraries | Schedule inputs of the request |
| Oracle Reports XML definitions | 6 | reports | Schedule inputs of the request |
| SQL files | 23 | files | Schedule inputs of the request |
| PL/SQL packages | 23 | packages | Schedule inputs of the request |
| PL/SQL package schemas | JF_API, JF_SEC | | Schedule inputs of the request |
| Oracle tables | 62 | tables | Schedule inputs of the request |
| Oracle table schemas | JF_DATA, JF_SEC | | Schedule inputs of the request |
| Verification views | 22 | views | Schedule inputs of the request |
| Verification view schema | JF_VERIFY_V | | Schedule inputs of the request |
| VPD policies | 7 | policies | Schedule inputs of the request |
| Objects retained in Oracle Database | all tables, verification views, PL/SQL packages and VPD policies | | Schedule inputs of the request |
| Java components | 6 | components | Schedule inputs of the request |
| Java files | 23 | files | Schedule inputs of the request |

### Benchmark slice

| Input | Value | Unit | Source |
| --- | ---: | --- | --- |
| Benchmark slice base | 88,000 | lines | Schedule inputs of the request |
| Benchmark slice low end | 85,000 | lines | Schedule inputs of the request |
| Benchmark slice high end | 90,000 | lines | Schedule inputs of the request |
| Benchmark duration | 13 | calendar days | Schedule inputs of the request |
| Benchmark reverse engineering stage | 2 | calendar days | Schedule inputs of the request |
| Benchmark target code completion stage | 7 | calendar days | Schedule inputs of the request |
| Benchmark compiler and parity closure stage | 4 | calendar days | Schedule inputs of the request |
| Benchmark hours with Blitzy | \~190 | person-hours per slice | Schedule inputs of the request |
| Benchmark hours without Blitzy | \~8,916 | person-hours per slice | Schedule inputs of the request |

The benchmark records a migration from MUMPS to Rust and PostgreSQL. The schedules apply that result to Oracle Forms, .NET and React as design intent, not as a measured JusticeFlow result.

### First project and target stack

| Input | Value | Unit | Source |
| --- | --- | --- | --- |
| First project | Casework and Charge Assessment | | Schedule inputs of the request |
| First project lines | 11,170 | lines | Schedule inputs of the request |
| First project code files | 12 | files | Schedule inputs of the request |
| First project FormModules | 3 | modules | Schedule inputs of the request |
| First project FormModule files | forms/xml/jf_case_fmb.xml, forms/xml/jf_assessment_fmb.xml, forms/xml/jf_police_report_fmb.xml | | Schedule inputs of the request |
| First project Forms2XML lines | 543 | lines | Schedule inputs of the request |
| First project shared library file | forms/jf_common.pld | | Schedule inputs of the request |
| First project shared library lines | 656 | lines | Schedule inputs of the request |
| First project report | JF_RPT_CROWN_PIPELINE | | Schedule inputs of the request |
| First project report file | reports/xml/jf_rpt_crown_pipeline.xml | | Schedule inputs of the request |
| First project report lines | 140 | lines | Schedule inputs of the request |
| First project SQL files | sql/04_sec_pkg_and_vpd.sql, sql/06_enable_vpd.sql, sql/07_api_types_and_core.sql, sql/11_api_casework.sql, sql/12_api_handoff.sql, sql/13_trusted_handoff_security.sql, sql/14_api_handoff_trusted.sql | | Schedule inputs of the request |
| First project SQL counting rule | each file counted whole although some also hold objects outside the sample | | Schedule inputs of the request |
| First project SQL lines | 9,831 | lines | Schedule inputs of the request |
| First project closing milestone | M-05 | | Schedule inputs of the request |
| Target stack | idiomatic .NET backend services (strongly typed Oracle data access via ODP.NET / Dapper, explicit transaction boundaries replacing FORMS_DDL commits, VPD session context propagation) and a React web client (replacing 15 FormModules, 1 MenuModule, and 6 Swing Java Beans / PJCs) backed by the retained Oracle Database schemas and JF_API PL/SQL packages, on the dev branch | | Schedule inputs of the request |

### Phase basis

| Input | Value | Unit | Source |
| --- | ---: | --- | --- |
| Phase 1 span without Blitzy | 1 to 2 | months | Schedule inputs of the request |
| Phase 1 fixed hours without Blitzy | \~800 | person-hours | Schedule inputs of the request |
| Phase 1 hours basis without Blitzy | fixed only | | Schedule inputs of the request |
| Phase 2 span without Blitzy | 3 to 6 | months | Schedule inputs of the request |
| Phase 2 fixed hours without Blitzy | \~1,200 | person-hours | Schedule inputs of the request |
| Phase 2 hours basis without Blitzy | fixed plus translation | | Schedule inputs of the request |
| Phase 3 span without Blitzy | 6 to 10 | months | Schedule inputs of the request |
| Phase 3 fixed hours without Blitzy | \~400 | person-hours | Schedule inputs of the request |
| Phase 3 hours basis without Blitzy | fixed plus translation | | Schedule inputs of the request |
| Phase 4 span without Blitzy | 10 to 12 | months | Schedule inputs of the request |
| Phase 4 fixed hours without Blitzy | \~1,200 | person-hours | Schedule inputs of the request |
| Phase 4 hours basis without Blitzy | fixed only | | Schedule inputs of the request |
| Phase 1 fixed hours with Blitzy | \~20 | person-hours | Schedule inputs of the request |
| Phase 1 hours basis with Blitzy | fixed only | | Schedule inputs of the request |
| Phase 2 fixed hours with Blitzy | \~40 | person-hours | Schedule inputs of the request |
| Phase 2 hours basis with Blitzy | fixed plus translation | | Schedule inputs of the request |
| Phase 3 fixed hours with Blitzy | \~20 | person-hours | Schedule inputs of the request |
| Phase 3 hours basis with Blitzy | fixed plus translation | | Schedule inputs of the request |
| Phase 4 fixed hours with Blitzy | \~40 | person-hours | Schedule inputs of the request |
| Phase 4 hours basis with Blitzy | fixed only | | Schedule inputs of the request |
| Phase 4 length with Blitzy | 7 | calendar days | Instruction given after the request |

A later instruction sets Phase 4 with Blitzy at 1 week, or 7 calendar days. This is a planning input, not a benchmark result.

### Parameters and boundary

| Input | Value | Unit | Source |
| --- | --- | --- | --- |
| Parallel pipelines | 2 | pipelines | Schedule inputs of the request |
| Staffing | not given | | Schedule inputs of the request |
| Hours per FTE-month | \~157 | person-hours | Schedule inputs of the request |
| Sequence step length | 2.5 | weeks | Schedule inputs of the request |
| Outside the boundary | Oracle Database migration or schema replacement (the Oracle database stays in place), agency UAT and legal/compliance sign-off gates, penetration testing, live agency production cutovers, screen layout or UX redesign beyond functional parity, and cloud hosting | | Schedule inputs of the request |

Staffing is not given. The input of \~157 hours per FTE-month is unused, and the `fte` column stays empty.

## Slice-equivalent arithmetic

The first project uses 11,170 ÷ 88,000 ≈ 0.127 slices. The remainder uses 27,854 − 11,170 = 16,684 lines, or 16,684 ÷ 88,000 ≈ 0.190 slices.

| Slice size, lines | First project slices | Remaining slices |
| ---: | ---: | ---: |
| 90,000 | 0.124 | 0.185 |
| 88,000 | 0.127 | 0.190 |
| 85,000 | 0.131 | 0.196 |

The table rounds ratios for display only. Hours use the full ratios without rounding up to whole slices.

The sizing counts all 27,854 lines, including 19,403 lines of SQL that stay in Oracle and are not translated. The first project counts 9,831 SQL lines, and the remainder counts 9,572.

## Without Blitzy phase sizing

The [phase sizing ledger](data/phase-sizing.csv) holds the bounds, lengths and hours for both approaches. Compute each phase from its full ratio before rounding the total for that phase.

Round phase hours to the nearest 10 below 1,000, to 50 from 1,000 to 9,999, and to 100 from 10,000, halves up. The formula tables show intermediate results to one decimal. Sum the rounded phases without rounding again.

| Phase | Formula at 88,000 lines per slice | Person-hours |
| --- | --- | ---: |
| Phase 1 | 800 fixed | \~800 |
| Phase 2 | 1,200 + (11,170 ÷ 88,000) × 8,916 = 1,200 + 1,131.7 = 2,331.7 | \~2,350 |
| Phase 3 | 400 + (16,684 ÷ 88,000) × 8,916 = 400 + 1,690.4 = 2,090.4 | \~2,100 |
| Phase 4 | 1,200 fixed | \~1,200 |
| **Total** | Sum of rounded phases | **\~6,450** |

| Slice size, lines | Phase 2 person-hours | Phase 3 person-hours | Total person-hours |
| ---: | ---: | ---: | ---: |
| 90,000 | \~2,300 | \~2,050 | \~6,350 |
| 88,000 | \~2,350 | \~2,100 | \~6,450 |
| 85,000 | \~2,350 | \~2,150 | \~6,500 |

| Phase | Basis span | Elapsed month at start | Elapsed month at finish | Length, months |
| --- | --- | ---: | ---: | ---: |
| Phase 1 | Months 1 to 2 | 0.0 | 2.0 | 2.0 |
| Phase 2 | Months 3 to 6 | 2.0 | 6.0 | 4.0 |
| Phase 3 | Months 6 to 10 | 5.0 | 10.0 | 5.0 |
| Phase 4 | Months 10 to 12 | 9.0 | 12.0 | 3.0 |

Months 3 to 6 runs from the start of Month 3 to the end of Month 6. Months 6 and 10 each belong to two phases. The phase lengths sum to 14.0 months, but elapsed time is 12.0 months because that sum counts both overlaps twice.

The ledger rows for this approach follow. `start`, `finish` and `months` are elapsed months. Phases 1 and 4 have fixed hours only, so their slice and translation cells are empty. `fte` is empty because staffing is not given.

| `phase` | `approach` | `start` | `finish` | `months` | `fixed_hours` | `slice_equivalents` | `hours_per_slice` | `translation_hours` | `person_hours` | `fte` | `milestones` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Phase 1 | Without Blitzy | 0.0 | 2.0 | 2.0 | \~800 | | | | \~800 | | M-01 |
| Phase 2 | Without Blitzy | 2.0 | 6.0 | 4.0 | \~1,200 | 0.127 | \~8,916 | \~1,131.7 | \~2,350 | | M-02 to M-05 |
| Phase 3 | Without Blitzy | 5.0 | 10.0 | 5.0 | \~400 | 0.190 | \~8,916 | \~1,690.4 | \~2,100 | | M-06 to M-09 |
| Phase 4 | Without Blitzy | 9.0 | 12.0 | 3.0 | \~1,200 | | | | \~1,200 | | M-10 |

## With Blitzy phase sizing and cycle arithmetic

The fixed inputs and full slice ratios give \~180 person-hours at all three slice sizes.

| Phase | Formula at 88,000 lines per slice | Person-hours |
| --- | --- | ---: |
| Phase 1 | 20 fixed | \~20 |
| Phase 2 | 40 + (11,170 ÷ 88,000) × 190 = 40 + 24.1 = 64.1 | \~60 |
| Phase 3 | 20 + (16,684 ÷ 88,000) × 190 = 20 + 36.0 = 56.0 | \~60 |
| Phase 4 | 40 fixed | \~40 |
| **Total** | Sum of rounded phases | **\~180** |

### Days behind each phase

A fraction of a slice takes a full 13-day pass; only hours scale with the fraction. Phase 1 takes 2 days of reverse engineering. Phase 2 takes 7 + 4 = 11 days of target code completion and closure.

Phase 3 takes one 13-day cycle. Divide the full remaining-slice ratio (about 0.190) by 2 pipelines, then round up to one cycle. Phase 4 adds its fixed 7 days. The slice size range therefore produces one duration.

| Phase | Days | Length in days | Elapsed weeks | Start, finish, length in months |
| --- | --- | ---: | --- | --- |
| Phase 1 | 1 to 2 | 2 | 0.0 to 0.3 | 0.0, 0.1, 0.1 |
| Phase 2 | 3 to 13 | 11 | 0.3 to 1.9 | 0.1, 0.4, 0.4 |
| Phase 3 | 14 to 26 | 13 | 1.9 to 3.7 | 0.4, 0.9, 0.4 |
| Phase 4 | 27 to 33 | 7 | 3.7 to 4.7 | 0.9, 1.1, 0.2 |
| **Total** | 1 to 33 | 33 | 4.7 weeks elapsed | 1.1 months elapsed |

Weeks equal elapsed days ÷ 7, and months equal elapsed days ÷ 30.4. Convert each bound, length and total from its own day count, then round to one decimal. Phase 2 spans Month 0.1 to Month 0.4, but its 11 days round to 0.4 months.

Phase 4 closes at 26 + 7 = 33 days, or Week 4.7 (Month 1.1). Each sequence step is 2.5 weeks, or 17.5 days. The second window ends on day 35, but delivery ends on day 33, so it is only partly used. The window length does not set the elapsed duration.

The ledger rows for this approach follow, with the same empty cells.

| `phase` | `approach` | `start` | `finish` | `months` | `fixed_hours` | `slice_equivalents` | `hours_per_slice` | `translation_hours` | `person_hours` | `fte` | `milestones` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Phase 1 | With Blitzy | 0.0 | 0.1 | 0.1 | \~20 | | | | \~20 | | M-01 |
| Phase 2 | With Blitzy | 0.1 | 0.4 | 0.4 | \~40 | 0.127 | \~190 | \~24.1 | \~60 | | M-02 to M-05 |
| Phase 3 | With Blitzy | 0.4 | 0.9 | 0.4 | \~20 | 0.190 | \~190 | \~36.0 | \~60 | | M-06 to M-09 |
| Phase 4 | With Blitzy | 0.9 | 1.1 | 0.2 | \~40 | | | | \~40 | | M-10 |

### Savings

Subtract the rounded figures without rounding the difference again. Divide that difference by the Without Blitzy value and round the percentage to one decimal.

| Saving | Calculation | Result | Reduction |
| --- | --- | ---: | ---: |
| Phase 1 | 800 − 20 | \~780 | Not shown |
| Phase 2 | 2,350 − 60 | \~2,290 | Not shown |
| Phase 3 | 2,100 − 60 | \~2,040 | Not shown |
| Phase 4 | 1,200 − 40 | \~1,160 | Not shown |
| Total hours | 6,450 − 180 | \~6,270 | 97.2% |
| First project hours | (800 + 2,350) − (20 + 60) = 3,150 − 80 | \~3,070 | 97.5% |
| Benchmark slice hours | 8,916 − 190 | \~8,726 | 97.9% |
| First project time | 6.0 − 0.4 | 5.6 months | 93.3% |
| Full estate time | 12.0 − 1.1 | 10.9 months | 90.8% |

## Milestone finishes under each approach

Implementation plan, Implementation sequencing sets milestone order and gates. The [milestone finish ledger](data/milestone-finishes.csv) holds each milestone's step, workstream, finishes and exit criterion.

**With Blitzy.** M-01 closes with reverse engineering on day 2, and M-10 closes with Phase 4 on day 33. Each other milestone takes one comparison day in ID order during closure, on days 10 to 13 or 23 to 26.

**Without Blitzy.** Each phase's final milestone finishes at the phase end. Its milestones divide the interval since the previous phase's final milestone evenly.

| Milestone | Workstream | Phase | Day with Blitzy | Step | With Blitzy | Without Blitzy | Exit criterion |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| M-01 | Extraction and blueprint | 1 | 2 | 1 | Week 0.3 (Month 0.1) | Week 8.7 (Month 2.0) | Dependency graph, transaction map and recorded inquiry cases complete; target blueprint complete |
| M-02 | Proof slice | 2 | 10 | 1 | Week 1.4 (Month 0.3) | Month 3.0 | All 43 mandatory cases compared and matching; comparison record |
| M-03 | Sample, first pass | 2 | 11 | 1 | Week 1.6 (Month 0.4) | Month 4.0 | Police reads and the Crown pipeline dataset match; record per routine |
| M-04 | Shared runtime and sample write paths | 2 | 12 | 1 | Week 1.7 (Month 0.4) | Month 5.0 | Library services and five components in use; every sample command matches in table and audit evidence |
| M-05 | Sample, remainder | 2 | 13 | 1 | Week 1.9 (Month 0.4) | Month 6.0 | First project complete: handoffs across clients, report output and all 223 sample units that a sample module uses match; before-and-after comparison |
| M-06 | Casework wave | 3 | 23 | 2 | Week 3.3 (Month 0.8) | Month 7.0 | JF_REVIEW, JF_INTAKE and the queue aging report match; module acceptance record |
| M-07 | Court wave | 3 | 24 | 2 | Week 3.4 (Month 0.8) | Month 8.0 | Four forms, two reports and the scheduler component match; module acceptance record |
| M-08 | Records wave | 3 | 25 | 2 | Week 3.6 (Month 0.8) | Month 9.0 | Three forms and two reports match; module acceptance record |
| M-09 | Cross-cutting | 3 | 26 | 2 | Week 3.7 (Month 0.9) | Month 10.0 | JF_MENU, JF_HOME, JF_QUEUE and JF_ACCESS_ADMIN match; every interface class has a .NET or React provider for all 29 replaced modules; interface closure record |
| M-10 | Parity harness and cut-over tooling | 4 | 33 | 2 | Week 4.7 (Month 1.1) | Month 12 (Quarter 4) | Whole-estate comparison harness and cut-over verification tooling pass; no replacement needs Oracle Forms or Oracle Reports; verification record |

The unrounded finish days establish order where rounded months tie. A milestone's step is the 17.5-day window that contains its With Blitzy finish day.

### Hours saved by milestone

The phase basis supports cumulative savings only at phase closes. Six savings are to be verified because no input allocates a phase's fixed hours among its milestones.

| Milestone | Cumulative person-hours saved |
| --- | ---: |
| M-01 | \~780 |
| M-02 | to be verified |
| M-03 | to be verified |
| M-04 | to be verified |
| M-05 | 780 + 2,290 = \~3,070 |
| M-06 | to be verified |
| M-07 | to be verified |
| M-08 | to be verified |
| M-09 | 3,070 + 2,040 = \~5,110 |
| M-10 | 5,110 + 1,160 = \~6,270 |

## Workstream hours

The [workstream hours ledger](data/workstream-hours.csv) assigns the phase totals to nine sized workstreams and leaves two unsized.

| Workstream | Without Blitzy | With Blitzy | Sized | Source of hours |
| --- | ---: | ---: | --- | --- |
| Proof slice | \~340 | \~10 | yes | Phase 2 translation |
| Sample, first pass and remainder | \~810 | \~10 | yes | Phase 2 translation |
| Casework & Charge Assessment wave | \~120 | \~10 | yes | Phase 3 translation |
| Court Operations & Scheduling wave | \~920 | \~10 | yes | Phase 3 translation |
| Records, Audit & Reporting wave | \~140 | \~10 | yes | Phase 3 translation |
| Shared Platform, Navigation & Access Administration | \~520 | \~10 | yes | Phase 3 translation |
| Interfaces and shared runtime | \~1,200 | \~40 | yes | Phase 2 fixed |
| Recording and expert input | to be verified | to be verified | no | Needs agency reviewers and a live Oracle Forms baseline |
| Technical governance | \~1,200 | \~40 | yes | Phase 1 fixed and Phase 3 fixed |
| Automated parity review | \~1,200 | \~40 | yes | Phase 4 fixed |
| Data tooling | to be verified | to be verified | no | Needs an allocation from Phase 4's fixed hours |
| **Total of the nine sized rows** | **\~6,450** | **\~180** | | |

Technical governance combines the fixed hours of Phases 1 and 3: 800 + 400 without Blitzy and 20 + 20 with Blitzy. The two parts are already included in that workstream and do not appear separately in its ledger.

Translation pools use the rounded phase total less fixed hours. Phase 2 uses 2,350 − 1,200 = 1,150 and 60 − 40 = 20. Phase 3 uses 2,100 − 400 = 1,700 and 60 − 20 = 40.

The phase sizing ledger's `translation_hours` column shows the values before phase rounding, to one decimal. These are \~1,131.7 and \~1,690.4 without Blitzy, and \~24.1 and \~36.0 with Blitzy.

Each fixed pool goes whole to one workstream. Divide each translation pool into units of 10 person-hours. Allocate whole units first, then assign remaining units in descending order of the fractional remainders. A sized row with zero units takes one from the largest allocation.

| Phase pool | Weights, in workstream order | Unallocated shares, Without Blitzy, in units of 10 | Unallocated shares, With Blitzy, in units of 10 |
| --- | --- | --- | --- |
| Phase 2: 1,150 and 20 | 41 measured package and dataset calls: 12 proof slice, 29 rest | 33.66, 81.34 | 0.59, 1.41 |
| Phase 3: 1,700 and 40 | 16,684 lines outside the sample: 1,192, 9,065, 1,323, 5,104 | 12.15, 92.37, 13.48, 52.01 | 0.29, 2.17, 0.32, 1.22 |

With Blitzy, the Casework wave takes one Phase 3 unit from the Court wave. Otherwise Casework receives no units.

| Slice size, lines | Phase 2 translation without Blitzy | Phase 3 translation without Blitzy |
| ---: | --- | --- |
| 90,000 | \~320, \~780 | \~120, \~900, \~130, \~500 |
| 85,000 | \~340, \~810 | \~120, \~950, \~140, \~540 |

With Blitzy, each translation workstream stays at \~10 person-hours across the range.

## First project slice and pod arithmetic

The first project uses 0.127 slices and one full pass. Reverse engineering runs on days 1 to 2, target code completion on days 3 to 9, and closure on days 10 to 13. The pass takes 2 + 7 + 4 = 13 days and closes at M-05.

Phases 1 and 2 total 800 + 2,350 = \~3,150 person-hours without Blitzy and 20 + 60 = \~80 with Blitzy.

The first project's own packages save (11,170 ÷ 88,000) × (8,916 − 190) = 1,107.6 person-hours, or \~1,100 after rounding. This uses unrounded translation inputs, not the difference between the rounded Phase 2 pools (1,150 − 20). The checks do not require those figures to match.

| Engineering role | Pool | Person-hours |
| --- | --- | ---: |
| Forms and PL/SQL analyst | Phase 1 fixed | \~20 |
| .NET and React runtime engineer | Phase 2 fixed | \~40 |
| Parity and Oracle access engineer | Phase 2 translation, 60 − 40 | \~20 |
| **Total** | Phases 1 and 2, 20 + 60 | **\~80** |

The pool sets a role's hours, not its calendar; each role works across weeks 1 to 1.9.

The first project replaces five Java components totaling 2,784 lines. The arithmetic counts them in the remainder, outside the first project's 11,170 lines.

| Component | Lines |
| --- | ---: |
| `JfAppHeader` | 325 |
| `JfSideNav` | 726 |
| `JfProcessBar` | 429 |
| `JfMetricCards` | 511 |
| `JfActivityTimeline` | 793 |

## Questions for human judgment

| No. | Question | What the calculation does now | What an answer changes |
| ---: | --- | --- | --- |
| 1 | Does a benchmark migration from MUMPS to Rust and PostgreSQL represent an Oracle Forms migration to .NET and React? | Uses the benchmark duration and hours unchanged | Every translation hour and every With Blitzy duration taken from the slice |
| 2 | Should the 19,403 lines of retained SQL count in the slice arithmetic? | Counts all 27,854 lines | Both slice equivalents and all translation hours |
| 3 | Should the 2,784 lines of the five Java components count in the first project? | Counts them in the remainder | The split between Phases 2 and 3 |
| 4 | What staffing applies? | None is given; the `fte` column is empty | The `fte` column only |
| 5 | How many hours do recording and expert input, and data tooling, take? | Both read "to be verified" | Two workstream rows. Totals change only if the hours are additional and not part of Phase 4's fixed pool. |
| 6 | How do the fixed hours in each phase divide among its milestones? | Gives cumulative savings only when milestones close phases | The six savings that read "to be verified" |
