# thrumble.manufacturer — India Pricing & Plans (Thrumble)

**Discrete Manufacturing MES, Multi-Level BOM & Shop-Floor ERP — Built for Indian Factories**  
**Free Managed Cloud Hosting Included on Every Plan** · **All Prices in INR (`₹`), Exclusive of 18% GST (SAC `998314`)**

`thrumble.manufacturer` (under the **Thrumble** banner) unifies Multi-Level Bill of Materials (BOM), Dynamic Cost Rollups (Material + Routing Labour + 35% Factory Overhead), Live MRP Explosion, Shop-Floor Work Orders & Kitting, Perpetual Stock Ledger, Quality Control (IQC/IPQC/FQC & NCR), Purchase Orders, General Ledger, and Machine Asset Telemetry into one fast, India-ready web platform—with **₹0 separate server or DevOps bills**.

---

## 1. Pricing Plans Overview (Monthly & Annual)

Save **2 Months Free (~16.7% off)** on Annual billing (`Annual = 10 × Monthly`) **plus 50% OFF the One-Time Setup Fee**.

| Plan | Ideal For | Monthly Price | Annual Price *(2 Months Free)* | Standard Setup Fee *(Monthly)* | Annual Setup Fee *(50% Off)* | Free Managed Hosting Tier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Starter** | Single Plant SME *(BOM, Live MRP & Work Orders)* | **₹749/mo** | **₹7,490/yr** *(~₹624/mo effective, save ₹1,498/yr)* | ₹2,999 | **₹1,500** | Indian Cloud · `yourbusiness.thrumble.in` · 5 GB SSD · 7-day backups |
| **Growth ⭐ MOST POPULAR** | Full Factory MES *(QC/NCR, Machine Telemetry & GL)* | **₹1,499/mo** | **₹14,990/yr** *(~₹1,249/mo effective, save ₹2,998/yr)* | ₹5,399 | **₹2,700** | Indian Cloud · Custom Domain + SSL · 25 GB SSD · 30-day backups |
| **Enterprise** | Multi-Company / Multi-Plant Industrial Group | **₹2,999/mo** | **₹29,990/yr** *(~₹2,499/mo effective, save ₹5,998/yr)* | ₹10,499 | **₹5,250** | High-Priority Indian Node · Wildcard SSL · 100 GB SSD · 90-day backups + snapshots |

> **All prices are in INR (`₹`) and exclude 18% GST.** Full B2B GST Tax Invoices under SAC **`998314`** are issued for **100% Input Tax Credit (ITC)** eligibility.

---

## 2. Free Managed Cloud Hosting Included (₹0 Server Bills)

Most manufacturing ERPs in India quote software separately and then push you onto AWS, DigitalOcean, or a local VPS—adding unexpected cloud bills, SSL renewals, database backup scripts, and part-time sysadmin retainers. **Every `thrumble.manufacturer` subscription includes fully managed Indian cloud hosting at zero extra cost:**

| Hosting & Infrastructure Benefit | Starter | Growth ⭐ | Enterprise |
| :--- | :--- | :--- | :--- |
| **Cloud Server Region** | India (Mumbai / Hyderabad) | India (Mumbai / Hyderabad) | High-Priority Indian Cloud Node |
| **Domain & URL** | Free `yourbusiness.thrumble.in` subdomain | Free Custom Domain Mapping (`erp.yourcompany.in`) | Custom Domain + Wildcard SSL (`*.yourcompany.in`) |
| **HTTPS / SSL Encryption** | ✅ Included (Auto-renewed SSL) | ✅ Included (Auto-renewed SSL) | ✅ Included (Wildcard SSL) |
| **Managed SSD Storage** | **5 GB** SSD Storage | **25 GB** SSD Storage | **100 GB** SSD Storage |
| **Automated Encrypted DB Backups** | Daily (`7-day` retention) | Daily (`30-day` retention) | Daily (`90-day` retention) + On-Demand Snapshots |
| **Updates & Monitoring** | Zero-downtime security updates | Automated uptime monitoring & updates | Priority SLA & managed updates |

### What You Save on Server & DevOps Costs
Running a production ERP stack yourself on Indian cloud infrastructure typically costs:
- **Cloud VPS / Managed Database + Backup Storage:** ₹1,000 – ₹3,000/mo (`₹12,000 – ₹36,000/yr`)
- **SSL, Uptime Monitoring & Freelance Linux/DB Maintenance:** ₹500 – ₹2,000/mo (`₹6,000 – ₹24,000/yr`)
- **Total Hosting & DevOps Savings with Thrumble:** **₹18,000 – ₹60,000/year saved from Day 1**

