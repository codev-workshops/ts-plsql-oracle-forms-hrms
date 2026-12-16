# HRMS Modernization Blueprint

> **Related Documents:** [Component Mapping](./COMPONENT_MAPPING.md) | [Phased Cutover Plan](./CUTOVER_PLAN.md) | [Risk Register](./RISK_REGISTER.md)

## 1. Executive Summary & Scope Verification

This blueprint evaluates four modernization strategies across the seven functional areas of the legacy **Oracle Forms 12c / Oracle Database 19c HRMS** application (`codev-workshops/ts-plsql-oracle-forms-hrms`), grounded directly in the exported source artifacts.

### Documented vs. Actual Artifact Inventory

A codebase audit reveals significant discrepancies between `README.md` / package headers and the artifacts actually present in the repository. All downstream planning ([COMPONENT_MAPPING.md](./COMPONENT_MAPPING.md), [CUTOVER_PLAN.md](./CUTOVER_PLAN.md), [RISK_REGISTER.md](./RISK_REGISTER.md)) is anchored to the **verified actual inventory**, while explicitly accounting for missing/unexported modules.

| Artifact Type | Documented (`README.md` / Headers) | Verified Actual in Repo | Discrepancies & Evidence |
| :--- | :--- | :--- | :--- |
| **Forms XML Exports** | 18 forms (`README.md:36`); 10 named (`README.md:56-65`) | **6 XML exports** (`forms/xml-exports/*.xml`) | Missing exports: `HRMS_DEPARTMENT.xml` (referenced in `plsql/packages/PKG_EMPLOYEE.pks:7`, `README.md:57`), `HRMS_REPORTS.xml` (`plsql/packages/PKG_REPORTING.pks:7`, `forms/xml-exports/HRMS_MENU.xml:119,161`, `forms/menus/HRMS_MENU.mmb.sql:46`), `HRMS_ADMIN` (`forms/xml-exports/HRMS_MENU.xml:165`, `forms/menus/HRMS_MENU.mmb.sql:47`), `HRMS_LOV.xml` & `HRMS_TOOLBAR.xml` (`README.md:64-65`). |
| **PL/SQL Libraries (PLL)** | Shared PLL libraries (`README.md:101`) | **2 PLL exports** (`forms/libraries/`) | `HRMS_COMMON_LIB.pll.sql` (151 lines) and `HRMS_VALIDATION_LIB.pll.sql` (135 lines). |
| **Menu Modules (MMB)** | Role-based `.mmb` (`README.md:102`) | **1 MMB export** (`forms/menus/HRMS_MENU.mmb.sql`) | References unexported forms `HRMS_REPORTS` (`:46`) and `HRMS_ADMIN` (`:47`), plus `WIN_CHANGE_PWD` (`:50`). |
| **PL/SQL Packages** | 12 packages (`README.md:36,68-79`) | **11 packages** (`plsql/packages/*.pks/.pkb`) | `PKG_DEPARTMENT` (`README.md:69`) does not exist in `plsql/packages/`. |
| **Oracle Reports** | 8 reports (`.rdf/.rep`, `README.md:36`) | **0 report files** | No `.rdf`/`.rep` files exist; reporting logic resides in `PKG_REPORTING` (`plsql/packages/PKG_REPORTING.pkb`) and 6 views (`schema/views/hrms_views.sql`). |
| **Database Tables** | 42 tables (`README.md:44`) | **30 tables** across 4 DDL scripts (`schema/tables/`) | `USER_CREDENTIALS` (`plsql/packages/PKG_SECURITY.pkb:60,230`) and `RPT_*` tables (`plsql/packages/PKG_REPORTING.pkb:201`) are referenced in comments/code but absent from DDL. |
| **Database Views** | 15 views (`README.md:45`) | **6 views** (`schema/views/hrms_views.sql`) | `VW_ACTIVE_EMPLOYEES`, `VW_ORG_HIERARCHY`, `VW_EMPLOYEE_COMPENSATION`, `VW_LEAVE_SUMMARY`, `VW_PAYROLL_LATEST`, `VW_PENDING_APPROVALS`. |
| **Database Triggers** | 200+ triggers (`README.md:46`) | **6 triggers** across 2 files (`plsql/triggers/`) | `trg_audit.sql` (3) and `trg_employees.sql` (3); `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:78-109`) references non-existent `EMPLOYEE_HISTORY` columns (`HISTORY_ID`, `CHANGE_DATE`, `OLD_VALUE`, `NEW_VALUE`, `CHANGED_BY`, `CHANGE_REASON`). |
| **Sequences** | Sequences (`README.md:87`) | **29 sequences** (`schema/sequences/hrms_sequences.sql`) | `SEQ_EMP_NUMBER` (`hrms_sequences.sql:21`) is unused by `PKG_EMPLOYEE.generate_emp_number` (`PKG_EMPLOYEE.pkb:43-46`), which uses `MAX()+1`. |
| **Other Directories** | `procedures/`, `functions/`, `types/`, `indexes/`, `constraints/`, `config/`, `docs/` (`README.md:80-92`) | **0 files** (directories absent) | Only `data/seed/01_reference_data.sql` and `02_employee_data.sql` exist outside `forms/`, `plsql/`, `schema/`. |
| **Automated Tests** | None (`README.md:120`) | **0 test files** | Confirmed: all regression verification is manual via Oracle Forms. |

