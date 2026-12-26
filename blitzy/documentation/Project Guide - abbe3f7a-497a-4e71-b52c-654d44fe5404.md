# 1. Executive Summary

## 1.1 Project Overview

JusticeFlow is the records system shared by police, Crown and court staff. It runs on Oracle Forms 14c, a shared PL/SQL library, Oracle Reports and Java Beans over one Oracle database. This project delivers the technical plan for moving it to .NET and React while the database stays. Four documents cover business rules and security, target design, requirements and acceptance, and implementation with a schedule. Technical and agency reviewers use them to decide whether and how the migration starts.

The package is documentation only: 129 new files under `blueprint/`, drawn from 27,854 lines in 69 code files. No existing file changed. Building the .NET and React system is separate work and is not counted here.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 88.8% Complete
    "Completed Work (342h)" : 342
    "Remaining Work (43h)" : 43
```

| Metric | Hours |
| --- | ---: |
| Total Hours | 385 |
| Completed Hours (Baseline: Human with agentic-assist) | 342 |
| Remaining Hours | 43 |

342 completed hours / 385 total hours = 88.8% complete.

## 1.3 Key Accomplishments

- ✅ All 129 planned files are in place, and every existing file is unchanged.
- ✅ Every module, call, commit point and system parameter of the 69 code files is inventoried.
- ✅ 338 business rules and 20 security findings point to source lines.
- ✅ The target design covers 34 interfaces and all 52 modules.
- ✅ 74 requirements each trace to a rule, a backlog item, a test and a criterion.
- ✅ The implementation plan orders 42 backlog items and ten milestones to retirement of Oracle Forms.
- ✅ The schedule arithmetic reconciles with its published inputs.
- ✅ All four PDFs are tagged and bookmarked, and carry all 49 figures.

## 1.4 Critical Unresolved Issues

Five items are open. 1 of the 45 plan requirements is not met (commit history). The other four need a decision or a check before sign-off.

| Issue | Impact | Owner | ETA |
| --- | --- | --- | --- |
| The branch has 70 commits; the plan sets five with fixed messages | A plain merge puts all 70 in `main` | Repository owner | 1 hour, before merge |
| None of the 47 open-question rows is answered, and 6 of the 7 listed parity differences need confirmation | The target stack and the proof-slice criteria block the first migration step | Client technical owner, agency reviewers | 11 hours |
| For the M-02 gate, document 4 asks for extra checks of six criteria; document 5 names only the 43 cases | Reviewers could accept the gate on two different bases | Technical lead | 2 hours |
| 41 of 49 figures stay blank in GitHub's web view | GitHub readers see captions and tables, but no picture | Repository owner | 3 hours |
| Names and facts quoted from the Technical Specification are not compared with that document | A citation could name the wrong section | Technical lead | 3 hours |

## 1.5 Access Issues

| System/Resource | Type of Access | Issue Description | Resolution Status | Owner |
| --- | --- | --- | --- | --- |
| Technical Specification (document 1) | Document file | It is not in this repository, and documents 2 to 5 cite its sections | Open | Technical lead |
| Oracle Forms 14c, WebLogic and a test database | Runtime | Not needed for these documents. The first comparison of the migration needs them. | Open | Client technical owner |

The plan branch is published on the remote. The repository holds no CI workflow.

## 1.6 Recommended Next Steps

1. [High] Review the four PDFs, starting with the 20 security findings in document 2.
2. [High] Confirm the target stack and the proof-slice acceptance criteria.
3. [High] Regroup the branch into five commits, or accept the history, and merge.
4. [Medium] Give the M-02 gate one wording in documents 4 and 5.
5. [Medium] Decide how GitHub readers see the figures.

# 2. Project Hours Breakdown

Hours are estimates of human effort with agentic assistance. They cover the plan's deliverables and the steps needed to accept and merge them. AAP is the Agent Action Plan.

## 2.1 Completed Work Detail

| Component | Hours | Description |
| --- | ---: | --- |
| Code inventory and dependency graph (AAP 0.2.2, 0.2.3) | 24 | 52 modules, 1,573 call edges by kind, and a missing-object search with no unknown name left |
| Business rules catalog (AAP 0.3.5) | 40 | 338 rules in 13 families; 785 decision points assigned and 79 excluded with a reason |
| Security findings and construct census (AAP 0.3.5) | 20 | 20 findings with severity, CWE and deciding step; 36 constructs with their target handling |
| Transaction and parameter inventories (AAP 0.2.3, 0.4.6) | 18 | 814 commit and rollback sites; 25 parameter names in 112 rows, each with what replaces it |
| Discrepancy inventory (AAP 0.2.3) | 16 | 230 statements that the code contradicts, with source lines for both sides |
| Document 2 text (AAP 0.6.1.1) | 14 | Current and future rules, transaction classes, security assessment, evidence |
| Document 3 with its registers (AAP 0.6.1.2) | 44 | Target architecture, 34 interfaces, 52-module gap analysis, 244 sample units, coexistence |
| Document 4 with its registers (AAP 0.6.1.3) | 36 | 74 requirements, 45 parity cases, traceability, acceptance criteria |
| Document 5, technical sections (AAP 0.6.1.4) | 40 | Scope, backlog, work breakdown, dependencies, order, migration, tests, 16 risks |
| Schedule sections and schedule basis (AAP 0.7) | 20 | Two delivery roadmaps, first project scope, and five files with the arithmetic |
| Figures (AAP 0.6.3) | 30 | 49 chart sources with PNG files, captions and breakdown tables |
| PDF editions (AAP 0.4.7) | 16 | Four tagged US Letter PDFs, 176 pages |
| Verification (AAP 0.10, 0.12) | 24 | Structure, wording, data, figure, PDF, link and arithmetic checks |
| **Total** | **342** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
| --- | ---: | --- |
| Review of documents 2 to 5 by technical, security and agency reviewers (path to production) | 20 | High |
| Entry decisions, 41 open-question rows of the documents, six parity differences (AAP 0.3.8, 0.5.2) | 8 | High |
| Commit history and merge (AAP 0.12.5) | 1 | High |
| Comparison of cited names and facts with the Technical Specification (AAP 0.4.9) | 3 | Medium |
| Figures in GitHub's web view (AAP 0.1.3, 0.4.7) | 3 | Medium |
| Six questions that affect the schedule (AAP 0.7.6) | 3 | Medium |
| One wording for the M-02 gate, with a rebuilt PDF (AAP 0.6.2, 0.10.2) | 2 | Medium |
| Decision on the recorded departures in Section 5.2 (AAP 0.6.1, 0.12.1, 0.12.2) | 1 | Low |
| Reader checks: screen reader, paper print, a second PDF viewer, CSVs in a spreadsheet (AAP 0.4.7) | 2 | Low |
| **Total** | **43** | |

## 2.3 Hours Calculation and Task Detail

Completed 342 + remaining 43 = 385 total hours. 342 / 385 = 88.8%.

By priority: High 29, Medium 11, Low 3.

Confidence is high for the commit history, the gate wording and the reader checks. It is medium for the review and the open questions, because their length depends on how many reviewers take part. Plan 15 to 30 hours for the review.

| Task | Steps | Done when |
| --- | --- | --- |
| **Review (20 h)** | Document 2: 7 h. Document 3: 5 h. Document 4: 5 h. Document 5: 3 h. | Each reviewer accepts or lists changes |
| **Decisions (8 h)** | Settle the target stack and the proof-slice criteria first. Then take the question tables under "Assumptions and open questions" in each document. | Each row has an answer or a named owner |
| **Commit history (1 h)** | Use the commands in Section 9.6 | `main` holds five commits, or the owner accepts 70 |
| **Technical Specification (3 h)** | Compare each cited section name, and the counts of 17 features and 110 requirements | Every citation matches |
| **GitHub figures (3 h)** | Point readers to the PDFs, or allow relative image links and change the documents | A GitHub reader can see each figure |
| **Schedule questions (3 h)** | Answer the table at the end of `blueprint/scheduleBasis/schedule-basis.md` | Six answers recorded |
| **M-02 wording (2 h)** | Align `blueprint/plan/4-requirements-and-acceptance.md:360` with `blueprint/plan/5-implementation-plan.md:662` and `:783`, then print the changed PDF (Section 9.7) | One statement of the gate |
| **Recorded departures (1 h)** | Decide on rows 1, 2 and 10 of Section 5.2 | Each is accepted or has an owner |
| **Reader checks (2 h)** | Try a screen reader, a paper print, a second PDF viewer, and the CSVs in a spreadsheet | Each works, or a change is listed |

# 3. Test Results

The repository has no unit or integration test suite, and the plan rules out running the application. The checks below take that place. All were run on commit `50b0af2`.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
| --- | --- | ---: | ---: | ---: | --- | --- |
| Acceptance checks of the plan (AAP 0.10.2) | Python 3.13, Poppler 26.01 | 11 | 10 | 1 | 11 of 12; the plan skips the twelfth | Files, sections, wording, figures, PDFs and schedule values meet the plan. The one failure is the commit history. |
| Size counts | Separate Python count of the legacy source | 14 | 14 | 0 | 69 files, 27,854 lines | The headline size figures match the code |
| Register generation | Extraction from source, compared byte for byte | 18 | 18 | 0 | All 18 CSVs of `blueprint/plan/data` | The registers follow from the code |
| Source references | Python range check | 5,523 | 5,523 | 0 | 7 registers | Every cited source line exists |
| Quoted content | Python search of the legacy source | 530 | 530 | 0 | 150 error codes, 338 routine names, 42 messages | Codes stand at the cited lines; names and messages match the code |
| Traceability | Python joins | 117 | 117 | 0 | 74 requirements, 43 mandatory cases | Each requirement has a future-state rule, a test and a criterion; each mandatory case has a requirement and a criterion |
| Charts | Mermaid CLI 12.2, Vega-Lite 5.21 | 49 | 49 | 0 | 49 of 49 sources | Every figure can be drawn again; 44 match the committed PNG exactly and five differ only in edge smoothing |
| Documents and PDFs | Pandoc 3.14, Chrome 159 | 13 | 13 | 0 | 5 pages, 4 rebuilt PDFs, 4 PDFs in the viewer | Pages load without errors, and rebuilt PDFs have the same text and pages |

In addition, 22 register entries were read in full against the source lines they cite: 8 rules, 8 discrepancies and 6 security findings. All 22 hold.

**Not Covered**

- **Runtime behavior.** No statement about Oracle Forms, Oracle Reports or the database was observed in a running system. The plan excludes it.
- **The target design.** The .NET and React contracts, the 74 acceptance criteria and the 45 planned parity cases have never been run. The migration's first comparison tests them.
- **Meaning of most register entries.** The checks prove that lines, codes and names match. Reviewers should read more entries themselves, starting with the 20 security findings.
- **The Technical Specification.** Section names and facts quoted from it have not been compared with the document.
- **Assistive and paper use.** A live screen reader, a paper print, a second PDF viewer and a spreadsheet program were not tried. In a spreadsheet, a line range such as `11-19` in `2-discrepancies.csv` may turn into a date; import those columns as text.

# 4. Runtime Validation & UI Verification

There is no application to start. These are the ways a reader uses the package.

- ✅ **Documents as web pages:** all four, and the schedule basis, load in Chrome at 1280 px. All 41 embedded images show, with no console error and no sideways page scroll.
- ✅ **PDFs:** all 176 pages open in Chrome's viewer. No page is blank, and no content leaves the margins. 21 pages were read closely and are legible.
- ✅ **Links:** 23 of 23 CSV links open, and 6 of 6 in-page links land on their heading.
- ✅ **PDF navigation:** 78 headings match 78 bookmarks, and 25 of 25 link targets exist.
- ✅ **Chart sources:** 49 of 49 draw with freshly installed tools.
- ✅ **PDF rebuild:** four of four give the same text, page count and page images as the committed files.
- ⚠ **Large files on GitHub:** `3-target-design.md` (2.8 MB) and `5-implementation-plan.md` (3.7 MB) exceed the 2 MB up to which GitHub generally shows a formatted view.
- ❌ **Figures on GitHub:** a one-pixel sample sent to GitHub's Markdown service came back without its image data. The 41 embedded figures will therefore stay blank there; the eight charts built from emoji squares still show.

**Never exercised at runtime:** sign-in, screens, commits, handoffs and Oracle Reports output of the existing system, and every part of the proposed .NET and React system.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

44 of the 45 plan requirements are met. Several of them carry a departure, which Section 5.2 lists.

| Deliverable | Benchmark | Status | Progress |
| --- | --- | --- | --- |
| File set | Exactly the 129 planned files; `forms/`, `reports/`, `sql/`, `components/`, `docs/`, `README.md` and licenses unchanged | ✅ Pass | 129 of 129 |
| Document 2, Business rules and security | Planned sections in order; 4,773 of 6,500 words | ✅ Pass | 100% |
| Document 3, Target design | Planned sections in order; 7,498 of 7,500 words | ✅ Pass | 100% |
| Document 4, Requirements and acceptance | Planned sections in order; 5,085 of 6,500 words | ✅ Pass | 100% |
| Document 5, Implementation plan | Planned sections in order; 7,736 of 8,000 words, plus 4,052 of 4,500 in the schedule sections | ✅ Pass | 100% |
| Registers | 18 CSVs in `blueprint/plan/data` that agree with the code | ✅ Pass | 18 of 18 |
| Traceability | Each requirement has one future-state rule, a backlog item, a test and a criterion | ✅ Pass | 74 of 74 |
| Figures | Each has a source, a PNG, a caption and a breakdown table | ✅ Pass | 49 of 49 |
| PDF quality | US Letter, tagged, bookmarks, embedded fonts, 150 ppi or more (lowest is 192) | ✅ Pass | 4 of 4 |
| Schedule | Values follow from the stated inputs; no durations outside the four schedule sections | ✅ Pass | 100% |
| Clean text | No money, placeholders, em dashes or remarks on how the text was written | ✅ Pass | 4 of 4 |
| Commit history | Five commits with fixed messages | ❌ Fail | 70 commits |

## 5.2 AAP & Rule Divergences and Gaps

No user-specified rules were supplied (AAP 0.13), so every row below departs from the Agent Action Plan (AAP). None was asked for by a person. Rows 7 to 9 follow the plan's own order of precedence, in which executable code governs (AAP 0.1.2). Documents and charts named without a folder are in `blueprint/plan/`.

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
| --- | --- | --- | --- | --- |
| **1. Commit history.** Five commits with fixed messages, in a set order (0.12.5) | 70 commits from `52e76cd` to `50b0af2` | Files were committed as they were finished, with later edits in further commits. Published history was not rewritten. | History only; the files are the same | Regroup before merge (Section 9.6), or accept 70 |
| **2. Section lengths.** A word share per section (0.6.1) | Six sections are longer than their share. The paragraph below lists them. | No single reason is recorded. The plan also fixes the tables these sections hold, and its length check covers only document totals. | More to read in six places; every document total holds | Accept, or trim the six |
| **3. PDF build.** Pandoc, then Chrome, then a metadata step (0.12.2) | Extra steps between Pandoc and Chrome, and more print rules than 0.12.1 lists | Without them, long names break inside words and Chrome cuts overhanging letters | Better print. A build without these steps has other page breaks. | None for the delivered PDFs. After an edit, use Section 9.7. |
| **4. PDF margins.** One inch, set in the print style (0.12.1) | In `3-target-design.pdf`, a 90 px page margin plus 6 px of padding. `5-implementation-plan.pdf` has a similar edge setting. | Chrome cuts letters that reach past the page box | None visible: the text still starts one inch from the edge | None |
| **5. Chart layout.** One layout engine, dagre, for all Mermaid charts (0.12.1) | 17 of 41 sources set another layout, such as `charts/3-interface-map-calls.mmd`. Two also turn off HTML labels. | The default layout hides arrows or cuts labels in these charts, and the plan asks for legible figures | Clearer figures with the same content | None |
| **6. Users of the job contract.** Only the comparison harness uses the two job DTOs (0.7.5) | `web/features/reporting` is added "from wave 3" (`5-implementation-plan.md:971`) | The plan also says users request Oracle Reports output in the web client from wave 3 | The contract table agrees with the rollout order | None |
| **7. Scope code.** The plan calls it "printed" (0.3.4) | "Its scope code keeps the creation region" (`3-target-design.md:489`) | The layouts select the code but do not print it (`reports/xml/jf_rpt_crown_pipeline.xml:7-19`) | More exact | None |
| **8. Trace finding.** The switch logs "an edited field" (0.3.5) | "The current field" (`2-business-rules-and-security.md:272`, SF-20) | The code logs the field whether or not it was edited (`forms/jf_common.pld:478`) | The finding states the full exposure | None |
| **9. Failed reload.** Loaders catch their errors and show them (0.3.4) | Assessment notes are the exception: an error leaves them blank (`2-business-rules-and-security.md:136`) | The inner handler clears the notes and shows nothing (`forms/xml/jf_assessment_fmb.xml:138`) | The parity target matches the screen's real behavior | None |
| **10. Sequential IDs.** Rule IDs are sequential and never renumbered (0.4.3) | `BR-160` to `BR-163` are unused: 338 rules run to `BR-342` | Rows with no decision of their own are not rules (0.3.5), and issued IDs keep their number | A reader may look for four rules that do not exist | None, or add a note |

**Row 1, commit history (needs a decision; also in Section 1.4).** The plan wants one commit per document and a last one for the schedule basis, so that each can be reviewed or reverted alone. The branch instead holds 70 commits, and most documents are spread over several. Run `git log --oneline 556c515..50b0af2` to see them. The file content is not affected. The owner can regroup the branch into the five planned commits with the commands in Section 9.6; a trial in a separate clone gave the five messages in order and exactly the same files. The alternative is to accept the longer history, or to let the hosting service squash the merge into one commit.

**Row 2, section lengths (needs a decision).** Words delivered against the share: in document 3, High-level design 2,048 of 1,850 and Target integration architecture 3,132 of 2,000; in document 4, Functional parity matrix 2,086 of 1,800; in document 5, Defined scope of delivery 2,044 of 1,900, Master test strategy 1,583 of 600 and Risk register 748 of 700. The document ceilings hold, but document 3 has two words left. Accepting the lengths costs nothing. Trimming would remove detail that reviewers may want, mainly the interface tables and the parity method, so acceptance is the better choice unless readers find these sections too long.

# 6. Risk Assessment

These risks concern the use of the package. The migration's own 16 risks are in `blueprint/plan/5-implementation-plan.md`, Risk register.

| Risk | Category | Severity | Probability | Mitigation | Status |
| --- | --- | --- | --- | --- | --- |
| The 20 weaknesses in document 2 exist in the current system, and the document gives their file and line | Security | High | High | Limit who can read document 2. Assess the 13 High findings now instead of waiting for their migration step. | Open |
| The target design rests on source reading; no contract or parity case has been run | Technical | High | Medium | Run the read-only proof slice first and hold later work until it matches | Open, by design |
| A Forms result cannot be recorded for some cases. The failure run of `PC-03` and one extra check of `AC-17` may be impossible to stage in Forms. | Integration | High | Medium | Secure a Forms test environment before the proof slice, and agree on a substitute for these two checks | Open |
| The deployed Oracle release, the .NET provider and named-user sign-in do not fit together | Integration | High | Medium | Confirm the release and test two named users on one connection pool first | Open |
| The schedule extrapolates from one benchmark, a move from MUMPS to Rust and PostgreSQL | Technical | High | Medium | Answer the six schedule questions before using the dates or hours in a commitment | Open |
| Readers on GitHub miss the figures | Operational | Medium | High | Send the PDFs; settle the image form | Open |
| Documents, PDFs and CSVs drift apart after an edit, because the plan keeps the build scripts out of the repository | Operational | Medium | Medium | Name one owner. Change the Markdown first, then its chart, CSV and PDF (Section 9.7). | Open |
| A citation of the Technical Specification names a section that does not exist there | Integration | Medium | Low | Compare the citations before sign-off | Open |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (342h)" : 342
    "Remaining Work (43h)" : 43
```