---

## 3. Detailed Feature Comparison Across Plans

Every line item below maps directly to modules verified in the **`thrumble.manufacturer`** codebase. Features requiring custom modules, external gateways, or third-party connectors are listed transparently in **Section 5 (Optional Add-Ons)**.

### A. Capacity, Organization & Access Control

| Capability | Starter | Growth ⭐ | Enterprise |
| :--- | :--- | :--- | :--- |
| **Companies / Legal Entities** | 1 Company | 1 Company | **Unlimited Companies** *(with live switcher & `BelongsToCompany` scope)* |
| **Manufacturing Plants / Branches** | **1 Plant** | **Up to 2 Plants** | **Unlimited Plants / Branches** *(Factory, Warehouse, HQ, Subcontractor Unit)* |
| **Active Users** | **Up to 10 Users** | **Up to 30 Users** | **Unlimited Users** *(scoped by Company & Plant)* |
| **Departments & Multi-Plant Assignment** | ✅ Included | ✅ Included | ✅ Included |
| **Role-Based Access Control (Spatie RBAC)** | Standard Roles | Up to 9 Seeded Roles *(72 granular permissions)* | **Full 9-Role / 72-Permission Spatie RBAC + Custom Roles** |
| **Tamper-Evident Activity & Audit Trail (`ActivityLog`)** | ✅ Login, Master & WO logs | ✅ Full Operational & Switch Logs | ✅ Full Audit Trail *(User, Plant, IP, User Agent)* |

> **Transparency Note on RBAC & Dashboards:** Navigation and UI modules are role-gated across the 9 seeded roles (`Super Administrator`, `Plant Manager`, `Production Head`, `Quality Inspector`, `Warehouse & Inventory Manager`, `Procurement Manager`, `Sales & Dispatch Manager`, `Accounts & Finance Manager`, `Machine Operator`). In the current core release, route-level endpoint middleware enforcement and connecting the 6 role dashboard KPI cards from curated demo datasets to live SQL aggregations can be enabled during Enterprise onboarding.

### B. Engineering, MRP & Shop-Floor Execution (MES)

| Capability | Starter | Growth ⭐ | Enterprise |
| :--- | :--- | :--- | :--- |
| **Products & Item Master** *(FG, SF, RM, Consumables, Reorder Alerts)* | ✅ Included | ✅ Included | ✅ Included |
| **Multi-Level BOM Registry & Versioned Revisions** | ✅ Included | ✅ Included | ✅ Included |
| **Manufacturing Routings** *(Setup/Run Time, Hourly Cost, `requires_qc` flag, SOPs)* | ✅ Included | ✅ Included | ✅ Included |
| **Dynamic BOM Cost Rollups** *(Material + Routing Labour + 35% Factory Overhead)* | ✅ Included | ✅ Included | ✅ Included |
| **Live Interactive MRP BOM Explosion** *(Scrap-adjusted net qty, stock shortage & `₹` cost)* | ✅ Included | ✅ Included | ✅ Included |
| **Work Orders Dispatch Board** *(Priority/Status Filters, Quick-Add Modals)* | ✅ Included | ✅ Included | ✅ Included |
| **Automatic BOM Material Shortage Flagging on Dispatch** | ✅ Included | ✅ Included | ✅ Included |
| **Material Kitting & Shortage Matrix per Work Order** | ✅ Included | ✅ Included | ✅ Included |
| **Production Output & Scrap Recording** *(Auto `released` → `in_progress` → `completed`)* | ✅ Included | ✅ Included | ✅ Included |
| **Work Center & Machine Line Registration** | ✅ Included | ✅ Included | ✅ Included |

### C. Inventory, Quality, Procurement, Maintenance & Finance

