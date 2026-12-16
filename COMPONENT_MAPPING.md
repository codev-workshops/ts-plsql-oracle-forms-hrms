# HRMS Component Mapping (Oracle Forms / PL/SQL → Spring Boot + React)

> **Related Documents:** [Modernization Blueprint](./MODERNIZATION_BLUEPRINT.md) | [Phased Cutover Plan](./CUTOVER_PLAN.md) | [Risk Register](./RISK_REGISTER.md)

This document maps all **6 exported Oracle Forms** (`forms/xml-exports/*.xml`), their attached PLL libraries (`HRMS_COMMON_LIB`, `HRMS_VALIDATION_LIB`), menu module (`HRMS_MENU.mmb.sql`), and PL/SQL packages (`plsql/packages/*.pks/.pkb`) + triggers (`plsql/triggers/*.sql`) to target **Spring Boot + React** components, plus the **Reporting & Integration** surface (where `HRMS_REPORTS.xml` and `HRMS_DEPARTMENT.xml` are missing from the repo).

---

## 1. Summary Mapping Table

| Source Form / Surface | Attached PLLs | PL/SQL Packages & Triggers Called | Target Spring Controller(s) | Target Spring Service(s) | Target JPA Entities / Repositories | Target React Pages / Components |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`HRMS_LOGIN`** (`forms/xml-exports/HRMS_LOGIN.xml`) | None | `PKG_SECURITY.authenticate` (`:75`), direct `EMPLOYEES` lookup (`:86-90`) | `AuthController` (`/api/v1/auth/*`) | `AuthService`, `JwtTokenService`, `CryptoService` | `UserCredential`, `UserSession`, `EmployeeRepository` | `LoginPage`, `AuthProvider`, `ProtectedRoute` |
| **`HRMS_MENU`** (`HRMS_MENU.xml`, `HRMS_MENU.mmb.sql`) | `HRMS_COMMON_LIB` (`:16`) | `PKG_SECURITY.has_permission` (`:26,30,34,75,115`), `PKG_SECURITY.logout` (`:131,149`) | `NavigationController`, `UserPreferenceController` | `AuthorizationService`, `SessionService` | `Role`, `Permission`, `UserSession` | `AppShell`, `SidebarNav`, `TopMenuBar`, `ChangePasswordModal`, `AboutDialog` |
| **`HRMS_EMPLOYEE`** (`HRMS_EMPLOYEE.xml`) | `HRMS_COMMON_LIB` (`:22`), `HRMS_VALIDATION_LIB` (`:23`) | `PKG_SECURITY`, `PKG_EMPLOYEE`, `PKG_VALIDATION`, `PKG_PAYROLL` (via `PKG_EMPLOYEE`), `PKG_AUDIT`, `PKG_NOTIFICATION`, `TRG_EMP_*` | `EmployeeController`, `DepartmentController` *(fills missing `HRMS_DEPARTMENT`)*, `ReferenceDataController` | `EmployeeService`, `EmployeeHistoryService`, `OrgHierarchyService`, `SalaryRecordService` | `Employee`, `EmployeeHistory`, `EmployeeDependent`, `EmergencyContact`, `Department`, `JobTitle`, `JobGrade`, `Location` | `EmployeeListPage`, `EmployeeDetailTabs` (Personal, Job & Comp, Dependents, History), `OrgChartView`, `DepartmentAdminPage` |
| **`HRMS_LEAVE`** (`HRMS_LEAVE.xml`) | `HRMS_COMMON_LIB` (`:19`) | `PKG_SECURITY`, `PKG_LEAVE`, `PKG_AUDIT`, `PKG_NOTIFICATION`, `TRG_LEAVE_REQUEST_AUDIT` | `LeaveRequestController`, `LeaveBalanceController`, `HolidayController` | `LeaveRequestService`, `LeaveBalanceService`, `LeaveAccrualBatchService`, `BusinessDayService` | `LeaveRequest`, `LeaveBalance`, `LeaveType`, `LeaveAccrualLog`, `Holiday` | `LeaveDashboardPage` (My Requests, Submit Request, Pending Approvals, Team Calendar), `CancelRequestDialog` |
| **`HRMS_PAYROLL`** (`HRMS_PAYROLL.xml`) | `HRMS_COMMON_LIB` (`:19`) | `PKG_SECURITY`, `PKG_PAYROLL`, `PKG_AUDIT`, `TRG_SALARY_AUDIT` | `PayPeriodController`, `PayrollRunController`, `PayslipController`, `SalaryController` | `PayrollRunService`, `PayrollCalculationEngine`, `TaxCalculationService`, `SalaryRecordService`, `PayRegisterExportService` | `PayPeriod`, `PayrollRun`, `PayrollDetail`, `SalaryRecord`, `PayElement`, `EmployeePayElement`, `TaxBracket`, `EmployeeTaxInfo`, `EmployeeBankAccount` | `PayrollWorkspacePage` (Pay Periods, Payroll Runs, Pay Details), `PayslipDrawer`, `RunApprovalModal` |
| **`HRMS_PERFORMANCE`** (`HRMS_PERFORMANCE.xml`) | `HRMS_COMMON_LIB` (`:18`) | `PKG_SECURITY`, `PKG_PERFORMANCE`, `PKG_AUDIT`, `PKG_NOTIFICATION` | `ReviewCycleController`, `PerformanceReviewController`, `PerformanceGoalController` | `ReviewCycleService`, `PerformanceReviewService`, `PerformanceGoalService` | `ReviewCycle`, `PerformanceReview`, `PerformanceGoal` | `PerformanceWorkspacePage` (Review Cycles, My Reviews, Team Reviews, Goals), `RatingCalibrationChart` |
| **Reporting & Integration** (`PKG_REPORTING`, `PKG_INTEGRATION`, `hrms_views.sql`) *(no `HRMS_REPORTS.xml`)* | N/A | `PKG_REPORTING`, `PKG_INTEGRATION`, `PKG_COMMON`, `PKG_PAYROLL`, 6 views | `ReportController` *(or ORDS endpoints)*, `IntegrationAdminController` | `ReportingReadService` (`JdbcTemplate`/jOOQ), `GlJournalBatchService`, `BenefitsFeedBatchService`, `TimeAttendanceImportService` | Read-only DTO projections + `SystemParameter`, `AuditLog`, `IntegrationJobRun` | `ReportsPortalPage` (7 parameterized reports + CSV/PDF export), `IntegrationStatusPage` |