**Remaining hours by category**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#B23AF2', 'titleColor': '#B23AF2'}}}}%%
xychart-beta horizontal
    title "Remaining hours by category (43h)"
    x-axis ["Document review", "Decisions and questions", "Technical Specification", "GitHub figures", "Schedule questions", "M-02 wording", "Reader checks", "Commit history", "Recorded departures"]
    y-axis "Hours" 0 --> 20
    bar [20, 8, 3, 3, 3, 2, 2, 1, 1]
```

| Priority | Hours | Share of remaining work |
| --- | ---: | ---: |
| High | 29 | 67% |
| Medium | 11 | 26% |
| Low | 3 | 7% |
| **Total** | **43** | **100%** |

# 8. Summary & Recommendations

The project is 88.8% complete: 342 of 385 hours. All 129 planned files are delivered. The four documents describe the current rules, the target system, the acceptance terms and the order of work for all 52 modules of JusticeFlow. The figures, registers and PDFs agree with each other and with the source code, and no existing file changed.

The remaining 43 hours are human work, and 29 of them are high priority. Most of that is reading and deciding: reviewers accept the documents, and the client confirms the target stack, the proof-slice acceptance criteria and six proposed or required differences from today's behavior. One plan requirement is not met, the five-commit history. It affects the history only and can be closed in about an hour.

The path to acceptance is short. Review the PDFs, record the answers to the open questions, align the M-02 gate wording, settle the commit history, and merge. The migration can then start with its read-only proof slice, which needs a Forms test environment and the client's entry decisions.

**Readiness.** The package is ready for review now. It is ready for sign-off once the five items in Section 1.4 are closed. It is not evidence that the target system works: nothing has been built, and no behavior was observed in a running Oracle Forms system. The 20 security findings describe the system in use today and deserve attention before the migration reaches them.

| Success measure | Target | Now |
| --- | ---: | ---: |
| Planned files delivered | 129 | 129 |
| Plan requirements met | 45 | 44 |
| Requirements with a full trace | 74 | 74 |
| Open-question rows answered | 47 | 0 |
| Security findings with a decision | 20 | 0 |

# 9. Development Guide

The package needs no build to be read: open the four PDFs in `blueprint/plan/`. The steps below are for people who want to browse the Markdown with its figures, check the data or redraw a chart. All commands were run on Linux with bash.

## 9.1 System Prerequisites

- Linux with bash, or a similar shell. About 1 GB of free disk space for the tools.
- Git, `curl`, Node.js 22 with npm, and Python 3.13 with the `venv` module.
- Google Chrome at `/usr/bin/google-chrome`.
- No database, Oracle Forms, Java or .NET is needed. Do not run the scripts in `sql/` or compile the forms for this work.

## 9.2 Environment Setup

Run every block of this section from the root of the repository, in one shell.

```bash
export TOOLS="$HOME/doc-tools"          # outside the repository
export OUT="$HOME/justiceflow-preview"  # preview files, outside the repository
mkdir -p "$TOOLS" "$OUT"
```

Create the two settings files for the chart tool:

```bash
cat > "$TOOLS/puppeteer.json" <<'EOF'
{ "executablePath": "/usr/bin/google-chrome", "args": ["--no-sandbox"] }
EOF
cat > "$TOOLS/mermaid.json" <<'EOF'
{
  "theme": "base", "look": "classic", "layout": "dagre",
  "themeVariables": {
    "background": "#FFFFFF", "fontFamily": "Liberation Sans, Arial, sans-serif", "fontSize": "16px",
    "primaryColor": "#FFFFFF", "primaryTextColor": "#000000", "primaryBorderColor": "#0072B2",
    "secondaryColor": "#BFBFBF", "secondaryTextColor": "#000000", "secondaryBorderColor": "#000000",
    "tertiaryColor": "#FFFFFF", "tertiaryTextColor": "#000000", "tertiaryBorderColor": "#BFBFBF",
    "lineColor": "#000000", "textColor": "#000000", "titleColor": "#000000",
    "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#FFFFFF", "clusterBorder": "#BFBFBF",
    "quadrant1Fill": "#FFFFFF", "quadrant2Fill": "#FFFFFF", "quadrant3Fill": "#FFFFFF", "quadrant4Fill": "#FFFFFF",
    "quadrant1TextFill": "#000000", "quadrant2TextFill": "#000000",
    "quadrant3TextFill": "#000000", "quadrant4TextFill": "#000000",
    "quadrantPointFill": "#0072B2", "quadrantPointTextFill": "#000000", "quadrantTitleFill": "#000000",
    "quadrantXAxisTextFill": "#000000", "quadrantYAxisTextFill": "#000000",
    "quadrantInternalBorderStrokeFill": "#BFBFBF", "quadrantExternalBorderStrokeFill": "#000000",
    "xyChart": { "backgroundColor": "#FFFFFF", "titleColor": "#000000",
      "xAxisLabelColor": "#000000", "xAxisTitleColor": "#000000", "xAxisTickColor": "#000000", "xAxisLineColor": "#000000",
      "yAxisLabelColor": "#000000", "yAxisTitleColor": "#000000", "yAxisTickColor": "#000000", "yAxisLineColor": "#000000",
      "plotColorPalette": "#0072B2, #E69F00, #BFBFBF, #F0E442" }
  }
}
EOF
```

## 9.3 Dependency Installation

```bash
PUPPETEER_SKIP_DOWNLOAD=1 npm install --yes --no-fund --no-audit --prefix "$TOOLS" \
  @mermaid-js/mermaid-cli@12.2.0 mermaid@12.4.1 puppeteer@25.19.0
