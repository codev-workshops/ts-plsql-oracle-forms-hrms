# HRMS Phased Cutover Plan

> **Document Suite**: [Modernization Plan](./MODERNIZATION_PLAN.md) | [Dependency Map](./DEPENDENCY_MAP.md) | **Cutover Plan** (this document) | [Risk Register](./RISK_REGISTER.md)

---

## 1. Cutover Strategy & Principles

Cutover is sequenced from **lowest to highest complexity** following the rankings in [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md#6-migration-complexity-ranking-lowest--highest), using the **Strangler-Fig** pattern ([MODERNIZATION_PLAN.md](./MODERNIZATION_PLAN.md#7-strangler-fig-rollout-pattern)) over the shared Oracle 19c `HRMS` database.

- **Explicit Parallelization**: Independent leaf modules run on concurrent tracks after Phase 0 establishes shared infrastructure, auth bridging, and the characterization test harness.
- **Additive-Only Schema Evolution**: During Phases 0–4, all Flyway migrations are strictly additive (new tables, nullable columns, new indexes) so Oracle Forms 12c never breaks and rollback remains a routing flip.
- **No Big-Bang Financial Cutover**: Payroll (`PKG_PAYROLL`) undergoes two full biweekly shadow pay-cycle reconciliations before cutover, coordinated with `PKG_EMPLOYEE` after breaking their circular dependency.

---

## 2. Phase Dependency & Parallelization Diagram

```mermaid
flowchart LR
    P0["Phase 0: Foundation<br/>(Common, Audit, Validation,<br/>Auth Bridge, CI/CD, Test Harness)"]

    subgraph P1["Phase 1: Parallel Leaf Tracks"]
        direction TB
        T1A["Track 1A (Pilot):<br/>Leave Management<br/>(PKG_LEAVE + HRMS_LEAVE)"]
        T1B["Track 1B:<br/>Performance Reviews<br/>(PKG_PERFORMANCE + HRMS_PERFORMANCE)"]
        T1C["Track 1C:<br/>Notifications<br/>(PKG_NOTIFICATION + SMTP->SES)"]
    end

    subgraph P2["Phase 2: Security & Read Model (Parallel)"]
        direction TB
        T2A["Track 2A:<br/>Security Hardening<br/>(PKG_SECURITY + HRMS_LOGIN + HRMS_MENU)"]
        T2B["Track 2B:<br/>Employee Read Model &<br/>Org/Dept CRUD"]
    end

    subgraph P3["Phase 3: Core Coordinated Cutover"]
        direction TB
        S31["3.1 Break Cycle:<br/>Extract SalaryRecordService &<br/>Domain Events"]
        S32["3.2 Shadow Run:<br/>2 Biweekly Payroll Cycles<br/>+ Employee Lifecycle Build"]
        S33["3.3 Coordinated Cutover:<br/>PKG_EMPLOYEE + PKG_PAYROLL<br/>(HRMS_EMPLOYEE + HRMS_PAYROLL)"]
        S31 --> S32 --> S33
    end

    subgraph P4["Phase 4: Downstream & Decommission (Parallel)"]
        direction TB
        T4A["Track 4A:<br/>Integrations<br/>(PKG_INTEGRATION: GL, ADP, Time, AD)"]
        T4B["Track 4B:<br/>Reporting<br/>(PKG_REPORTING + React Reports UI)"]
    end

    DECOM["Decommission WebLogic 12c /<br/>Oracle Forms 12c<br/>(Optional Phase 5: PostgreSQL)"]

    P0 --> T1A
    P0 --> T1B
    P0 --> T1C

    T1A --> T2A
    T1C --> T2A
    P0 --> T2B

    T2A --> S31
    T2B --> S31
    T1A --> S33
    T1B --> S33

    S33 --> T4A
    S33 --> T4B
    T4A --> DECOM
    T4B --> DECOM
```

---

## 3. Detailed Phase Plans

### Phase 0 — Foundation, Auth Bridge & Characterization Harness

- **Scope**:
  - Stand up React + TypeScript SPA shell, Spring Boot 3 modular monolith skeleton, API Gateway/reverse proxy alongside WebLogic 12c, CI/CD pipelines, and Flyway baseline matching `schema/tables/01_core_tables.sql`–`04_performance_tables.sql`.
  - Migrate foundational packages: `PKG_COMMON` (`PKG_COMMON.pks/.pkb`), `PKG_AUDIT` (`PKG_AUDIT.pks/.pkb`), and `PKG_VALIDATION` (`PKG_VALIDATION.pks/.pkb`), plus shared utilities from `HRMS_COMMON_LIB.pll.sql` and `HRMS_VALIDATION_LIB.pll.sql`.
  - Deploy JWT authentication bridge issuing tokens backed by `USER_SESSIONS` (`04_performance_tables.sql:148-160`) so Phase 1 React screens can authenticate while `HRMS_LOGIN` remains active for Forms users.
  - Build the **Characterization Test Harness** using Testcontainers Oracle Free (`gvenzl/oracle-free:23-slim-faststart`), capturing golden-master outputs across all 11 packages (overlaying fixes for the 3 pre-existing compile errors at `PKG_NOTIFICATION.pkb:122`, `PKG_PAYROLL.pkb:317`, `trg_employees.sql:78-110` and seed drift in `data/seed/01_reference_data.sql`).
  - Reconcile production inventory against `README.md` gaps (confirming whether `HRMS_DEPARTMENT`, `HRMS_REPORTS`, `HRMS_ADMIN`, `PKG_DEPARTMENT`, `USER_CREDENTIALS`, `RPT_*` tables, and 8 `.rdf` reports exist in prod).
- **Entry Criteria**: Architecture sign-off ([MODERNIZATION_PLAN.md](./MODERNIZATION_PLAN.md)), DBA approval for shared Oracle 19c access and Flyway baseline, Vault/KMS provisioned for secrets.
- **Exit Criteria**:
  - CI pipeline green with characterization tests passing for all 11 packages.
  - `AuditService` (`REQUIRES_NEW`), `ParameterService`, and `ProblemDetail` error mapping (`-20000`..`-20999`) verified in staging.
  - Production DBA inventory reconciliation signed off.
- **Parallel-Run / Dual-Write Strategy**: Shared Oracle 19c DB; both Forms (`PKG_AUDIT.log_action`) and Spring Boot (`AuditService`) append to `AUDIT_LOG` using `SEQ_AUDIT` (`allocationSize = 1`). No end-user traffic cut over yet.
- **Rollback Plan**: Deactivate reverse-proxy `/api/v1/*` routes; zero impact on Oracle Forms 12c users.
- **Data Migration Approach**: None (baseline Flyway metadata table `FLYWAY_SCHEMA_HISTORY` added to schema; no table data altered).
- **Legacy Forms Retired**: None.

---

### Phase 1 — Parallel Leaf Modules (Leave Pilot, Performance, Notifications)

Three independent tracks execute concurrently after Phase 0 exit (all have zero inbound package dependencies per [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md#6-migration-complexity-ranking-lowest--highest)).

- **Scope**:
  - **Track 1A (Pilot — Leave Management)**: Migrate `PKG_LEAVE` (`PKG_LEAVE.pks/.pkb`) + `HRMS_LEAVE.xml` → React `features/leave` + Spring `leave` module (`LeaveRequestService`, `LeaveBalanceService`, `LeaveAccrualBatchJob`). Fix `REQUIRES_APPROVAL='N'` auto-approve crash (`PKG_LEAVE.pkb:170,200-202`), half-day overlap (`:45-62`), observed holidays (`:12-40`), `VW_LEAVE_SUMMARY` missing `- lb.PENDING` (`hrms_views.sql:96`), `MOD(..., 100)` partial commits (`:543`), and carryover double-expiry (`:610-623`).
  - **Track 1B (Performance Management)**: Migrate `PKG_PERFORMANCE` (`PKG_PERFORMANCE.pks/.pkb`) + `HRMS_PERFORMANCE.xml` → React `features/performance` + Spring `performance` module. Add missing unique constraint on `PERFORMANCE_REVIEWS(CYCLE_ID, EMP_ID)` (`04_performance_tables.sql:31-59`).
  - **Track 1C (Notifications)**: Migrate `PKG_NOTIFICATION` (`PKG_NOTIFICATION.pks/.pkb`) → Spring `notification` module (`JavaMailSender`/SES + `@Scheduled` + ShedLock + Thymeleaf templates), fixing `PKG_NOTIFICATION.pkb:122` and removing hard-coded SMTP (`:7-10`).
- **Entry Criteria**: Phase 0 exit criteria met; business sign-off on Leave bug-fix list (`R-07` in [RISK_REGISTER.md](./RISK_REGISTER.md)); SMTP/SES relay credentials stored in Vault.
- **Exit Criteria**:
  - **Track 1A**: 100% characterization parity on leave balance & accrual calculations; 1 regional office pilot completes 2 weeks of live leave submissions/approvals + 1 shadow monthly accrual run matching legacy `LEAVE_BALANCES` (`AVAILABLE` virtual column).
  - **Track 1B**: One staging review cycle (`DRAFT` → `OPEN` → `CLOSED`) completed end-to-end including CLOB review/goal persistence and rating distributions.
  - **Track 1C**: Legacy `DBMS_SCHEDULER` job for `PKG_NOTIFICATION.process_queue` disabled; Spring dispatcher drains `NOTIFICATION_QUEUE` for 7 consecutive days with <0.1% delivery error rate.
- **Parallel-Run / Dual-Write Strategy**:
  - **Leave & Performance**: Shared Oracle tables (`LEAVE_REQUESTS`, `LEAVE_BALANCES`, `REVIEW_CYCLES`, `PERFORMANCE_REVIEWS`, `PERFORMANCE_GOALS`). Feature-flag rollout by regional office (Office 1 pilot → Offices 2 & 3). Legacy Forms and React read/write the same tables safely using `SEQ_LEAVE_*` / `SEQ_PERF_*` (`allocationSize = 1`) and pessimistic `FOR UPDATE` locking on `LEAVE_BALANCES` (`PKG_LEAVE.pkb:150-156`).
  - **Notifications**: Legacy PL/SQL packages still call `PKG_NOTIFICATION.send_notification` to insert `'PENDING'` rows into `NOTIFICATION_QUEUE`, while the new Spring Boot dispatcher polls and delivers them (single consumer; legacy `DBMS_SCHEDULER` job paused).
  - **Monthly Accrual**: Run Spring Batch `LeaveAccrualBatchJob` in dry-run/shadow mode against a snapshot before disabling legacy `PKG_LEAVE.run_monthly_accrual`.
- **Rollback Plan**: Flip regional office feature flag / menu link back to `HRMS_LEAVE` or `HRMS_PERFORMANCE`; re-enable `DBMS_SCHEDULER` job for `PKG_NOTIFICATION.process_queue` (all rows remain in standard `NOTIFICATION_QUEUE` format).
- **Data Migration Approach**:
  - Deduplicate any existing duplicate `(CYCLE_ID, EMP_ID)` rows in `PERFORMANCE_REVIEWS` before adding unique index.
  - Audit `LEAVE_BALANCES` for prior carryover over-subtractions (`PKG_LEAVE.pkb:612`) and reconcile with HR before enabling new carryover job.
  - Fix `TRG_LEAVE_REQUEST_AUDIT` (`trg_audit.sql:54`) to log `'UPDATE'` instead of `'STATUS_CHANGE'` so audit records are no longer silently dropped.
- **Legacy Forms Retired**: `HRMS_LEAVE.xml` (after Track 1A all-office rollout), `HRMS_PERFORMANCE.xml` (after Track 1B rollout).

---

### Phase 2 — Security Hardening & Employee Read Model (Parallel)

- **Scope**:
  - **Track 2A (Security Hardening)**: Migrate `PKG_SECURITY` (`PKG_SECURITY.pks/.pkb`), `HRMS_LOGIN.xml`, and `HRMS_MENU.xml`/`HRMS_MENU.mmb.sql` → React `features/auth` + AppShell navigation + Spring `security` module. Create `USER_CREDENTIALS` table (or integrate corporate OIDC/SSO), replace stub authentication (`PKG_SECURITY.pkb:59-61`) and MD5 hashing (`:21`) with BCrypt/Argon2id + account lockout (`-20302`), replace grade-based `has_permission` (`:134-174`) with explicit RBAC tables (`ROLES`, `PERMISSIONS`, `USER_ROLES`), eliminate `PKG_SECURITY` → `PKG_EMPLOYEE.set_session_context` coupling (`:75`), and re-encrypt `EMPLOYEES.SSN_ENCRYPTED` using Vault/KMS AES-256-GCM (eliminating hard-coded key at `PKG_SECURITY.pkb:7`).
  - **Track 2B (Employee Read Model & Reference CRUD)**: Build `EmployeeStatusQueryService` (read-only port needed to break the Phase 3 cycle), indexed recursive CTE / closure-table `OrgChartService` (replacing slow `CONNECT BY` in `VW_ORG_HIERARCHY` at `hrms_views.sql:47-57` and `PKG_EMPLOYEE.get_org_chart` at `PKG_EMPLOYEE.pkb:822-840`), and CRUD for `DEPARTMENTS`, `LOCATIONS`, `JOB_TITLES`, `JOB_GRADES` (filling the missing `PKG_DEPARTMENT`/`HRMS_DEPARTMENT` gap).
- **Entry Criteria**: Phase 1 Leave & Notifications stable in production; InfoSec approval on JWT/OIDC, RBAC role matrix, and SSN re-encryption key rotation plan.
- **Exit Criteria**:
  - Penetration test & security scan pass (zero cleartext password transmission, lockout verified, RBAC parity verified against legacy grade matrix, SSN re-encryption 100% verified).
  - `OrgChartService` responds in <200ms at 5,000+ employee synthetic load (resolving `R-12` timeout risk).
  - All users log in through React portal; unmigrated modules (`HRMS_EMPLOYEE`, `HRMS_PAYROLL`) launch via SSO/authenticated Forms links.
- **Parallel-Run / Dual-Write Strategy**:
  - Dual-column SSN migration: add nullable `SSN_ENCRYPTED_V2` (`RAW(256)` + `KEY_VERSION`) on `EMPLOYEES` while retaining `SSN_ENCRYPTED` until Forms retires; Spring Boot writes both during transition.
  - Seed RBAC tables directly from current `JOB_GRADES` / `DEPARTMENTS` rules (`PKG_SECURITY.pkb:134-174`) and run shadow permission checks logging any discrepancy between legacy `has_permission` and new RBAC before cutover.
- **Rollback Plan**: Re-enable `HRMS_LOGIN` and `HRMS_MENU` entry points on WebLogic 12c; revert portal redirect; retain `SSN_ENCRYPTED` column intact for legacy decryption.
- **Data Migration Approach**:
  - Provision `USER_CREDENTIALS` (or map corporate OIDC `email` → `EMPLOYEES.EMAIL`) with mandatory password reset on first login (since legacy MD5 hashes are insecure and stubbed).
  - Batch job re-encrypts all `EMPLOYEES.SSN_ENCRYPTED` rows into `SSN_ENCRYPTED_V2` using KMS, verifying round-trip match on a checksum without logging plaintext SSNs.
  - Resolve seed/reference data inconsistencies (`data/seed/02_employee_data.sql:163-170` duplicate Dept 30 manager update).
- **Legacy Forms Retired**: `HRMS_LOGIN.xml`, `HRMS_MENU.xml`, `HRMS_MENU.mmb.sql` (and `HRMS_DEPARTMENT` / `HRMS_ADMIN` if present in prod).

---

### Phase 3 — Break Employee/Payroll Cycle & Coordinated Core Cutover

- **Scope**:
  - **Step 3.1 (Cycle Breaking)**: Introduce `SalaryRecordService` (`com.company.hrms.compensation`) owning `SALARY_RECORDS` writes/reads and wire `EmployeeLifecycleService` + `PayrollCalculationService` downward to `SalaryRecordService` and `EmployeeStatusQueryService` (Phase 2B), with `EmployeeTerminatedEvent` listeners handling salary/pay-element/leave/session cleanup ([DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md#32-target-decoupling-architecture)).
  - **Step 3.2 (Build & Shadow Run)**:
    - Migrate `PKG_EMPLOYEE` (`PKG_EMPLOYEE.pks/.pkb`), `HRMS_EMPLOYEE.xml`, and `trg_employees.sql` → React `features/employees` + Spring `employee` module. Fix SQL injection in `search_employees` (`PKG_EMPLOYEE.pkb:467-494`), `MAX()+1` race condition in `generate_emp_number` (`:43`, switch to `SEQ_EMP_NUMBER`), `ROWNUM=1` before `ORDER BY` bug (`:598-603`), hire-date 90d vs 180d drift (`HRMS_EMPLOYEE.xml:383` vs `trg_employees.sql:35`), and broken `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:78-110`).
    - Migrate `PKG_PAYROLL` (`PKG_PAYROLL.pks/.pkb`) + `HRMS_PAYROLL.xml` → React `features/payroll` + Spring `payroll` module (`Spring Batch` restartable calculation job replacing `MOD(..., 50)` partial commits at `PKG_PAYROLL.pkb:324`). Replace hard-coded 2024 federal brackets (`:643-677`) and flat state rates (`:703-715`) with data-driven `TAX_BRACKETS` engine; fix `HEAD_OF_HOUSEHOLD` zero-tax bug, pretax deduction subtraction (`:437`), holiday overtime & mid-year-hire YTD bugs (`PKG_PAYROLL.pks:11-12`), `get_payslip` zero YTD (`:784-785`), and `UTL_FILE` pay register (`:842` → S3 downloadable CSV).
  - **Step 3.3 (Coordinated Cutover)**: Cut over Employee and Payroll together during a scheduled weekend freeze between biweekly pay periods.
- **Entry Criteria**: Phase 2 exit criteria met; Finance & HR sign-off on tax-engine rule corrections (2025/2026 `TAX_BRACKETS` table populated, pretax/HOH/overtime deltas documented); **2 consecutive biweekly shadow payroll runs** reconciled to $0.00 unexplained variance against legacy `PKG_PAYROLL`.
- **Exit Criteria**:
  - First production biweekly payroll run calculated, approved, and paid via Spring Boot + React with Finance sign-off.
  - All employee lifecycle operations (hire, update, transfer, promote, terminate, rehire) running on React/Spring Boot with `EMPLOYEE_HISTORY` and `AUDIT_LOG` verified.
  - Legacy `HRMS_EMPLOYEE` and `HRMS_PAYROLL` locked read-only / disabled.
- **Parallel-Run / Dual-Write Strategy**:
  - **Shadow Payroll (2 full biweekly cycles)**: Immediately after legacy `PKG_PAYROLL.calculate_payroll` completes for a real pay period, execute Spring Batch `PayCalculationBatchJob` against a shadow run record (or read-only DB clone) and run an automated SQL/Java reconciliation report comparing `GROSS_PAY`, `FEDERAL_TAX`, `STATE_TAX`, `SOCIAL_SECURITY`, `MEDICARE`, `PRETAX_DEDUCTIONS`, `NET_PAY` per `EMP_ID`. Every non-zero diff must map to an approved bug fix (e.g., HOH, pretax deductions).
  - **Coordinated Freeze Cutover**: Because `HRMS_EMPLOYEE` and `HRMS_PAYROLL` share `SALARY_RECORDS` and `EMPLOYEE_PAY_ELEMENTS`, do **not** split writes across Forms and Spring Boot after cutover — switch both modules together during a 4-hour weekend window.
- **Rollback Plan**:
  - Pre-cutover DB snapshot / Oracle Flashback restore point (`CREATE RESTORE POINT pre_phase3_cutover GUARANTEE FLASHBACK DATABASE`).
  - If a critical issue occurs during the first live week before payroll approval: revert API Gateway routes to `HRMS_EMPLOYEE` and `HRMS_PAYROLL` (schema is backward-compatible); void any unapproved Spring `PAYROLL_RUNS` record (`STATUS = 'CANCELLED'`) and re-run in legacy `PKG_PAYROLL`.
- **Data Migration Approach**:
  - Populate `TAX_BRACKETS` (`02_payroll_tables.sql:165-182`) with current-year federal and state brackets (verified by Finance/Tax).
  - Advance `SEQ_EMP_NUMBER` (`hrms_sequences.sql:21`) to `MAX(TO_NUMBER(SUBSTR(EMP_NUMBER, 4))) + 1` so `generate_emp_number` has zero collisions when switching from `MAX()+1` (`PKG_EMPLOYEE.pkb:43`).
  - Fix/replace `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:78-110`) to match actual `EMPLOYEE_HISTORY` columns (`01_core_tables.sql:152-177`) or disable trigger once Spring Boot owns all `EMPLOYEES` writes.
  - Preserve `EMPLOYEE_HISTORY` rows and `EMPLOYEES.NOTES` (CLOB) / `PHOTO_BLOB` (BLOB) in place; optionally migrate `PHOTO_BLOB` asynchronously to object storage with a nullable `PHOTO_URL` column.
- **Legacy Forms Retired**: `HRMS_EMPLOYEE.xml`, `HRMS_PAYROLL.xml`, `HRMS_COMMON_LIB.pll.sql`, `HRMS_VALIDATION_LIB.pll.sql`.

---

### Phase 4 — Integration, Reporting & Legacy Decommissioning (Parallel)

- **Scope**:
  - **Track 4A (External Integrations)**: Migrate `PKG_INTEGRATION` (`PKG_INTEGRATION.pks/.pkb`) → Spring Batch + Quartz jobs + S3/SFTP delivery:
    - `generate_gl_journal` (`:15-83`): pipe-delimited Oracle Financials GL feed with SHA-256 checksum & retry.
    - `export_benefits_feed` (`:88-147`): fixed-width ADP feed with schema validation & SFTP delivery.
    - `import_time_attendance` (`:152-194`): implement the missing CSV parser (`TODO` at `:170`) with staging table & error report.
    - `sync_org_structure` (`:196-203`): implement LDAP/AD sync or formally decommission if unused.
    - Purge cleartext FTP credentials from `SYSTEM_PARAMETERS` (`PKG_INTEGRATION.pks:12`) and move to Vault.
  - **Track 4B (Reporting)**: Migrate `PKG_REPORTING` (`PKG_REPORTING.pks/.pkb`) + build React `features/reports` (replacing missing `HRMS_REPORTS` and 8 `.rdf` reports) with typed JSON endpoints and streamed CSV/XLSX/PDF exports. Replace hard-coded Oct 1 fiscal year (`PKG_COMMON.pkb:174`) with `SYSTEM_PARAMETERS.FISCAL_YEAR_START`, and replace hard-coded `ELEMENT_ID IN (100..103)` (`PKG_REPORTING.pkb:157-160`) with `PAY_ELEMENTS.ELEMENT_TYPE` / `ELEMENT_CODE`. Replace nightly `refresh_reporting_tables` placeholder (`:196-204`) with indexed live queries or on-demand materialized views.
  - **Decommissioning**: Revoke `EXECUTE` on legacy `PKG_*` packages, drop obsolete Forms-only triggers, shut down Oracle Forms 12c / WebLogic 12c servers, and archive legacy source.
- **Entry Criteria**: Phase 3 stable in production through at least 1 complete month-end payroll close; downstream consumers (Oracle Financials GL team, ADP vendor) ready for parallel file comparison.
- **Exit Criteria**:
  - Byte-for-byte (or schema-approved) parity on GL journal and ADP benefits files across 2 scheduled cycles; SFTP delivery and retry alerting verified.
  - All 7 `PKG_REPORTING` reports validated by HR/Finance analysts against legacy outputs; export latency <5s.
  - Zero active sessions on WebLogic 12c for 14 consecutive days → WebLogic 12c decommissioned.
- **Parallel-Run / Dual-Write Strategy**:
  - **Integrations**: Generate Spring Batch GL and ADP files into a shadow S3 bucket alongside legacy `UTL_FILE` output for 2 cycles; run automated `diff` before switching downstream SFTP delivery to Spring Batch and disabling legacy `DBMS_SCHEDULER` jobs.
  - **Reporting**: Read-only; run React Reports alongside any legacy Oracle Reports for 2 weeks to verify totals.
- **Rollback Plan**: Re-enable legacy `DBMS_SCHEDULER` jobs for `PKG_INTEGRATION` (`UTL_FILE` directory objects kept intact for 30 days post-cutover) and revert downstream SFTP pickup path.
- **Data Migration Approach**:
  - Migrate FTP/SFTP secrets out of `SYSTEM_PARAMETERS` into Vault and delete plaintext rows.
  - Add covering indexes on `PAYROLL_DETAILS(RUN_ID, ELEMENT_ID)`, `EMPLOYEES(EMPLOYMENT_STATUS, DEPT_ID)`, and `LEAVE_BALANCES(EMP_ID, PLAN_YEAR)` to support live reporting without nightly denormalized tables.
- **Legacy Forms Retired**: `HRMS_REPORTS` & Oracle Reports `.rdf` (if present in prod); **Oracle Forms 12c / WebLogic 12c fully retired**.

---

## 4. Summary of Legacy Forms Retirement Schedule

| Legacy Artifact | Present in Repo? | Retired In | Replacement |
| --- | --- | --- | --- |
| `HRMS_LEAVE.xml` | Yes | Phase 1 (Track 1A) | React `features/leave` |
| `HRMS_PERFORMANCE.xml` | Yes | Phase 1 (Track 1B) | React `features/performance` |
| `HRMS_LOGIN.xml` | Yes | Phase 2 (Track 2A) | React `features/auth` (JWT/OIDC) |
| `HRMS_MENU.xml` / `HRMS_MENU.mmb.sql` | Yes | Phase 2 (Track 2A) | React AppShell RBAC Navigation |
| `HRMS_DEPARTMENT` / `HRMS_ADMIN` | Missing from repo (in README/menu) | Phase 2 (Tracks 2A/2B) | React `features/employees` (Departments) + Admin |
| `HRMS_EMPLOYEE.xml` | Yes | Phase 3 (Step 3.3) | React `features/employees` |
| `HRMS_PAYROLL.xml` | Yes | Phase 3 (Step 3.3) | React `features/payroll` |
| `HRMS_COMMON_LIB.pll.sql` / `HRMS_VALIDATION_LIB.pll.sql` | Yes | Phase 3 (Step 3.3) | React `shared/` + Spring Validation |
| `HRMS_REPORTS` / 8 `.rdf` Reports | Missing from repo (in README/menu) | Phase 4 (Track 4B) | React `features/reports` |

---

## Related Documents

- [MODERNIZATION_PLAN.md](./MODERNIZATION_PLAN.md) — Target architecture, Forms trigger mappings, Oracle built-in replacements, and testing strategy.
- [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md) — Dependency graph, `PKG_EMPLOYEE` ↔ `PKG_PAYROLL` cycle analysis, and complexity rankings driving this phase sequence.
- [RISK_REGISTER.md](./RISK_REGISTER.md) — Risk register with owners and mitigations tied to each cutover gate above.