---

## 2. Shared Cross-Cutting Conversions

### 2.1 PLL Libraries & Global State

| Legacy Construct | Source Reference | Target Equivalent |
| :--- | :--- | :--- |
| `HRMS_COMMON_LIB.handle_error` | `forms/libraries/HRMS_COMMON_LIB.pll.sql:16-38` | Spring `@RestControllerAdvice` (`GlobalExceptionHandler`) mapping domain exceptions to RFC 7807 `ProblemDetail` + structured SLF4J logging + React toast/banner notifications. |
| `HRMS_COMMON_LIB.toolbar_*` (`COMMIT_FORM`, `ENTER_QUERY`, `NEXT_RECORD`, etc.) | `HRMS_COMMON_LIB.pll.sql:44-96` | Standard React CRUD controls (Save button, filter bar, paginated data table, unsaved-changes guard via `useBlocker`). |
| `HRMS_COMMON_LIB.check_session` / `:GLOBAL.session_id` / `:GLOBAL.current_user` / `:GLOBAL.current_emp_id` | `HRMS_COMMON_LIB.pll.sql:114-138`, `HRMS_LOGIN.xml:82-90` | Spring Security `SecurityContextHolder` populated from validated JWT/OIDC token (`principal.empId`, `principal.username`, `principal.roles`); React `AuthContext` with silent token refresh. |
| `PKG_EMPLOYEE.g_current_user` / `g_current_emp_id` / `g_current_dept_id` | `plsql/packages/PKG_EMPLOYEE.pks:14-17`, `.pkb:948-963` | Eliminated (Oracle session-state anti-pattern); passed explicitly via `SecurityContext` / `AuditorAware<String>` per stateless HTTP request. |
| `HRMS_COMMON_LIB.refresh_lov` | `HRMS_COMMON_LIB.pll.sql:143-151` | TanStack Query (`useQuery`) cache invalidation (`queryClient.invalidateQueries(['lov', ...])`) against `/api/v1/reference/*`. |
| `HRMS_VALIDATION_LIB.*` vs. `PKG_VALIDATION.*` | `HRMS_VALIDATION_LIB.pll.sql:21-135`, `PKG_VALIDATION.pkb:6-122` | Unified server-side Bean Validation (`@Valid`) + domain validators, mirrored via Zod/React Hook Form schemas generated from OpenAPI specs — eliminating the subdomain email drift (`HRMS_VALIDATION_LIB.pll.sql:17-19,39`). |
| `PRAGMA AUTONOMOUS_TRANSACTION` (`PKG_COMMON.log_error`, `PKG_AUDIT.log_action`, `PKG_EMPLOYEE.log_history`, `PKG_NOTIFICATION.send_notification`) | `PKG_COMMON.pkb:16,46`, `PKG_AUDIT.pkb:14`, `PKG_EMPLOYEE.pkb:155`, `PKG_NOTIFICATION.pkb:27` | `@Transactional(propagation = Propagation.REQUIRES_NEW)` for audit/history/error logging, or transactional outbox pattern for async notifications. |

### 2.2 Standard Data-Access Conversions

