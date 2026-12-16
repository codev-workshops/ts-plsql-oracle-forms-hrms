# HRMS Phased Cutover Plan

> **Related Documents:** [Modernization Blueprint](./MODERNIZATION_BLUEPRINT.md) | [Component Mapping](./COMPONENT_MAPPING.md) | [Risk Register](./RISK_REGISTER.md)

## 1. Cutover Strategy & Parallel Tracks

The migration follows a **Strangler Fig** progression ordered from **lowest-risk, most-isolated** modules to **highest-risk, tightly coupled** financial core and external feeds. Legacy Oracle Forms 12c and the new Spring Boot + React application share Oracle Database 19c during transition (with isolated schemas/bridges where required) so each phase can cut over and roll back independently.

```mermaid
gantt
    title HRMS Phased Modernization & Cutover Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0: Foundation
    Auth/SSO, Audit, Common Utils, Characterization Harness :p0, 2027-01-04, 6w

    section Phase 1: Pilot
    HRMS_LEAVE / PKG_LEAVE + Employee Read-Model Stub       :p1, after p0, 6w

    section Phase 2: Parallel Self-Service
    HRMS_PERFORMANCE / PKG_PERFORMANCE                      :p2a, after p1, 5w
    PKG_NOTIFICATION (Spring Mail / Async Queue)            :p2b, after p1, 5w

    section Phase 3: Security & Read Model
    HRMS_LOGIN / HRMS_MENU / PKG_SECURITY + Emp Read Model  :p3, after p2a, 5w

    section Phase 4: Core Cycle Break & Cutover
    Extract Salary-Record Service & Status Read Model       :p4a, after p3, 4w
    HRMS_EMPLOYEE + HRMS_PAYROLL Coordinated Rewrite        :p4b, after p4a, 10w
    Payroll Parallel Runs (2+ Cycles Reconciliation)        :p4c, after p4b, 6w

    section Phase 5: Reporting & Integrations
    Hybrid Reporting Portal (PKG_REPORTING + 6 Views)       :p5a, after p4b, 5w
    PKG_INTEGRATION (GL / ADP / Time & Attendance Batch)    :p5b, after p4c, 6w
```

---

## 2. Phase-by-Phase Plan

### Phase 0: Foundation & Characterization Harness
- **Scope:**
  - Replace cross-cutting primitives: `PKG_COMMON` (`plsql/packages/PKG_COMMON.pkb` — logging, `SYSTEM_PARAMETERS` access, date/currency/name utilities), `PKG_AUDIT` (`plsql/packages/PKG_AUDIT.pkb` — autonomous audit logging), and `HRMS_COMMON_LIB` (`forms/libraries/HRMS_COMMON_LIB.pll.sql`).
  - Provision Spring Security OIDC/JWT gateway, KMS/Vault secret store (removing hard-coded AES key `PKG_SECURITY.pkb:7` and cleartext SMTP/FTP configs), and React SPA shell scaffold.
  - Build a **characterization-test harness** against an Oracle Free/19c test container (zero tests currently exist, `README.md:120`) to capture golden outputs from PL/SQL packages (`PKG_LEAVE`, `PKG_PERFORMANCE`, `PKG_EMPLOYEE`, `PKG_PAYROLL`, `PKG_REPORTING`). First fix or document pre-existing invalid objects (`PKG_NOTIFICATION.pkb:122`, `PKG_PAYROLL.pkb:317`, `trg_employees.sql:78-109`) and seed drift (`data/seed/01_reference_data.sql:11,23`) in the test harness so baseline behavior is reproducible.
- **Data-Migration Requirements:**
  - Tables: `SYSTEM_PARAMETERS`, `LOOKUP_VALUES`, `AUDIT_LOG` (`schema/tables/04_performance_tables.sql:92-124,170-182`).
  - Sequences: `SEQ_AUDIT` (`CACHE 100`), `SEQ_SYSTEM_PARAM`, `SEQ_LOOKUP` (`schema/sequences/hrms_sequences.sql:45,48-49`).
  - New tables in target schema: `USER_CREDENTIALS` (closing the gap noted at `PKG_SECURITY.pkb:60`), `ROLES`, `PERMISSIONS`, `USER_ROLES`.
  - CLOBs: `AUDIT_LOG.OLD_VALUES` / `NEW_VALUES` preserved in-place.
