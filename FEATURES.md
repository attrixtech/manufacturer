# thrumble.manufacturer — Complete Feature Guide

**Banner:** **Thrumble** (`thrumble.manufacturer`)  
**Product Category:** Enterprise Manufacturing Execution System (MES) & Discrete/Batch ERP  
**Architecture:** Multi-Company, Multi-Plant Laravel 13 Web Application  
**Attribution:** Developed by Attrix Technologies | Marketed by Infusionn Pvt. Ltd. (MIT License)

---

## 1. Executive Overview

**thrumble.manufacturer** is a multi-company, multi-plant Manufacturing Execution System (MES) and discrete/batch Enterprise Resource Planning (ERP) platform engineered for Indian manufacturing enterprises. Built on Laravel 13, Livewire v4, Alpine.js, and Tailwind CSS v4, it unifies shop-floor work order execution, multi-level Bill of Materials (BOM) and process routings, perpetual stock ledger tracking, quality control (IQC/IPQC/FQC & NCRs), procurement, general ledger accounting, and machine telemetry in a single web workspace.

### Ideal Target Business in India
- **Discrete & Precision Engineering Units**: CNC machining shops, forging & casting units, flange/valve manufacturers, automotive tier-1/tier-2 component suppliers, and industrial equipment fabricators.
- **Multi-Plant Mid-Market Manufacturers**: Companies operating multiple factories, warehouses, and corporate offices across Indian states (e.g., Maharashtra & Karnataka plants under separate state GSTINs) requiring centralized entity switching, standardized BOMs/routings, and role-segmented dashboards.
- **Batch & Process-Light Operations**: Facilities tracking batch/lot genealogy across Raw Store, Shop Floor WIP, Quarantine, and Finished Goods stores.

### Core Value Proposition
- **Role-Tailored Operational Workspaces**: Dedicated landing dashboards for Executives/Plant Managers, Production Heads, Quality Inspectors, Warehouse & Inventory Managers, Finance Controllers, and Shop Floor Machine Operators.
- **Integrated Engineering-to-Shop-Floor Flow**: Dynamic BOM cost rollups (Material + Routing Labour + 35% Factory Overhead), interactive client-side MRP explosion with scrap-adjusted net requirements, and automatic work-order material shortage flagging upon dispatch.
- **India-First Statutory & Operational Readiness**: Native INR (`₹`) currency defaults and Indian numbering (`en-IN`), April–March Indian fiscal year configuration (`fiscal_year_start_month = 4`), corporate/plant GSTIN, PAN, and CIN fields, and GST liability accounts in the Chart of Accounts.
- **Tamper-Evident Audit Logging**: Every authentication event, workspace switch, master creation, production output log, stock transfer, QC verdict, journal post, and breakdown report is captured in `activity_logs` with user, company, branch, IP address, and user agent.

### Quick Codebase Metrics

| Metric | Count / Value | Verified Source |
| :--- | :--- | :--- |
| **Core Functional Modules** | 12 operational/admin modules (+ 12-phase roadmap view) | `app/Http/Controllers/` (12 controllers) & `routes/web.php` |
| **Eloquent Models** | 5 Eloquent models (`Company`, `Branch`, `Department`, `User`, `ActivityLog`) + 16 operational tables queried via `DB::table()` | `app/Models/`, `database/migrations/` |
| **Database Tables** | 31 total tables (18 core & manufacturing tables, 5 Spatie RBAC tables, 8 Laravel framework tables) | `database/migrations/` |
| **HTTP Routes** | 40 application routes in `routes/web.php` (+ `/up` health route = 41 total; 0 API routes) | `routes/web.php`, `bootstrap/app.php` |
| **User Roles & Permissions** | 9 seeded roles, 72 granular permissions across 16 permission domains | `database/seeders/RolesAndPermissionsSeeder.php` |
| **Technology Stack** | PHP `^8.3`, Laravel `^13.17`, Livewire `^4.4`, Tailwind CSS `^4.0`, Alpine.js (via Livewire), SQLite/MySQL 8 | `composer.json`, `package.json`, `resources/views/` |

---

## 2. Technology Stack & Architecture

### Backend & Framework
- **Runtime & Framework**: PHP `^8.3`, Laravel Framework `^13.17` (`laravel/framework`), Laravel Tinker `^3.0`.
- **Database Layer**: Configured for SQLite (`DB_CONNECTION=sqlite`) out of the box in `.env.example` and `config/database.php`, with full MySQL 8.0+ / MariaDB connection support (`strict => true`, `utf8mb4_unicode_ci`).
- **Session, Cache & Queue Drivers**: Database-backed (`SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`) using Laravel's `sessions`, `cache`, and `jobs` migrations.
- **Exception Handling**: Configured in `bootstrap/app.php` to render JSON automatically for `api/*` or `Accept: application/json` requests.

### Frontend & UI Architecture
- **Templating & Reactivity**: Server-rendered Blade templates (`resources/views/`) with a custom `AppLayout` component (`app/View/Components/AppLayout.php`, `resources/views/layouts/app.blade.php`), `@livewireStyles` / `@livewireScripts` (`livewire/livewire` `^4.4`), and Alpine.js reactive state (`x-data`, `x-show`, `x-model`, `x-text`, `@click`) for tabs, priority/status filters, and live MRP BOM explosion.
- **Styling & Asset Bundling**: Tailwind CSS `^4.0.0` via `@tailwindcss/vite` (`^4.0.0`), Vite `^8.0.0`, and `laravel-vite-plugin` `^3.1`. Uses Plus Jakarta Sans & JetBrains Mono web fonts in a clean light-mode industrial UI (`bg-slate-50` / amber accent theme).