---

## 2. Modernization Strategies Evaluated

Each functional area is evaluated against four candidate strategies:

- **(a) Lift-and-Shift to Oracle APEX** — Replace Oracle Forms UI with Oracle APEX pages running directly on the existing Oracle Database 19c schema and PL/SQL packages.
- **(b) Rewrite as Spring Boot + React** — Re-architect business logic into Java 17 / Spring Boot REST microservices (or modular monolith) with JPA/Hibernate, paired with a React TypeScript SPA, decoupling from Oracle Forms and enabling database portability (PostgreSQL or Oracle).
- **(c) Rewrite as .NET + Blazor** — Re-architect business logic into ASP.NET Core (.NET 8) + EF Core services paired with a Blazor WebAssembly/Server frontend.
- **(d) Hybrid (ORDS + New UI)** — Retain existing PL/SQL packages and views in Oracle DB, expose them as REST endpoints via **Oracle REST Data Services (ORDS)** (or thin Spring JDBC wrappers), and build a modern React UI layer on top.

### Scoring Rubric (1 = Poor Fit / High Friction, 5 = Strong Fit / Low Friction)

| Dimension | Weight | Evaluation Criteria |
| :--- | :---: | :--- |
| **Business-Logic Complexity** | 25% | How cleanly the strategy handles existing rules, calculations, state machines, and hidden trigger/PLL logic. |
| **Data Coupling** | 25% | How well the strategy accommodates Oracle-specific SQL/PL/SQL constructs (`CONNECT BY`, `UTL_FILE`, `SYS_REFCURSOR`, `%ROWTYPE`, autonomous transactions, virtual columns). |
| **Team Skill Availability** | 25% | Market & enterprise hiring/upskilling availability for long-term maintenance (Java/React > .NET/Blazor > APEX/PL/SQL). |
| **Risk Tolerance** | 25% | Financial, security, and operational risk during migration and cutover (lower blast radius / better testability = higher score). |

---

## 3. Functional Area Evaluations