python3 -m venv "$TOOLS/venv"
"$TOOLS/venv/bin/pip" install -q vl-convert-python==1.9.0.post1
curl -fsSL https://github.com/jgm/pandoc/releases/download/3.14/pandoc-3.14-linux-amd64.tar.gz | tar -xz -C "$TOOLS"
"$TOOLS/node_modules/.bin/mmdc" --version        # expected: 12.2.0
"$TOOLS/pandoc-3.14/bin/pandoc" --version | head -1   # expected: pandoc 3.14
```

Only Pandoc is needed to browse the documents.

## 9.4 View the Documents

```bash
for b in 2-business-rules-and-security 3-target-design 4-requirements-and-acceptance 5-implementation-plan; do
  "$TOOLS/pandoc-3.14/bin/pandoc" -f gfm -t html5 --standalone -M pagetitle="$b" -M lang=en-US \
    "blueprint/plan/$b.md" -o "$OUT/$b.html"
done
cp -r blueprint/plan/data "$OUT/"
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$OUT"
```

Open `http://127.0.0.1:8000/3-target-design.html`. Figures and CSV links work. Stop the server with Ctrl+C.

## 9.5 Verification Steps

**The change adds 129 files and touches nothing else:**

```bash
git diff --name-only 556c515 HEAD | wc -l                      # expected: 129
git diff --name-only 556c515 HEAD | grep -vc '^blueprint/'     # expected: 0
```

