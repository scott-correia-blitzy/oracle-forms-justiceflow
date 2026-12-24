# JusticeFlow — Oracle Forms Enterprise Sample Application

JusticeFlow is a fictional, multi-agency justice-administration enterprise application built on **Oracle Forms 14c**, **Oracle Reports**, **Oracle Database (SQL / PL-SQL + Virtual Private Database)**, and **custom Oracle Forms Java Beans / Pluggable Java Components (PJCs)**.

Three independent agency contexts (**Police**, **Crown Prosecution**, and **Court Administration**) operate under row-level security isolation and exchange cases only through audited, trusted cross-agency handoffs. All people, places, organizations, and case records in the dataset are synthetic and fictional.

## Architecture Overview

| Layer | Directory | Files | LOC | Highlights |
|---|---|---:|---:|---|
| **Oracle Forms2XML** | `forms/xml/` | 16 | 2,419 | 15 `FormModule` screens + 1 `MenuModule` (`jf_menu_mmb.xml`); 38 blocks, 41 canvases, 706 items, 333 triggers, 240 program units; validated against Oracle Forms 14c XSD |
| **Shared PL/SQL Library** | `forms/jf_common.pld` | 1 | 656 | 29 shared procedures/functions for session bootstrap, role checks, navigation, theming, and `FORMS_DDL` transaction handling |
| **Oracle Reports XML** | `reports/xml/` | 6 | 840 | Case Audit History, Crown Pipeline, Daily Docket, Queue Aging, Records Retention, and Room Utilization |
| **Oracle SQL & PL/SQL** | `sql/` | 23 | 19,403 | 62 tables (`JF_DATA`, `JF_SEC`), 22 verification views (`JF_VERIFY_V`), 23 distinct PL/SQL API/security packages (`JF_API`, `JF_SEC`), and 7 Oracle VPD row-level security policies |
| **Java Bean / PJC UI Components** | `components/` | 23 `.java` (+12 meta/usage) | 4,536 (+820) | 6 custom Swing/Forms PJCs: `JfAppHeader`, `JfSideNav`, `JfProcessBar`, `JfMetricCards`, `JfActivityTimeline`, `JfSchedulerCalendar` |
| **Domain Architecture Docs** | `docs/` | 10 | 1,773 | System architecture, ERD, data model, agency workflow state map, aggregate lifecycles, API contracts, report contracts, security matrix, UI wireframes |

## Enterprise Modernization Patterns Represented

- **Split business logic across tiers:** UI triggers and program units in Forms XML, shared client logic in `jf_common.pld`, and core domain orchestration in PL/SQL API packages (`JF_API.*`).
- **Database-enforced security (Oracle VPD / DBMS_RLS):** Multi-schema separation (`JF_DATA`, `JF_SEC`, `JF_API`), regional/unit row-level security policies, dual-control membership/records approvals, and time-limited sealed-case access grants.
- **Cross-agency trusted handoffs:** Outbox/inbox event delivery (`JF_OUTBOX_EVENT`, `JF_INBOX_RECEIPT`) with idempotency tracking (`JF_REQUEST_IDEMPOTENCY`) and dedicated VPD handoff security (`JF_SEC.JF_VPD_HANDOFF`).
- **Explicit Forms transaction control:** Forms triggers avoid bare `COMMIT`/`ROLLBACK` in favor of `FORMS_DDL('COMMIT')` / `FORMS_DDL('ROLLBACK')` around PL/SQL API calls.
- **Custom Java Bean / PJC UI extensions:** Six custom Java UI widgets embedded via Forms Bean Areas (`ImplementationClass`), representing one of the most common real-world Oracle Forms migration challenges.
- **Oracle Reports integration:** Six declarative Oracle Reports XML definitions backed by PL/SQL dataset APIs (`20_report_datasets.sql`).

## Directory Structure

```
forms/
  jf_common.pld          # Shared Oracle Forms PL/SQL library
  xml/                   # 15 FormModule + 1 MenuModule Forms2XML files
reports/
  xml/                   # 6 Oracle Reports XML definitions
sql/                     # 23 ordered Oracle DDL, VPD, seed, and PL/SQL package scripts
components/              # 6 custom Java Bean / PJC UI components (source, tests, FORMS-USAGE.md)
docs/                    # Domain architecture, ERD, lifecycles, security matrix, and API contracts
```

## Attribution & License

This standalone repository is extracted from the `examples/justiceflow/` sample application in [richfrem/oracle-forms-workbench](https://github.com/richfrem/oracle-forms-workbench), with its Oracle Forms2XML files pre-generated from the upstream form builders and validated against the Oracle Forms 14c XSD.

Dual-licensed under the **Apache License, Version 2.0** (`LICENSE-APACHE`) or the **MIT License** (`LICENSE-MIT`), at your option, matching the upstream repository.
