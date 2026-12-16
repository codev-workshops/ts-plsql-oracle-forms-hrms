# HRMS Dependency Map & Complexity Analysis

> **Document Suite**: [Modernization Plan](./MODERNIZATION_PLAN.md) | **Dependency Map** (this document) | [Cutover Plan](./CUTOVER_PLAN.md) | [Risk Register](./RISK_REGISTER.md)

---

## 1. Forms, Libraries & Menu → Package / Table Dependencies

Only **6 XML form exports**, **2 PLL libraries**, and **1 menu module** exist in the repository (see inventory discrepancies in [MODERNIZATION_PLAN.md](./MODERNIZATION_PLAN.md#11-discrepancies-between-readmemd-and-actual-repository-contents)). Every call site below was verified directly from source.

| UI Artifact | Attached Libraries | PL/SQL Packages Called | Direct Table / Sequence Access | Child Forms Launched |
| --- | --- | --- | --- | --- |
| `HRMS_LOGIN.xml` (130 LOC) | None | `PKG_SECURITY.authenticate` (`:75`) | `EMPLOYEES` (`:86-90`) | `HRMS_MENU` (`:93`) |
| `HRMS_MENU.xml` (175 LOC) | `HRMS_COMMON_LIB` (`:16`) | `PKG_SECURITY.has_permission` (`:26,30,34,75,115`), `PKG_SECURITY.logout` (`:131,149`) | None | `HRMS_EMPLOYEE`, `HRMS_PAYROLL`, `HRMS_LEAVE`, `HRMS_PERFORMANCE`, `HRMS_REPORTS` *(missing)*, `HRMS_ADMIN` *(missing)* |
| `HRMS_EMPLOYEE.xml` (538 LOC) | `HRMS_COMMON_LIB` (`:22`), `HRMS_VALIDATION_LIB` (`:23`) | `PKG_SECURITY.is_session_valid` (`:35`), `PKG_SECURITY.has_permission` (`:45`), `PKG_EMPLOYEE.generate_emp_number` (`:327`), `PKG_VALIDATION.validate_email_format` (`:377`) | `EMPLOYEES` (block + `POST-QUERY` `:362-363` + `LOV_MANAGERS` `:488-492`), `SALARY_RECORDS` (detail block `:431-457`), `DEPARTMENTS` (`:350-351,391-393,466-468`), `JOB_TITLES` (`:356-357,402-404,476-480`), `JOB_GRADES` (`:478`), `LOCATIONS` (`:500-502`), `SEQ_EMPLOYEE` (`:326`) | None |
| `HRMS_LEAVE.xml` (219 LOC) | `HRMS_COMMON_LIB` (`:19`) | `PKG_SECURITY.is_session_valid` (`:25`), `PKG_LEAVE.cancel_leave_request` (`:84`), `PKG_LEAVE.submit_leave_request` (`:152`) | `LEAVE_REQUESTS` (block `:53-54` + `POST-QUERY` `:99`), `LEAVE_BALANCES` (block `:175-176`), `LEAVE_TYPES` (`:98,196`) | None |
| `HRMS_PAYROLL.xml` (166 LOC) | `HRMS_COMMON_LIB` (`:19`) | `PKG_SECURITY.is_session_valid` (`:28`), `PKG_SECURITY.has_permission` (`:34,137`), `PKG_PAYROLL.create_payroll_run` (`:98`), `PKG_PAYROLL.calculate_payroll` (`:122`), `PKG_PAYROLL.approve_payroll` (`:142`) | `PAY_PERIODS` (block `:51-52`), `PAYROLL_RUNS` (block `:69-70`) | None |
| `HRMS_PERFORMANCE.xml` (131 LOC) | `HRMS_COMMON_LIB` (`:18`) | `PKG_SECURITY.is_session_valid` (`:23`) *(Note: form performs direct DML on `PERFORMANCE_REVIEWS` and `PERFORMANCE_GOALS` without calling `PKG_PERFORMANCE`)* | `REVIEW_CYCLES` (`:40-41`), `PERFORMANCE_REVIEWS` (`:57-58`), `PERFORMANCE_GOALS` (`:95-96`), `EMPLOYEES` (`:82-83`) | None |
| `HRMS_COMMON_LIB.pll.sql` (151 LOC) | Standalone | `PKG_COMMON.log_error` (`:25`), `PKG_SECURITY.is_session_valid` (`:134`) | None | None |
| `HRMS_VALIDATION_LIB.pll.sql` (135 LOC) | Standalone | None (duplicates `PKG_VALIDATION`) | `JOB_GRADES` (`:122-123`) | None |
| `HRMS_MENU.mmb.sql` (60 LOC) | N/A | `PKG_SECURITY.has_permission` (`:60`) | None | `HRMS_EMPLOYEE`, `HRMS_PAYROLL`, `HRMS_LEAVE`, `HRMS_PERFORMANCE`, `HRMS_REPORTS` *(missing)*, `HRMS_ADMIN` *(missing)* |

> **Unexported / Missing Forms**: `HRMS_DEPARTMENT.xml`, `HRMS_REPORTS.xml`, `HRMS_LOV.xml`, `HRMS_TOOLBAR.xml` (listed in `README.md:56-65`), and `HRMS_ADMIN` (launched in `HRMS_MENU.xml:165` and `HRMS_MENU.mmb.sql:47`) are absent from `forms/xml-exports/`.

---

## 2. PL/SQL Package → Package, Table & Trigger Dependency Matrix

The table below distinguishes **declared dependencies** (from `.pks` header comments) from **actual call sites** in `.pkb` bodies. Several packages have undocumented or stale header declarations.

| Package (LOC: `.pks` + `.pkb`) | Declared Pkg Deps (`.pks`) | Actual Pkg Calls in `.pkb` | Tables Read / Written | Sequences & Oracle Built-ins |
| --- | --- | --- | --- | --- |
| **`PKG_COMMON`** (121 + 283 = **404**) | None (`:6`) | None | **R**: `SYSTEM_PARAMETERS`; **W**: `AUDIT_LOG`, `SYSTEM_PARAMETERS` | `SEQ_AUDIT`; `PRAGMA AUTONOMOUS_TRANSACTION`, `DBMS_OUTPUT`, `REGEXP_*` |
| **`PKG_AUDIT`** (32 + 72 = **104**) | None (`:6`) | None | **R/W**: `AUDIT_LOG` | `SEQ_AUDIT`; `PRAGMA AUTONOMOUS_TRANSACTION`, `SYS_CONTEXT`, `SYS_REFCURSOR`, `DBMS_OUTPUT` |
| **`PKG_VALIDATION`** (47 + 125 = **172**) | `PKG_COMMON` (`:6`) | `PKG_COMMON.is_valid_email` (`:54`), `PKG_COMMON.is_valid_phone` (`:61`) | **R**: `JOB_GRADES`, `HOLIDAYS`, `EMPLOYEES` | `REGEXP_LIKE`, `%ROWTYPE` |
| **`PKG_NOTIFICATION`** (42 + 177 = **219**) | `PKG_COMMON` (`:6`) | `PKG_COMMON.log_error` (`:61`), `PKG_COMMON.log_info` (`:140`) | **R**: `EMPLOYEES`, `NOTIFICATION_QUEUE`; **W**: `NOTIFICATION_QUEUE` | `SEQ_NOTIFICATION`; `PRAGMA AUTONOMOUS_TRANSACTION`, `UTL_SMTP`, `UTL_TCP` |
| **`PKG_SECURITY`** (63 + 237 = **300**) | `PKG_COMMON`, `PKG_AUDIT` (`:6`) | `PKG_AUDIT.log_action` (`:77,233`), **`PKG_EMPLOYEE.set_session_context` (`:75`)** *(undocumented in `.pks`!)*; `PKG_COMMON` not called | **R**: `EMPLOYEES`, `JOB_TITLES`, `USER_SESSIONS`; **W**: `USER_SESSIONS` *(stub for missing `USER_CREDENTIALS`)* | `SEQ_USER_SESSION`; `DBMS_CRYPTO`, `UTL_RAW`, `REGEXP_LIKE` |
| **`PKG_LEAVE`** (128 + 673 = **801**) | `PKG_EMPLOYEE`, `PKG_COMMON`, `PKG_AUDIT`, `PKG_NOTIFICATION` (`:6`) | `PKG_AUDIT.log_action` (`:204,262,313,363,421`), `PKG_NOTIFICATION.send_notification` (`:186,251,305`) *(reads `EMPLOYEES` directly; does not call `PKG_EMPLOYEE` or `PKG_COMMON`)* | **R**: `EMPLOYEES`, `LEAVE_TYPES`, `HOLIDAYS`, `LEAVE_REQUESTS`, `LEAVE_BALANCES`; **W**: `LEAVE_REQUESTS`, `LEAVE_BALANCES`, `LEAVE_ACCRUAL_LOG` | `SEQ_LEAVE_REQUEST`, `SEQ_LEAVE_BALANCE`, `SEQ_LEAVE_ACCRUAL`; `REF CURSOR`, `DBMS_OUTPUT`, `%ROWTYPE`, `FOR UPDATE` |
| **`PKG_PERFORMANCE`** (97 + 320 = **417**) | `PKG_EMPLOYEE`, `PKG_COMMON`, `PKG_AUDIT`, `PKG_NOTIFICATION` (`:6`) | `PKG_AUDIT.log_action` (`:29`), `PKG_NOTIFICATION.send_notification` (`:83,121,172`) *(reads `EMPLOYEES`/`DEPARTMENTS`/`JOB_TITLES` directly; does not call `PKG_EMPLOYEE` or `PKG_COMMON`)* | **R**: `EMPLOYEES`, `DEPARTMENTS`, `JOB_TITLES`, `REVIEW_CYCLES`, `PERFORMANCE_REVIEWS`, `PERFORMANCE_GOALS`; **W**: `REVIEW_CYCLES`, `PERFORMANCE_REVIEWS`, `PERFORMANCE_GOALS` | `SEQ_REVIEW_CYCLE`, `SEQ_PERF_REVIEW`, `SEQ_PERF_GOAL`; `REF CURSOR`, `SYS_REFCURSOR`, `DBMS_OUTPUT`, `CLOB` |
| **`PKG_REPORTING`** (63 + 207 = **270**) | `PKG_EMPLOYEE`, `PKG_PAYROLL`, `PKG_COMMON` (`:6`) | `PKG_COMMON.log_info` (`:202`) *(queries tables directly; does not call `PKG_EMPLOYEE` or `PKG_PAYROLL`)* | **R**: `EMPLOYEES`, `DEPARTMENTS`, `LOCATIONS`, `JOB_TITLES`, `JOB_GRADES`, `SALARY_RECORDS`, `LEAVE_BALANCES`, `LEAVE_TYPES`, `PAYROLL_DETAILS`, `PAYROLL_RUNS` | `REF CURSOR`, `MEDIAN()`, `MONTHS_BETWEEN()` |
| **`PKG_INTEGRATION`** (50 + 213 = **263**) | `PKG_COMMON`, `PKG_PAYROLL`, `PKG_EMPLOYEE` (`:6`) | `PKG_COMMON.log_info` (`:74,138,185,201`), `PKG_COMMON.log_error` (`:81,145,178,192`), `PKG_COMMON.get_param` (`:209`) *(queries tables directly)* | **R**: `PAYROLL_DETAILS`, `PAYROLL_RUNS`, `PAY_PERIODS`, `EMPLOYEES`, `DEPARTMENTS`, `PAY_ELEMENTS`, `EMPLOYEE_DEPENDENTS` | `UTL_FILE` (3 directory objects: `GL_FEED_OUT`, `BENEFITS_FEED_OUT`, `TIME_ATTENDANCE_IN`) |
| **`PKG_EMPLOYEE`** (192 + 966 = **1,158**) | `PKG_COMMON`, `PKG_AUDIT`, `PKG_NOTIFICATION`, **`PKG_PAYROLL`** (`:6`) | **`PKG_PAYROLL.create_salary_record` (`:275,617,778`)**, `PKG_AUDIT.log_action` (`:298,388,570,641,723,792`), `PKG_NOTIFICATION.send_notification` (`:306,317,727`), `PKG_COMMON.log_error` (`:335,574,743`) | **R**: `EMPLOYEES`, `DEPARTMENTS`, `JOB_TITLES`, `JOB_GRADES`, `SALARY_RECORDS`, `LEAVE_REQUESTS`; **W**: `EMPLOYEES`, `EMPLOYEE_HISTORY`, `SALARY_RECORDS`, `EMPLOYEE_PAY_ELEMENTS`, `LEAVE_REQUESTS` | `SEQ_EMPLOYEE`, `SEQ_EMP_HISTORY`; `PRAGMA AUTONOMOUS_TRANSACTION`, dynamic SQL (`OPEN p_cursor FOR v_sql`), `CONNECT BY`, `FOR UPDATE NOWAIT`, package globals (`g_current_*`) |
| **`PKG_PAYROLL`** (164 + 897 = **1,061**) | **`PKG_EMPLOYEE`**, `PKG_COMMON`, `PKG_AUDIT`, `PKG_NOTIFICATION` (`:6`) | `PKG_AUDIT.log_action` (`:57,599`), `PKG_COMMON.log_error` (`:547,892`) *(declares `PKG_EMPLOYEE` cycle for `is_active` validation at `.pks:9` & `PKG_EMPLOYEE.pkb:274`; reads `EMPLOYEES`/`DEPARTMENTS` directly)* | **R**: `EMPLOYEES`, `DEPARTMENTS`, `SALARY_RECORDS`, `PAY_PERIODS`, `PAYROLL_RUNS`, `PAYROLL_DETAILS`, `EMPLOYEE_TAX_INFO`, `EMPLOYEE_PAY_ELEMENTS`, `PAY_ELEMENTS`; **W**: `SALARY_RECORDS`, `PAY_PERIODS`, `PAYROLL_RUNS`, `PAYROLL_DETAILS` | `SEQ_SALARY`, `SEQ_PAY_PERIOD`, `SEQ_PAYROLL_RUN`, `SEQ_PAYROLL_DETAIL`; `UTL_FILE` (`PAYROLL_OUTPUT`), `REF CURSOR`, `DBMS_OUTPUT`, `FOR UPDATE` |

### 2.1 Database Triggers & Views Dependencies

- **Database Triggers**:
  - `plsql/triggers/trg_audit.sql`: `TRG_SALARY_AUDIT` (`SALARY_RECORDS` → `PKG_AUDIT.log_action`), `TRG_LEAVE_REQUEST_AUDIT` (`LEAVE_REQUESTS` → `PKG_AUDIT.log_action` with invalid `'STATUS_CHANGE'` action at `:54`), `TRG_DEPARTMENT_AUDIT` (`DEPARTMENTS` → `PKG_AUDIT.log_action`).
  - `plsql/triggers/trg_employees.sql`: `TRG_EMP_BEFORE_INSERT` (defaults, hire date `> SYSDATE + 180`, email uniqueness on `EMPLOYEES`), `TRG_EMP_BEFORE_UPDATE` (blocks `TERMINATED` → `ACTIVE`, inserts into `EMPLOYEE_HISTORY` with mismatched columns causing compile failure at `:78-110`), `TRG_EMP_INSTEAD_OF_DELETE` (blocks `DELETE` on `EMPLOYEES` with `-20504`).
- **Database Views (`schema/views/hrms_views.sql`)**:
  - `VW_ACTIVE_EMPLOYEES` → `EMPLOYEES`, `DEPARTMENTS`, `JOB_TITLES`, `JOB_GRADES`, `LOCATIONS`, `SALARY_RECORDS`
  - `VW_ORG_HIERARCHY` → `EMPLOYEES` (`CONNECT BY`)
  - `VW_EMPLOYEE_COMPENSATION` → `EMPLOYEES`, `DEPARTMENTS`, `JOB_TITLES`, `JOB_GRADES`, `SALARY_RECORDS`
  - `VW_LEAVE_SUMMARY` → `LEAVE_BALANCES`, `EMPLOYEES`, `DEPARTMENTS`, `LEAVE_TYPES` *(bug at `:96`: omits `- lb.PENDING`)*
  - `VW_PAYROLL_LATEST` → `PAYROLL_DETAILS`, `EMPLOYEES`, `PAYROLL_RUNS`, `PAY_PERIODS`
  - `VW_PENDING_APPROVALS` → `LEAVE_REQUESTS`, `LEAVE_TYPES`, `PERFORMANCE_REVIEWS`, `REVIEW_CYCLES`, `EMPLOYEES`

---

## 3. Breaking the `PKG_EMPLOYEE` ↔ `PKG_PAYROLL` Circular Dependency

### 3.1 Anatomy of the Cycle (and Secondary Coupling)

1. **`PKG_EMPLOYEE` → `PKG_PAYROLL` (Write Coupling)**:
   - `PKG_EMPLOYEE.create_employee` (`PKG_EMPLOYEE.pkb:275-281`) calls `PKG_PAYROLL.create_salary_record` for `NEW_HIRE`.
   - `PKG_EMPLOYEE.promote_employee` (`PKG_EMPLOYEE.pkb:617-626`) calls `PKG_PAYROLL.create_salary_record` for `PROMOTION`.
   - `PKG_EMPLOYEE.rehire_employee` (`PKG_EMPLOYEE.pkb:778-784`) calls `PKG_PAYROLL.create_salary_record` for `REHIRE`.
   - Additionally, `PKG_EMPLOYEE.terminate_employee` (`PKG_EMPLOYEE.pkb:696-711`) directly updates `SALARY_RECORDS` and `EMPLOYEE_PAY_ELEMENTS` (bypassing `PKG_PAYROLL`), and `get_employee`/`promote_employee` (`:402-408, 598-603`) directly read `SALARY_RECORDS`.
2. **`PKG_PAYROLL` → `PKG_EMPLOYEE` (Validation & Read Coupling)**:
   - `PKG_PAYROLL.pks:6,9` and `PKG_EMPLOYEE.pkb:273-274` document that `PKG_PAYROLL` depends on `PKG_EMPLOYEE.is_active` for salary/employee validation, and `PKG_PAYROLL.pkb:297-302, 787, 862` reads `EMPLOYEES` directly during payroll runs, payslips, and pay registers.
3. **Secondary Cycle Risk (`PKG_SECURITY` → `PKG_EMPLOYEE`)**:
   - `PKG_SECURITY.authenticate` (`PKG_SECURITY.pkb:75`) calls `PKG_EMPLOYEE.set_session_context(p_username, v_emp_id)` to populate package globals (`PKG_EMPLOYEE.pks:14-16`).

### 3.2 Target Decoupling Architecture

Break both cycles cleanly in Spring Boot before Phase 3 cutover ([CUTOVER_PLAN.md](./CUTOVER_PLAN.md#phase-3--employee--payroll-coordinated-core-cutover)):

1. **Extract `SalaryRecordService` (`com.company.hrms.compensation`)**:
   - Owns all reads/writes to `SALARY_RECORDS` (`createSalaryRecord`, `endActiveSalaryRecord`, `getCurrentSalary`, `getSalaryAsOf`).
   - Both `EmployeeLifecycleService` (for hire/promote/terminate/rehire) and `PayrollCalculationService` (for period salary lookup) depend **downward** on `SalaryRecordService` — `EmployeeLifecycleService` never calls `PayrollCalculationService`.
2. **Extract `EmployeeStatusQueryService` (`com.company.hrms.employee.readmodel`)**:
   - Lightweight, read-only query port (`isActive(empId)`, `findActiveEmployeeIds()`, `getEmployeeSummary(empId)`).
   - Consumed by `PayrollCalculationService`, `LeaveRequestService`, `PerformanceReviewService`, `NotificationService`, and `SecurityService`. Has **zero** dependency on `SalaryRecordService` or `PayrollService`.
3. **Domain Events for Termination Side Effects**:
   - `EmployeeLifecycleService.terminateEmployee` publishes an in-process Spring `ApplicationEvent` (`EmployeeTerminatedEvent(empId, terminationDate, reason)`).
   - Listeners in `SalaryRecordService` (end-date `SALARY_RECORDS`), `PayrollService` (deactivate `EMPLOYEE_PAY_ELEMENTS`), `LeaveService` (cancel `PENDING` leave requests — removing direct `LEAVE_REQUESTS` update at `PKG_EMPLOYEE.pkb:675-682`), and `SecurityService` (revoke active JWT/sessions — fulfilling the `TODO` at `PKG_EMPLOYEE.pkb:738`) react cleanly inside the same transaction (or transactional outbox).
4. **Remove `PKG_SECURITY` → `PKG_EMPLOYEE` Call**:
   - Replace `PKG_EMPLOYEE.set_session_context` (`PKG_SECURITY.pkb:75`) with stateless JWT claims (`empId`, `deptId`) loaded via `EmployeeStatusQueryService` at login.

---

## 4. Visual Dependency Graph (Mermaid)

```mermaid
flowchart TB
    subgraph Forms["Oracle Forms 12c (Existing 6 XMLs + 2 PLLs)"]
        F_LOGIN[HRMS_LOGIN]
        F_MENU[HRMS_MENU + .mmb]
        F_EMP[HRMS_EMPLOYEE]
        F_LEAVE[HRMS_LEAVE]
        F_PAY[HRMS_PAYROLL]
        F_PERF[HRMS_PERFORMANCE]
        L_COM[HRMS_COMMON_LIB.pll]
        L_VAL[HRMS_VALIDATION_LIB.pll]
    end

    subgraph Core["Core Domain Packages"]
        P_EMP[PKG_EMPLOYEE<br/>1,158 LOC]
        P_PAY[PKG_PAYROLL<br/>1,061 LOC]
        P_LEAVE[PKG_LEAVE<br/>801 LOC]
        P_PERF[PKG_PERFORMANCE<br/>417 LOC]
    end

    subgraph Downstream["Downstream Consumers"]
        P_REP[PKG_REPORTING<br/>270 LOC]
        P_INT[PKG_INTEGRATION<br/>263 LOC]
    end

    subgraph Shared["Foundation & Cross-Cutting Packages"]
        P_SEC[PKG_SECURITY<br/>300 LOC]
        P_NOTIF[PKG_NOTIFICATION<br/>219 LOC]
        P_VAL[PKG_VALIDATION<br/>172 LOC]
        P_COM[PKG_COMMON<br/>404 LOC]
        P_AUD[PKG_AUDIT<br/>104 LOC]
    end

    %% Forms -> Packages
    F_LOGIN --> P_SEC
    F_MENU --> P_SEC
    F_MENU --> L_COM
    F_EMP --> P_SEC
    F_EMP --> P_EMP
    F_EMP --> P_VAL
    F_EMP --> L_COM
    F_EMP --> L_VAL
    F_LEAVE --> P_SEC
    F_LEAVE --> P_LEAVE
    F_LEAVE --> L_COM
    F_PAY --> P_SEC
    F_PAY --> P_PAY
    F_PAY --> L_COM
    F_PERF --> P_SEC
    F_PERF --> L_COM
    L_COM --> P_COM
    L_COM --> P_SEC

    %% Circular Dependency (highlighted)
    P_EMP ==>|"create_salary_record<br/>(CIRCULAR)"| P_PAY
    P_PAY -.->|"is_active / EMPLOYEES<br/>(CIRCULAR)"| P_EMP

    %% Secondary cycle
    P_SEC -->|"set_session_context"| P_EMP

    %% Core -> Shared
    P_EMP --> P_COM
    P_EMP --> P_AUD
    P_EMP --> P_NOTIF
    P_PAY --> P_COM
    P_PAY --> P_AUD
    P_LEAVE --> P_AUD
    P_LEAVE --> P_NOTIF
    P_PERF --> P_AUD
    P_PERF --> P_NOTIF
    P_SEC --> P_AUD
    P_NOTIF --> P_COM
    P_VAL --> P_COM

    %% Downstream -> Core/Shared
    P_REP --> P_COM
    P_REP -.->|"reads tables"| P_EMP
    P_REP -.->|"reads tables"| P_PAY
    P_REP -.->|"reads tables"| P_LEAVE
    P_INT --> P_COM
    P_INT -.->|"reads tables"| P_PAY
    P_INT -.->|"reads tables"| P_EMP

    style P_EMP fill:#ffdddd,stroke:#cc0000,stroke-width:2px
    style P_PAY fill:#ffdddd,stroke:#cc0000,stroke-width:2px
```

---

## 5. Module-to-Target Mapping (React + Spring Boot)

| Legacy Module(s) | React Feature Module (`src/features/...`) | Spring Boot Module (`com.company.hrms...`) | Primary REST Controllers |
| --- | --- | --- | --- |
| `PKG_COMMON`, `PKG_VALIDATION`, `HRMS_COMMON_LIB`, `HRMS_VALIDATION_LIB` | `shared/` (API client, Zod validators, lookup hooks, date/currency formatters) | `common` (`ParameterService`, validators, `ProblemDetailAdvice`) | `SystemParameterController` (`/api/v1/admin/parameters`), `LookupController` (`/api/v1/lookups/*`) |
| `PKG_AUDIT`, `trg_audit.sql` | `features/audit` (Change history drawer/timeline) | `audit` (`AuditService`, `AuditEventListener`) | `AuditController` (`/api/v1/audit/{table}/{recordId}`) |
| `PKG_NOTIFICATION` | `features/notifications` (In-app bell, admin queue monitor) | `notification` (`NotificationService`, `EmailDispatcherJob`) | `NotificationController` (`/api/v1/notifications`) |
| `PKG_LEAVE`, `HRMS_LEAVE` | `features/leave` (My Requests, Submit Form, Balances, Approvals, Team Calendar) | `leave` (`LeaveRequestService`, `LeaveBalanceService`, `LeaveAccrualBatchJob`) | `LeaveRequestController` (`/api/v1/leave-requests`), `LeaveBalanceController` (`/api/v1/leave-balances`) |
| `PKG_PERFORMANCE`, `HRMS_PERFORMANCE` | `features/performance` (Review Cycles, Self/Manager Reviews, Goals, Calibration) | `performance` (`ReviewCycleService`, `PerformanceReviewService`, `GoalService`) | `ReviewCycleController` (`/api/v1/review-cycles`), `PerformanceReviewController` (`/api/v1/reviews`) |
| `PKG_SECURITY`, `HRMS_LOGIN`, `HRMS_MENU` | `features/auth` (Login, Password Change, ProtectedRoute, AppShell Nav) | `security` (`AuthService`, `JwtService`, `RbacService`, `PiiCryptoService`) | `AuthController` (`/api/v1/auth/login`, `/logout`, `/refresh`, `/password`) |
| `PKG_EMPLOYEE`, `HRMS_EMPLOYEE`, `trg_employees.sql` *(+ missing `HRMS_DEPARTMENT`/`PKG_DEPARTMENT`)* | `features/employees` (Directory, 4-tab Profile, Lifecycle Modals, Org Chart, Departments) | `employee` (`EmployeeLifecycleService`, `EmployeeStatusQueryService`, `OrgChartService`, `DepartmentService`) | `EmployeeController` (`/api/v1/employees`), `DepartmentController` (`/api/v1/departments`) |
| `PKG_PAYROLL`, `HRMS_PAYROLL` | `features/payroll` (Pay Periods, Payroll Runs, Async Calculation Progress, Payslips, Pay Register) | `compensation` (`SalaryRecordService`) + `payroll` (`PayrollRunService`, `PayCalculationBatchJob`, `TaxEngineService`) | `SalaryController` (`/api/v1/employees/{id}/salaries`), `PayrollRunController` (`/api/v1/payroll-runs`), `PayPeriodController` (`/api/v1/pay-periods`) |
| `PKG_REPORTING` *(+ missing `HRMS_REPORTS`)* | `features/reports` (Headcount, Compa-Ratio, Turnover, New Hires, Leave Util, Payroll Summary, EEO + CSV/XLSX export) | `reporting` (`ReportingService`, `ReportExportService`) | `ReportController` (`/api/v1/reports/*`) |
| `PKG_INTEGRATION` | `features/integrations` (Admin job status dashboard, manual trigger/re-run, file logs) | `integration` (`GlJournalJob`, `BenefitsFeedJob`, `TimeAttendanceImportJob`, `OrgSyncJob`) | `IntegrationController` (`/api/v1/admin/integrations/*`) |

---

## 6. Migration Complexity Ranking (Lowest → Highest)

Modules are ranked from lowest to highest migration complexity to drive the phased schedule in [CUTOVER_PLAN.md](./CUTOVER_PLAN.md).

| Rank | Module | Total LOC (`.pks`/`.pkb`) | Fan-In / Fan-Out (Pkg) | Complexity | Evidence & Justification |
| --- | --- | --- | --- | --- | --- |
| **1** | `PKG_AUDIT` | **104** (32 / 72) | High fan-in (6 pkgs + 3 triggers) / **0** fan-out | **Lowest** | 3 simple procedures; only touches `AUDIT_LOG`. Main work is replacing `PRAGMA AUTONOMOUS_TRANSACTION` (`PKG_AUDIT.pkb:14`) with `REQUIRES_NEW` and fixing `TRG_LEAVE_REQUEST_AUDIT`'s invalid `'STATUS_CHANGE'` action (`trg_audit.sql:54`). |
| **2** | `PKG_VALIDATION` | **172** (47 / 125) | Medium fan-in (`HRMS_EMPLOYEE`) / **1** (`PKG_COMMON`) | **Lowest** | Pure read-only validation functions against `JOB_GRADES`, `HOLIDAYS`, `EMPLOYEES`. Low risk; consolidates drift with `HRMS_VALIDATION_LIB.pll.sql:8-19,102-135`. |
| **3** | `PKG_COMMON` | **404** (121 / 283) | Highest fan-in (all pkgs & forms) / **0** fan-out | **Lowest** | Stateless utility functions (dates, formatting, regex) + `SYSTEM_PARAMETERS` CRUD. Zero outbound package dependencies; replaces `AUDIT_LOG` error/info inserts (`PKG_COMMON.pkb:10-61`) with SLF4J. Note hard-coded Oct 1 fiscal year (`:170-179`). |
| **4** | `PKG_NOTIFICATION` | **219** (42 / 177) | Medium fan-in (4 pkgs) / **1** (`PKG_COMMON`) | **Low** | Self-contained outbox queue (`NOTIFICATION_QUEUE`) + SMTP dispatcher. Has 1 pre-existing compile bug (`SQLERRM` in SQL at `PKG_NOTIFICATION.pkb:122`), hard-coded SMTP host (`:7-10`), and no rate limiting (`PKG_NOTIFICATION.pks:10`). Clean drop-in replacement with Spring Mail + `@Scheduled`. |
| **5** | `PKG_PERFORMANCE` | **417** (97 / 320) | Low fan-in (0 pkgs; `HRMS_PERFORMANCE` does direct DML) / **2** (`PKG_AUDIT`, `PKG_NOTIFICATION`) | **Low-Medium** | Straightforward state machine (`DRAFT`→`OPEN`→`CLOSED`; `NOT_STARTED`→`MANAGER_REVIEW`→`COMPLETED`→`ACKNOWLEDGED`), rating label bands (`:148-154`), and 8 CLOB columns (`04_performance_tables.sql:40-45,69,77`). Missing unique constraint on `(CYCLE_ID, EMP_ID)` makes `DUP_VAL_ON_INDEX` at `:310` dead code. |
| **6** | `PKG_LEAVE` | **801** (128 / 673) | Low fan-in (`HRMS_LEAVE` only) / **2** (`PKG_AUDIT`, `PKG_NOTIFICATION`) | **Medium** | Ideal **Phase 1 pilot**: no other package calls `PKG_LEAVE`, yet it exercises UI forms, virtual columns (`AVAILABLE`), `FOR UPDATE` locking, and batch jobs (`run_monthly_accrual`, `process_carryover`, `expire_carryover`). Moderate rule density with 5 known bugs: half-day overlap (`:45-62`), observed holidays (`:9-40`), `REQUIRES_APPROVAL='N'` crash (`:170,200-202`), partial commit every 100 rows (`:543`), and carryover double-expiry/over-subtraction (`:608-623`). |
| **7** | `PKG_SECURITY` | **300** (63 / 237) | **Universal fan-in** (all 6 forms + `HRMS_COMMON_LIB`) / **2** (`PKG_AUDIT`, `PKG_EMPLOYEE.set_session_context`) | **Medium-High** | Small LOC, but **high blast radius** and severe security debt: MD5 hashing (`:21`), stubbed password verification (`:59-61`), hard-coded AES-256 key (`:7`), no account lockout (`:28`), timing attack (`:48-50`), grade-based `has_permission` (`:134-174`), and hidden dependency on `PKG_EMPLOYEE.set_session_context` (`:75`). Requires careful auth coexistence during strangler-fig rollout. |
| **8** | `PKG_REPORTING` | **270** (63 / 207) | Low fan-in (`HRMS_REPORTS` missing) / **1** (`PKG_COMMON`) + **10 tables read** | **Medium-High** | Read-only analytical SQL across 10 core/payroll/leave tables (`MEDIAN`, window functions, hard-coded `ELEMENT_ID IN (100..103)` at `:157-160`). Low write risk, but depends on stabilized Employee/Payroll/Leave schemas and requires replacing the unimplemented `refresh_reporting_tables` nightly placeholder (`:196-204`) and missing `HRMS_REPORTS` UI. |
| **9** | `PKG_INTEGRATION` | **263** (50 / 213) | 0 pkg fan-in (external batch consumers) / **1** (`PKG_COMMON`) + **7 tables read** | **High** | External vendor & financial coupling: pipe-delimited Oracle Financials GL journal (`UTL_FILE` at `:27-72`), fixed-width ADP benefits feed (`:99-136`), unimplemented `TODO` CSV parser in `import_time_attendance` (`:170`), placeholder LDAP/AD `sync_org_structure` (`:196-203`), no retry logic, and cleartext FTP credentials in `SYSTEM_PARAMETERS` (`PKG_INTEGRATION.pks:11-12`). |
| **10** | `PKG_EMPLOYEE` | **1,158** (192 / 966) | **Very high fan-in** (core entity read by 8 packages + 6 views + 3 forms) / **4** (incl. **`PKG_PAYROLL` cycle**) | **Highest** | Largest package; owns core lifecycle (`hire`, `transfer`, `promote`, `terminate`, `rehire`), stateful package globals (`g_current_*` at `.pks:14-17`), SQL injection in `search_employees` (`:467-494`), `MAX()+1` race condition in `generate_emp_number` (`:43`), `ROWNUM=1` before `ORDER BY` bug (`:598-603`), `CONNECT BY` timeout in `get_org_chart` (`:820-840`), cross-domain writes to `SALARY_RECORDS`/`EMPLOYEE_PAY_ELEMENTS`/`LEAVE_REQUESTS`, and broken `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:78-110`). |
| **11** | `PKG_PAYROLL` | **1,061** (164 / 897) | High financial criticality + **`PKG_EMPLOYEE` cycle** / **2** (`PKG_AUDIT`, `PKG_COMMON`) | **Highest** | Highest business risk: financial accuracy & tax compliance. Pre-existing compile error (`SQLERRM` in SQL + `ELEMENT_ID=0` FK violation at `:316-317`), partial commits every 50 employees (`:324-326`), hard-coded 2024 federal tax brackets (`:643-677`) omitting `HEAD_OF_HOUSEHOLD`, flat state tax rates (`:703-715`), pretax deductions not subtracted (`:437`), overtime/holiday & mid-year-hire YTD bugs (`.pks:11-12`), placeholder `0` YTD in `get_payslip` (`:784-785`), and `UTL_FILE` pay register (`:842`). |

---

## Related Documents

- [MODERNIZATION_PLAN.md](./MODERNIZATION_PLAN.md) — Target React + Spring Boot architecture, Forms trigger translations, Oracle built-in replacements, and characterization testing strategy.
- [CUTOVER_PLAN.md](./CUTOVER_PLAN.md) — Phased execution order derived directly from the complexity rankings above, with parallel tracks and rollback criteria.
- [RISK_REGISTER.md](./RISK_REGISTER.md) — Detailed risk entries and mitigations for every bug, cycle, and vulnerability surfaced in this map.