**Every CSV is well formed:**

```bash
python3 - <<'EOF'
import csv, glob
for p in sorted(glob.glob("blueprint/plan/data/*.csv") + glob.glob("blueprint/scheduleBasis/data/*.csv")):
    with open(p, encoding="utf-8", newline="") as f:
        rows = list(csv.reader(f, strict=True))
    assert all(len(r) == len(rows[0]) for r in rows), p
    print(f"{p}: {len(rows) - 1} rows")
EOF
```

Expected: 22 lines, among them `2-business-rules.csv: 338 rows` and `4-requirements.csv: 74 rows`. `2-missing-db-objects.csv: 0 rows` is correct, because every referenced name was found.

**A chart draws from its source:**

```bash
"$TOOLS/node_modules/.bin/mmdc" -p "$TOOLS/puppeteer.json" -c "$TOOLS/mermaid.json" -s 2 --size 800 -b white \
  -i blueprint/plan/charts/5-phase-flow.mmd -o "$OUT/5-phase-flow.png"
"$TOOLS/venv/bin/python" -c "import vl_convert as v,sys;s=open(sys.argv[1]).read();open(sys.argv[2],'wb').write(v.vegalite_to_png(s,vl_version='5.21',scale=2))" \
  blueprint/plan/charts/5-person-hours.vl.json "$OUT/5-person-hours.png"
cmp "$OUT/5-phase-flow.png" blueprint/plan/charts/5-phase-flow.png && echo same
cmp "$OUT/5-person-hours.png" blueprint/plan/charts/5-person-hours.png && echo same
```