### Auth, RBAC & Multi-Tenancy Architecture
- **Authentication**: Session-based authentication (`AuthController` using `Illuminate\Support\Facades\Auth` and `web` guard) with account `status === 'active'` enforcement and `last_login_at` tracking.
- **RBAC**: `spatie/laravel-permission` `^8.5` using the `User` model (`HasRoles` trait).
- **Multi-Company & Multi-Branch Context**:
  - `App\Http\Middleware\SetCompanyContext` is appended globally to the `web` middleware group in `bootstrap/app.php`. It initializes `session('current_company_id')` and `session('current_branch_id')` (preferring the user's `user_branches` pivot `is_default = true`, then first assigned branch, then `user->branch_id`).
  - `App\Traits\BelongsToCompany` automatically assigns `company_id` on model creation and applies a global Eloquent scope (`company_scope`) on `Branch`, `Department`, and `ActivityLog`.
  - Operational controllers (`ProductController`, `WorkOrderController`, `BomController`, `InventoryController`, `QualityController`, `ProcurementController`, `AccountingController`, `MaintenanceController`) explicitly scope queries by `$companyId = session('current_company_id') ?? auth()->user()->company_id`.

### PDF, Excel, Barcode & API Packages
- **Installed Packages Check**: Verified from `composer.json` and `package.json` — **no** third-party PDF generator (e.g., DomPDF/Snappy), Excel/CSV exporter (e.g., Maatwebsite/FastExcel), barcode/QR generator, or REST API token package (Sanctum/Passport) is currently installed.
- **Dev & Quality Tooling**: PHPUnit `^12.5.12`, Mockery `^1.6`, Faker `^1.23`, Laravel Pint `^1.27`, Laravel Pail `^1.2.5`, Laravel Pao `^1.0.6`, Nunomaduro Collision `^8.6`.

---

## 3. User Roles & Access Control

### Authentication Guard & Login Security
- **Guard**: `web` session guard (`config/auth.php`, `config/permission.php`).
- **Active Account Enforcement**: `AuthController::login()` checks `$user->status !== 'active'`; inactive or suspended users are immediately logged out, their session invalidated, and a validation error is returned.
- **Login Demo Assistance**: `resources/views/auth/login.blade.php` includes one-click demo role selector buttons to prefill credentials (`password`) for 6 primary personas during evaluation/demos.

### Seeded Roles & Permission Matrix (`RolesAndPermissionsSeeder`)
The seeder provisions **9 roles** and **72 permissions** across **16 modules** (`companies`, `branches`, `users`, `roles`, `products`, `inventory`, `procurement`, `bom`, `work_orders`, `mrp`, `quality`, `maintenance`, `sales`, `accounting`, `reports`, `settings`):

| Role Name | Seeded User (Demo) | Assigned Permissions Scope |
| :--- | :--- | :--- |
| **Super Administrator** | `admin@thrumble.manufacturer` (Rajesh Sharma) | All **72** permissions across all 16 modules |
| **Plant Manager** | `plant.manager@thrumble.manufacturer` (Vikram Deshmukh) | **24 permissions**: `products.*` (view, create, edit, export), `inventory.*` (view, transfer, export), `procurement.*` (view, approve, export), `bom.*` (view, approve), `work_orders.*` (view, create, release, complete, export), `mrp.*` (view, run, export), `quality.*` (view, approve), `maintenance.*` (view, schedule), `reports.*` (view, export) |
| **Production Head** | `production@thrumble.manufacturer` (Anil Kulkarni) | **15 permissions**: `products.view`, `bom.*` (view, create, edit, approve), `work_orders.*` (view, create, edit, release, complete, export), `mrp.*` (view, run), `inventory.*` (view, transfer), `reports.view` |
| **Quality Inspector** | `quality@thrumble.manufacturer` (Pooja Nair) | **10 permissions**: `products.view`, `procurement.*` (view, grn), `quality.*` (view, inspect, approve, reject), `work_orders.view`, `reports.view` |
| **Warehouse & Inventory Manager** | `inventory@thrumble.manufacturer` (Suresh Patil) | **14 permissions**: `products.*` (view, create, edit, export), `inventory.*` (view, create, edit, adjust, transfer, export), `procurement.*` (view, grn), `sales.dispatch`, `reports.view` |
| **Procurement Manager** | *(Role seeded; no demo user)* | **8 permissions**: `products.view`, `procurement.*` (view, create, edit, delete, export), `inventory.view`, `reports.view` |
| **Sales & Dispatch Manager** | *(Role seeded; no demo user)* | **10 permissions**: `products.view`, `sales.*` (view, create, edit, delete, approve, dispatch, export), `inventory.view`, `reports.view` |
| **Accounts & Finance Manager** | `accounts@thrumble.manufacturer` (Meera Sundaram) | **13 permissions**: `accounting.*` (view, create_journal, view_reports, close_period, export), `procurement.*` (view, export), `sales.*` (view, export), `inventory.*` (view, export), `reports.*` (view, export) |
| **Machine Operator** | `operator@thrumble.manufacturer` (Dinesh Pawar) | **3 permissions**: `work_orders.view`, `maintenance.view`, `maintenance.log_breakdown` |

### Access Control Behavior in Code
- **Sidebar & Header Visibility (`layouts/app.blade.php`)**:
  - `Enterprise Administration` (`Companies & Plants`, `Users, Roles & RBAC`) and top-bar Company/Plant context switchers are shown only to `Super Administrator`, `Plant Manager`, or users with `companies.view`.
  - Operational module links (`Work Orders & MES`, `BOM & Routings`, `Stock Ledger & Bins`, `Quality & Inspections`, `Procurement & PO`, `General Ledger & GST`, `Breakdown & Downtime`, `Roadmap & Execution`) are gated via `@if(auth()->user()->can(...))` or `hasRole('Machine Operator')`. `Products & Item Master` is visible to all authenticated users.
- **Important Security Note**: Route definitions in `routes/web.php` currently use `Route::middleware('auth')` only and do not attach Spatie `permission:` middleware or Laravel `Policy` classes at the HTTP endpoint level.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Session Workspace Context
- **Controllers & Views**: `AuthController`, `SetCompanyContext` middleware, `resources/views/auth/login.blade.php`.
- **Implemented Features**:
  - Email/password login with `remember` checkbox support (`Auth::attempt($credentials, $remember)`), CSRF protection, and session regeneration.
  - Active-status gate: rejects users whose `status` is not `'active'` (supports `active`, `inactive`, `suspended`).
  - Automatic update of `users.last_login_at` and initialization of `current_company_id` and `current_branch_id` in session.
  - Safe logout (`POST /logout`) with session invalidation, token regeneration, and audit log entry (`login` / `logout` under module `auth`).
  - Redirect from `/` to `/login` for guests (`Route::middleware('guest')`).

### 4.2 Role-Tailored Operational Command Dashboard
- **Controller & View**: `DashboardController`, `resources/views/dashboard/index.blade.php`.
- **Implemented Features**:
  - Dynamically renders one of **6 role-specific layouts** (`view_type`) based on the authenticated user's primary role:
    1. **Executive & Plant Command Center** (`Super Administrator`, `Plant Manager`, default): Displays 4 KPI cards, live production line progress bars (`CNC Milling Line A`, `Robotic Arc Welding Cell 2`, `VMC Precision Line 4`, `Heat Treatment Furnace 1`), and the live **Activity & Audit Trail** feed (`ActivityLog::with(['user', 'branch'])->latest()->take(6)`).
    2. **Shop Floor & Production Execution Center** (`Production Head`, `Production Engineer`): Production KPIs (Active WOs, Plant OEE, MTD Output, Scrap Rate), live line telemetry bars, and capacity bottleneck alerts.
    3. **QA / QC Quality Command Center** (`Quality Inspector`): Pending IQC/IPQC/FQC batches, pass rate KPI, inspection clearance queue table, and active NCR/CAPA cards.
    4. **Warehouse & Inventory Command Center** (`Warehouse & Inventory Manager`): Stock valuation, low-stock reorder alerts table with urgency tags (`CRITICAL`, `HIGH`, `MEDIUM`), and live stock ledger movement cards.
    5. **Financial & Cost Accounting Center** (`Accounts & Finance Manager`): AR/AP/GST net liability/cost variance KPIs, WIP Cost Absorption breakdown bars (`Direct Raw Material`, `Direct Shop Floor Labor`, `Machine Overheads`, `Factory Power & Consumables`, `Plant Depreciation`), and pending 3-way match/collection vouchers.
    6. **Shop Floor Machine Terminal** (`Machine Operator`): Active job card panel (`JC-2026-0891-01`), cycle time & shift output progress bar, accepted/rework/scrap counters, and machine telemetry panel (Spindle Load, Coolant Pressure, Tool Life).
  - **Live vs. Curated Data**: `baseStats` (plant count, warehouse count, department count, active staff count) and `recentActivities` are queried live from the database; the role-specific `cards`, queues, and line telemetry arrays in `DashboardController::getRoleSpecificData()` are currently hardcoded presentation datasets.

### 4.3 Multi-Company, Plant/Branch & Department Administration
- **Controller, Models & View**: `CompanyController`, `Company`, `Branch`, `Department`, `resources/views/companies/index.blade.php`.
- **Implemented Features**:
  - **Company Entity Management**: Register corporate entities with trade `name`, `legal_name`, unique `code`, `gstin` (15 chars), `pan` (10 chars), `cin` (21 chars), `email`, `phone`, `website`, `currency` (`INR`, `USD`, `EUR`, `GBP`), `currency_symbol`, address/city/state/state_code/country/postal_code, `is_active`, and JSON `settings` (`fiscal_year_start_month`, `valuation_method`, `allow_negative_stock`, `auto_post_journals`). Soft deletes enabled on `companies`.
  - **Manufacturing Plants & Branches**: Create units under a company with `type` enum (`factory`, `warehouse`, `head_office`, `branch`, `subcontractor_unit`), unit-level `gstin`, `state_code`, `is_head_office` flag, and unique `['company_id', 'code']` constraint. Soft deletes enabled on `branches`.
  - **Departments**: Create operational departments linked to a `company_id` and optionally a specific `branch_id` (unique `['company_id', 'code']`).
  - **Live Context Switching**: Top-bar dropdowns and in-page buttons post to `companies.switch` and `branches.switch`. Switching a company automatically sets `current_branch_id` to that company's first branch and logs a `switch_company` or `switch_branch` audit event.
  - **Implementation Note**: `CompanyController::edit()` and `CompanyController::update()` routes exist, and `edit()` references `view('companies.edit')`, though `resources/views/companies/edit.blade.php` is not yet created.

### 4.4 User Management & Role-Based Access Control (RBAC)
- **Controller, Models & View**: `UserController`, `User`, `Spatie\Permission\Models\Role`, `resources/views/users/index.blade.php`.
- **Implemented Features**:
  - Paginated staff directory (15 per page) showing avatar initials, name, email, `employee_code`, assigned Spatie roles, department, designation, assigned plant/branch, and account status badge (`Active` / `Suspended`).
  - **Staff Creation (`POST /users`)**: Validates `name`, unique `email`, `password` (min 8 chars, hashed), `phone`, `designation`, `employee_code`, `branch_id`, `department_id`, and `role` (must exist in `roles`), assigns the Spatie role, scopes user to active `current_company_id`, and logs to `activity_logs`.
  - **Security Role Creation (`POST /roles`)**: Dynamically creates new Spatie RBAC roles (`guard_name = 'web'`, unique `name`, max 50 chars).
  - **Account Activation Toggle (`PATCH /users/{user}/toggle-status`)**: Self-deactivation guard prevents an admin from deactivating their own account.
  - **Implementation Note**: `UserController::store()` and `toggleStatus()` read/write `$user->is_active`, whereas the `users` table migration defines `status` (`enum('active', 'inactive', 'suspended')`) and `users/index.blade.php` checks `$user->status === 'active'`. Additionally, `User` has a `branches()` many-to-many relation via `user_branches` (used by `DemoCompanySeeder` and `SetCompanyContext`), though `users/index.blade.php` assigns a single primary `branch_id`.

### 4.5 Products & Item Master
- **Controller & View**: `ProductController`, `resources/views/products/index.blade.php`.
- **Implemented Features**:
  - **4-Type Item Classification**: `finished_good`, `semi_finished`, `raw_material`, `consumable` with summary KPI cards per classification.
  - **Search & Filtering**: Server-side filtering by item `type` (`all` or specific type) and keyword search across `name`, `code`, and `category` with query-string pagination (`15` per page).
  - **Product Registration (`POST /products`)**: Validates unique `code` (automatically uppercased via `strtoupper()`), `name`, `type`, `category`, `uom` (`Pcs`, `Kg`, `Meters`, `Liters`, `Sets`, `Boxes`), `standard_cost` (decimal 15,2), `current_stock`, and `reorder_level` (defaults to `10.00` in controller, `20.00` in UI modal).
  - **Reorder Visual Highlighting**: Products with `current_stock <= reorder_level` have their stock figure highlighted in rose (`text-rose-600`).
  - **Quick-Create Integration**: Embedded "Quick Add Product" modals are also available directly inside the BOM and Work Order creation workflows.

### 4.6 Engineering: Bill of Materials (BOM), Routings & MRP Explosion
- **Controller & View**: `BomController`, `resources/views/engineering/bom.blade.php`.
- **Implemented Features**:
  - **4-Tab Engineering Workspace**:
    1. *Multi-Level BOM Registry*: Lists BOM headers (`bom_number`, `version`, `approval_status`, linked `routing_code` & cycle time, `output_qty`, `effective_date`, `expiry_date`, `change_reason`) with a full component table (`operation_seq`, component SKU, `component_type`, `quantity`, `scrap_percentage`, `unit_cost`, `subtotal_cost`, `issue_warehouse`, `remarks`).
    2. *Interactive BOM Explosion (MRP)*: Real-time Alpine.js simulator where engineers select any BOM and enter any `targetQty` to compute:
       - Gross Lot Required: $\text{targetQty} \times \text{component.quantity}$
       - Scrap-Adjusted Net Requirement: $\text{targetQty} \times \text{quantity} \times (1 + \frac{\text{scrap\_percentage}}{100})$
       - Warehouse Current Stock vs. Requirement Shortage (`✓ In Stock` vs. `⚠ Shortage: X`)
       - Estimated Line Cost and Total Manufacturing Cost in `en-IN` INR format.
    3. *Manufacturing Routings*: Displays routing headers (`routing_code`, `version`, `status`, `total_cycle_time_mins`) and ordered `routing_operations` (`sequence_no`, `operation_name`, `work_center`, `setup_time_mins`, `run_time_mins`, `hourly_cost`, `requires_qc` flag for Mandatory QA vs. Self-Inspect, and SOP `instructions`).
    4. *Cost Rollup & Absorption*: Visual cost breakdown cards per BOM comparing Direct Raw Materials, Direct Shop Floor Labour, and Factory Overhead Absorption with percentage progress bars.
  - **Dynamic BOM Costing Engine (`POST /bom`)**: Inside a database transaction (`DB::beginTransaction()`), sums component subtotals (`quantity * unit_cost` using item `standard_cost` fallback), computes routing labour cost as $\sum \frac{\text{run\_time\_mins} + \text{setup\_time\_mins}}{60} \times \text{hourly\_cost}$, applies a **35% factory overhead allocation** (`$overheadCost = $labourCost * 0.35`), and rolls up `standard_cost = material_cost + labour_cost + overhead_cost`.
  - **Routing Builder (`POST /bom/routings`)**: Transactional creation of routing headers and dynamic multi-row operation steps, automatically summing `total_cycle_time_mins` across `setup_time_mins + run_time_mins`.
  - **BOM Approval Endpoint (`PATCH /bom/{id}/approve`)**: Sets `approval_status = 'approved'` and `status = 'approved'` with audit logging (note: newly created BOMs currently default to `'approved'` on creation; no UI button currently triggers the `approve` route).

### 4.7 Shop Floor Execution (MES): Work Orders & Work Centers
- **Controller & View**: `WorkOrderController`, `resources/views/production/work_orders.blade.php`.
- **Implemented Features**:
  - **3-Tab Shop Floor Console**:
    1. *Shop Floor Dispatch Board*: Client-side Alpine.js filtering by `status` (`all`, `released`, `in_progress`, `completed`) and `priority` (`all`, `urgent`, `high`, `medium`, `low`), displaying `wo_number`, `sales_order_ref`, product & BOM reference, `work_center`, `supervisor`, priority badge, `material_status` badge, yield progress bar (`completed_qty / planned_qty`, percentage, and scrap count), `target_date`, and status badge.
    2. *Material Kitting & Shortage Analysis*: Per-Work-Order BOM explosion comparing `required_qty = component.quantity * wo.planned_qty` against `products.current_stock`, showing exact shortage quantities and `Ready to Kit` vs. `Raise PO` status badges.
    3. *Work Center & Machine Lines*: Card grid of registered machines/work centers displaying `status`, `work_center`, `spindle_load`, `coolant_pressure`, and `tool_life`.
  - **Work Order Dispatch (`POST /work-orders`)**: Automatically evaluates BOM component stock at creation time—setting `material_status` to `'shortage'` if any component's `quantity * planned_qty > current_stock`, or `'available'` otherwise. Supports inline quick-creation modals for Products, BOMs, Routings, and Work Centers without leaving the dispatch screen.
  - **Production Output & Scrap Recording (`POST /work-orders/{id}/record-output`)**: Logs `completed_delta`, `scrap_delta`, and `operator_notes`. Automatically transitions Work Order `status` from `released` to `in_progress` when `completed_qty > 0`, and to `completed` when `completed_qty >= planned_qty`.
  - **Status Transitions (`PATCH /work-orders/{id}/status`)**: Direct status dropdown supporting `released`, `in_progress`, `completed`, `on_hold` (backend validation also permits `draft` and `cancelled`).
  - **Work Center Registration (`POST /work-orders/work-centers`)**: Registers a new machine asset (`code`, `name`, `work_center`) in `machines` with default telemetry (`status='running'`, `spindle_load=60`, `coolant_pressure=5.0`, `tool_life=100`).

### 4.8 Perpetual Inventory & Stock Ledger
- **Controller & View**: `InventoryController`, `resources/views/inventory/index.blade.php`.
- **Implemented Features**:
  - **Live Valuation & Alerts**: Calculates real-time total stock valuation (`SUM(current_stock * standard_cost)`), active warehouse count (`raw_store`, `wip_floor`, `finished_store`, `quarantine`), and low-stock item count (`current_stock <= reorder_level`).
  - **Immutable Perpetual Stock Ledger**: Chronological ledger table tracking `created_at`, product SKU/name, warehouse, `batch_no`, signed `quantity_change`, `balance_after`, `unit_cost`, `total_value`, `voucher_type` (`GRN`, `Production Issue`, `Production Receipt`, `Stock Transfer Out`, `Stock Transfer In`), `source_doc`, and `remarks`.
  - **Inter-Warehouse Stock Transfer (`POST /inventory/transfer`)**: Validates distinct `from_warehouse_id` and `to_warehouse_id` and `quantity >= 1`. Writes paired debit (`Stock Transfer Out`, negative `quantity_change`) and credit (`Stock Transfer In`, positive `quantity_change`) entries to `stock_ledger` with timestamped `batch_no` (`TR-YmdHis`) and `source_doc` (`TR-MANUAL-xxx`), plus audit logging.
  - **Implementation Note**: Transfers record ledger movements between warehouses without altering `products.current_stock` (net company stock remains unchanged); `products.current_stock` is not yet broken down per warehouse in a separate `warehouse_stock` balance table.

### 4.9 Quality Control (QA/QC) & Non-Conformance Reports (NCR)
- **Controller & View**: `QualityController`, `resources/views/quality/index.blade.php`.
- **Implemented Features**:
  - **3-Stage Inspection Queue**: Supports `incoming_iqc` (Incoming QC), `in_process_ipqc` (In-Process QC), and `final_fqc` (Final QC) tied to `product_id`, `batch_no`, `reference_doc` (e.g., GRN or WO number), `sample_size`, `accepted_qty`, `rejected_qty`, `status` (`pending`, `accepted`, `rejected`, `quarantined`), and `findings`.
  - **Inspection Evaluation (`POST|PATCH /quality/{id}/inspect`)**: Modal workflow to certify an inspection lot as `accepted`, `rejected`, or `quarantined` with accepted/rejected quantities and lab notes, logged to `activity_logs`.
  - **Non-Conformance Reports (NCR) (`POST /quality/ncr`)**: Logs NCRs with unique `ncr_number`, `severity` (`minor`, `major`, `critical`), `title`, `description`, `status` (`open`, `investigating`, `resolved`, `closed`), and `disposition`.
  - **Implementation Notes**:
    - In `quality/index.blade.php`, the Evaluate modal's JavaScript sets the form action to `/quality/inspections/{id}/inspect` whereas `routes/web.php` registers `/quality/{id}/inspect`.
    - The Raise NCR modal submits a field named `corrective_action`, while `QualityController::storeNcr()` reads `$request->disposition` (defaulting to `'Under Investigation'`).
    - Badge color matching in `quality/index.blade.php` checks `'iqc'`/`'ipqc'`/`'fqc'` whereas database enum values are `'incoming_iqc'`/`'in_process_ipqc'`/`'final_fqc'`.

### 4.10 Procurement & Purchase Orders
- **Controller & View**: `ProcurementController`, `resources/views/procurement/index.blade.php`.
- **Implemented Features**:
  - **Purchase Order Registry**: Lists POs with `po_number`, `supplier_name`, `order_date`, `expected_date`, `total_amount` (`₹`), `status` (`draft`, `approved`, `received_partial`, `completed`, `cancelled`), `payment_status` (`unpaid`, `partial`, `paid`), and nested line-item tables (`product_code`, `product_name`, `quantity`, `uom`, `unit_price`, line total).
  - **PO Creation (`POST /procurement`)**: Validates unique `po_number`, `supplier_name`, `order_date`, `product_id`, `quantity`, and `unit_price`; computes `total_amount = quantity * unit_price`; sets `expected_date` to +7 days and `status = 'approved'`, `payment_status = 'unpaid'`; creates the `purchase_order_items` row; and logs to `activity_logs`.
  - **Implementation Note**: `procurement/index.blade.php` KPI cards count statuses `'sent'` and `'received'`, whereas `purchase_orders` uses enum values `'draft'`, `'approved'`, `'received_partial'`, `'completed'`, `'cancelled'`. Dedicated GRN receiving, multi-line PO creation, and 3-way matching endpoints are not yet implemented.

### 4.11 General Ledger & Accounting
- **Controller & View**: `AccountingController`, `resources/views/accounting/index.blade.php`.
- **Implemented Features**:
  - **Financial Summary Cards**: Aggregates live balances across `chart_of_accounts` by `type`: Total Assets, Total Liabilities, Operating Revenue, and Operating Expenses (`₹`).
  - **Chart of Accounts (COA)**: Company-scoped account ledger with unique `['company_id', 'code']`, `name`, `type` (`asset`, `liability`, `equity`, `revenue`, `expense`), and current `balance`. Demo seed includes Raw Materials Inventory (`1001`), WIP Inventory (`1002`), Finished Goods Inventory (`1003`), SBI Operations Bank (`1010`), Accounts Payable (`2001`), GRN Suspense (`2002`), GST Output Tax Liability (`2010`), Domestic Manufacturing Sales Revenue (`4001`), Direct Shop Floor Wages (`5001`), and Factory Power & Overheads (`5002`).
  - **Journal Voucher Posting (`POST /accounting/journal`)**: Records journal entries with unique `entry_number`, `entry_date`, `reference_doc` (default `MANUAL-VCH`), `description`, and `total_amount`, logging the posting to `activity_logs`.
  - **Implementation Note**: Journal vouchers currently store header records in `journal_entries` without debit/credit account line splits or automatic recalculation of `chart_of_accounts.balance`.

### 4.12 Machine Telemetry & Breakdown Maintenance
- **Controller & View**: `MaintenanceController`, `resources/views/maintenance/index.blade.php`.
- **Implemented Features**:
  - **Machine Asset Telemetry Registry**: Card grid for all company machines (`code`, `name`, `work_center`, `status` among `running`, `idle`, `maintenance`, `breakdown`) with progress-bar telemetry gauges for:
    - **Spindle Load (%)**
    - **Coolant Pressure (Bar)** (scaled against 8 Bar max)
    - **Tool Remaining Life (%)** (turns rose alert below 25%)
  - **Breakdown & Incident Log**: Tracks `incident_number`, machine code/name, `issue_description`, `severity` (`low`, `medium`, `high`, `critical`), `downtime_minutes`, `reported_by`, and `status` (`reported`, `under_repair`, `resolved`).
  - **Breakdown Reporting (`POST /maintenance/breakdown`)**: Logs a new breakdown incident attributed to `auth()->user()->name`, automatically updates the machine's `machines.status` to `'breakdown'`, and records an audit event.
  - **Implementation Note**: `maintenance/index.blade.php` KPI/badge filters check `'in_repair'` while the database enum and seeder use `'under_repair'`. Machine telemetry values are stored columns in `machines` (updated via DB/seeders rather than live PLC/MQTT ingestion), and breakdown resolution/MTTR update routes are not yet built.

### 4.13 Architecture & 12-Phase Development Roadmap
- **Route & View**: `GET /roadmap` (`roadmap.index`), `resources/views/roadmap/index.blade.php`.
- **Implemented Features**: Displays an interactive 12-phase enterprise ERP/MES delivery blueprint derived from `todo.txt`, covering Architecture/RBAC (marked Completed), Master Data (Ready), and Phases 3–12 (Inventory, Procurement, Engineering, MRP, MES, QA/Maintenance, Sales/E-Way Bill/GST Invoices, Accounting/GSTR-1/3B, Subcontracting/Barcodes/DMS, Testing/Deployment).

---

## 5. Dashboards, Analytics, Reports & Exports

### Dashboards & Live Analytics
- **6 Role-Tailored Command Dashboards** (`DashboardController`): Executive, Production, Quality, Inventory, Finance, and Machine Operator views.
- **Module-Level KPI Summary Cards**:
  - **Products**: Counts by `finished_good`, `semi_finished`, `raw_material`, `consumable`.
  - **BOM & Engineering**: Total BOMs, approved revisions, total routings, average unit manufacturing cost (`₹`), plus per-BOM Material/Labour/Overhead percentage split bars and live MRP Explosion matrix.
  - **Work Orders**: Total dispatched, running on floor, urgent/high priority open orders, completed batches, per-order completion progress bars, and material kitting shortage matrices.
  - **Inventory**: Total FIFO stock valuation (`₹`), active warehouses, low-stock warning count.
  - **Quality**: Total inspections, pending clearance, accepted lots, open NCRs.
  - **Procurement**: Total POs, procurement value (`₹`), line-item totals.
  - **Accounting**: Assets, Liabilities, Revenue, and Expenses totals (`₹`).
  - **Maintenance**: Total machine assets, operational assets, active breakdowns, total recorded downtime (`min`), and visual telemetry bars.

### Reports, PDFs & Exports Status
- **Implemented**: HTML/Blade tables and inline audit feeds (`ActivityLog`).
- **Not Yet Implemented**: Although `RolesAndPermissionsSeeder` defines `.export` permissions for `products`, `inventory`, `procurement`, `work_orders`, `mrp`, `sales`, `accounting`, and `reports`, and `reports.view` / `reports.export`, there are currently **no** PDF invoice/certificate generators, **no** Excel/CSV export classes or routes, **no** chart JS libraries (Chart.js/ApexCharts), and **no** dedicated print views in the codebase.

---

## 6. Indian Business & Compliance Features

Verified directly from migrations, seeders, controllers, and Blade views:
1. **INR (`₹`) Currency & Indian Numbering**:
   - `companies` table defaults `currency` to `'INR'` and `currency_symbol` to `'₹'`.
   - All monetary values across Products, BOMs, MRP Explosion, Inventory Valuation, Purchase Orders, and General Ledger are formatted with `₹` (`number_format(..., 2)` in PHP and `.toLocaleString('en-IN')` in the MRP Explosion UI).
   - Seeded financial figures use Indian lakhs/crores notation on dashboards (`₹4.82 Cr`, `₹94.20 L`, `₹84,20,000`).
2. **Indian Corporate & Tax Identifiers**:
   - `companies` schema includes `gstin` (`string(15)`, indexed), `pan` (`string(10)`, indexed), `cin` (`string(21)`), `state`, `state_code` (`string(5)`), and `country` (default `'India'`).
   - `branches` schema supports unit-specific `gstin` and `state_code` (demonstrated in `DemoCompanySeeder` with Maharashtra code `27` for Pune/Mumbai and Karnataka code `29` for Bengaluru).
3. **Indian Fiscal Year & Accounting Heads**:
   - `DemoCompanySeeder` configures `settings['fiscal_year_start_month'] => 4` (April–March Indian financial year).
   - Seeded Chart of Accounts includes `GST Output Tax Liability (IGST/CGST/SGST)` (`2010`), `GRN Suspense / Clearing Account` (`2002`), and `State Bank of India (Operations)` (`1010`).
4. **Indian Industrial Demo Context**:
   - Seeded plants in Chakan MIDC Phase II (Pune), Peenya Industrial Area (Bengaluru), and Nariman Point (Mumbai), with Indian `+91` phone formats and Indian industrial suppliers/customers (Tata Steel, Bharat Forge, Jindal Stainless, Sandvik Coromant India, L&T Hydrocarbon, Mahindra Auto).
5. **Not Yet Implemented (Planned in Roadmap)**:
   - Automated CGST/SGST/IGST tax calculation on POs/invoices, HSN/SAC codes on products, E-Way Bill staging, GSTR-1 / GSTR-3B statutory return reports, local payment mode tracking (UPI/NEFT/RTGS/Cheque), and WhatsApp/SMS notifications.

---

## 7. Data Model & Core Entities

### Eloquent Models (`app/Models/`) & Organizational Tables

| Entity / Table | Model Class | Key Fields & Relationships |
| :--- | :--- | :--- |
| `companies` | `App\Models\Company` | `name`, `legal_name`, `code`, `gstin`, `pan`, `cin`, `currency`, `currency_symbol`, `state_code`, `settings` (JSON), `SoftDeletes`. HasMany `branches`, `departments`, `users`. |
| `branches` | `App\Models\Branch` | `company_id`, `name`, `code`, `type` (`factory`/`warehouse`/`head_office`/`branch`/`subcontractor_unit`), `gstin`, `state_code`, `is_head_office`, `SoftDeletes`, `BelongsToCompany`. HasMany `departments`; BelongsToMany `users` via `user_branches`. |
| `departments` | `App\Models\Department` | `company_id`, `branch_id`, `name`, `code`, `description`, `is_active`, `BelongsToCompany`. BelongsTo `branch`; HasMany `users`. |
| `users` | `App\Models\User` | `company_id`, `branch_id`, `department_id`, `name`, `email`, `phone`, `designation`, `employee_code`, `status`, `last_login_at`, `HasRoles`. BelongsTo `company`, `branch`, `department`; BelongsToMany `branches` via `user_branches`; HasMany `activityLogs`. |
| `user_branches` | *(Pivot table)* | `user_id`, `branch_id`, `is_default`. Unique `(user_id, branch_id)`. |
| `activity_logs` | `App\Models\ActivityLog` | `company_id`, `branch_id`, `user_id`, `action`, `module`, `subject_type`, `subject_id` (morph), `description`, `properties` (JSON), `ip_address`, `user_agent`, `BelongsToCompany`. Static helper `ActivityLog::log(...)`. |

### Manufacturing & Operational Tables (`DB::table()` in Controllers)

| Domain | Tables | Key Fields & Foreign Keys |
| :--- | :--- | :--- |
| **Master Data** | `products`, `warehouses` | `products`: `company_id`, `code`, `name`, `type`, `category`, `uom`, `standard_cost`, `current_stock`, `reorder_level`. `warehouses`: `company_id`, `branch_id`, `code`, `name`, `type` (`raw_store`/`wip_floor`/`finished_store`/`quarantine`), `location`. |
| **Engineering** | `bom_headers`, `bom_components`, `routings`, `routing_operations` | `bom_headers`: `company_id`, `bom_number`, `product_id`, `routing_id`, `version`, `output_qty`, `standard_cost`, `material_cost`, `labour_cost`, `overhead_cost`, `status`, `approval_status`, `effective_date`, `expiry_date`. `bom_components`: `bom_header_id`, `product_id`, `component_type`, `quantity`, `uom`, `unit_cost`, `subtotal_cost`, `scrap_percentage`, `operation_seq`, `issue_warehouse`. `routings` & `routing_operations`: sequence, work center, setup/run mins, `hourly_cost`, `requires_qc`, `instructions`. |
| **MES / Production** | `work_orders` | `company_id`, `branch_id`, `wo_number`, `product_id`, `bom_header_id`, `routing_id`, `planned_qty`, `completed_qty`, `scrap_qty`, `status`, `priority`, `sales_order_ref`, `supervisor`, `work_center`, `production_line`, `material_status`, `start_date`, `target_date`. |
| **Inventory** | `stock_ledger` | `company_id`, `branch_id`, `warehouse_id`, `product_id`, `batch_no`, `quantity_change`, `balance_after`, `unit_cost`, `total_value`, `voucher_type`, `source_doc`, `remarks`. |
| **Procurement** | `purchase_orders`, `purchase_order_items` | `purchase_orders`: `company_id`, `branch_id`, `po_number`, `supplier_name`, `order_date`, `expected_date`, `total_amount`, `status`, `payment_status`. `purchase_order_items`: `purchase_order_id`, `product_id`, `quantity`, `unit_price`, `received_qty`. |
| **Quality** | `quality_inspections`, `non_conformance_reports` | `quality_inspections`: `company_id`, `branch_id`, `inspection_number`, `type`, `product_id`, `batch_no`, `reference_doc`, `sample_size`, `accepted_qty`, `rejected_qty`, `status`, `findings`. `non_conformance_reports`: `company_id`, `ncr_number`, `title`, `description`, `severity`, `status`, `disposition`. |
| **Maintenance** | `machines`, `machine_breakdowns` | `machines`: `company_id`, `branch_id`, `code`, `name`, `work_center`, `status`, `spindle_load`, `coolant_pressure`, `tool_life`. `machine_breakdowns`: `company_id`, `machine_id`, `incident_number`, `reported_by`, `issue_description`, `severity`, `downtime_minutes`, `status`. |
| **Finance** | `chart_of_accounts`, `journal_entries` | `chart_of_accounts`: `company_id`, `code`, `name`, `type`, `balance`. `journal_entries`: `company_id`, `entry_number`, `entry_date`, `reference_doc`, `description`, `total_amount`. |
| **RBAC** | `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions` | Managed by `spatie/laravel-permission`. |

---

## 8. APIs, Automation & Integrations

- **REST APIs & Webhooks**: None implemented. `routes/api.php` does not exist; all application routes are stateful web routes in `routes/web.php` (plus Laravel's `/up` health endpoint).
- **Artisan Console Commands & Scheduled Jobs**: `routes/console.php` contains only Laravel's default `inspire` command; no custom Artisan commands, scheduled cron jobs, queued `App\Jobs\`, `App\Mail\`, or `App\Notifications\` classes exist yet.
- **Multi-Company & Multi-Branch Support**:
  - **Multi-Company**: Full `company_id` isolation across models (`BelongsToCompany` trait) and controller queries, with top-bar company switcher (`POST /switch-company`).
  - **Multi-Branch / Multi-Plant**: Users are mapped to multiple branches via `user_branches` and can switch `current_branch_id` via `POST /switch-branch`. New records in Work Orders, Stock Ledger, Purchase Orders, and Machines stamp the active `branch_id`, though list views currently filter by `company_id` rather than narrowing by `current_branch_id`.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble's Managed Hosting Setup
- **Zero-Dependency Runtime Footprint**: Runs on standard PHP `8.3+` + SQLite (`database/database.sqlite` auto-created by `composer.json` `post-create-project-cmd`) or MySQL 8.0+, with database-backed sessions, cache, and queues—requiring no Redis, supervisor, or external microservices to boot.
- **One-Command Setup Script**: `composer.json` defines a `setup` script (`composer install`, `.env` copy, `key:generate`, `migrate --force`, `npm install --ignore-scripts`, `npm run build`).
- **Pre-Seeded Demo Environment**: `DatabaseSeeder` (`RolesAndPermissionsSeeder`, `DemoCompanySeeder`, `OperationsDataSeeder`) provisions a complete Indian precision-engineering company (`Thrumble Precision Engineering Pvt. Ltd.`), 3 plants/offices (Pune, Bengaluru, Mumbai HQ), 8 departments, 7 role-based demo users (password: `password`), 7 products, 4 warehouses, a 6-operation CNC routing, a multi-component BOM, 5 work orders, stock ledger entries, 3 purchase orders, 3 QC inspections, 2 NCRs, 4 machines, 1 breakdown incident, 10 COA accounts, and 2 journal entries.
- **Automated Test Suite**: Includes `tests/Feature/FoundationAndAuthenticationTest.php` (6 tests covering guest redirect, login branding, role-specific dashboards, and branch switching) and `tests/Feature/ManufacturingOperationsTest.php` (13 tests covering all 8 module views and POST creation flows). Note: `vendor/` is not committed in the workspace; `composer install` and `npm run build` must be executed during deployment.

### Implementation Notes & Observed Gaps
For complete transparency with technical evaluators and deployment teams, the following gaps exist in the current codebase:
1. **Route-Level RBAC Enforcement**: Sidebar links check Spatie permissions/roles, but `routes/web.php` applies only `auth` middleware—direct URL requests are not blocked by permission middleware or policies yet.
2. **Dashboard Static Datasets**: Role-specific KPI cards, pending inspection queues, reorder alerts, line telemetry, and cost breakdown bars in `DashboardController` are currently hardcoded demo arrays rather than aggregated live queries (except `baseStats` and `recentActivities`).
3. **Missing Edit View**: `CompanyController::edit()` references `companies.edit`, which does not exist in `resources/views/companies/`.
4. **User Status Column Mismatch**: `UserController::store()` and `toggleStatus()` set `$user->is_active`, whereas the `users` schema and `users/index.blade.php` use `$user->status` (`active`/`inactive`/`suspended`).
5. **Quality & Status Enum Mismatches**:
   - `quality/index.blade.php` JS posts the inspection verdict modal to `/quality/inspections/{id}/inspect`, whereas the route is `/quality/{id}/inspect`.
   - The NCR modal submits `corrective_action`, while `QualityController::storeNcr()` reads `disposition`.
   - Minor UI badge/KPI label mismatches exist between views and DB enums (`iqc`/`incoming_iqc`, `sent`/`approved`, `in_repair`/`under_repair`).
6. **Cross-Module Automation & Unbuilt Roadmap Modules**: Production output does not yet auto-post material backflush or GL journal entries; POs do not yet have GRN receiving/3-way-matching endpoints; and Sales/Invoicing, GST returns (GSTR-1/3B), PDF/Excel exports, and top-bar global search/notifications remain unimplemented roadmap items.