- **Transition Bridges:**
  - Both legacy Forms and new Spring Boot services write to `HRMS.AUDIT_LOG` using `SEQ_AUDIT.NEXTVAL` (no dual-write conflict).
  - Read-only `SYSTEM_PARAMETERS` adapter shared across both stacks; legacy `DBMS_SCHEDULER` jobs remain untouched.
- **Rollback Strategy:**
  - No user-facing traffic cut over in Phase 0; rollback is simply disabling the new Spring gateway/SPA deployment while legacy Forms continues uninterrupted.
- **Phase-Gate Acceptance Criteria:**
  - Characterization test suite executes deterministically in CI against Oracle container for all 11 packages.
  - Spring Boot audit/config services pass integration tests writing to `AUDIT_LOG` without breaking `CHK_AUDIT_ACTION` (`04_performance_tables.sql:104`).
  - Security sign-off on KMS envelope encryption and OIDC/JWT token lifecycle.

---

### Phase 1: Pilot — `HRMS_LEAVE` & `PKG_LEAVE`
- **Scope:**
  - Migrate `forms/xml-exports/HRMS_LEAVE.xml` and `plsql/packages/PKG_LEAVE.pks/.pkb` (request submission, approval/rejection/cancellation, balance inquiry, team calendar, monthly accrual, year-end carryover/expiry) into Spring Boot + React.
  - Deliver thin **Employee Read-Model stub** (read-only view/query over `HRMS.EMPLOYEES` for `EMP_ID`, `HIRE_DATE`, `LOCATION_CODE`, `MANAGER_EMP_ID`, `EMPLOYMENT_STATUS`) and **Notification/Audit stubs** (inserting into `HRMS.NOTIFICATION_QUEUE` and `HRMS.AUDIT_LOG` so legacy `PKG_NOTIFICATION` continues sending emails).
  - Remediate known defects: half-day overlap (`PKG_LEAVE.pks:9`), observed holidays (`PKG_LEAVE.pkb:9-11`), auto-approve status conflict (`PKG_LEAVE.pkb:170,201,225`), carryover double-expiry (`PKG_LEAVE.pkb:610-623`), partial commits every 100 employees (`PKG_LEAVE.pkb:543-545`), and `VW_LEAVE_SUMMARY` missing `- PENDING` (`schema/views/hrms_views.sql:96`).
- **Data-Migration Requirements:**
  - Tables: `LEAVE_TYPES`, `LEAVE_BALANCES` (preserve virtual column `AVAILABLE`, `03_leave_tables.sql:47`), `LEAVE_REQUESTS`, `LEAVE_ACCRUAL_LOG`, `HOLIDAYS` (`schema/tables/03_leave_tables.sql`).
  - Sequences: `SEQ_LEAVE_TYPE`, `SEQ_LEAVE_BALANCE`, `SEQ_LEAVE_REQUEST`, `SEQ_LEAVE_ACCRUAL`, `SEQ_HOLIDAY` (`hrms_sequences.sql:33-37`).
  - Backfill observed-holiday flag/mapping in `HOLIDAYS` and add idempotency key (`RUN_ID` + unique constraint on `(EMP_ID, LEAVE_TYPE_ID, ACCRUAL_DATE)`) to `LEAVE_ACCRUAL_LOG`.