Expected: `same` twice, given the versions in Appendix D and the Liberation Sans font.

## 9.6 Example Usage

**Follow one requirement from rule to acceptance:**

```bash
python3 - <<'EOF'
import csv
for r in csv.DictReader(open("blueprint/plan/data/4-traceability.csv", encoding="utf-8")):
    if r["req_id"] == "REQ-38":
        print(r["fbr_id"], r["bl_ids"], r["wp_id"], r["tc_id"], r["ac_id"])
EOF
```

Expected: `FBR-02 BL-16 WP-05 TC-38 AC-38`.

**Regroup the branch into the five planned commits.** Do this last, after any edit from Section 2.2. Start on the plan branch with a clean tree. The commands make a new branch and leave the old one as it is.

```bash
PLAN=$(git rev-parse HEAD)
git switch -c plan-five-commits 556c515
git checkout "$PLAN" -- blueprint && git reset -q
commit_doc() {
  git add blueprint/plan/$1-* blueprint/plan/charts/$1-* blueprint/plan/data/$1-*
  git commit -q -m "$2" -m "Sections: $(grep '^## ' blueprint/plan/$1-*.md | sed 's/^## //' | paste -sd ';' | sed 's/;/; /g')"
}
commit_doc 2 "Add Business rules and security (Markdown and PDF)"
commit_doc 3 "Add Target design (Markdown and PDF)"
commit_doc 4 "Add Requirements and acceptance (Markdown and PDF)"
commit_doc 5 "Add Implementation plan (Markdown and PDF)"
git add blueprint/scheduleBasis && git commit -q -m "Add schedule basis"
git log --reverse --format=%s 556c515..HEAD          # expected: the five messages above
git diff --quiet "$PLAN" HEAD && echo "same content"  # expected: same content
```

