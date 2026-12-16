# HRMS Modernization Plan: Oracle Forms 12c + PL/SQL to React + Spring Boot

> **Document Suite**: **Modernization Plan** (this document) | [Dependency Map](./DEPENDENCY_MAP.md) | [Cutover Plan](./CUTOVER_PLAN.md) | [Risk Register](./RISK_REGISTER.md)

---

## 1. Executive Summary & Repository Inventory Audit

This document defines the target architecture, technical translation patterns, testing strategy, and strangler-fig rollout plan for migrating the legacy **HR Management System (HRMS)** (`README.md:1-17`) from **Oracle Forms 12c + Oracle Database 19c PL/SQL** to a **React (TypeScript) SPA** backed by a **Spring Boot (Java 17+) REST API**.

### 1.1 Discrepancies Between `README.md` and Actual Repository Contents

A full audit of `forms/xml-exports/`, `forms/libraries/`, `forms/menus/`, `plsql/packages/`, `plsql/triggers/`, `schema/`, `data/seed/`, and `README.md` identified significant inventory discrepancies that directly affect migration scoping:

| Artifact Category | Claimed in `README.md` | Actually Present in Repo | Missing / Discrepancy Notes |
| --- | --- | --- | --- |
| **Forms XML Exports** | 18 forms (`README.md:36`), 10 listed in directory tree (`README.md:56-65`) | **6 XML files** (`HRMS_EMPLOYEE.xml`, `HRMS_LEAVE.xml`, `HRMS_LOGIN.xml`, `HRMS_MENU.xml`, `HRMS_PAYROLL.xml`, `HRMS_PERFORMANCE.xml`) | Missing 4 listed in README: `HRMS_DEPARTMENT.xml` (also cited in `PKG_EMPLOYEE.pks:7`), `HRMS_REPORTS.xml` (launched in `HRMS_MENU.xml:119,161` and `HRMS_MENU.mmb.sql:46`), `HRMS_LOV.xml`, `HRMS_TOOLBAR.xml` (referenced in `HRMS_COMMON_LIB.pll.sql:42`). Also missing `HRMS_ADMIN` (launched in `HRMS_MENU.xml:165` and `HRMS_MENU.mmb.sql:47`). |
| **Form Blocks & LOVs** | Header comments in each XML file | Partial exports | `HRMS_EMPLOYEE.xml:11-12` claims 5 blocks / 8 LOVs, actually has 2 blocks (`EMPLOYEE`, `SALARY`) / 4 LOVs. `HRMS_LEAVE.xml:11-12` claims 5 blocks / 3 LOVs, actually has 3 blocks / 1 LOV. `HRMS_PAYROLL.xml:11-12` claims 4 blocks / 3 LOVs, actually has 2 blocks / 0 LOVs. `HRMS_PERFORMANCE.xml:11` claims 4 blocks, actually has 3 blocks. |
| **PL/SQL Packages** | 12 packages (`README.md:36,68-79`), "several exceed 3,000 lines" (`README.md:122`) | **11 packages** (22 `.pks`/`.pkb` files, 5,093 total LOC) | Missing `PKG_DEPARTMENT.pks`/`.pkb`. Largest package is `PKG_EMPLOYEE` at 1,158 LOC (192 `.pks` + 966 `.pkb`); second is `PKG_PAYROLL` at 1,061 LOC (164 `.pks` + 897 `.pkb`). |
| **Standalone PL/SQL** | `plsql/procedures/`, `plsql/functions/`, `plsql/types/` (`README.md:80,82-83`) | **None** | Directories do not exist. |
| **Database Tables** | 42 tables (`README.md:44`), `_HIST` tables (`README.md:116`), nightly `RPT_*` tables (`README.md:117`) | **30 tables** across 4 DDL files (`01_core_tables.sql` [8], `02_payroll_tables.sql` [9], `03_leave_tables.sql` [5], `04_performance_tables.sql` [8]) | No `_HIST`-suffixed tables exist (only `EMPLOYEE_HISTORY` in `01_core_tables.sql:152`). No `RPT_*` tables exist (`PKG_REPORTING.pkb:200-203` is a placeholder). No `USER_CREDENTIALS` table exists (`PKG_SECURITY.pkb:59-61,230-233` is a stub). |
| **Database Views** | 15 views (`README.md:45`) | **6 views** (`schema/views/hrms_views.sql`) | `VW_ACTIVE_EMPLOYEES`, `VW_ORG_HIERARCHY`, `VW_EMPLOYEE_COMPENSATION`, `VW_LEAVE_SUMMARY`, `VW_PAYROLL_LATEST`, `VW_PENDING_APPROVALS`. |
| **Database Triggers** | 200+ triggers (`README.md:46`) | **6 triggers** across 2 files (`plsql/triggers/trg_audit.sql` [3], `plsql/triggers/trg_employees.sql` [3]) | Only `EMPLOYEES`, `SALARY_RECORDS`, `LEAVE_REQUESTS`, and `DEPARTMENTS` have triggers. |
| **Oracle Reports** | 8 reports `.rdf/.rep` (`README.md:36`) | **0 files** | No report definitions exist in the repository; reporting queries live in `PKG_REPORTING.pkb`. |
| **Supporting Dirs** | `schema/indexes/`, `schema/constraints/`, `config/`, `docs/` (`README.md:88-92`) | **None** | Directories do not exist. `forms/libraries/` (2 `.pll.sql` files) and `forms/menus/` (1 `.mmb.sql` file) exist but are omitted from the `README.md:52-93` tree. |

**Migration Implication**: Before Phase 0 sign-off ([CUTOVER_PLAN.md](./CUTOVER_PLAN.md)), the engineering team must confirm with production DBAs whether `HRMS_DEPARTMENT`, `HRMS_REPORTS`, `HRMS_ADMIN`, `PKG_DEPARTMENT`, `USER_CREDENTIALS`, `RPT_*` tables, and the 8 `.rdf` reports exist in the live Oracle 19c / WebLogic 12c environment or were decommissioned. Where missing from source control, new Spring Boot endpoints must be designed from the existing schema (`DEPARTMENTS`, `SYSTEM_PARAMETERS`, `PKG_REPORTING`).