- **Transition Bridges:**
  - Shared Oracle DB tables: new Leave service reads `EMPLOYEES` directly (read-only) and writes `LEAVE_REQUESTS`/`LEAVE_BALANCES` using existing `SEQ_*` sequences.
  - `PKG_EMPLOYEE.terminate_employee` (`PKG_EMPLOYEE.pkb:668-683`) still cancels `PENDING` leave rows directly in `LEAVE_REQUESTS` — keep `TRG_LEAVE_REQUEST_AUDIT` fixed (log `'UPDATE'` instead of invalid `'STATUS_CHANGE'`, `trg_audit.sql:54`) or reconcile via event polling until Phase 4.
  - Keep legacy `DBMS_SCHEDULER` accrual job paused once Spring Batch `LeaveAccrualBatchJob` is validated on a shadow run.
- **Rollback Strategy:**
  - Feature-flag `HRMS_MENU` / API Gateway to re-enable `HRMS_LEAVE.fmx` and resume legacy `DBMS_SCHEDULER` accrual job. Because both stacks share the exact `LEAVE_*` tables and sequences, rollback is zero-data-loss.
- **Phase-Gate Acceptance Criteria:**
  - 100% parity on characterization tests for balance formula, min-tenure, 5-day backdating, and accrual math (plus passing tests for remediated edge cases).
  - Shadow monthly accrual run matches legacy totals within 0.00 days across all active employees.
  - 2-week pilot with 1 regional office (e.g., HR + IT) with zero P1/P2 defects before full org rollout.

---

### Phase 2: Parallel Track — `HRMS_PERFORMANCE` & `PKG_NOTIFICATION`
- **Scope:**
  - **Track 2A (`HRMS_PERFORMANCE`):** Rewrite `forms/xml-exports/HRMS_PERFORMANCE.xml` and `plsql/packages/PKG_PERFORMANCE.pks/.pkb` (review cycles, bulk review generation, self-assessment, manager review, employee acknowledgement, goal CRUD & progress auto-status, rating distribution).
  - **Track 2B (`PKG_NOTIFICATION`):** Replace `plsql/packages/PKG_NOTIFICATION.pks/.pkb` (`UTL_SMTP` hardcoded to `smtp.internal.company.com:25`, `PKG_NOTIFICATION.pkb:7-10`, broken `SQLERRM` at `:122`) with a Spring Boot Notification Service polling/consuming `NOTIFICATION_QUEUE` (or Kafka/SQS outbox) via Spring Mail / modern SMTP with rate limiting, HTML templates, and exponential-backoff retry.
- **Data-Migration Requirements:**
  - Tables: `REVIEW_CYCLES`, `PERFORMANCE_REVIEWS` (6 `CLOB` columns: `SELF_ASSESSMENT`, `MANAGER_ASSESSMENT`, `STRENGTHS`, `AREAS_FOR_IMPROVEMENT`, `DEVELOPMENT_PLAN`, `EMPLOYEE_COMMENTS`, `04_performance_tables.sql:40-45`), `PERFORMANCE_GOALS` (2 `CLOB` columns), `NOTIFICATION_QUEUE` (1 `CLOB` `BODY`, `:135`).
  - Sequences: `SEQ_REVIEW_CYCLE`, `SEQ_PERF_REVIEW`, `SEQ_PERF_GOAL`, `SEQ_NOTIFICATION` (`hrms_sequences.sql:40-42,46`).
  - Ensure UTF-8 CLOB encoding validation for historical performance narratives.
- **Transition Bridges:**
  - Legacy `PKG_EMPLOYEE` and `PKG_PAYROLL` continue inserting into `HRMS.NOTIFICATION_QUEUE` via `PKG_NOTIFICATION.send_notification` (`:16-63`); the new Spring Notification worker drains `STATUS = 'PENDING'` rows (replacing the broken 5-minute `DBMS_SCHEDULER` `process_queue` job) using `SELECT ... FOR UPDATE SKIP LOCKED` for safe concurrency.
  - `VW_PENDING_APPROVALS` (`schema/views/hrms_views.sql:135-159`) stays intact because both `LEAVE_REQUESTS` and `PERFORMANCE_REVIEWS` remain in place.