Push the new branch and merge it without squashing, so that `main` receives the five commits.

## 9.7 Print a PDF After an Edit

Save this script outside the repository. It puts the PNG in place of each emoji chart, prints with Chrome, and leaves only the title and language as metadata.

```bash
cat > "$TOOLS/makepdf.py" <<'EOF'
import base64, glob, json, os, re, subprocess, sys
name, title = sys.argv[1:3]                       # run from the repository root
tools, out = os.environ["TOOLS"], os.environ["OUT"]
png = {}                                          # caption -> PNG of each emoji chart
for spec in glob.glob(f"blueprint/plan/charts/{name[0]}-*.vl.json"):
    data = base64.b64encode(open(spec[:-8] + ".png", "rb").read()).decode()
    png[json.load(open(spec, encoding="utf-8"))["description"]] = data
text = open(f"blueprint/plan/{name}.md", encoding="utf-8").read()
chart = re.compile(r"^[🟧🟦⬜🟨🔶] .*?^(\*([^*\n]+)\*)$", re.M | re.S)
text = chart.sub(lambda m: f"![{m[2]}](data:image/png;base64,{png.pop(m[2])})\n\n{m[1]}", text)
assert not png, f"no place found for {list(png)}"
css = """@page{size:Letter;margin:1in}
body{margin:0;padding:0;max-width:none;font:10.5pt/1.4 'Liberation Sans',Arial,sans-serif}
h1,h2,h3{break-after:avoid} code{font-family:'Liberation Mono',monospace;white-space:normal;overflow-wrap:anywhere} pre{white-space:pre-wrap}
table{width:100%;max-width:6.5in;border-collapse:collapse;font-size:8.5pt} thead{display:table-header-group}
th,td{border:.5pt solid #BFBFBF;padding:3pt 4pt;text-align:left;vertical-align:top;overflow-wrap:break-word}
tr{break-inside:avoid} img{display:block;zoom:.5;max-width:13in;max-height:16.8in}
p:has(>img){break-inside:avoid;break-after:avoid}"""
open(f"{out}/print.css", "w").write(css)
open(f"{out}/print.md", "w", encoding="utf-8").write(text)
subprocess.run([f"{tools}/pandoc-3.14/bin/pandoc", "-f", "gfm", "-t", "html5", "--standalone", "--embed-resources",
    "-c", f"{out}/print.css", "-M", f"pagetitle={title}", "-M", "lang=en-US", f"{out}/print.md", "-o", f"{out}/print.html"], check=True)
html = open(f"{out}/print.html", encoding="utf-8").read()
html = re.sub(r"<(/?)strong>", r"<\1b>", re.sub(r"<(/?)em>", r"<\1i>", html))   # tags older PDF readers know
open(f"{out}/print.html", "w", encoding="utf-8").write(html)
subprocess.run(["google-chrome", "--headless", "--no-sandbox", "--no-pdf-header-footer", "--generate-pdf-document-outline",
    f"--print-to-pdf={out}/raw.pdf", f"file://{out}/print.html"], check=True, stderr=subprocess.DEVNULL)
pdf = open(f"{out}/raw.pdf", "rb").read()
blank = lambda m: b" " * len(m[0])                # same length, so the PDF index stays valid
pdf = re.sub(rb"/(?:Creator|Producer|CreationDate|ModDate) ?\((?:\\.|[^()\\])*\)", blank, pdf)
pdf = re.sub(rb"/URI \(file://[^)]*/(data/[^/)]+\.csv)\)", lambda m: (b"/URI (" + m[1] + b")").ljust(len(m[0])), pdf)
open(f"{out}/{name}.pdf", "wb").write(pdf)
EOF
python3 "$TOOLS/makepdf.py" 5-implementation-plan "Implementation plan"
```