### 3.1 Employee Management
- **Source Footprint:** `forms/xml-exports/HRMS_EMPLOYEE.xml` (538 lines; 2 blocks exported vs. 5 documented in header `:11`), `plsql/packages/PKG_EMPLOYEE.pks/.pkb` (1,158 lines), `plsql/triggers/trg_employees.sql` (130 lines), `forms/libraries/HRMS_VALIDATION_LIB.pll.sql`, tables `DEPARTMENTS`, `LOCATIONS`, `JOB_GRADES`, `JOB_TITLES`, `EMPLOYEES`, `EMPLOYEE_HISTORY`, `EMPLOYEE_DEPENDENTS`, `EMERGENCY_CONTACTS` (`schema/tables/01_core_tables.sql`).
- **Key Technical Findings:**
  - Circular dependency with `PKG_PAYROLL`: `PKG_EMPLOYEE.pkb:275,617,778` calls `PKG_PAYROLL.create_salary_record`, while `PKG_PAYROLL.pks:6,9` declares dependency on `PKG_EMPLOYEE` (`is_active` check) and directly queries `EMPLOYEES` (`PKG_PAYROLL.pkb:297-302`).
  - Hidden/duplicated logic across 3 layers: `HRMS_EMPLOYEE.xml:370-413` (`WHEN-VALIDATE-ITEM`: hire date ≤ +90 days), `plsql/triggers/trg_employees.sql:35-38` (`TRG_EMP_BEFORE_INSERT`: hire date ≤ +180 days), and `PKG_EMPLOYEE.pkb:203-241` (soft salary-range warning).
  - Security/concurrency defects: SQL injection in `PKG_EMPLOYEE.search_employees` (`PKG_EMPLOYEE.pkb:465-494`), race condition in `generate_emp_number` (`PKG_EMPLOYEE.pkb:39-55`), autonomous-transaction history logging (`PKG_EMPLOYEE.pkb:137-179`), and `CONNECT BY` timeout risk in `get_org_chart` (`PKG_EMPLOYEE.pkb:822-840`) and `VW_ORG_HIERARCHY` (`schema/views/hrms_views.sql:47-57`).
  - `HRMS_DEPARTMENT` form (`README.md:57`, `PKG_EMPLOYEE.pks:7`) and `PKG_DEPARTMENT` (`README.md:69`) are missing; department CRUD must be confirmed with stakeholders and built cleanly.

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 3 | 5 | 2 | 3 | **3.25** |
| **(b) Spring Boot + React** | **4** | **3** | **5** | **4** | **4.00** |
| (c) .NET + Blazor | 4 | 3 | 3 | 4 | **3.50** |
| (d) Hybrid (ORDS + React) | 2 | 4 | 3 | 2 | **2.75** |