- **Rollback Strategy:**
  - Track 2A: Re-enable `HRMS_PERFORMANCE.fmx` (shared tables/sequences, instant rollback).
  - Track 2B: Pause Spring Notification worker and re-enable legacy `DBMS_SCHEDULER` job (after patching line 122 `SQLERRM` variable assignment).
- **Phase-Gate Acceptance Criteria:**
  - Full review lifecycle (`DRAFT → OPEN → SELF_REVIEW → MANAGER_REVIEW → COMPLETED → ACKNOWLEDGED`) verified end-to-end with CLOB payloads >32 KB.
  - Notification worker delivers 100% of queued messages from both legacy PL/SQL callers and Spring services with zero duplicate sends and verified retry/DLQ behavior.

---

### Phase 3: Security Cutover — `HRMS_LOGIN`, `HRMS_MENU`, `PKG_SECURITY` & Employee Read Model
- **Scope:**
  - Replace `HRMS_LOGIN.xml`, `HRMS_MENU.xml`, `HRMS_MENU.mmb.sql`, and `PKG_SECURITY.pks/.pkb` with the production React `AppShell` + Spring Security OIDC/JWT identity layer and proper RBAC (`ROLES`/`PERMISSIONS`, replacing grade-only checks at `PKG_SECURITY.pkb:148-170`).
  - Harden and promote the **Employee Read Model** (materialized view or CDC-backed read projection of `EMPLOYEES`, `DEPARTMENTS`, `JOB_TITLES`, `JOB_GRADES`, `LOCATIONS`) used by Auth, Leave, Performance, and Menu navigation.
  - Re-encrypt `EMPLOYEES.SSN_ENCRYPTED` (`01_core_tables.sql:108`), `EMPLOYEE_DEPENDENTS.SSN_ENCRYPTED` (`:189`), and `EMPLOYEE_BANK_ACCOUNTS.ACCOUNT_NUMBER_ENC` (`02_payroll_tables.sql:208`) from the hard-coded AES key (`PKG_SECURITY.pkb:7`) to KMS-managed envelope encryption.
- **Data-Migration Requirements:**
  - Tables: `USER_SESSIONS` (`04_performance_tables.sql:153-165`), new `USER_CREDENTIALS` / `ROLES` / `PERMISSIONS`, plus in-place key-versioned migration of encrypted PII columns (`SSN_ENCRYPTED`, `ACCOUNT_NUMBER_ENC`).
  - Sequences: `SEQ_USER_SESSION` (`hrms_sequences.sql:47`).
  - Seed initial RBAC mappings from existing grade rules (`GRADE_ID >= 8` → `ADMIN`/`PAYROLL_APPROVER`, `>= 5` → `MANAGER`, `< 5` → `EMPLOYEE`) and trigger mandatory password reset (migrating away from MD5, `PKG_SECURITY.pkb:14-24`).
- **Transition Bridges:**
  - **Dual-Auth Bridge:** For modules still on Oracle Forms (`HRMS_EMPLOYEE`, `HRMS_PAYROLL`), provide an SSO launch link or short-lived session token synchronized into `USER_SESSIONS` so users authenticate once via the new portal.
  - Version-prefix encrypted PII (`v2:<kms_ciphertext>`) so legacy `PKG_SECURITY.decrypt_ssn` (`PKG_SECURITY.pkb:192-206`) can remain read-compatible until Phase 4 retires it (or route SSN reads exclusively through the new `CryptoService` API).
- **Rollback Strategy:**
  - Maintain dual-format encrypted columns (`v1` legacy fallback) until Phase 4 completes; if OIDC/Auth fails, revert DNS/portal routing to `HRMS_LOGIN.fmx` with zero data loss.
- **Phase-Gate Acceptance Criteria:**
  - Penetration test / security review confirms: zero MD5 hashes, zero hard-coded keys in code, account lockout after 5 failures, constant-time auth, and enforced RBAC across all API endpoints.
  - All 200 concurrent users (`README.md:16`) load-tested on new `AppShell` and Employee Read Model (<100ms p95).

---