---

## 2. Target Architecture

### 2.1 High-Level Architecture

```mermaid
flowchart LR
    subgraph Client["Browser (React 18 + TypeScript SPA)"]
        UI[Feature Modules<br/>Employee / Payroll / Leave /<br/>Performance / Reports / Admin]
        AuthClient[Auth & Session<br/>JWT + Refresh Token]
        Query[TanStack Query +<br/>React Hook Form + Zod]
    end

    subgraph Edge["Strangler-Fig Edge"]
        GW[API Gateway / Reverse Proxy<br/>Nginx or Spring Cloud Gateway]
    end

    subgraph Legacy["Legacy Stack (Retiring)"]
        Forms[Oracle Forms 12c /<br/>WebLogic 12c]
    end

    subgraph Backend["Spring Boot 3.x Modular Monolith (Java 17+)"]
        Sec[Spring Security<br/>JWT + RBAC]
        API[REST Controllers<br/>OpenAPI 3 / ProblemDetail]
        Services[Domain Modules<br/>Employee, Salary, Payroll,<br/>Leave, Performance, Security,<br/>Notification, Reporting, Integration]
        Jobs[Spring Batch /<br/>@Scheduled + ShedLock]
        JPA[Spring Data JPA /<br/>Hibernate + Flyway]
    end

    subgraph Infra["External & Storage Services"]
        DB[(Oracle Database 19c<br/>HRMS Schema - Retained Initially)]
        Storage[(Object Storage / SFTP<br/>GL & Benefits Feeds)]
        Mail[SMTP / SES / SendGrid<br/>Email Service]
        Secrets[Secrets Manager / Vault<br/>AES-256 KMS Key & Credentials]
    end

    UI --> GW
    GW -->|Migrated routes /api/v1/*| Sec
    GW -->|Unmigrated modules| Forms
    Sec --> API --> Services --> JPA --> DB
    Services --> Jobs --> DB
    Jobs --> Storage
    Jobs --> Mail
    Services --> Secrets
    Forms --> DB
```

### 2.2 Technology Stack Decisions