| Legacy PL/SQL / Oracle Pattern | Examples in Codebase | Target Spring Data JPA / SQL Pattern |
| :--- | :--- | :--- |
| `REF CURSOR` / `SYS_REFCURSOR` OUT params | `PKG_EMPLOYEE.search_employees` (`:445`), `PKG_LEAVE.get_pending_requests` (`:628`), `PKG_PAYROLL.get_payslip` (`:765`), `PKG_REPORTING.*` (`:6-194`) | Spring Data `Page<TDto>` with `Pageable` (`JpaSpecificationExecutor` or `@Query` returning interface/record projections). |
| Row-by-row cursor loops (`FOR rec IN (...) LOOP`) | `PKG_PAYROLL.calculate_payroll` (`:296-327`), `PKG_LEAVE.run_monthly_accrual` (`:470-546`), `PKG_PERFORMANCE.generate_reviews_for_cycle` (`:295-313`) | Spring Batch chunked `ItemReader`/`ItemProcessor`/`ItemWriter` or set-based SQL / JPA batch inserts (`hibernate.jdbc.batch_size`). |
| `%ROWTYPE` / PL/SQL `RECORD` types | `EMPLOYEES%ROWTYPE` (`PKG_EMPLOYEE.pkb:515,654`), `t_emp_rec` (`PKG_EMPLOYEE.pks:32-43`), `t_payslip_rec` (`PKG_PAYROLL.pks:26-40`) | `@Entity` JPA classes for persistence and immutable Java `record` DTOs for API/service boundaries. |
| Oracle Sequences (`SEQ_*.NEXTVAL`) | 29 sequences in `schema/sequences/hrms_sequences.sql` | `@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "...")` with `@SequenceGenerator(allocationSize = 1)` matching legacy `NOCACHE` sequences during dual-run. |
| `SELECT ... FOR UPDATE [NOWAIT]` | `PKG_EMPLOYEE.pkb:523,660`, `PKG_LEAVE.pkb:223,279,329`, `PKG_PAYROLL.pkb:196,564` | `@Lock(LockModeType.PESSIMISTIC_WRITE)` on repository query methods, or optimistic locking (`@Version`) where contention is low. |
| Virtual column (`GENERATED ALWAYS AS`) | `LEAVE_BALANCES.AVAILABLE` (`schema/tables/03_leave_tables.sql:47`) | `@Column(insertable = false, updatable = false)` on entity + domain method calculating `opening + accrued - used + adjustment - pending`. |

---

## 3. Detailed Form-by-Form & Surface Mappings