### Phase 4: Break Cycle & Coordinated Cutover — `HRMS_EMPLOYEE` + `HRMS_PAYROLL`
- **Scope:**
  - **Step 4A — Break the `PKG_EMPLOYEE`↔`PKG_PAYROLL` Circular Dependency:**
    1. Extract **`SalaryRecordService`** owning `SALARY_RECORDS` writes (`create_salary_record`, end-dating on termination) so `EmployeeLifecycleService` (`create_employee`, `promote_employee`, `rehire_employee`, `terminate_employee`) calls `SalaryRecordService` instead of `PKG_PAYROLL` (`PKG_EMPLOYEE.pkb:275,617,778`).
    2. Provide an **`EmployeeStatusReadModel`** (replacing `PKG_PAYROLL`'s `is_active` / `EMPLOYEES` dependency, `PKG_PAYROLL.pks:9`, `.pkb:297-302`) so `PayrollCalculationEngine` never calls `PKG_EMPLOYEE`.
  - **Step 4B — Coordinated Rewrite:**
    - Migrate `HRMS_EMPLOYEE.xml`, `PKG_EMPLOYEE.pks/.pkb`, `HRMS_VALIDATION_LIB.pll.sql`, `PKG_VALIDATION.pks/.pkb`, and `trg_employees.sql` (including building the missing `HRMS_DEPARTMENT` UI and fixing `search_employees` SQLi, `generate_emp_number` race, `get_org_chart` recursive timeout, and `TRG_EMP_BEFORE_UPDATE` column mismatch).
    - Migrate `HRMS_PAYROLL.xml` and `PKG_PAYROLL.pks/.pkb` into a table-driven Java `PayrollCalculationEngine` (reading `TAX_BRACKETS` instead of hard-coded 2024 brackets, subtracting `PRETAX_FLAG='Y'` deductions, fixing overtime/holiday and YTD mid-year-hire bugs, replacing partial commits every 50 rows with Spring Batch chunking).
- **Data-Migration Requirements:**
  - Tables: All 8 tables in `01_core_tables.sql` (including `EMPLOYEES.PHOTO_BLOB`, `EMPLOYEES.NOTES` CLOB, `EMPLOYEE_HISTORY`) + all 9 tables in `02_payroll_tables.sql`.
  - Sequences: `SEQ_DEPARTMENT` through `SEQ_EMERGENCY_CONTACT`, `SEQ_EMP_NUMBER` (synced to `MAX(EMP_NUMBER)+1`), `SEQ_SALARY` through `SEQ_TAX_BRACKET` (`hrms_sequences.sql:9-30`).
  - Populate `TAX_BRACKETS` for current and prior tax years so table-driven tax calculations match IRS/state schedules.
- **Transition Bridges:**
  - **Dual-Write / Shadow Payroll Run (Mandatory):** Keep `HRMS_PAYROLL` legacy runs as system-of-record for ≥2 full pay periods while running the new Spring Batch `PayrollCalculationEngine` in shadow mode against snapshot/replicated tables (`PAYROLL_RUNS_SHADOW`, `PAYROLL_DETAILS_SHADOW`) and automated line-by-line reconciliation.
  - Keep legacy `PKG_INTEGRATION` (`generate_gl_journal`, `export_benefits_feed`) reading from the committed `PAYROLL_DETAILS` and `EMPLOYEES`/`EMPLOYEE_DEPENDENTS` tables so Oracle Financials and ADP feeds continue uninterrupted during Phase 4.
  - Disable broken `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:62-111`) once all writes route through `EmployeeService` (which writes `EMPLOYEE_HISTORY` cleanly via `Propagation.REQUIRES_NEW`).
- **Rollback Strategy:**
  - **Employee:** Keep Forms `HRMS_EMPLOYEE.fmx` in standby for 1 pay cycle; since table schemas are preserved, fallback is immediate if `TRG_EMP_*` triggers are toggled back (with fixed column names).
  - **Payroll:** Never cut over mid-period. Cut over at the start of a new `PAY_PERIOD` after 2+ green shadow cycles; if a calculation anomaly appears before `APPROVED` status, reverse the Spring run (`STATUS='REVERSED'`) and execute the period in legacy `PKG_PAYROLL`.