The PDF appears in `$OUT`. In a trial, all four documents came out as tagged US Letter files with every figure, bookmark and CSV link, and with embedded fonts. They have 39, 45, 32 and 71 pages instead of 36, 42, 30 and 68, because the committed PDFs use further layout steps (Section 5.2, row 3). Look at each page before you replace a committed PDF.

The other titles are "Business rules and security", "Target design" and "Requirements and acceptance".

## 9.8 Troubleshooting

- **`mmdc` cannot find a browser:** set `executablePath` in `$TOOLS/puppeteer.json` to your Chrome.
- **Chrome stops at once with an abort signal:** the path of the temporary folder is too long. Set `TMPDIR` to a short path.
- **Chrome prints D-Bus errors:** they are harmless. Judge by the exit code and the output file.
- **A chart differs from its PNG by a few edge pixels:** expected for `3-agency-states`, `4-acceptance-lifecycle` and the three `5-component-hosts` charts. Leave the committed file.
- **Figures are blank on GitHub:** GitHub drops embedded image data. Use the PDFs or Section 9.4.
- **A CSV value looks like a date in a spreadsheet:** import the columns as text.
- **`git switch` refuses to change branch:** commit or stash your own changes first.

# 10. Appendices

## A. Command Reference

| Purpose | Command |
| --- | --- |
| List the delivered files | `git diff --name-status 556c515 HEAD` |
| Prove that existing files are unchanged | `git diff --quiet 556c515 HEAD -- forms reports sql components docs README.md LICENSE-APACHE LICENSE-MIT && echo unchanged` |
| Count the commits | `git rev-list --count 556c515..HEAD` |
| Find a rule, finding or requirement | `grep -rn 'SF-08' blueprint/plan/data` |