| Capability | Starter | Growth ⭐ | Enterprise |
| :--- | :--- | :--- | :--- |
| **Perpetual Stock Ledger & Valuation** *(Raw Store, WIP, FG, Quarantine)* | ✅ Included | ✅ Included | ✅ Included |
| **Inter-Warehouse Stock Transfers** *(Paired Debit/Credit Ledger Entries)* | ✅ Included | ✅ Included | ✅ Included |
| **6 Persona Operational Dashboards + Shop-Floor Machine Terminal** | ❌ *(Standard Executive/Ops view)* | ✅ **All 6 Persona Views** | ✅ **All 6 Persona Views** |
| **Quality Control Queue (`IQC`, `IPQC`, `FQC` Inspection Verdicts)** | ❌ | ✅ Included | ✅ Included |
| **Non-Conformance Reports (`NCR` Severity & Disposition Tracking)** | ❌ | ✅ Included | ✅ Included |
| **Machine Asset Telemetry Cards** *(Spindle Load, Coolant Pressure, Tool Life)* | ❌ | ✅ Included | ✅ Included |
| **Breakdown & Downtime Incident Logging** *(Auto-marks machine `breakdown`)* | ❌ | ✅ Included | ✅ Included |
| **Procurement & Purchase Order Registry** *(Single-line PO, Supplier, Payment Status)* | ❌ | ✅ Included | ✅ Included |
| **General Ledger & India-Ready Chart of Accounts** *(Assets, Liabilities, GST Output `2010`)* | ❌ | ✅ Included | ✅ Included |
| **Manual Journal Voucher Posting** | ❌ | ✅ Included | ✅ Included |

### D. Indian Compliance, Localization & Roadmap

| Capability | Starter | Growth ⭐ | Enterprise |
| :--- | :--- | :--- | :--- |
| **Default INR (`₹`) Currency & `en-IN` Number Formatting** | ✅ Included | ✅ Included | ✅ Included |
| **Company & Plant GSTIN, PAN, CIN & State Codes** *(e.g., `27` MH, `29` KA)* | ✅ Included | ✅ Included | ✅ Included |
| **April–March Indian Fiscal Year Configuration** *(`fiscal_year_start_month = 4`)* | ✅ Included | ✅ Included | ✅ Included |
| **12-Phase Architecture & Execution Roadmap Tracker** | ✅ Included | ✅ Included | ✅ Included |
| **Custom ERP Extensions, Dedicated Onboarding & Roadmap Modules** *(PDF/Excel, GRN/3-Way Match, Sales/GST Invoices, Route-Level RBAC)* | ❌ *(Available as Add-On)* | ❌ *(Available as Add-On)* | ✅ **Custom Scoping & Priority Delivery** |

---

## 4. One-Time Setup & Onboarding Fee Breakdown

Unlike horizontal CRMs, a discrete manufacturing ERP only delivers value when your **Item Master, BOMs, Routings, and Plant GSTINs** are cleanly structured. Our one-time onboarding fee gets your factory live without hiring an external ERP consultant:

| Onboarding Workstream | Starter *(₹2,999 · **₹1,500 Annual**)* | Growth *(₹5,399 · **₹2,700 Annual**)* | Enterprise *(₹10,499 · **₹5,250 Annual**)* |
| :--- | :--- | :--- | :--- |
| **Cloud Provisioning & Domain Setup** | `yourbusiness.thrumble.in` + SSL + DB provisioning | Custom domain DNS/SSL + 2-plant workspace setup | High-priority node + wildcard SSL + multi-company tree |
| **Master Data Import** | Up to 250 Items (FG/SF/RM/Consumables) + up to 25 BOMs/Routings via CSV template | Up to 1,000 Items + up to 100 Multi-Level BOMs, Routings & Warehouse setup | Full multi-company Item, BOM, Routing, Machine & Chart of Accounts migration |
| **Indian Statutory & COA Config** | Company/Plant GSTIN, PAN, CIN, State Code & Apr–Mar FY setup | Multi-plant GSTINs + India-ready COA (`1001`–`5002`, GST Output `2010`) | Multi-GSTIN legal entity isolation + custom COA & Spatie role mapping |
| **Role-Based Staff Training (Hindi / English)** | 2 remote live sessions *(Production, Store & Admin)* | 4 remote live sessions *(incl. QA/QC, Maintenance, Accounts & Operators)* | Dedicated departmental workshops + SOP playbook for plant supervisors |
| **Go-Live Hypercare Support** | 14-day WhatsApp & ticket go-live support | 30-day WhatsApp & ticket go-live support | 45-day dedicated onboarding engineer + priority SLA |

> **Annual Discount Tip:** Choosing **Annual Billing cuts your One-Time Setup Fee in HALF** — saving ₹1,499 on Starter, ₹2,699 on Growth, and ₹5,249 on Enterprise immediately.