- **Phase-Gate Acceptance Criteria:**
  - **Zero-variance reconciliation** (within $0.00, except explicitly approved & documented fixes for known legacy bugs like pretax deductions or 2024→current tax brackets signed off by Finance/Payroll).
  - Zero circular module dependencies verified via ArchUnit / Maven module graph.
  - `get_org_chart` benchmarked at <500ms for ≥5,000 synthetic employees.
  - All `EMPLOYEES.PHOTO_BLOB` and `NOTES` CLOB integrity checksums verified.

---

### Phase 5: Reporting & `PKG_INTEGRATION` (GL / Benefits / Time & Attendance)
- **Scope:**
  - **Reporting (`PKG_REPORTING` + 6 Views):** Stand up the React `ReportsPortalPage` (filling the missing `HRMS_REPORTS.xml`) backed by Hybrid ORDS / thin Spring `JdbcTemplate` read endpoints over parameterized views and materialized views (eliminating daytime staleness from stubbed `refresh_reporting_tables`, `PKG_REPORTING.pkb:196-204`, and hard-coded Oct 1 fiscal year, `PKG_COMMON.pkb:174`).
  - **Integrations (`PKG_INTEGRATION` + `generate_pay_register`):** Replace `UTL_FILE` jobs (`GL_FEED_OUT`, `BENEFITS_FEED_OUT`, `TIME_ATTENDANCE_IN`, `PAYROLL_OUTPUT`, `PKG_INTEGRATION.pkb:7-9`, `PKG_PAYROLL.pkb:842`) with Spring Batch SFTP/REST jobs, secret-vault credentials (eliminating cleartext FTP credentials in `SYSTEM_PARAMETERS`, `PKG_INTEGRATION.pks:12`), retry/DLQ, and complete the stubbed `import_time_attendance` (`PKG_INTEGRATION.pkb:169-171`) and `sync_org_structure` (`:196-203`).
  - Decommission Oracle Forms 12c / WebLogic 12c server and legacy `DBMS_SCHEDULER` jobs.
- **Data-Migration Requirements:**
  - Views: `VW_ACTIVE_EMPLOYEES`, `VW_ORG_HIERARCHY`, `VW_EMPLOYEE_COMPENSATION`, `VW_LEAVE_SUMMARY` (fixed to subtract `PENDING`), `VW_PAYROLL_LATEST`, `VW_PENDING_APPROVALS` (`schema/views/hrms_views.sql`).
  - New operational tables: `INTEGRATION_JOB_RUNS` / Spring Batch metadata tables; purge cleartext FTP secrets from `SYSTEM_PARAMETERS`.
- **Transition Bridges:**
  - Run new Spring Batch GL journal (`GL_JOURNAL_*.dat`) and ADP benefits (`BENEFITS_*.txt`) generators in **parallel output mode** to a staging SFTP directory and byte-for-byte diff against legacy `UTL_FILE` outputs before switching downstream Oracle Financials / ADP consumers.
- **Rollback Strategy:**
  - Re-enable legacy `DBMS_SCHEDULER` jobs calling `PKG_INTEGRATION.generate_gl_journal` / `export_benefits_feed` (Oracle DB remains live until 30-day post-cutover soak completes).
- **Phase-Gate Acceptance Criteria:**
  - 100% byte-for-byte parity (header `H|`, detail `D|`, trailer `T|` and 203-char fixed-width ADP lines) across 2 consecutive GL postings and 2 weekly ADP feeds.
  - All 7 `PKG_REPORTING` reports reconciled against legacy `REF CURSOR` outputs and signed off by HR/Finance/Compliance.
  - Oracle Forms 12c / WebLogic 12c receives zero traffic for 30 consecutive days prior to decommissioning.