- **Front End**: React 18 + TypeScript + Vite; React Router for navigation (replacing `HRMS_MENU` MDI windows); TanStack Query for server state/caching (replacing Forms blocks and `POST-QUERY` lookups); React Hook Form + Zod for client-side validation (replacing `HRMS_VALIDATION_LIB.pll` and `WHEN-VALIDATE-ITEM` triggers); component library (MUI or Ant Design) with accessible data grids for master-detail tables.
- **Back End**: Spring Boot 3.x (Java 17+) structured as a **modular monolith** with explicit package boundaries (enforced by ArchUnit or Spring Modulith) matching the domain modules in [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md). A modular monolith avoids distributed transaction complexity during the payroll/employee cutover while remaining extractable into microservices later.
- **Database Strategy**:
  - **Initial Target — Retain Oracle Database 19c**: Keeps the existing 30-table `HRMS` schema (`schema/tables/01_core_tables.sql`–`04_performance_tables.sql`) intact during the strangler-fig transition so Oracle Forms 12c and Spring Boot can coexist safely against a single source of truth without cross-engine replication lag. Schema changes are managed via **Flyway** (`V1__baseline.sql` matching existing DDL, followed by additive migrations).
  - **Optional Phase 5 — PostgreSQL Migration**: Once all Oracle Forms modules and PL/SQL packages are retired ([CUTOVER_PLAN.md](./CUTOVER_PLAN.md) Phase 4 complete), migrating from Oracle 19c to PostgreSQL 16+ eliminates Oracle licensing costs. Key translation items for a future PostgreSQL move include:
    - `NUMBER(p,s)` → `NUMERIC(p,s)` / `BIGINT` / `INTEGER`; `VARCHAR2` → `VARCHAR`; `DATE` (includes time in Oracle) → `TIMESTAMP` or `DATE`; `CLOB` → `TEXT`; `BLOB` → `BYTEA`.
    - `CONNECT BY PRIOR` in `VW_ORG_HIERARCHY` (`hrms_views.sql:47-57`) and `PKG_EMPLOYEE.get_org_chart` (`PKG_EMPLOYEE.pkb:822-840`) → ANSI `WITH RECURSIVE` CTEs (or closure table).
    - `GENERATED ALWAYS AS (...) VIRTUAL` on `LEAVE_BALANCES.AVAILABLE` (`03_leave_tables.sql:47`) → `GENERATED ALWAYS AS (...) STORED` (PostgreSQL 12+).
    - `MEDIAN()` in `PKG_REPORTING.compensation_summary` (`PKG_REPORTING.pkb:50`) → `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY ...)`.
    - `SYSDATE` / `ADD_MONTHS` / `MONTHS_BETWEEN` / `NVL` → `CURRENT_TIMESTAMP` / `INTERVAL` / `AGE()` / `COALESCE`.
    - `PRAGMA AUTONOMOUS_TRANSACTION` in `PKG_AUDIT` (`PKG_AUDIT.pkb:14`), `PKG_COMMON` (`PKG_COMMON.pkb:16,46`), `PKG_EMPLOYEE.log_history` (`PKG_EMPLOYEE.pkb:155`), and `PKG_NOTIFICATION.send_notification` (`PKG_NOTIFICATION.pkb:27`) → Spring `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

---

## 3. Package-by-Package Migration Approach

Each of the 11 existing `PKG_*` packages becomes a Spring Boot domain module under `com.company.hrms.<module>` with strict layered boundaries (`controller`, `service`, `repository`, `dto`, `entity`). Detailed dependency edges and complexity rankings are documented in [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md).

| Legacy PL/SQL Package | Spring Boot Module | Key Responsibilities & Refactoring Notes |
| --- | --- | --- |
| `PKG_COMMON` (`PKG_COMMON.pks/.pkb`) | `common` (`ParameterService`, `DateUtils`, `FormatUtils`) | Replace `log_error`/`log_info` autonomous `AUDIT_LOG` inserts (`PKG_COMMON.pkb:10-61`) with SLF4J/JSON structured logging + centralized log aggregation. Keep `SYSTEM_PARAMETERS` CRUD in `ParameterService` with Spring Cache. Externalize fiscal year start (`PKG_COMMON.pkb:170-179` hard-codes Oct 1 despite `SYSTEM_PARAMETERS` row `FISCAL_YEAR_START=10` in `01_reference_data.sql:189`). |
| `PKG_AUDIT` (`PKG_AUDIT.pks/.pkb`) | `audit` (`AuditService`, `AuditController`) | Replace `PRAGMA AUTONOMOUS_TRANSACTION` (`PKG_AUDIT.pkb:14`) with `@Transactional(propagation = REQUIRES_NEW)` or async Spring ApplicationEvent listener. Fix `TRG_LEAVE_REQUEST_AUDIT` (`trg_audit.sql:54`) which passes `'STATUS_CHANGE'` violating `CHK_AUDIT_ACTION` (`04_performance_tables.sql:104`). |
| `PKG_VALIDATION` (`PKG_VALIDATION.pks/.pkb`) | `common.validation` (Jakarta Bean Validation + custom validators) | Unify duplicated validation rules across `PKG_VALIDATION`, `PKG_COMMON` (`PKG_COMMON.pkb:265-280`), `HRMS_VALIDATION_LIB.pll.sql`, and `HRMS_EMPLOYEE.xml:370-413` into a single server-side validator suite + shared OpenAPI/Zod schema for React. |
| `PKG_NOTIFICATION` (`PKG_NOTIFICATION.pks/.pkb`) | `notification` (`NotificationService`, `NotificationDispatcher`) | Fix pre-existing compile error at `PKG_NOTIFICATION.pkb:122` (`SQLERRM` in SQL). Move hard-coded SMTP constants (`PKG_NOTIFICATION.pkb:7-10`) to `application.yml`/Vault. Replace `UTL_SMTP` loop with Spring Mail / SES + Thymeleaf HTML templates + rate limiting. |
| `PKG_LEAVE` (`PKG_LEAVE.pks/.pkb`) | `leave` (`LeaveRequestService`, `LeaveBalanceService`, `LeaveAccrualJob`) | Fix auto-approve bug (`PKG_LEAVE.pkb:170,200-202`), half-day overlap bug (`PKG_LEAVE.pkb:45-62`), observed-holiday bug (`PKG_LEAVE.pkb:12-40`), carryover double-expiry/over-subtraction bug (`PKG_LEAVE.pkb:610-623`), and `VW_LEAVE_SUMMARY` missing `- lb.PENDING` (`hrms_views.sql:96`). Replace `MOD(v_total_employees, 100)` partial commits (`PKG_LEAVE.pkb:543-545`) with idempotent Spring Batch chunking. |
| `PKG_PERFORMANCE` (`PKG_PERFORMANCE.pks/.pkb`) | `performance` (`ReviewCycleService`, `PerformanceReviewService`, `GoalService`) | Migrate cycle/review/goal CRUD and rating label computation (`PKG_PERFORMANCE.pkb:148-154`). Ensure `generate_reviews_for_cycle` (`PKG_PERFORMANCE.pkb:289-317`) enforces uniqueness via a DB unique constraint on `(CYCLE_ID, EMP_ID)` (currently missing in `04_performance_tables.sql:31-59`, so `DUP_VAL_ON_INDEX` at line 310 never fires). |
| `PKG_SECURITY` (`PKG_SECURITY.pks/.pkb`) | `security` (`AuthController`, `JwtService`, `RbacService`, `PiiCryptoService`) | **Critical security remediation**: Replace stub `authenticate` (`PKG_SECURITY.pkb:30-80`, which never checks passwords) and MD5 `hash_password` (`PKG_SECURITY.pkb:14-24`) with BCrypt/Argon2id + `USER_CREDENTIALS` table (or OIDC/SSO). Remove hard-coded AES key (`PKG_SECURITY.pkb:7`) into KMS/Vault with per-record random IV. Replace grade-based `has_permission` (`PKG_SECURITY.pkb:134-174`) with proper RBAC tables while preserving backward-compatible role mapping. |
| `PKG_EMPLOYEE` (`PKG_EMPLOYEE.pks/.pkb`) | `employee` (`EmployeeService`, `OrgChartService`, `DepartmentService`) | **Break cycle with `PKG_PAYROLL`** by extracting `SalaryRecordService` + `EmployeeStatusQueryService` ([DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md#3-breaking-the-pkg_employee--pkg_payroll-circular-dependency)). Fix SQL injection in `search_employees` (`PKG_EMPLOYEE.pkb:445-498`) using JPA Specifications/bind parameters. Fix `generate_emp_number` race condition (`PKG_EMPLOYEE.pkb:39-55`) by using `SEQ_EMP_NUMBER` (`hrms_sequences.sql:21`). Fix `ROWNUM = 1` + `ORDER BY` bug in `promote_employee` (`PKG_EMPLOYEE.pkb:598-603`). Replace recursive `CONNECT BY` in `get_org_chart` (`PKG_EMPLOYEE.pkb:822-840`) with indexed CTE + depth/node pagination or closure table. Absorb `DEPARTMENTS` CRUD (since `PKG_DEPARTMENT` is missing). |
| `PKG_PAYROLL` (`PKG_PAYROLL.pks/.pkb`) | `payroll` (`PayrollRunService`, `PayCalculationService`, `TaxEngineService`, `SalaryRecordService`) | Fix compile error (`PKG_PAYROLL.pkb:317` `SQLERRM` in SQL & `ELEMENT_ID=0` FK violation). Replace hard-coded 2024 federal brackets (`PKG_PAYROLL.pkb:643-677`) and flat state rates (`PKG_PAYROLL.pkb:703-715`) with data-driven `TAX_BRACKETS` lookup (including `HEAD_OF_HOUSEHOLD`, currently returning 0 tax). Subtract `PRETAX_FLAG='Y'` deductions before tax (`PKG_PAYROLL.pkb:437`). Replace `MOD(v_emp_count, 50)` partial commits (`PKG_PAYROLL.pkb:324-326`) with Spring Batch restartable jobs. Implement real YTD in `get_payslip` (`PKG_PAYROLL.pkb:784-785`). |
| `PKG_REPORTING` (`PKG_REPORTING.pks/.pkb`) | `reporting` (`ReportingService`, `ReportingController`) | Replace `t_report_cursor` procedures with read-only JPA/jOOQ/JdbcTemplate queries returning typed DTOs + CSV/XLSX/PDF export endpoints. Replace nightly `refresh_reporting_tables` placeholder (`PKG_REPORTING.pkb:196-204`) with indexed live queries or on-demand/event-driven materialized views. |
| `PKG_INTEGRATION` (`PKG_INTEGRATION.pks/.pkb`) | `integration` (`GlJournalExporter`, `BenefitsFeedExporter`, `TimeAttendanceImporter`, `OrgSyncService`) | Replace `UTL_FILE` flat files (`PKG_INTEGRATION.pkb:27,99,162`) with Spring Batch file writers/readers pushing to S3/SFTP with retry & dead-letter handling. Implement missing CSV parser in `import_time_attendance` (`PKG_INTEGRATION.pkb:170`). Move FTP/SFTP credentials out of `SYSTEM_PARAMETERS` into Secrets Manager/Vault. |

---

## 4. Oracle Forms Triggers & PLL Libraries → React + Spring Boot Mapping

### 4.1 Trigger-by-Trigger Translation Matrix

| Oracle Forms Trigger | Legacy Behavior & Examples | React (TypeScript) Equivalent | Spring Boot REST API Equivalent |
| --- | --- | --- | --- |
| `WHEN-NEW-FORM-INSTANCE` | Validates session, checks module permissions, sets `DEFAULT_WHERE`, populates LOV record groups, runs initial `EXECUTE_QUERY` (`HRMS_EMPLOYEE.xml:28-64`, `HRMS_LEAVE.xml:21-50`, `HRMS_PAYROLL.xml:22-48`, `HRMS_PERFORMANCE.xml:20-38`, `HRMS_MENU.xml:18-41`). | Route guard (`<ProtectedRoute requiredPermission="..."/>`) + `useQuery` hooks on mount fetching initial paginated list and lookup dropdowns. | JWT filter validates token; `@PreAuthorize("hasAuthority('PAYROLL:VIEW')")` enforces RBAC; `GET /api/v1/employees?status=ACTIVE` + `GET /api/v1/lookups/*`. |
| `WHEN-VALIDATE-ITEM` | Field-level format/business validation + auto-lookup of display labels (`HRMS_EMPLOYEE.xml:370-413` validates email via `PKG_VALIDATION`, hire date `<= SYSDATE + 90`, `DEPT_ID`, `JOB_ID`). | Zod schema + React Hook Form `mode: "onBlur"` for instant format checks; async debounced lookup or preloaded `<Autocomplete>` for `deptId`/`jobId`. | Jakarta Bean Validation (`@Email`, `@NotNull`, custom `@HireDateWindow`) on request DTOs + domain validation in Service layer (reconciling the 90-day form rule vs. 180-day `TRG_EMP_BEFORE_INSERT` rule at `trg_employees.sql:35`). |
| `PRE-INSERT` | Assigns sequence PK (`SEQ_EMPLOYEE.NEXTVAL`), calls `PKG_EMPLOYEE.generate_emp_number`, sets defaults (`ACTIVE_FLAG='Y'`, `EMPLOYMENT_STATUS='ACTIVE'`), stamps `CREATED_BY`/`CREATED_DATE` (`HRMS_EMPLOYEE.xml:323-334`). | Client omits server-managed fields from `CreateEmployeeRequest` payload. | `@GeneratedValue(strategy = SEQUENCE)` for PK; `EmployeeNumberGenerator` using `SEQ_EMP_NUMBER`; Spring Data JPA Auditing (`@CreatedBy`, `@CreatedDate`) + entity defaults. |
| `PRE-UPDATE` | Stamps `MODIFIED_BY := :GLOBAL.current_user` and `MODIFIED_DATE := SYSDATE` (`HRMS_EMPLOYEE.xml:336-343`). | Client sends `PATCH`/`PUT` with only editable fields (and `If-Match` ETag / version for optimistic locking). | Spring Data JPA Auditing (`@LastModifiedBy`, `@LastModifiedDate`) reading principal from `SecurityContextHolder`. |
| `POST-QUERY` | Runs N+1 `SELECT` queries per fetched row to populate non-database display items (`DEPT_NAME_DISP`, `JOB_TITLE_DISP`, `MANAGER_NAME_DISP` in `HRMS_EMPLOYEE.xml:345-368`; `LEAVE_TYPE_NAME_DISP` in `HRMS_LEAVE.xml:94-106`; `EMP_NAME_DISP` in `HRMS_PERFORMANCE.xml:79-88`). | Renders hydrated fields directly from JSON response (`employee.departmentName`, `employee.managerName`) — zero extra round-trips. | Single `JOIN FETCH` / DTO projection query in Spring Data JPA repository (eliminates N+1 queries). |
| `WHEN-BUTTON-PRESSED` | Invokes PL/SQL package procedures (`BTN_LOGIN` → `PKG_SECURITY.authenticate` in `HRMS_LOGIN.xml:62-104`; `BTN_SUBMIT`/`BTN_CANCEL_REQUEST` → `PKG_LEAVE` in `HRMS_LEAVE.xml:75-91,133-170`; `BTN_CREATE_RUN`/`BTN_CALCULATE`/`BTN_APPROVE` → `PKG_PAYROLL` in `HRMS_PAYROLL.xml:93-148`; module launch buttons in `HRMS_MENU.xml:60-136`). | `onClick` handler invoking TanStack Query `useMutation`, displaying confirmation modal (replacing `SHOW_ALERT`), loading spinner (replacing `SYNCHRONIZE`), and calling `queryClient.invalidateQueries()` (replacing `EXECUTE_QUERY`). | Dedicated REST action endpoints (`POST /api/v1/auth/login`, `POST /api/v1/leave-requests`, `POST /api/v1/payroll-runs/{id}/calculate`, `POST /api/v1/payroll-runs/{id}/approve`). Long-running payroll calculation returns `202 Accepted` + job status polling/SSE. |
| `ON-ERROR` | Intercepts Forms error codes (`40202`, `40401`, `40501` record lock) (`HRMS_EMPLOYEE.xml:66-88`). | Axios/fetch interceptor mapping RFC 7807 `ProblemDetail` to inline field errors or toast notifications (`409 Conflict` → "Record modified by another user"). | `@RestControllerAdvice` translating `OptimisticLockException`, `EntityNotFoundException`, and domain exceptions to HTTP `4xx`/`5xx` `ProblemDetail`. |
| `KEY-EXIT` / `KEY-NEXT-ITEM` | Dirty-form exit confirmation (`HRMS_EMPLOYEE.xml:90-105`, fixing its double `SHOW_ALERT` bug at lines 94-96) and Enter-to-submit (`HRMS_LOGIN.xml:108-118`). | React Router `useBlocker` when `formState.isDirty` + standard HTML `<form onSubmit>` for Enter key. | N/A (client-side UX concern). |
| **LOVs & Record Groups** | `LOV_DEPARTMENTS`, `LOV_JOB_TITLES`, `LOV_MANAGERS`, `LOV_LOCATIONS` (`HRMS_EMPLOYEE.xml:462-504`), `LOV_LEAVE_TYPES` (`HRMS_LEAVE.xml:193-200`). | Reusable `<EntitySelect>` / `<AsyncCombobox>` components backed by cached TanStack Query hooks (`staleTime: 5 min`). | Lightweight lookup endpoints (`GET /api/v1/departments?active=true`, `GET /api/v1/job-titles`, `GET /api/v1/locations`, `GET /api/v1/leave-types`, `GET /api/v1/employees/managers`). |

### 4.2 PLL Libraries & Menu Module Mapping

- **`HRMS_COMMON_LIB.pll.sql`**:
  - `handle_error` (`lines 16-38`) → Global React ErrorBoundary + API error toast handler + backend `@RestControllerAdvice` logging.
  - `toolbar_*` (`lines 44-96`) → Standard React CRUD toolbar/pagination/filter bar components (replaces `ENTER_QUERY`/`EXECUTE_QUERY`/`FIRST_RECORD`/`NEXT_RECORD`).
  - `format_date` / `format_datetime` (`lines 101-109`) → Frontend `date-fns` / `Intl.DateTimeFormat` utilities; API exchanges ISO-8601 (`YYYY-MM-DD` / UTC timestamps).
  - `get_current_user` / `get_session_id` / `check_session` (`lines 114-138`) → React `AuthContext` + Axios 401 refresh/redirect interceptor.
  - `refresh_lov` (`lines 143-151`) → `queryClient.invalidateQueries(['lookups', ...])`.
- **`HRMS_VALIDATION_LIB.pll.sql`**:
  - Eliminate client/server validation drift (`lines 8-19`: client `validate_email` had a documented comment about subdomain drift vs. `PKG_VALIDATION`; `validate_salary_range` at `lines 102-135` duplicates `PKG_VALIDATION.validate_salary_for_grade`). Consolidate into Zod schemas (client) + Jakarta/domain validators (server).
- **`HRMS_MENU.mmb.sql` & `HRMS_MENU.xml`**:
  - Role-based menu tree (`HRMS_MENU.mmb.sql:9-60`) → React AppShell sidebar/topbar rendered dynamically from JWT permission claims (`permissions[]`), replacing `SET_MENU_ITEM_PROPERTY(..., ENABLED, PROPERTY_FALSE)` (`HRMS_MENU.xml:26-36`).

---

## 5. Oracle Built-in & Pattern Replacement Strategies

### 5.1 `REF CURSOR` / `SYS_REFCURSOR` Outputs → Typed DTOs & Pagination

Every cursor-returning procedure/function in the codebase (`PKG_EMPLOYEE.search_employees`, `PKG_EMPLOYEE.get_org_chart`, `PKG_PAYROLL.get_payslip`, `PKG_LEAVE.get_pending_requests`, `PKG_LEAVE.get_team_calendar`, `PKG_PERFORMANCE.get_team_reviews`, `PKG_PERFORMANCE.get_rating_distribution`, `PKG_AUDIT.get_change_history`, and all 7 report procedures in `PKG_REPORTING.pks:15-56`) currently opens an unpaginated Oracle `REF CURSOR`.

- **Replacement**: Spring Data JPA `Page<Dto>` / `Slice<Dto>` with `Pageable` (`?page=0&size=25&sort=lastName,asc`) returning a standard JSON envelope `{ "content": [...], "page": { "size": 25, "number": 0, "totalElements": 142, "totalPages": 6 } }`.
- **Large Report Exports**: Streamed `StreamingResponseBody` (CSV/XLSX) using Spring `JdbcTemplate.query` with `fetchSize = 500` so large reports never exhaust JVM heap.

### 5.2 `DBMS_SCHEDULER` Batch Jobs → Spring `@Scheduled` / Spring Batch / Quartz

| Legacy Batch Procedure | Schedule / Trigger | Target Spring Replacement | Key Fix During Migration |
| --- | --- | --- | --- |
| `PKG_NOTIFICATION.process_queue` (`PKG_NOTIFICATION.pkb:70`) | Every 5 min (`line 68`) | `@Scheduled(fixedDelayString = "PT5M")` + ShedLock (or RabbitMQ/SQS consumer) | Add rate limiting & exponential backoff; replace `UTL_SMTP`. |
| `PKG_NOTIFICATION.retry_failed` (`PKG_NOTIFICATION.pkb:148`) | Periodic | `@Scheduled` + ShedLock / DLQ redrive | Respect `maxRetries` with backoff window. |
| `PKG_LEAVE.run_monthly_accrual` (`PKG_LEAVE.pkb:459`) | 1st of month (`line 457`) | **Spring Batch** chunked job (`chunkSize = 100`) | Idempotent per `(emp_id, leave_type_id, accrual_month)` key; removes broken `MOD(..., 100)` partial commit (`line 543`). |
| `PKG_LEAVE.process_carryover` & `expire_carryover` (`PKG_LEAVE.pkb:558,610`) | Year-end / Daily | **Spring Batch** job | Idempotent expiry ledger preventing double-subtraction and respecting Q1 used days. |
| `PKG_PAYROLL.calculate_payroll` (`PKG_PAYROLL.pkb:271`) | On-demand via UI or scheduler | **Spring Batch** async job triggered by `POST /api/v1/payroll-runs/{id}/calculate` | Replaces `MOD(v_emp_count, 50)` partial commits (`line 324`) with restartable Spring Batch step execution + per-employee error isolation table. |
| `PKG_REPORTING.refresh_reporting_tables` (`PKG_REPORTING.pkb:196`) | Nightly | Indexed live queries or scheduled materialized view refresh (`@Scheduled` + ShedLock) | Eliminates business-hours staleness (`PKG_REPORTING.pks:9`). |
| `PKG_INTEGRATION.generate_gl_journal`, `export_benefits_feed`, `import_time_attendance`, `sync_org_structure` (`PKG_INTEGRATION.pkb`) | Nightly / Weekly (`PKG_INTEGRATION.pks:7`) | **Spring Batch** + Quartz (for cron management & audit) | Adds retry, checksums, and SFTP/API delivery. |
| `PKG_AUDIT.purge_old_records` (`PKG_AUDIT.pkb:33`) | Monthly/Annual | `@Scheduled` + ShedLock archive-then-purge job | Partitioned or batched deletes to avoid undo tablespace exhaustion. |

### 5.3 `UTL_FILE` and `UTL_SMTP` / `UTL_MAIL` Replacement

- **`UTL_FILE` (`PKG_PAYROLL.generate_pay_register` at `PKG_PAYROLL.pkb:842`, `PKG_INTEGRATION.pkb:27,99,162`)**:
  - Legacy code writes directly to Oracle DB server OS directories (`PAYROLL_OUTPUT`, `GL_FEED_OUT`, `BENEFITS_FEED_OUT`, `TIME_ATTENDANCE_IN`).
  - **Target**: Abstract behind a `FileStoragePort` interface backed by **S3 / Azure Blob Storage** (for archival, pre-signed UI downloads of pay registers) and **Spring Integration SFTP** (for Oracle Financials GL and ADP benefits exchange) with retry (`Spring Retry`) and SHA-256 manifest logging.
- **`UTL_SMTP` / `UTL_MAIL` (`PKG_NOTIFICATION.pkb:90-107`)**:
  - Legacy code opens raw port-25 SMTP connections to hard-coded `smtp.internal.company.com` (`PKG_NOTIFICATION.pkb:7-8`) with inline string concatenation for email bodies.
  - **Target**: `JavaMailSender` (TLS/STARTTLS) or cloud email API (AWS SES / SendGrid) with externalized credentials, Thymeleaf HTML+plain-text templates, and transactional outbox pattern on `NOTIFICATION_QUEUE`.

### 5.4 Session Globals → Stateless JWT & Spring Security Context

Legacy state relies on two tightly coupled mechanisms:
1. **Oracle Forms Globals**: `:GLOBAL.session_id`, `:GLOBAL.current_user`, `:GLOBAL.current_emp_id` set in `HRMS_LOGIN.xml:82-90` and read across all forms and `HRMS_COMMON_LIB.pll.sql:26,116,121`. (Note: 4 forms also mistakenly read `TO_NUMBER(GET_APPLICATION_PROPERTY(USERNAME))` for session ID — e.g., `HRMS_EMPLOYEE.xml:34`.)
2. **PL/SQL Package Globals**: `PKG_EMPLOYEE.g_current_user`, `g_current_emp_id`, `g_current_dept_id`, `g_debug_mode` (`PKG_EMPLOYEE.pks:14-17`), populated by `PKG_SECURITY.authenticate` calling `PKG_EMPLOYEE.set_session_context` (`PKG_SECURITY.pkb:75`). Because Oracle Forms holds a dedicated stateful DB session per user, package variables persist across calls — which **breaks completely under JDBC connection pooling** (HikariCP) where connections are shared across requests!

**Target Replacement**:
- **Stateless JWT (short-lived 15-min access token + HttpOnly Secure SameSite=Strict refresh token cookie)** issued by `POST /api/v1/auth/login` (or corporate OIDC/IdP).
- JWT claims carry `sub` (username), `empId`, `deptId`, `gradeId`, `roles[]`, `permissions[]`, `jti` (session ID tracked in `USER_SESSIONS` / Redis for immediate revocation on logout or termination).
- Spring Security populates `SecurityContextHolder` per HTTP request via `JwtAuthenticationFilter`; `AuditorAware<String>` reads the username for JPA audit columns.
- During the strangler-fig transition, if Spring Boot must invoke any remaining PL/SQL procedure that reads `PKG_EMPLOYEE.g_current_*`, wrap the call in a connection-scoped helper that sets and resets context inside the same transaction (or pass `p_user` explicitly, as most procedures already accept `p_user IN VARCHAR2 DEFAULT USER`).

### 5.5 Custom Error Code Mapping (`-20000` Range → HTTP + RFC 7807 `ProblemDetail`)

All custom `RAISE_APPLICATION_ERROR` codes discovered across the codebase map cleanly to HTTP status codes and Spring Boot 3 `ProblemDetail` (`application/problem+json`):

| Oracle Error Range | Source File(s) | Example Codes & Meaning | HTTP Status | Spring Exception / `ProblemDetail.type` |
| --- | --- | --- | --- | --- |
| `-20001` | `PKG_EMPLOYEE.pks:25`, `PKG_LEAVE.pkb:92` | `e_employee_not_found` | `404 Not Found` | `ResourceNotFoundException` (`.../employee-not-found`) |
| `-20002` | `PKG_EMPLOYEE.pks:26` | `e_duplicate_emp_number` | `409 Conflict` | `ConflictException` (`.../duplicate-employee-number`) |
| `-20003`..`-20012` | `PKG_EMPLOYEE.pks:27-29`, `.pkb:204,217,526` | Invalid dept/manager/job, circular reporting, non-active transfer, already terminated | `400 Bad Request` / `422 Unprocessable Entity` | `BusinessRuleViolationException` |
| `-20101`..`-20104` | `PKG_PAYROLL.pks:20-23` | Invalid salary (`-20101`), period closed (`-20102`), run already paid/wrong status (`-20103`), calculation error (`-20104`) | `422` (`-20101,-20104`) / `409` (`-20102,-20103`) | `PayrollDomainException` |
| `-20201`..`-20212` | `PKG_LEAVE.pks:18-21`, `.pkb:117-137` | Insufficient balance (`-20201`), overlapping leave (`-20202`), invalid leave type/tenure (`-20203`), invalid status transition (`-20204`), date range/backdate (`-20210..-20212`) | `422` (`-20201,-20203,-20210..-20212`) / `409` (`-20202,-20204`) | `LeaveDomainException` |
| `-20301`..`-20303` | `PKG_SECURITY.pks:19-21` | Invalid credentials (`-20301`), account locked (`-20302`), session expired (`-20303`) | `401 Unauthorized` (`423 Locked` for `-20302`) | `AuthenticationException` |
| `-20304` | `PKG_SECURITY.pks:22` | Insufficient privileges | `403 Forbidden` | `AccessDeniedException` |
| `-20310`..`-20312` | `PKG_SECURITY.pkb:219-227` | Password complexity failures | `400 Bad Request` | `ValidationException` |
| `-20401`..`-20403` | `PKG_PERFORMANCE.pkb:46,110,143` | Invalid cycle/review status (`-20401,-20402`), rating out of 1.0–5.0 (`-20403`) | `409` / `422` | `PerformanceDomainException` |
| `-20501`..`-20504` | `plsql/triggers/trg_employees.sql:36,51,72,127` | Hire date >180d (`-20501`), duplicate email (`-20502`), direct reactivation (`-20503`), direct delete blocked (`-20504`) | `422` / `409` / `405` | `BusinessRuleViolationException` |
| `-20900` | `PKG_COMMON.pkb:124` | Parameter not found or not editable | `404` / `403` | `ParameterNotEditableException` |

### 5.6 JPA / Hibernate Handling of Oracle Schema Patterns

- **Sequences (`schema/sequences/hrms_sequences.sql`)**: All 28 sequences use `INCREMENT BY 1 NOCACHE` (except `SEQ_AUDIT` with `CACHE 100`). Map with `@SequenceGenerator(name = "...", sequenceName = "HRMS.SEQ_EMPLOYEE", allocationSize = 1)` so Hibernate's pooled optimizer matches `INCREMENT BY 1` and never collides with legacy Oracle Forms inserts.
- **`%ROWTYPE` and `%TYPE` Declarations**: Replaced by strongly typed JPA `@Entity` classes and Java `record` DTOs. Numeric columns use `BigDecimal` (for `NUMBER(12,2)` / `NUMBER(15,2)` financial fields and `NUMBER(5,1)`/`NUMBER(6,2)` leave days) — never `double`/`float`.
- **Soft Deletes (`ACTIVE_FLAG CHAR(1) DEFAULT 'Y'`)**: Map via a shared `@Converter` (`YesNoConverter` converting `'Y'`/`'N'` ↔ `boolean`) and Hibernate `@SQLRestriction("ACTIVE_FLAG = 'Y'")` on standard repositories, with explicit native/JPQL queries where terminated/inactive records must be visible (e.g., `rehire_employee`, `turnover_report`). Retain `TRG_EMP_INSTEAD_OF_DELETE` (`trg_employees.sql:120-129`) as a safety net until Forms retires.
- **Audit Columns (`CREATED_BY`, `CREATED_DATE`, `MODIFIED_BY`, `MODIFIED_DATE`)**: Abstract `@MappedSuperclass AuditableEntity` with `@EntityListeners(AuditingEntityListener.class)` (`@CreatedBy`, `@CreatedDate`, `@LastModifiedBy`, `@LastModifiedDate`). Disable duplicate trigger overwrites carefully — `TRG_EMP_BEFORE_UPDATE` (`trg_employees.sql:66`) uses `NVL(:NEW.MODIFIED_BY, USER)`, so JPA-populated values are preserved.
- **Virtual Columns**: `LEAVE_BALANCES.AVAILABLE` (`03_leave_tables.sql:47`) is `GENERATED ALWAYS AS (...) VIRTUAL`; map in JPA with `@Column(name = "AVAILABLE", insertable = false, updatable = false)`.
- **CLOB & BLOB Columns**: `EMPLOYEES.NOTES` (CLOB), `EMPLOYEES.PHOTO_BLOB` (BLOB), `PERFORMANCE_REVIEWS.*` (6 CLOBs), `PERFORMANCE_GOALS.*` (2 CLOBs), `AUDIT_LOG.OLD_VALUES/NEW_VALUES` (CLOBs), `NOTIFICATION_QUEUE.BODY` (CLOB). Map with `@Lob` and `@Basic(fetch = FetchType.LAZY)` (with Hibernate bytecode enhancement) or separate projection DTOs so list queries never stream multi-kilobyte LOBs. Move `PHOTO_BLOB` to object storage long-term.

---

## 6. Testing Strategy (Characterization-First)

Because **zero automated tests exist** (`README.md:120`), refactoring business logic directly into Java without a behavioral baseline risks silent regressions in payroll taxes, leave accruals, and lifecycle transitions ([RISK_REGISTER.md](./RISK_REGISTER.md#risk-register) `R-09`).

1. **Step 1 — Legacy Characterization Suite (Phase 0)**:
   - Spin up ephemeral Oracle Database Free containers (`gvenzl/oracle-free:23-slim-faststart`, matching the repo blueprint) via **Testcontainers** in CI.
   - Fix the 3 pre-existing compilation errors (`PKG_NOTIFICATION.pkb:122`, `PKG_PAYROLL.pkb:317`, `trg_employees.sql:78-110`) and seed script column drift (`data/seed/01_reference_data.sql`) in a dedicated test harness overlay so legacy PL/SQL can execute deterministically.
   - Capture **golden-master outputs** for every package procedure: federal/state/FICA/Medicare tax calculations across filing statuses and YTD boundaries, leave business-day and accrual calculations, employee hire/transfer/promote/terminate/rehire state transitions, and GL/ADP export files.
   - Explicitly tag **known legacy bugs** (e.g., hard-coded 2024 brackets, `HEAD_OF_HOUSEHOLD` returning 0 tax, half-day overlap, `REQUIRES_APPROVAL='N'` crash) in two buckets: *preserve temporarily for parity* vs. *fix with business sign-off*.
2. **Step 2 — Contract & Parity Testing (Phases 1–4)**:
   - Run the exact same golden-master test vectors against both the legacy PL/SQL procedure and the new Spring Boot service; assert penny-exact equality on `PAYROLL_DETAILS` and `LEAVE_BALANCES` (except approved bug fixes).
   - Add OpenAPI contract tests (SpringDoc + Pact/OpenAPI Validator) between React TypeScript clients (generated via `openapi-typescript`) and Spring Boot controllers.
3. **Step 3 — Integration, Security & E2E Tests**:
   - `@SpringBootTest` + Testcontainers Oracle tests for JPA mappings, sequence coexistence, soft-delete filters, and `@Transactional(REQUIRES_NEW)` audit isolation.
   - Security tests verifying JWT expiration, RBAC enforcement per role/grade, SQL injection resistance on employee search, and PII encryption/masking.
   - Playwright E2E tests covering critical HR workflows (login, leave request/approval, employee hire/promote/terminate, payroll run/approve).

---

## 7. Strangler-Fig Rollout Pattern

To avoid a high-risk big-bang cutover across 200 concurrent users in 3 regional offices (`README.md:16`), migration follows the **Strangler-Fig** pattern (detailed phase-by-phase in [CUTOVER_PLAN.md](./CUTOVER_PLAN.md)):

1. **Shared Database Backbone**: Oracle 19c (`HRMS` schema) remains the single source of truth throughout Phases 0–4. Both Oracle Forms 12c and Spring Boot read/write the same tables using compatible sequence increments (`allocationSize = 1`), soft-delete conventions, and audit columns.
2. **Routing & Navigation Coexistence**:
   - Deploy the React SPA behind an API Gateway/reverse proxy alongside WebLogic 12c.
   - Users log in to the modern React portal (backed by `PKG_SECURITY` replacement / SSO). Modules not yet migrated remain accessible via Oracle Forms links (or deep-link launches) until their phase cutover completes.
3. **Module-by-Module Cutover (Least → Most Complex)**:
   - **Phase 0**: Foundation (Auth/JWT, Audit, Common/Validation, CI/CD, Characterization Harness).
   - **Phase 1 (Parallel)**: Leaf modules — Leave Management (pilot), Performance Reviews, Notifications.
   - **Phase 2**: Security hardening + Employee Read Model & Department CRUD.
   - **Phase 3 (Coordinated)**: Break `PKG_EMPLOYEE` ↔ `PKG_PAYROLL` cycle via `SalaryRecordService`, shadow-run payroll calculations for 2 full pay cycles, then cut over Employee + Payroll together.
   - **Phase 4**: Integration batch jobs (`PKG_INTEGRATION`) + Reporting (`PKG_REPORTING`), then decommission Oracle Forms 12c / WebLogic 12c.
4. **Shadow / Parallel-Run Verification**: For high-risk batch processes (`calculate_payroll`, `run_monthly_accrual`, `generate_gl_journal`), run the Spring Boot implementation in shadow mode against a read-only clone or shadow tables and diff outputs automatically against legacy PL/SQL before switching traffic.
5. **Fast Rollback**: Because the shared Oracle schema stays backward-compatible during each phase (additive-only Flyway migrations; no destructive column drops until legacy Forms are retired), rolling back a UI module requires only flipping the reverse-proxy / feature-flag route back to Oracle Forms.

---

## Related Documents

- [DEPENDENCY_MAP.md](./DEPENDENCY_MAP.md) — Full Form → Package → Table dependency graph, circular dependency analysis, Mermaid diagram, and evidence-based complexity rankings.
- [CUTOVER_PLAN.md](./CUTOVER_PLAN.md) — Phased execution schedule (Phases 0–4), parallel tracks, entry/exit criteria, rollback plans, and Forms retirement schedule.
- [RISK_REGISTER.md](./RISK_REGISTER.md) — Comprehensive risk register covering payroll accuracy, partial commits, security vulnerabilities, integration gaps, leave edge cases, and data migration hazards.