## B. Port Reference

The package opens no port. The optional local preview in Section 9.4 uses port 8000 on `127.0.0.1`.

## C. Key File Locations

| Path | Content |
| --- | --- |
| `blueprint/plan/2-business-rules-and-security.md`, `.pdf` | Current and future rules, transactions, security findings (36 pages) |
| `blueprint/plan/3-target-design.md`, `.pdf` | Target architecture, interfaces, gap analysis (42 pages) |
| `blueprint/plan/4-requirements-and-acceptance.md`, `.pdf` | Requirements, parity cases, traceability, acceptance (30 pages) |
| `blueprint/plan/5-implementation-plan.md`, `.pdf` | Scope, backlog, order, schedule, migration, tests, risks (68 pages) |
| `blueprint/plan/data/` | 18 CSV registers; the number in front of a name is the document it supports |
| `blueprint/plan/charts/` | 49 chart sources (41 Mermaid, 8 Vega-Lite) and 49 PNG files |
| `blueprint/scheduleBasis/` | Schedule arithmetic and questions for people; internal, not for customers |

## D. Technology Versions

| Tool | Version | Use |
| --- | --- | --- |
| Node.js, npm | 22.24.0, 11.21.3 | Runs the Mermaid tool |
| Mermaid CLI, Mermaid, puppeteer | 12.2.0, 12.4.1, 25.19.0 | Diagrams |
| vl-convert-python, Vega-Lite | 1.9.0.post1, 5.21 | Bar and step charts |
| Pandoc | 3.14 | Markdown to HTML |
| Google Chrome | 159 | Drawing and PDF print |
| Poppler | 26.01.0 | PDF inspection (optional) |
| Python | 3.13.18 | Data checks |

## E. Environment Variable Reference

| Variable | Meaning | Example |
| --- | --- | --- |
| `TOOLS` | Folder of the document tools, outside the repository | `$HOME/doc-tools` |
| `OUT` | Folder for preview files, outside the repository | `$HOME/justiceflow-preview` |
| `PUPPETEER_SKIP_DOWNLOAD` | `1` keeps npm from downloading a second browser | `1` |

No secret or credential is needed.

## F. Developer Tools Guide

**Order of work for an edit.** Change the Markdown first. If a figure changes, change its source in `charts/`, draw the PNG, and replace the image data at the end of the Markdown file. If a count changes, change the CSV as well. Print the PDF last, as Section 9.7 shows.

**Room for edits.** Word ceilings are 6,500 for documents 2 and 4, 7,500 for document 3, and 8,000 plus 4,500 for document 5. Document 3 has two words left, so shorten something before you add to it.

**Rules of the text.** No em dashes, no money, and no durations outside the four schedule sections of document 5. Issued IDs are never renumbered.

## G. Glossary

| Term | Meaning |
| --- | --- |
| **AAP** | Agent Action Plan, the plan this package was written to |
| **BR, FBR** | Current business rule; future-state business rule |
| **Companion check** | A check that a criterion needs beyond the 43 mandatory cases |
| **DTO** | Data transfer object: the typed request or answer of a web service |
| **M-01 to M-10** | Milestones of the migration; M-02 closes the proof slice |
| **Parity case** | A planned comparison of the same action in Oracle Forms and in the web client |
| **Proof slice** | The first, read-only comparison: case overview and charge assessment |
| **Sample** | Casework and Charge Assessment: 12 files, 11,170 lines |
| **SF** | Security finding in the current system |
| **VPD** | Virtual Private Database: Oracle row filters per named user |