### 3.1 `HRMS_LOGIN` — Authentication & Session Initiation
- **Source:** `forms/xml-exports/HRMS_LOGIN.xml` (no PLL attached).
- **Package/SQL Calls:** `PKG_SECURITY.authenticate` (`HRMS_LOGIN.xml:75-79`), direct query `SELECT EMP_ID FROM EMPLOYEES WHERE UPPER(EMAIL) = UPPER(:LOGIN.USERNAME) AND EMPLOYMENT_STATUS = 'ACTIVE' AND ROWNUM = 1` (`:86-90`), `OPEN_FORM('HRMS_MENU')` (`:93`).
- **Target Components:**
  - `AuthController` (`POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `POST /api/v1/auth/change-password`, `GET /api/v1/auth/me`)
  - `AuthService`, `UserDetailsServiceImpl`, `CryptoService` (KMS-backed AES-256-GCM replacing `PKG_SECURITY.encrypt_ssn`/`decrypt_ssn`)
  - Entities: `UserCredential` *(new table, closing the `PKG_SECURITY.pkb:60` gap)*, `UserSession` (`USER_SESSIONS`), `Employee` (read-only lookup)
  - React: `LoginPage`, `AuthProvider`
- **Business Rules to Preserve & Remediate:**
  - Active-employee-only login (`EMPLOYMENT_STATUS = 'ACTIVE'`, `PKG_SECURITY.pkb:45`).
  - Password complexity on change: ≥8 chars, ≥1 uppercase, ≥1 digit (`PKG_SECURITY.pkb:218-228`), upgraded to modern NIST guidelines + **Argon2id/BCrypt** (replacing MD5 at `:14-24`).
  - Session timeout of 30 minutes (`c_session_timeout_min`, `PKG_SECURITY.pkb:8,114`, `SYSTEM_PARAMETERS` `SECURITY.SESSION_TIMEOUT_MIN` at `01_reference_data.sql:191`) enforced via JWT expiry / server session store using app-server UTC time.
  - Add account lockout after N failed attempts, constant-time password verification, and HTTPS transport (fixing `HRMS_LOGIN.xml:11-13` and `PKG_SECURITY.pkb:28,48-50`).
- **UI Elements to Recreate:**
  - `USERNAME`, `PASSWORD` (`ConcealData="Yes"`), `BTN_LOGIN`, `ERROR_MSG` display item, `KEY-NEXT-ITEM` Enter-key submit (`HRMS_LOGIN.xml:38-118`) → accessible HTML `<form>` with `onSubmit` and inline validation.

---

### 3.2 `HRMS_MENU` — Application Shell & Role-Based Navigation
- **Source:** `forms/xml-exports/HRMS_MENU.xml`, `forms/menus/HRMS_MENU.mmb.sql`, attached `HRMS_COMMON_LIB` (`HRMS_MENU.xml:16`).
- **Package Calls:** `PKG_SECURITY.has_permission(:GLOBAL.current_emp_id, 'PAYROLL'|'ADMIN'|'REPORTS', 'VIEW')` (`HRMS_MENU.xml:26,30,34,75,115`), `PKG_SECURITY.logout` (`:131,149`).
- **Target Components:**
  - `NavigationController` (`GET /api/v1/auth/permissions`), `AuthController` (logout, change password)
  - `AuthorizationService` (Spring `@PreAuthorize` + RBAC tables replacing grade-based checks in `PKG_SECURITY.pkb:134-174`)
  - React: `AppShell`, `SidebarNav`, `ModuleLauncherGrid`, `ChangePasswordModal`, `AboutModal`
- **Business Rules to Preserve:**
  - Permission-gated module visibility and route guards (`PAYROLL`, `ADMIN`, `REPORTS` hidden/disabled unless authorized; `LEAVE` and `EMPLOYEE` self-service accessible to all active employees, `PKG_SECURITY.pkb:162-168`).
  - Note unexported targets referenced in menu: `HRMS_REPORTS` (`HRMS_MENU.xml:119,161`) → `ReportsPortalPage`; `HRMS_ADMIN` (`HRMS_MENU.xml:165`, `HRMS_MENU.mmb.sql:47`) → `SystemAdminPage` (System Parameters & User/Role Management, `HRMS_MENU.mmb.sql:51-52`).
- **UI Elements to Recreate:**
  - MDI window title showing user & session (`HRMS_MENU.xml:21-23`), 6 dashboard launch tiles (`BTN_EMPLOYEES`, `BTN_PAYROLL`, `BTN_LEAVE`, `BTN_PERFORMANCE`, `BTN_REPORTS`, `BTN_LOGOUT`, `:57-136`), top menu bar (`File`, `Modules`, `Admin`, `Help`, `:146-173`), `WIN_CHANGE_PWD` modal (`:167`), and `ALT_ABOUT` dialog (`HRMS_MENU.mmb.sql:56`).

---

### 3.3 `HRMS_EMPLOYEE` — Employee Maintenance (& Missing `HRMS_DEPARTMENT`)
- **Source:** `forms/xml-exports/HRMS_EMPLOYEE.xml` (header `:11-12` lists 5 blocks / 8 LOVs; actual XML defines 2 blocks `EMPLOYEE` + `SALARY` and 4 LOVs), attached `HRMS_COMMON_LIB` (`:22`) & `HRMS_VALIDATION_LIB` (`:23`).
- **Package & Trigger Calls:** `PKG_SECURITY.is_session_valid` (`:35`), `PKG_SECURITY.has_permission(..., 'EMPLOYEE', 'EDIT')` (`:45`), `PKG_EMPLOYEE.generate_emp_number` (`:327`), `PKG_VALIDATION.validate_email_format` (`:377`), direct DML on `HRMS.EMPLOYEES` (firing `TRG_EMP_BEFORE_INSERT`, `TRG_EMP_BEFORE_UPDATE`, `TRG_EMP_INSTEAD_OF_DELETE` in `plsql/triggers/trg_employees.sql`), plus `PKG_EMPLOYEE` lifecycle procedures (`create_employee`, `update_employee`, `transfer_employee`, `promote_employee`, `terminate_employee`, `rehire_employee`, `get_org_chart`).
- **Target Components:**
  - Controllers: `EmployeeController` (`/api/v1/employees/*`), `DepartmentController` (`/api/v1/departments/*`), `ReferenceDataController` (`/api/v1/reference/*`)
  - Services: `EmployeeService`, `EmployeeLifecycleService`, `EmployeeHistoryService`, `OrgHierarchyService`, `SalaryRecordService`
  - Entities/Repos: `Employee`, `EmployeeHistory`, `EmployeeDependent`, `EmergencyContact`, `Department`, `JobTitle`, `JobGrade`, `Location`
  - React: `EmployeeListPage`, `EmployeeDetailPage` (4 tabs: Personal, Job & Compensation, Dependents, History), `TransferPromoteModal`, `TerminateModal`, `DepartmentAdminPage`
- **Business Rules to Preserve:**
  - **History logging via autonomous transaction:** `PKG_EMPLOYEE.log_history` (`PKG_EMPLOYEE.pkb:137-179`) writes to `EMPLOYEE_HISTORY` for `HIRE`, `TRANSFER`, `PROMOTION`, `TERMINATION`, `REHIRE` independently of main rollback → `@Transactional(REQUIRES_NEW)` in `EmployeeHistoryService` (also removing the broken duplicate writes in `TRG_EMP_BEFORE_UPDATE`, `trg_employees.sql:78-110`).
  - **Employee number generation:** Format `EMP-NNNNNN` (`PKG_EMPLOYEE.pkb:7,48`, `PKG_VALIDATION.pkb:68`) — switch from racy `MAX()+1` (`PKG_EMPLOYEE.pkb:43`) to `SEQ_EMP_NUMBER` (`hrms_sequences.sql:21`).
  - **Circular reporting prevention:** `validate_manager` walks up to `c_max_hierarchy_depth = 15` (`PKG_EMPLOYEE.pkb:8,88-131`) to reject cycles and inactive managers.
  - **Name/email normalization:** `UPPER(TRIM(first_name/last_name))`, `LOWER(TRIM(email))` (`PKG_EMPLOYEE.pkb:264,267,369-371`).
  - **Hire date & salary range validation:** Reconcile `HRMS_EMPLOYEE.xml:383` (≤+90 days) vs. `trg_employees.sql:35` (≤+180 days) into a single configurable rule; preserve soft salary-range warning (`PKG_EMPLOYEE.pkb:231-239`) with manager-override flag.
  - **Termination cascade:** Auto-cancel `PENDING` leave requests (`PKG_EMPLOYEE.pkb:668-683`), end-date `SALARY_RECORDS` (`:696-702`) and `EMPLOYEE_PAY_ELEMENTS` (`:705-711`), soft-delete (`ACTIVE_FLAG='N'`, `EMPLOYMENT_STATUS='TERMINATED'`), disallow direct hard DELETE (`trg_employees.sql:120-129`) and direct reactivation of terminated employees outside `rehire_employee` (`trg_employees.sql:71-74`).
  - **Org chart query:** Replace Oracle `CONNECT BY` (`PKG_EMPLOYEE.pkb:828-837`, `VW_ORG_HIERARCHY`) with bounded recursive CTE (`WITH RECURSIVE`) and `maxDepth` limit + indexed `MANAGER_EMP_ID`.
- **Data-Access Conversions:**
  - `PKG_EMPLOYEE.search_employees` dynamic concatenated SQL (`PKG_EMPLOYEE.pkb:455-498`) → parameterized JPA `Specification<Employee>` + `Pageable` (eliminates SQL injection).
  - `POST-QUERY` N+1 lookups for `DEPT_NAME_DISP`, `JOB_TITLE_DISP`, `MANAGER_NAME_DISP` (`HRMS_EMPLOYEE.xml:345-368`) → single `JOIN FETCH` / DTO projection query.
- **UI Elements to Recreate:**
  - 4 tab pages (`TP_PERSONAL`, `TP_JOB`, `TP_DEPENDENTS`, `TP_HISTORY`, `HRMS_EMPLOYEE.xml:509-514`).
  - Master-detail `EMPLOYEE` → `SALARY` (`EMP_SALARY_REL`, `:431-457`, read-only grid) plus Dependents, Emergency Contacts, and History tabs.
  - 4 LOVs/Record Groups (`LOV_DEPARTMENTS`/`RG_DEPARTMENTS`, `LOV_JOB_TITLES`/`RG_JOB_TITLES`, `LOV_MANAGERS`/`RG_MANAGERS`, `LOV_LOCATIONS`/`RG_LOCATIONS`, `:462-504`) → searchable async comboboxes.
  - Poplists (`GENDER`, `MARITAL_STATUS`, `EMPLOYMENT_TYPE`, `EMPLOYMENT_STATUS`, `:157-178,291-313`).
  - Alerts (`ALT_CONFIRM_EXIT` 3-button Save/Discard/Cancel, `ALT_CONFIRM_DELETE`, `:528-536`) and `ON-ERROR` lock-handling message (`40501` → HTTP 409 Conflict banner, `:79-81`).
  - `WHEN-VALIDATE-ITEM` (`:370-413`) → React Hook Form field validation + backend `@Valid` + service checks.

---

### 3.4 `HRMS_LEAVE` — Leave Requests, Approvals & Balances
- **Source:** `forms/xml-exports/HRMS_LEAVE.xml` (header `:11-12` lists 5 blocks / 3 LOVs; actual XML defines 3 blocks `LEAVE_REQUEST`, `NEW_REQUEST`, `LEAVE_BALANCE` and 1 LOV `LOV_LEAVE_TYPES`), attached `HRMS_COMMON_LIB` (`:19`).
- **Package & Trigger Calls:** `PKG_SECURITY.is_session_valid` (`:25`), `PKG_LEAVE.cancel_leave_request` (`:84-85`), `PKG_LEAVE.submit_leave_request` (`:152-160`), plus `PKG_LEAVE` approval/balance/accrual/calendar procedures (`approve_leave_request`, `reject_leave_request`, `get_pending_requests`, `get_team_calendar`, `run_monthly_accrual`, `process_carryover`, `expire_carryover`), `TRG_LEAVE_REQUEST_AUDIT` (`plsql/triggers/trg_audit.sql:47-60`).
- **Target Components:**
  - Controllers: `LeaveRequestController` (`/api/v1/leave/requests/*`), `LeaveBalanceController` (`/api/v1/leave/balances/*`), `TeamCalendarController` (`/api/v1/leave/team-calendar`)
  - Services: `LeaveRequestService`, `LeaveBalanceService`, `BusinessDayService`, `LeaveAccrualBatchService` (Spring Batch)
  - Entities/Repos: `LeaveRequest`, `LeaveBalance`, `LeaveType`, `LeaveAccrualLog`, `Holiday`
  - React: `LeavePage` (4 tabs: My Requests, Submit Request, Pending Approvals, Team Calendar), `LeaveBalanceCards`, `ConfirmCancelDialog`
- **Business Rules to Preserve (and Edge Cases to Fix):**
  - **Minimum tenure:** `SYSDATE - hireDate >= MIN_TENURE_DAYS` (`PKG_LEAVE.pkb:107-113`, e.g., 90 days for `COMP`, 365 for `FMLA` per `01_reference_data.sql:108,111`).
  - **5-day backdating limit:** `startDate >= today - 5 days` and `startDate <= endDate` (`PKG_LEAVE.pkb:116-126`).
  - **Half-day calculation:** `halfDayFlag == 'Y'` → `totalDays = 0.5` (`PKG_LEAVE.pkb:129-134`); otherwise business days excluding weekends and `HOLIDAYS` for employee's `LOCATION_CODE` (or global `NULL`) (`:12-40`). *Fix:* support observed holidays and AM/PM half-day overlap checks (`PKG_LEAVE.pks:9,11`).
  - **Auto-approval:** If `LEAVE_TYPES.REQUIRES_APPROVAL = 'N'` (e.g., `JURY`, `BEREAVE`, `01_reference_data.sql:114,117`), request is inserted and immediately transitioned to `APPROVED` (`PKG_LEAVE.pkb:170,200-202`). *(Note bug to fix: line 170 inserts `'APPROVED'` then line 201 calls `approve_leave_request` which rejects non-`'PENDING'` status at line 225!)*
  - **Balance formula & state transitions:** `AVAILABLE = OPENING_BALANCE + ACCRUED - USED + ADJUSTMENT - PENDING` (`03_leave_tables.sql:47`, `PKG_LEAVE.pkb:376`). Submit adds to `PENDING` (`:176-182`); Approve moves `PENDING → USED` (`:241-248`); Reject decrements `PENDING` (`:296-302`); Cancel decrements `PENDING` or `USED` depending on prior status (`:345-361`). Only `PENDING`/`APPROVED` can be cancelled (`HRMS_LEAVE.xml:78`, `PKG_LEAVE.pkb:331`).
  - **Monthly accrual & carryover:** Cap accrual at `MAX_BALANCE` (`PKG_LEAVE.pkb:496-501`), cap carryover at `CARRYOVER_MAX` with `CARRYOVER_EXPIRY` months (`:577-593`). *Fix:* idempotent batch execution with `RUN_ID` / date guard to eliminate partial-commit every 100 rows (`:543-545`) and double-expiry (`:610-623`).
- **Data-Access Conversions:**
  - `get_pending_requests` & `get_team_calendar` `REF CURSOR` (`PKG_LEAVE.pkb:628-670`) → paginated JPA repository `@Query` DTOs.
  - `POST-QUERY` leave-type name lookup (`HRMS_LEAVE.xml:94-106`) → single `JOIN` projection.
  - Fix `TRG_LEAVE_REQUEST_AUDIT` (`trg_audit.sql:54`) logging `'STATUS_CHANGE'` (violates `CHK_AUDIT_ACTION`) by recording structured `UPDATE` audit events in `LeaveRequestService`.
- **UI Elements to Recreate:**
  - 4 tab pages (`TP_MY_REQUESTS`, `TP_NEW_REQUEST`, `TP_APPROVALS`, `TP_CALENDAR`, `HRMS_LEAVE.xml:203-208`).
  - Control block `NEW_REQUEST` (`NR_LEAVE_TYPE_ID` + `LOV_LEAVE_TYPES`/`RG_LEAVE_TYPES`, `NR_START_DATE`, `NR_END_DATE`, `NR_HALF_DAY` checkbox + `AM`/`PM` selector, `NR_REASON` multiline, live-calculated `NR_CALC_DAYS` and `NR_BALANCE_DISP`, `BTN_SUBMIT`, `:110-172`).
  - `ALT_CONFIRM_CANCEL` caution alert (`:214-217`) → React confirmation modal.

---

### 3.5 `HRMS_PAYROLL` — Pay Periods, Payroll Runs & Tax Calculations
- **Source:** `forms/xml-exports/HRMS_PAYROLL.xml` (header `:11-12` lists 4 blocks / 3 LOVs; actual XML defines 2 blocks `PAY_PERIOD` + `PAYROLL_RUN` and 0 LOVs), attached `HRMS_COMMON_LIB` (`:19`).
- **Package & Trigger Calls:** `PKG_SECURITY.is_session_valid` (`:28`), `PKG_SECURITY.has_permission(..., 'PAYROLL', 'VIEW'|'APPROVE')` (`:34,137`), `PKG_PAYROLL.create_payroll_run` (`:98`), `PKG_PAYROLL.calculate_payroll` (`:122`), `PKG_PAYROLL.approve_payroll` (`:142`), plus `create_pay_periods`, `close_pay_period`, `reverse_payroll`, `get_payslip`, `generate_pay_register`, `TRG_SALARY_AUDIT` (`trg_audit.sql:10-41`).
- **Target Components:**
  - Controllers: `PayPeriodController`, `PayrollRunController`, `PayslipController`, `SalaryController`
  - Services: `PayPeriodService`, `PayrollRunService`, `PayrollCalculationEngine` (Spring Batch job), `TaxCalculationService`, `PayRegisterExportService`
  - Entities/Repos: `PayPeriod`, `PayrollRun`, `PayrollDetail`, `SalaryRecord`, `PayElement`, `EmployeePayElement`, `TaxBracket`, `EmployeeTaxInfo`, `EmployeeBankAccount`
  - React: `PayrollWorkspacePage` (3 tabs: Pay Periods, Payroll Runs, Pay Details), `PayrollRunProgressBanner`, `PayslipViewerModal`
- **Business Rules to Preserve (and Defects to Remediate):**
  - **Pay period generation:** Monthly (12 periods; weekend pay dates shift back to Friday, `PKG_PAYROLL.pkb:120-146`) and Biweekly (26 periods; pay date = period end + 5 days, `:148-179`). Closed periods cannot accept new runs (`:245-248`).
  - **Run state machine:** `PENDING → CALCULATING → CALCULATED (or ERROR) → APPROVED → PAID / REVERSED` (`02_payroll_tables.sql:130`, `HRMS_PAYROLL.xml:114`, `PKG_PAYROLL.pkb:258,287,331,566-573,590`).
  - **Gross pay & deductions:** `periodGross = round(annualSalary / periodsPerYear, 2)` where `WEEKLY=52, BIWEEKLY=26, SEMIMONTHLY=24, MONTHLY=12` (`PKG_PAYROLL.pkb:385-402`). Employee deductions/benefits (`EMPLOYEE_PAY_ELEMENTS` ordered by `PRIORITY_ORDER`, `:502-543`) support `OVERRIDE_AMOUNT`, `FLAT`, and `PERCENTAGE`.
  - **Tax calculations:** Federal progressive brackets + standard deduction + allowances + `ADDITIONAL_FED_WH` (`:607-686`), state tax (`:693-718`), FICA 6.2% capped at annual wage base (`:723-735`), Medicare 1.45% + 0.9% additional above $200k (`:740-760`). *Remediate:* read brackets from `TAX_BRACKETS` by `TAX_YEAR`, subtract `PRETAX_FLAG='Y'` deductions before federal/state taxable income (`:437`), replace hard-coded element IDs `1, 100, 101, 102, 103` (`:409,448,466,481,495`) with `ELEMENT_CODE` lookups, and compute actual `YTD_GROSS`/`YTD_NET` in `get_payslip` (`:784-785`).
  - **Batch commit semantics:** Legacy `calculate_payroll` commits every 50 employees (`PKG_PAYROLL.pkb:324-326`) and logs per-employee errors (`:307-319`, broken `SQLERRM` in SQL). Replace with an async **Spring Batch** job (`POST /api/v1/payroll/runs/{id}/calculate` returning `202 Accepted` + job-status polling) with idempotent per-employee transactional isolation and clean rerun/rollback support (replacing synchronous UI blocking `SYNCHRONIZE`, `HRMS_PAYROLL.xml:120`).
- **UI Elements to Recreate:**
  - 3 tab pages (`TP_PERIODS`, `TP_RUNS`, `TP_DETAILS`, `HRMS_PAYROLL.xml:156-160`).
  - Master-detail `PAY_PERIOD` → `PAYROLL_RUN` (`PERIOD_RUN_REL`, `:150-152`) → `PAYROLL_DETAIL`.
  - Action buttons (`BTN_CREATE_RUN`, `BTN_CALCULATE`, `BTN_APPROVE`, `:90-148`) gated by `PAYROLL:APPROVE` permission + status guards.

---

### 3.6 `HRMS_PERFORMANCE` — Review Cycles, Assessments & Goals
- **Source:** `forms/xml-exports/HRMS_PERFORMANCE.xml` (header `:11` lists 4 blocks; actual XML defines 3 blocks `REVIEW_CYCLE`, `PERFORMANCE_REVIEW`, `PERFORMANCE_GOAL`), attached `HRMS_COMMON_LIB` (`:18`).
- **Package Calls:** `PKG_SECURITY.is_session_valid` (`:23`), direct table blocks on `REVIEW_CYCLES`, `PERFORMANCE_REVIEWS`, `PERFORMANCE_GOALS`, plus `PKG_PERFORMANCE` (`create_review_cycle`, `open_review_cycle`, `close_review_cycle`, `create_review`, `submit_self_assessment`, `submit_manager_review`, `acknowledge_review`, `add_goal`, `update_goal_progress`, `get_team_reviews`, `get_rating_distribution`, `generate_reviews_for_cycle`).
- **Target Components:**
  - Controllers: `ReviewCycleController`, `PerformanceReviewController`, `PerformanceGoalController`
  - Services: `ReviewCycleService`, `PerformanceReviewService`, `PerformanceGoalService`
  - Entities/Repos: `ReviewCycle`, `PerformanceReview`, `PerformanceGoal`
  - React: `PerformancePage` (3 tabs: Review Cycles, My Reviews, Goals), `ReviewEditorForm` (rich-text CLOB editors), `GoalProgressList`, `RatingDistributionChart`
- **Business Rules to Preserve:**
  - **Cycle lifecycle:** `DRAFT → OPEN → IN_PROGRESS → CALIBRATION → CLOSED` (`04_performance_tables.sql:25`, `PKG_PERFORMANCE.pkb:38-60`).
  - **Review workflow:** `NOT_STARTED / SELF_REVIEW → MANAGER_REVIEW → COMPLETED → ACKNOWLEDGED` (`PKG_PERFORMANCE.pkb:78,103-107,159,192-196`), sending email notifications at each handoff (`:83-90,121-128,172-179`).
  - **Rating validation & label mapping:** `1.0 <= rating <= 5.0` (`04_performance_tables.sql:58`, `PKG_PERFORMANCE.pkb:142-144`); `>=4.5` Exceptional, `>=3.5` Exceeds Expectations, `>=2.5` Meets Expectations, `>=1.5` Needs Improvement, else Unsatisfactory (`:148-154`).
  - **Goal progress auto-status:** `>=100%` → `COMPLETED`, `>0%` → `IN_PROGRESS` unless explicitly overridden (`PKG_PERFORMANCE.pkb:238-242`).
  - **Bulk review generation:** `generate_reviews_for_cycle` creates reviews for all active employees with a non-null `MANAGER_EMP_ID` (`PKG_PERFORMANCE.pkb:295-315`).
- **Data-Access Conversions:**
  - `get_team_reviews` & `get_rating_distribution` `REF CURSOR` (`PKG_PERFORMANCE.pkb:249-287`) → Spring Data `@Query` DTOs (retaining window-function percentage aggregation).
  - `POST-QUERY` employee name lookup (`HRMS_PERFORMANCE.xml:79-88`) → `JOIN FETCH` DTO projection.
- **UI Elements to Recreate:**
  - 3 tab pages (`TP_CYCLES`, `TP_REVIEWS`, `TP_GOALS`, `HRMS_PERFORMANCE.xml:121-125`).
  - 3-level master-detail: `REVIEW_CYCLE` → `PERFORMANCE_REVIEW` (`CYCLE_REVIEW_REL`, `:90-92`) → `PERFORMANCE_GOAL` (`REVIEW_GOAL_REL`, `:116-118`).
  - Multiline CLOB fields (`SELF_ASSESSMENT`, `MANAGER_ASSESSMENT`, `:72-77`) and `GOAL_CATEGORY` poplist (`:103-108` — note XML only lists 3 of 5 DB categories, omitting `INNOVATION` and `COMPLIANCE` from `04_performance_tables.sql:86`).

---

### 3.7 Reporting & Integration Surface (Unexported `HRMS_REPORTS` + Batch Packages)
- **Source:** `plsql/packages/PKG_REPORTING.pks/.pkb` (7 reports + stubbed `refresh_reporting_tables`), `plsql/packages/PKG_INTEGRATION.pks/.pkb` (`generate_gl_journal`, `export_benefits_feed`, `import_time_attendance`, `sync_org_structure`, `get_integration_status`), `schema/views/hrms_views.sql` (6 views), `PKG_PAYROLL.generate_pay_register` (`PKG_PAYROLL.pkb:826-894`).
- **Target Components:**
  - **Hybrid Read Tier (Phase 5 / Transition):** ORDS REST modules or `ReportController` (`/api/v1/reports/{headcount|compensation|turnover|new-hires|leave-utilization|payroll-summary|eeo}`) backed by parameterized SQL views / materialized views via `JdbcTemplate`/jOOQ, plus React `ReportsPortalPage` with filter forms and CSV/XLSX/PDF export.
  - **Integration Tier (Phase 5):** `GlJournalBatchJob` (pipe-delimited `H|`, `D|`, `T|` Oracle Financials contract from `PKG_INTEGRATION.pkb:30-70` or REST API), `BenefitsFeedBatchJob` (fixed-width 203-char ADP contract from `:119-132`), `TimeAttendanceImportJob` (completing the `TODO` CSV parser at `:169-171`), and `OrgSyncService` (completing LDAP/AD stub at `:196-203`), orchestrated via Spring Batch + SFTP with KMS-stored credentials and retry/DLQ.
- **Discrepancies & Rules to Preserve:**
  - Fix `VW_LEAVE_SUMMARY.AVAILABLE` (`schema/views/hrms_views.sql:96`) to subtract `lb.PENDING` so it matches `LEAVE_BALANCES.AVAILABLE` (`03_leave_tables.sql:47`).
  - Parameterize fiscal year start from `SYSTEM_PARAMETERS` (`PAYROLL.FISCAL_YEAR_START`, `01_reference_data.sql:189`) instead of hard-coded October (`PKG_COMMON.pkb:174`).
  - Replace hard-coded `ELEMENT_ID IN (100,101,102,103)` in `PKG_REPORTING.payroll_summary_report` (`PKG_REPORTING.pkb:157-160`) with `ELEMENT_CODE` lookups.