---

## 5. Optional Add-Ons & Customizations

Need capabilities beyond the core modules currently shipped in `thrumble.manufacturer`? Add only what your factory actually uses—priced transparently in INR (excl. 18% GST):

| Add-On / Custom Extension | Pricing (Excl. 18% GST) | Description |
| :--- | :--- | :--- |
| **Additional Manufacturing Plant / Warehouse Unit** | **₹449/mo** per extra plant | Expand Starter or Growth beyond base plant limits with separate state GSTIN & branch context |
| **Additional SSD Cloud Storage** | **₹149/mo** *(or ₹1,490/yr)* per extra `25 GB` | Expand database and operational record capacity on Indian cloud storage |
| **PDF, Excel/CSV & Tally Export Pack** | **₹4,499** one-time | Custom PDF BOM sheets, Work Order job cards, PO prints, CSV/Excel exports & Tally-compatible voucher export |
| **GRN Receiving & 3-Way Match Module** | **₹7,499** one-time | Extend Procurement with Goods Receipt Notes (GRN), IQC linkage, multi-line POs & vendor bill matching |
| **Sales Dispatch, GST Tax Invoice & E-Way Bill Pack** | **₹8,999** one-time | Custom CGST/SGST/IGST invoice calculations, HSN/SAC master fields, dispatch challans & GSTR-1/3B data prep |
| **WhatsApp & DLT SMS Alert Gateway Setup** | **₹1,499** setup *(+ actual DLT/Meta credits)* | Automated Work Order shortage alerts, PO approvals & QC NCR notifications to supervisors/vendors |
| **Razorpay / UPI Payment Gateway Integration** | **₹1,199** setup *(+ gateway MDR)* | Live UPI/NEFT/card reconciliation links for customer/vendor receivables & payables |
| **Legacy Tally / Excel Historical Data Migration** | **₹1,499 – ₹5,999** one-time | Cleanse and migrate multi-year SKU masters, opening stock balances, vendor lists & active BOM revisions |
| **On-Site Shop-Floor Training (India)** | **₹2,999/day** *(+ travel & stay at actuals)* | In-person floor rollout with CNC/VMC operators, storekeepers & QC inspectors in MIDC / Peenya / industrial hubs |
| **Hardening & Custom Integration Sprint** | **Custom Quote** *(from ₹7,499)* | Route-level Spatie policy enforcement, live SQL aggregation on role dashboards, REST API/Sanctum endpoints, or PLC/MQTT telemetry ingestion |

---

## 6. Indian Market Positioning & ROI Justification

### How `thrumble.manufacturer` Compares in India

| Solution | Typical India Cost | Hosting & Setup Reality | Best Fit & Trade-off |
| :--- | :--- | :--- | :--- |
| **TranZact** | ~₹4,000 – ₹10,000+/mo *(team-based)* | Cloud SaaS, but limited shop-floor MES, routing labour/overhead cost rollups & machine telemetry | Good for basic trading/light assembly; less suited for CNC/forging routing & QC workflows |
| **ERPNext Implementations** | ₹5,000 – ₹15,000+/mo *(hosting + partner AMC)* | Requires ₹75,000–₹3,00,000+ implementation & ongoing server/Frappe DevOps management | Powerful, but heavy complexity and high consultant dependency for Indian SMEs |
| **Prodsmart / Global MES** | ₹8,000 – ₹15,000+/mo *(USD-pegged)* | No native Indian GSTIN/PAN/CIN, April–March FY, or INR `en-IN` accounting heads | Strong shop-floor tracking, but expensive USD pricing and zero India statutory alignment |
| **thrumble.manufacturer** | **₹749 – ₹2,999/mo** | **₹0 Hosting · Setup ₹1,500–₹5,250 (Annual)** | Purpose-built for Indian discrete & precision engineering factories with MES, BOM/MRP, QC & GL in one stack |

### Realistic ₹ ROI for an Indian Precision Engineering Unit
Consider a typical 25-person CNC / fabrication plant in Chakan MIDC (Pune) or Peenya (Bengaluru) on the **Growth Annual Plan (`₹14,990/yr` + `₹2,700` setup = `₹17,690` Year-1 total, excl. GST — just ~`₹48/day` all-in)**:

1. **Preventing Just 1 Material Shortage / Missed OEM Dispatch per Quarter:**  
   With automatic BOM shortage detection on Work Order dispatch and live MRP explosion, avoiding even **one** urgent air-freight procurement or late-delivery penalty from a Tier-1 OEM saves **₹15,000 – ₹35,000 per incident** (`₹60,000 – ₹1,40,000/yr`).
2. **Catching 1% Scrap / Rework Early via IQC/IPQC & Machine Telemetry:**  
   On a modest ₹30 Lakh/month production throughput, reducing raw-material scrap or tool-wear defects by just **0.5%–1%** saves **₹15,000 – ₹30,000 every single month** (`₹1,80,000 – ₹3,60,000/yr`).
3. **Zero Cloud & Sysadmin Overhead:**  
   Free managed Indian cloud hosting saves **₹18,000 – ₹60,000/yr** in VPS, backup, and maintenance retainers.

**Bottom Line:** Avoiding **one** missed dispatch or **one** month of minor scrap savings pays for the **entire Year-1 cost (`₹17,690`)** of `thrumble.manufacturer` Growth within the first **15–35 days**.

---

## 7. Billing Terms, GST & Frequently Asked Questions

### Billing, GST & Payment Terms
- **GST & Tax Invoice:** All listed prices exclude **18% GST** (SAC **`998314`**). Every payment includes a compliant B2B GST Tax Invoice with your company GSTIN so you can claim **100% Input Tax Credit (ITC)**.
- **Accepted Payment Modes:** UPI (GPay / PhonePe / Paytm / BHIM), **NEFT / RTGS / IMPS**, Credit & Debit Cards, NetBanking, and **Account Payee Cheque / Demand Draft** *(accepted for Annual Plans)*.
- **Upgrades & Downgrades:** Upgrade anytime from Starter → Growth → Enterprise; your unused balance is adjusted **pro-rata** immediately. Downgrades take effect from the next billing cycle (subject to plan user/plant/storage limits).
- **Data Ownership & Export Guarantee:** **You retain 100% ownership** of all company, BOM, inventory, work order, QC, and accounting data. Upon cancellation or request, we provide a full structured database export (`SQL` / `CSV`) within **7 business days**.
- **Cancellation Policy:** Monthly plans can be cancelled anytime before the next renewal date with zero lock-in penalties. Annual plans are pre-paid for 12 months at the discounted 10-month rate and remain active through the end of the paid term.

### Frequently Asked Questions (FAQ)

**1. Can we start with 1 plant on Starter and add our second factory later?**  
Yes. Many Pune, Bengaluru, and Rajkot manufacturers begin on **Starter (`₹749/mo`)** for their primary unit's BOMs, MRP, and Work Orders, and upgrade pro-rata to **Growth (`₹1,499/mo`)** when they add a second plant or enable IQC/IPQC/FQC, NCRs, machine telemetry, and GL accounting.

**2. Do we need to buy AWS, Hostinger, or a local server to run `thrumble.manufacturer`?**  
No. **Managed Indian cloud hosting (Mumbai/Hyderabad region), SSL, automated encrypted backups, and security patches are 100% included** in your subscription fee.

**3. Is the system already aligned with Indian GST and Indian financial years?**  
Yes. `thrumble.manufacturer` defaults to **INR (`₹`)** with `en-IN` formatting, **April–March** fiscal year configuration (`fiscal_year_start_month = 4`), company and plant-level **GSTIN, PAN, CIN, and Indian State Codes** (e.g., `27` MH, `29` KA), and includes a **GST Output Tax Liability (IGST/CGST/SGST)** ledger head in the seeded Chart of Accounts. Automated GST Tax Invoice PDFs and GSTR-1/3B filing exports are available as optional custom add-ons.

**4. Do our CNC operators need expensive tablets or PCs for the Shop-Floor Machine Terminal?**  
No. `thrumble.manufacturer` is a lightweight web application built with Blade, Livewire, and Tailwind CSS—it runs smoothly in any modern browser on low-cost Android tablets, rugged floor kiosks, or standard office desktops.

**5. Can we connect live CNC PLC/MQTT sensors or export directly to Tally?**  
In the core release, machine telemetry (`spindle_load`, `coolant_pressure`, `tool_life`) and accounting journals are stored and updated within the web application without out-of-the-box PLC/MQTT ingestion or Tally XML export. Both **Tally/PDF/Excel export packs** and **custom PLC/API integrations** can be scoped cleanly via our Add-Ons & Custom Engineering sprints in Section 5.