- **Recommendation: Careful Rewrite as Spring Boot + React (b).** Retaining `PKG_EMPLOYEE` via Hybrid/APEX perpetuates the `PKG_EMPLOYEE`↔`PKG_PAYROLL` cycle, three-way validation drift, SQL injection in `search_employees`, and broken `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:78-109`). A disciplined Spring Boot + React rewrite consolidates all lifecycle rules (`hire`, `transfer`, `promote`, `terminate`, `rehire`), replaces `CONNECT BY` with bounded recursive CTEs/closure tables, and breaks the payroll cycle via an extracted salary-record service (see [CUTOVER_PLAN.md](./CUTOVER_PLAN.md#phase-4-break-cycle--coordinated-cutover--hrms_employee--hrms_payroll)).

---

### 3.2 Payroll Processing
- **Source Footprint:** `forms/xml-exports/HRMS_PAYROLL.xml` (166 lines), `plsql/packages/PKG_PAYROLL.pks/.pkb` (1,061 lines), `plsql/triggers/trg_audit.sql:10-41` (`TRG_SALARY_AUDIT`), 9 tables in `schema/tables/02_payroll_tables.sql`, `VW_PAYROLL_LATEST` (`schema/views/hrms_views.sql:109-129`).
- **Key Technical Findings:**
  - Highest financial-correctness risk in the system: hard-coded 2024 federal brackets & FICA wage base (`PKG_PAYROLL.pkb:7-14,643-677`), simplified flat state tax rates (`PKG_PAYROLL.pkb:703-715`), `TAX_BRACKETS` table (`02_payroll_tables.sql:159-173`) exists but is completely ignored, and `v_taxable_income` skips pretax deductions (`PKG_PAYROLL.pkb:437`).
  - Documented calculation bugs in `PKG_PAYROLL.pks:10-12`: overtime/holiday bug and YTD mid-year-hire reset edge cases; `get_payslip` returns `0` placeholders for `YTD_GROSS`/`YTD_NET` (`PKG_PAYROLL.pkb:784-785`).
  - Operational hazards: row-by-row cursor loop with partial `COMMIT` every 50 employees (`PKG_PAYROLL.pkb:296-327`), compile-breaking `SQLERRM` inside SQL `VALUES` (`PKG_PAYROLL.pkb:317`), and `UTL_FILE` CSV pay-register export (`PKG_PAYROLL.pkb:826-894`).

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 2 | 4 | 2 | 2 | **2.50** |
| **(b) Spring Boot + React** | **4** | **3** | **5** | **4** | **4.00** |
| (c) .NET + Blazor | 4 | 3 | 3 | 4 | **3.50** |
| (d) Hybrid (ORDS + React) | 2 | 4 | 3 | 2 | **2.75** |

- **Recommendation: Careful Rewrite as Spring Boot + React (b) with Mandatory Parallel-Run Reconciliation.** Financial calculation logic must be externalized into a deterministic, unit-tested, table-driven Java calculation engine (reading `TAX_BRACKETS`, handling pretax deductions properly, and using Spring Batch chunk transactions with idempotent restartability instead of partial-commit cursor loops). Because payroll correctness is non-negotiable, cutover requires ≥2 parallel pay cycles reconciling legacy vs. target to the cent (see [CUTOVER_PLAN.md](./CUTOVER_PLAN.md#phase-4-break-cycle--coordinated-cutover--hrms_employee--hrms_payroll) and [RISK_REGISTER.md](./RISK_REGISTER.md#top-10-risks-summary-table)).

---

### 3.3 Leave Management
- **Source Footprint:** `forms/xml-exports/HRMS_LEAVE.xml` (219 lines), `plsql/packages/PKG_LEAVE.pks/.pkb` (801 lines), `plsql/triggers/trg_audit.sql:47-60` (`TRG_LEAVE_REQUEST_AUDIT`), 5 tables in `schema/tables/03_leave_tables.sql`, `VW_LEAVE_SUMMARY` (`schema/views/hrms_views.sql:86-103`).
- **Key Technical Findings:**
  - Cleanest bounded context in the codebase: `PKG_LEAVE` is an edge-of-graph consumer (`PKG_LEAVE.pks:6`) — no other package depends on `PKG_LEAVE` (only `PKG_EMPLOYEE.terminate_employee` directly cancels `PENDING` rows in `LEAVE_REQUESTS`, `PKG_EMPLOYEE.pkb:668-683`).
  - Moderate, self-contained business rules: min-tenure check (`PKG_LEAVE.pkb:107-113`), 5-day backdating cap (`:120-126`), half-day = `0.5` (`:129-134`), auto-approve when `REQUIRES_APPROVAL = 'N'` (`:170,200-202`), balance formula `OPENING + ACCRUED - USED + ADJUSTMENT - PENDING` (`03_leave_tables.sql:47`, `PKG_LEAVE.pkb:376`).
  - Known edge-case bugs (`PKG_LEAVE.pks:8-11`): half-day overlap ignored (`check_leave_overlap`, `PKG_LEAVE.pkb:45-62`), carryover double-expiry (`expire_carryover`, `:610-623`), observed holidays not excluded (`calculate_business_days`, `:12-40`), and partial commits every 100 employees in `run_monthly_accrual` (`:543-545`).

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 4 | 4 | 2 | 3 | **3.25** |
| **(b) Spring Boot + React** | **5** | **4** | **5** | **5** | **4.75** |
| (c) .NET + Blazor | 5 | 4 | 3 | 5 | **4.25** |
| (d) Hybrid (ORDS + React) | 3 | 4 | 3 | 3 | **3.25** |

- **Recommendation: Full Rewrite as Spring Boot + React (b) — Pilot Module (Phase 1).** Self-contained rules, low coupling, and zero downstream package callers make Leave Management the ideal pilot to validate the target stack, CI/CD, auth, and dual-run patterns while fixing the known half-day, holiday, and carryover bugs cleanly.

---

### 3.4 Performance Reviews
- **Source Footprint:** `forms/xml-exports/HRMS_PERFORMANCE.xml` (131 lines), `plsql/packages/PKG_PERFORMANCE.pks/.pkb` (417 lines), 3 tables in `schema/tables/04_performance_tables.sql` (`REVIEW_CYCLES`, `PERFORMANCE_REVIEWS`, `PERFORMANCE_GOALS`), `VW_PENDING_APPROVALS` (`schema/views/hrms_views.sql:149-159`).
- **Key Technical Findings:**
  - Simple workflow state machine (`NOT_STARTED → SELF_REVIEW → MANAGER_REVIEW → COMPLETED → ACKNOWLEDGED`, `PKG_PERFORMANCE.pkb:78,103,159,192`) and rating-label mapping (`4.5+/3.5+/2.5+/1.5+`, `:148-154`).
  - Heavy use of `CLOB` narrative fields (`SELF_ASSESSMENT`, `MANAGER_ASSESSMENT`, `STRENGTHS`, `AREAS_FOR_IMPROVEMENT`, `DEVELOPMENT_PLAN`, `EMPLOYEE_COMMENTS` — `04_performance_tables.sql:40-45`), which map cleanly to modern rich-text web forms and `TEXT`/`CLOB` columns.
  - Zero downstream package dependencies; only reads `EMPLOYEES`/`DEPARTMENTS`/`JOB_TITLES` and calls `PKG_AUDIT`/`PKG_NOTIFICATION`.

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 4 | 4 | 2 | 4 | **3.50** |
| **(b) Spring Boot + React** | **5** | **5** | **5** | **5** | **5.00** |
| (c) .NET + Blazor | 5 | 5 | 3 | 5 | **4.50** |
| (d) Hybrid (ORDS + React) | 3 | 4 | 3 | 3 | **3.25** |

- **Recommendation: Full Rewrite as Spring Boot + React (b).** Straightforward workflow, zero reverse dependencies, and rich-text UI benefits make a clean rewrite low-risk and fast to deliver in parallel with `PKG_NOTIFICATION` (Phase 2).

---

### 3.5 Security, Authentication & Session Management
- **Source Footprint:** `forms/xml-exports/HRMS_LOGIN.xml` (130 lines), `forms/xml-exports/HRMS_MENU.xml` (175 lines), `forms/menus/HRMS_MENU.mmb.sql` (60 lines), `forms/libraries/HRMS_COMMON_LIB.pll.sql:114-138`, `plsql/packages/PKG_SECURITY.pks/.pkb` (300 lines), `USER_SESSIONS` (`04_performance_tables.sql:153-165`).
- **Key Technical Findings:**
  - Critical security vulnerabilities that **cannot** be carried forward:
    1. **MD5 password hashing** without salt (`PKG_SECURITY.pkb:14-24`).
    2. **Hard-coded AES-256 encryption key** in source (`c_encryption_key := 'HR$ystem_3ncrypt10n_K3y_2024!!'`, `PKG_SECURITY.pkb:7`).
    3. **Stubbed authentication** — `authenticate()` never actually verifies passwords (`USER_CREDENTIALS` table missing, `PKG_SECURITY.pkb:59-61`) and has timing-attack/no-lockout gaps (`HRMS_LOGIN.xml:11-13`, `PKG_SECURITY.pkb:28,48-50`).
    4. **Oversimplified grade-based RBAC** (`GRADE_ID >= 8` = full admin, `>= 5` = view all, `PKG_SECURITY.pkb:148-170`).
    5. **Session validation bug in forms**: `HRMS_EMPLOYEE.xml:34`, `HRMS_LEAVE.xml:26`, `HRMS_PAYROLL.xml:27`, and `HRMS_PERFORMANCE.xml:24` pass `TO_NUMBER(GET_APPLICATION_PROPERTY(USERNAME))` instead of `:GLOBAL.session_id` to `PKG_SECURITY.is_session_valid`.

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 2 | 3 | 2 | 2 | **2.25** |
| **(b) Spring Boot + React** | **5** | **4** | **5** | **5** | **4.75** |
| (c) .NET + Blazor | 5 | 4 | 3 | 5 | **4.25** |
| (d) Hybrid (ORDS + React) | 1 | 2 | 3 | 1 | **1.75** |

- **Recommendation: Full Rewrite as Spring Boot Security (OAuth2/OIDC + Argon2id/BCrypt + KMS) + React (b).** Keeping `PKG_SECURITY` under Hybrid or APEX is unacceptable due to MD5 hashing, the hard-coded encryption key, and missing credential storage. Replace with enterprise IdP (OIDC/SAML) or Spring Security + BCrypt/Argon2id, proper RBAC tables, and KMS-managed envelope encryption for `SSN_ENCRYPTED` and `ACCOUNT_NUMBER_ENC`.

---

### 3.6 Reporting & Analytics
- **Source Footprint:** `plsql/packages/PKG_REPORTING.pks/.pkb` (270 lines; 7 `REF CURSOR` report procedures + stubbed `refresh_reporting_tables`), 6 SQL views in `schema/views/hrms_views.sql` (159 lines). No `HRMS_REPORTS.xml` or `.rdf/.rep` files exist in the repo.
- **Key Technical Findings:**
  - Read-only, SQL-aggregation-heavy workloads (`MEDIAN`, `MONTHS_BETWEEN`, `GROUP BY`, `CONNECT BY`, hard-coded pay element IDs `100`–`103` in `PKG_REPORTING.pkb:157-160`).
  - Documented issues (`PKG_REPORTING.pks:8-10`): nightly-refreshed `RPT_*` tables (stubbed in `:196-204`) cause daytime staleness; hard-coded Oct 1 fiscal year in `PKG_COMMON.get_fiscal_year` (`PKG_COMMON.pkb:170-179`, despite `FISCAL_YEAR_START` existing in `SYSTEM_PARAMETERS`, `01_reference_data.sql:189`).

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 4 | 5 | 2 | 4 | **3.75** |
| (b) Spring Boot + React | 3 | 3 | 5 | 4 | **3.75** |
| (c) .NET + Blazor | 3 | 3 | 3 | 4 | **3.25** |
| **(d) Hybrid (ORDS / SQL Views + React)** | **4** | **5** | **4** | **5** | **4.50** |

- **Recommendation: Hybrid (d) — ORDS / Thin SQL Read-API over Parameterized Views + React Dashboard (or APEX if Oracle DB is retained long-term).** The reporting surface is pure set-based SQL already living in the database. Exposing parameterized read endpoints via ORDS (during transition) or thin Spring `JdbcTemplate`/jOOQ read queries backed by indexed views/materialized views delivers immediate value with minimal rewrite risk, while replacing the missing `HRMS_REPORTS` launcher with a unified React reporting portal.

---

### 3.7 External Integrations
- **Source Footprint:** `plsql/packages/PKG_INTEGRATION.pks/.pkb` (263 lines; `generate_gl_journal`, `export_benefits_feed`, `import_time_attendance`, `sync_org_structure`, `get_integration_status`), `plsql/packages/PKG_PAYROLL.pkb:826-894` (`generate_pay_register`), `plsql/packages/PKG_NOTIFICATION.pkb:70-143` (`UTL_SMTP` queue processor).
- **Key Technical Findings:**
  - Deeply coupled to Oracle OS-level file I/O (`UTL_FILE` writing to Oracle Directory objects `GL_FEED_OUT`, `BENEFITS_FEED_OUT`, `TIME_ATTENDANCE_IN`, `PAYROLL_OUTPUT`, `PKG_INTEGRATION.pkb:7-9`, `PKG_PAYROLL.pkb:842`).
  - Vendor-locked flat-file contracts: pipe-delimited Oracle Financials GL journal (`PKG_INTEGRATION.pkb:30-70`), fixed-width ADP benefits feed (`:118-132`).
  - Incomplete stubs & operational gaps: `import_time_attendance` parses lines with a `TODO` and performs no DB updates (`PKG_INTEGRATION.pkb:169-171`), `sync_org_structure` is a log-only stub (`:196-203`), no retry/dead-letter handling, and cleartext FTP credentials documented in `PKG_INTEGRATION.pks:12`.

| Strategy | Logic Complexity | Data Coupling | Team Skills | Risk Tolerance | Weighted Avg |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (a) Oracle APEX | 2 | 4 | 2 | 3 | **2.75** |
| (b) Spring Boot + React | 4 | 3 | 5 | 3 | **3.75** |
| (c) .NET + Blazor | 4 | 3 | 3 | 3 | **3.25** |
| **(d) Hybrid (ORDS / Strangler Wrapper → Phased Spring Batch)** | **4** | **5** | **4** | **4** | **4.25** |

- **Recommendation: Hybrid (d) Initially, Transitioning to Spring Batch/Integration in Phase 5.** Keep existing `UTL_FILE` GL and ADP feeds operational behind an ORDS/scheduler bridge while core transactional modules migrate (preserving downstream Oracle Financials and ADP contracts with zero disruption), then replace flat-file `UTL_FILE` jobs with Spring Batch + SFTP/REST connectors, secret-vault credentials, and retry/DLQ semantics once Payroll and Employee cut over (see [CUTOVER_PLAN.md](./CUTOVER_PLAN.md#phase-5-reporting--pkg_integration-gl--benefits--time--attendance)).

---

## 4. Decision Matrix Summary

| Functional Area | (a) Oracle APEX | (b) Spring Boot + React | (c) .NET + Blazor | (d) Hybrid (ORDS + React) | **Recommended Strategy** | Rationale Summary |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **Employee Management** | 3.25 | **4.00** | 3.50 | 2.75 | **Careful Rewrite (b)** | Must break `PKG_PAYROLL` cycle, fix SQLi/race condition/trigger drift, and build missing `HRMS_DEPARTMENT` UI. |
| **Payroll Processing** | 2.50 | **4.00** | 3.50 | 2.75 | **Careful Rewrite (b)** | Hard-coded 2024 brackets, partial commits, and calculation bugs demand a tested, table-driven engine + parallel runs. |
| **Leave Management** | 3.25 | **4.75** | 4.25 | 3.25 | **Full Rewrite (b)** | Most isolated domain; ideal Phase 1 pilot to validate stack and fix half-day/carryover/holiday bugs. |
| **Performance Reviews** | 3.50 | **5.00** | 4.50 | 3.25 | **Full Rewrite (b)** | Self-contained workflow, zero reverse dependencies, CLOB-heavy UX benefits from React SPA. |
| **Security & Login** | 2.25 | **4.75** | 4.25 | 1.75 | **Full Rewrite (b)** | MD5 hashing, hard-coded AES key, and stubbed auth must be replaced immediately in Phase 0. |
| **Reporting & Analytics** | 3.75 | 3.75 | 3.25 | **4.50** | **Hybrid (d)** | Read-only SQL aggregations already in DB; expose via ORDS/thin SQL read API + React portal. |
| **External Integrations** | 2.75 | 3.75 | 3.25 | **4.25** | **Hybrid (d) → Phase 5 Batch** | Preserve `UTL_FILE` GL/ADP contracts during core cutover; migrate to Spring Batch/SFTP last. |

*(Why Spring Boot + React over .NET + Blazor: Both score identically on logic/data/risk, but Java 17 / Spring Boot + React provides broader enterprise talent availability and native alignment with the organization's Java service ecosystem, while React decouples the UI from backend runtime choices so Hybrid ORDS endpoints and Spring Boot APIs share one unified SPA.)*

---

## 5. Overall Target Architecture

The target architecture adopts a **Modular Monolith (or bounded-context Spring Boot services) + React SPA** with a **Strangler Fig** facade over Oracle Database 19c during transition, enabling optional future migration to PostgreSQL once Oracle-specific packages (`UTL_FILE`, `UTL_SMTP`, `DBMS_CRYPTO`, `CONNECT BY`) are retired.

```mermaid
flowchart TB
    subgraph Client["Presentation Layer (React + TypeScript SPA)"]
        UI_Shell["App Shell & Role-Based Nav<br/>(Replaces HRMS_MENU / .mmb)"]
        UI_Auth["Login / OIDC Callback<br/>(Replaces HRMS_LOGIN)"]
        UI_Modules["Feature Modules:<br/>Leave | Performance | Employee | Payroll | Reports"]
    end

    subgraph Gateway["API Gateway / Security Edge"]
        Auth["Spring Security (OIDC / JWT)<br/>+ RBAC Policy Engine + KMS"]
    end

    subgraph Core["Spring Boot 3 (Java 17) Domain Services"]
        Svc_Leave["Leave Service<br/>(Phase 1 Pilot)"]
        Svc_Perf["Performance & Notification<br/>Services (Phase 2)"]
        Svc_Emp["Employee & Org Service<br/>+ Salary-Record Service (Phase 4)"]
        Svc_Pay["Payroll Engine & Spring Batch<br/>(Phase 4)"]
        Svc_Audit["Audit & Common Config Service<br/>(Phase 0)"]
    end

    subgraph Hybrid["Hybrid Read / Integration Tier"]
        ORDS["ORDS / Thin SQL Read API<br/>(Reporting Views & PKG_REPORTING)"]
        Batch_Int["Integration Adapter<br/>(Phase 5: Spring Batch SFTP/REST<br/>replacing UTL_FILE GL & ADP feeds)"]
    end

    subgraph Data["Data & Infrastructure Layer"]
        DB[("Oracle DB 19c (Transition)<br/>→ PostgreSQL (Optional Target)")]
        SMTP["Modern SMTP / Email API<br/>(Replaces UTL_SMTP)"]
        KMS["KMS / Vault<br/>(SSN, Bank Acct, SFTP Secrets)"]
    end

    Client --> Gateway
    Gateway --> Core
    Gateway --> Hybrid
    Core --> DB
    Hybrid --> DB
    Svc_Perf --> SMTP
    Auth --> KMS
    Batch_Int --> KMS
```

### Key Architectural Principles
1. **Single Source of Validation Truth:** Eliminate client/server/trigger drift (`HRMS_VALIDATION_LIB` vs. `PKG_VALIDATION` vs. `TRG_EMP_*`) by sharing OpenAPI/JSON-Schema validation contracts between React forms and Spring Bean Validation / domain services.
2. **Decouple Circular Dependencies:** Extract `SalaryRecordService` and an `EmployeeStatusReadModel` before migrating `PKG_EMPLOYEE` and `PKG_PAYROLL` (see [CUTOVER_PLAN.md](./CUTOVER_PLAN.md#phase-4-break-cycle--coordinated-cutover--hrms_employee--hrms_payroll)).
3. **Replace Oracle-Proprietary Mechanisms Systematically:**
   - `DBMS_CRYPTO` + hard-coded key → KMS-backed AES-256-GCM envelope encryption.
   - `DBMS_SCHEDULER` + partial-commit loops → Spring Batch / Quartz with idempotent chunking.
   - `UTL_SMTP` → Spring Mail / transactional email provider with rate limiting & DLQ.
   - `UTL_FILE` → Spring Batch + SFTP/object storage (with retry & checksums).
   - `PRAGMA AUTONOMOUS_TRANSACTION` → `Propagation.REQUIRES_NEW` or transactional outbox for audit/history.
   - `:GLOBAL.*` & package globals (`PKG_EMPLOYEE.g_current_*`) → Stateless `SecurityContext` / JWT claims.
