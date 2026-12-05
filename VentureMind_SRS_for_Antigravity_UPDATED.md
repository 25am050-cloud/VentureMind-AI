# VentureMind AI — Software Requirements Specification (SRS) and Build Brief

**Product:** VentureMind AI – Startup Validation, Market Simulation and Live Business Alert Platform
**Context:** 24-hour hackathon. Track: FinTech & Business Innovation, PS-FIN-02 "AI-Powered Startup Validation & Market Simulation Engine".
**Version:** 1.0 (3 Dec 2026)

---

## 0. INSTRUCTIONS TO THE AI AGENT (READ FIRST)

You are the lead engineer building this product for a student/hackathon team whose members are **beginners**. Read this whole document before writing code.

### 0.1 Input files you will receive
| File | How to use it |
|---|---|
| This SRS | The single source of truth for scope. |
| `Startup_Validation_Business_Engine_Rule_Books.xlsx` | The rule book. It must be **imported into MySQL** by a script (Section 7). Copy it to `/data/rulebook.xlsx` in the repo. |
| `UI-Details.docx` (if provided) | Image-generation prompts describing the intended screens. Use as a **visual reference only**. Where it conflicts with this SRS, this SRS wins. |
| `FORM_PROMPT.docx` (if provided) | Detailed spec of the entry form. Its content is already merged into Section 6 of this SRS. |

### 0.2 What you must deliver
1. A **working application** (backend, frontend, MySQL database, seed data) that follows this SRS.
2. A file named **`INSTRUCTIONS.md`** — a beginner-friendly, step-by-step guide to set up, run, test and demo the project (full requirements in Section 15). The team will follow it phase by phase: **Database → Backend → Frontend → Two-laptop network → Email → Demo**.
3. `README.md`, `ASSUMPTIONS.md` (every assumption you made, one line each), `.env.example`, `schema.sql`, and the scripts listed in Section 14.

### 0.3 Working rules
- **Build a thin end-to-end slice first** (Milestone M1, Section 13), then widen. Do not build every screen before the first working flow exists.
- Follow the priority tags: **[P0] must**, **[P1] should**, **[P2] could**. Never spend time on P2 before all P0 and P1 work.
- Do **not** build anything listed in Section 3.2 (Out of scope), except the stubs described there.
- Do **not** ask the team questions unless you are fully blocked. Make a sensible assumption, record it in `ASSUMPTIONS.md`, and continue.
- Never hard-code fake simulation results. All simulation numbers must come from the real Monte Carlo engine. A clearly labelled **Demo Data** button that submits sample *inputs* is allowed.
- Write simple, well-commented code. Prefer clarity over cleverness. Beginners must be able to read it.
- After each phase: run the app/tests, fix errors, and tell the team in plain language what works and how to verify it.
- All money is in **Indian Rupees (₹)**, formatted with Indian digit grouping (e.g., ₹18,50,000).
- Show this sentence wherever simulation results appear: **"These results are estimates based on the inputs and assumptions provided. They are not guarantees."**

---

## 1. PURPOSE AND VISION

Entrepreneurs invest money in ideas without knowing the demand, costs, competition or risk. VentureMind AI lets a founder:

1. Describe a business (company setup).
2. Feed it business data (an **Entry Form**, which can be submitted from a **separate laptop**).
3. Run a **Monte Carlo simulation** to see best, expected and worst outcomes, break-even timing, probability of loss and key risks.
4. Get **live alerts** (in-app and by email) produced by a **Business Rules Engine (BRE)** that is driven by a **rule book stored in the database**.
5. Get **AI guidance** (an auto-generated prompt for ChatGPT or another AI) and **web references** for further research.

The core idea: **the rule book drives everything**, like a real, successful business that runs on rules. Rules can be **added** (government rules, company rules) but the **mandatory rules cannot be removed**.

---

## 2. SYSTEM OVERVIEW — THE TWO-LAPTOP MODEL

```
 LAPTOP A  (Entry / Test laptop)                 LAPTOP B  (Master laptop)
 ┌────────────────────────────┐                 ┌─────────────────────────────────────────┐
 │ Browser → http://<B-IP>:8000/entry            │  FastAPI backend (port 8000)            │
 │ "Business Simulation –     │  ── HTTP/JSON ─▶ │  + MySQL database                       │
 │  Input Form"               │                 │  + Rules Engine (BRE) + Monte Carlo     │
 │ (Team A/B/C/D enters data) │                 │  + Email sender (SMTP)                  │
 └────────────────────────────┘                 │  Browser → http://localhost:8000        │
                                                │  Master Dashboard (live alerts, sim)    │
                                                └─────────────────────────────────────────┘
```

- One backend and one database, on Laptop B. Laptop A only needs a browser and the same Wi-Fi/hotspot.
- The **same frontend codebase** has two entry areas: `/` (master dashboard) and `/entry` (standalone test form on the separate test laptop). The master app does not contain an Update Centre or embedded entry form.
- The production frontend build is **served by the backend** so only **one port (8000)** is needed.
- The master dashboard shows the selected company's latest data and alerts **live** (polling every 3 seconds, **[P0]**; Server-Sent Events **[P2]**). Company data is isolated by company ID.

---

## 3. SCOPE

### 3.1 In scope
Multi-company management with company setup cards and progress; company-specific data and simulations; validation; automatic calculations; rule book in database; rules engine with severity and priority; Monte Carlo simulation; risk and viability scoring; alerts (in-app and email); optional AI guidance and web references in the Simulation Centre; rule book settings page; simple reports view; sample/demo data; step-by-step instructions.

### 3.2 Out of scope (build only the stub described)
| Feature | Stub to build |
|---|---|
| Employee CSV import, groups, permissions | A "Team & Attendance" card with 4 simple fields only. Settings page shows "Employees & Permissions — coming soon" (disabled). |
| Separate Bills / Daily report pages | None. These data live inside the entry form tabs. |
| Login/signup, multi-user roles | None. Use a shared API key (Section 9.1). |
| Real legal advice, tax filing | Legal rules are shown as **advisory only** (Section 7.4). |
| Fraud detection, graph networks | None. |
| Mobile apps | Desktop-first responsive web only. |
| Sidebar items without a screen (Competitor Analysis, Financial Analysis, Risk Analysis, Market Research pages) | Show them **greyed out with a "Coming soon" tag**, or omit them. No broken links. |

---

## 4. USERS

| User | Description | Main actions |
|---|---|---|
| **Founder / Master user** | Owns one or more business ideas | Create, select and manage companies; edit company data; view company-specific simulations and alerts; manage rule book; open optional AI/web guidance |
| **Judge / Evaluator** | Watches the demo | Sees company-specific simulation results and alerts |

---

## 5. TECHNOLOGY STACK (FIXED — do not change)

| Layer | Choice | Reason |
|---|---|---|
| Database | **MySQL 8** | Required by the problem statement |
| Backend | **Python 3.11+, FastAPI, SQLAlchemy 2, Pydantic v2, PyMySQL** | Simple, auto API docs at `/docs` |
| Simulation | **NumPy** (vectorised, 10,000 paths in about 1–3 seconds) | Fast, easy |
| Rule book import | **openpyxl** + **pandas** | Read the Excel file |
| Email | Python **`smtplib`** (STARTTLS), configured from `.env` | Team has used it before |
| Frontend | **React + Vite + TypeScript + Tailwind CSS + Lucide icons + Recharts** (SPA) | Modern, quick |
| API style | REST + JSON, OpenAPI docs | Required "API" |
| Config | `.env` file; no secrets in code | Safety |

Project layout (create exactly):
```
venturemind/
├─ INSTRUCTIONS.md  README.md  ASSUMPTIONS.md  .env.example
├─ data/rulebook.xlsx
├─ db/schema.sql  db/seed_demo.sql
├─ backend/
│  ├─ app/main.py  config.py  database.py  models.py  schemas.py
│  ├─ app/routers/ (companies.py entries.py simulation.py rules.py alerts.py settings.py ai.py)
│  ├─ app/services/ (rules_engine.py monte_carlo.py scoring.py alerts_service.py email_service.py prompt_builder.py calc.py)
│  ├─ app/config/ (form_schema.json field_mapping.json implemented_rules.json)
│  ├─ scripts/import_rulebook.py  scripts/seed_demo.py  scripts/send_test_email.py
│  ├─ tests/
│  └─ requirements.txt
└─ frontend/ (Vite React TS app; src/pages src/components src/api src/types)
```

---

## 6. THE ENTRY FORM — "Business Simulation – Input Form" [P0]

Subtitle: *"Enter your business data to simulate future performance, forecast revenue, and analyze profitability under uncertainty."*

### 6.1 Rules
- The form is **schema-driven**: the field list lives in `backend/app/config/form_schema.json`, served at `GET /api/form-schema`, and the frontend renders it. If organisers change fields later, the team edits the JSON only.
- Each field has: `key, label, section, type (int|currency|percent|rating|text|select|date), unit, required, min, max, helper, options`.
- Required fields have a red `*`. Optional fields can stay empty. **Empty optional fields are sent as `null` (omitted), never as 0.**
- Validation runs in the **frontend and again in the backend** (same rules, Section 6.4).
- Sections are collapsible cards with a number, icon, title, helper text, and "Required"/"Optional" labels.
- The primary button **"Run Monte Carlo Simulation"** is disabled until all required fields are valid. Show a list of missing/invalid required fields when the user tries to submit. Highlight **only** invalid required fields.
- Secondary buttons: **Reset Form**, **Save as Draft** (stores in browser memory only; no localStorage dependency required [P2]).
- While submitting show: *"Preparing your business simulation..."*; prevent double submission; then show a success message and, on the master dashboard, the new entry and alerts appear live.
- Entry laptop screen also shows a small **"Live result"** panel after submission: viability score, top 3 alerts. [P1]

### 6.2 Field definitions
Mandatory fields are marked **\***. Keys are used in the database and API.

**Section 1 — Team & Business**
| Key | Label | Type | Notes |
|---|---|---|---|
| `team`* | Team Selection | select | Team A, Team B, Team C, Team D. Each team maps to one company (auto-created on first entry). |
| `business_name` | Business Name | text | optional |
| `industry` | Industry | select | Food & Beverage, Retail, Manufacturing, E-commerce, Services, Other |
| `period_type`* | Reporting period | select | Daily / Weekly / Monthly (default Monthly) — pre-filled |
| `period_start`*, `period_end`* | Period dates | date | pre-filled; end ≥ start; not in the future; length must match `period_type` loosely (warning, not error) |

**Section 2 — Sales & Revenue**
`units_sold`* (int ≥0) · `sales_revenue`* (₹) · `avg_selling_price` (auto: revenue ÷ units; read-only; if units = 0 show "—") · `orders_received` (int) · `orders_cancelled` (int) · `orders_returned` (int) · `discount_pct` (0–100) · `revenue_online` (₹) · `revenue_offline` (₹)

**Section 3 — Customer Demand**
`current_demand`* (orders/units per period) · `expected_demand`* · `customer_enquiries` · `new_customers` · `repeat_customers` · `avg_orders_per_customer` · `retention_rate_pct` (0–100) · `complaints` (int) · `satisfaction_score` (0–10)

**Section 4 — Inventory & Supply** (all optional; helper text: *"Inventory and supplier data help estimate fluctuations in production costs and supply-chain risk."*)
`raw_material_purchased_qty` · `purchase_cost` (₹) · `inventory_value` (₹) · `stock_consumed_qty` · `stock_wasted_qty` · `supplier_cost_change_pct` (can be negative, −100 to 500) · `supplier_delay_days` (int) · `stock_shortage_qty` · `expected_raw_material_cost` (₹)

**Section 5 — Operational Expenses**
`fixed_costs`* (₹) · `variable_costs`* (₹) · optional breakdown: `salaries` · `rent` · `utilities` · `delivery_expenses` · `packaging_costs` · `maintenance` · `other_opex`
- Fixed breakdown = salaries + rent + utilities + maintenance + other_opex. Variable breakdown = delivery_expenses + packaging_costs.
- When breakdown values are entered, **auto-fill** the total *unless the user typed a total manually*. If a manual total is **less than** its breakdown sum, show an inline warning (not a block).
- Helper: *"Do not include marketing here. Enter marketing in Section 6."*

**Section 6 — Marketing** (all optional; helper: *"Marketing data helps estimate the effect of campaigns on customer acquisition and future revenue."*)
`marketing_spend` (₹) · `social_ads_cost` · `influencer_cost` · `promo_discounts` · `campaigns_count` (int) · `customers_from_campaigns` (int) · `campaign_conversion_pct` (0–100)

**Section 7 — Pricing** (helper: *"Pricing information helps analyze strategies and their effect on revenue, profit and demand."*)
`current_price`* (₹) · `production_cost_per_unit`* (₹) · `previous_price` · `proposed_price` · `competitor_avg_price` · (uses `discount_pct` from Section 2; do not duplicate)

**Mandatory list (11):** `team, period_type, period_start, period_end, units_sold, sales_revenue, current_demand, expected_demand, fixed_costs, variable_costs, current_price, production_cost_per_unit`. (Period fields are pre-filled so users normally fill 8.)

### 6.3 Automatic calculations (shown as read-only summary, also stored)
- Average Selling Price = sales_revenue ÷ units_sold (guard zero).
- Total Expenses = fixed_costs + variable_costs + marketing_spend.
- Profit per Unit = current_price − production_cost_per_unit.
- Estimated Profit = sales_revenue − Total Expenses.
- Profit Margin % = Estimated Profit ÷ sales_revenue × 100 (guard zero).
- Estimated Cost of Goods = units_sold × production_cost_per_unit.
- Calculated values **must not conflict** with typed values; show an inline warning when `avg_selling_price` differs from `current_price` by more than 25%.

### 6.4 Validation rules
1. Required fields not empty. 2. No negative numbers (except `supplier_cost_change_pct`). 3. Percentages 0–100 (`satisfaction_score` 0–10). 4. Counts are whole numbers. 5. `orders_cancelled + orders_returned ≤ orders_received` when all provided. 6. `sales_revenue` vs `units_sold × current_price`: warn if they differ by >30% (warning only). 7. `revenue_online + revenue_offline ≤ sales_revenue × 1.01` when provided. 8. `period_end ≥ period_start`. 9. Division by zero is always guarded. 10. Optional empty fields never produce errors.
Backend returns HTTP 422 with `{field, message}` for each error and separately a `warnings` list.

### 6.5 Period normalisation
The engine works in **monthly** values. On save, store a `normalisation_factor`: Daily = 30, Weekly = 4.33, Monthly = 1. All *monthly-flow* values (revenue, units, expenses, demand) are multiplied by this factor for simulation and rules. Percentages and per-unit values are not scaled.

---

## 7. THE RULE BOOK AND BUSINESS RULES ENGINE (BRE) [P0]

### 7.1 Source and import
The Excel rule book (`data/rulebook.xlsx`) contains these sheets that matter:

| Sheet | Becomes DB table | Key columns |
|---|---|---|
| `COMMON_RULE_MASTER` (~157 rules) | `rules` | Rule ID, Rule Name, Rule Category, Rule Authority, Required Application Inputs, Formula ID, Formula / Evaluation Logic, Direction (min/max), Thresholds WARNING / HIGH / CRITICAL (unit), Notification Message Template, Recommended Corrective Action, Financial Impact, Operational Impact, Applies To (Goods/Service/All) |
| `NOTIFICATION_MATRIX` | `notification_templates` | Rule ID, Severity, Notification Title, Notification Message, Display Conditions |
| `FORMULA_LIBRARY` | `formulas` | Formula ID, Name, Mathematical Expression, Variable Definitions, Implementation Notes |
| `MONTE_CARLO_VARIABLES` | `mc_variables` | Variable ID, Name, Probability Distribution, Distribution Parameters, Minimum/Maximum Value, Correlation, Related Rule IDs |
| `REGULATORY_COMPLIANCE`, `GST_RULE_MASTER` | `rules` (type = legal, **advisory**) | Rule ID, Regulation/Rule Name, Severity, Verification Status, Official Source URL |
| `SECTOR_REGISTER` + sector sheets `S32`, `S33`, `S34`, `S38`, `S30` | `sectors`, `rules` (type = sector) | Sector rows with Section = rules (skip "A. Sector Profile" rows, store the profile text in `sectors`) |
| `RULE_ASSUMPTIONS_AND_BENCHMARKS` | `rule_assumptions` | Assumption ID, Rule ID, Value, Configurable? |
| `README_AND_INSTRUCTIONS` | (read for the viability weights, Section 8.6) | — |

Do **not** import the other 51 sector sheets. Make the importer accept a `--sectors` argument so more can be added later (default: `S30,S32,S33,S34,S38`).

Industry → sector mapping (form `industry` → sector): Food & Beverage → S34, Retail → S32, Manufacturing → S33, E-commerce → S38, Services → S30, Other → common rules only. Add a note in `ASSUMPTIONS.md`: "GST classification of sectors is **not** applied automatically."

Write `scripts/import_rulebook.py`. It must: be re-runnable (upsert by Rule ID); print a summary (rules per category, per authority, per type); parse the **thresholds text** (e.g. `"90 / 75 / 50 (%)"` → warning=90, high=75, critical=50, unit="%") and the **Direction** (`min` = bad when value is **below** threshold, `max` = bad when **above**); store unparseable rows with `parse_status='manual'` and list them in the summary; never crash on a bad row.

### 7.2 Rule record (table `rules`)
`rule_id (PK) · name · type (common|sector|legal|government|company) · category · authority_text · authority_type (government|company|internal) · sector_id (null = all) · applies_to · required_inputs (JSON list) · formula_id · formula_text · direction · thr_warning · thr_high · thr_critical · unit · message_template · corrective_action · financial_impact · operational_impact · field_link_key · is_mandatory (bool) · is_active (bool) · verification_status · source_url · effective_date · version · parse_status · created_by`

### 7.3 Mandatory vs added rules (key requirement)
- Every rule imported from the Excel is **`is_mandatory = true`**: **it cannot be deleted or deactivated** (API returns 403; UI shows a lock icon and no delete button).
- For mandatory **internal-assumption** rules, thresholds **may be edited** (the book calls them configurable); the original values are kept in `rule_assumptions` and a "Reset to default" button restores them.
- Mandatory **legal** rules (`authority_type = government`, imported from REGULATORY/GST sheets) are **read-only**.
- Users can **add** rules of type `government` or `company` (Section 7.5). Added rules **can** be edited, deactivated and deleted.

### 7.4 Legal rules are advisory [P0]
- Show legal/GST rules in the rule book page with their **Verification Status** and **Source URL**.
- Show a banner: *"Legal and GST information is for awareness only and may need verification by a compliance professional."*
- Legal rules are **not evaluated** in v1 (no GSTIN or licence fields), except the optional P2 compliance checklist. Never claim a violation when data is missing.

### 7.5 Adding a rule (Settings → Rule Book → "Add Rule") [P0]
Form fields: Rule name · Rule type (Government rule / Company rule) · Category · Input field (dropdown of calculable metrics, Section 7.7) · Direction (alert when value is above / below) · Warning / High / Critical thresholds · Unit (auto from metric) · Alert message (supports `{actual}`, `{threshold}`, `{severity}`) · Corrective action · Priority boost (0–3). Validate that thresholds are ordered correctly for the direction. A new rule is active immediately and is evaluated on the next entry/simulation.

### 7.6 Evaluation
For each new entry, the engine:
1. **Normalises** the entry to monthly values (6.5) and builds a **metric dictionary** (Section 7.7) from the entry plus the company setup.
2. For every **active** rule in scope (common + the company's sector + added rules): if all required metrics exist → compute the value with the implemented formula → compare with thresholds by `direction` → status `NORMAL | WARNING | HIGH | CRITICAL` (**highest applicable severity wins**).
3. If any required metric is missing → status **`INSUFFICIENT_INFORMATION`** (no alert, shown greyed in the rule list).
4. If the rule exists but its formula is not implemented → status **`NOT_EVALUATED`** (shown as "formula pending"). Never fake a result.
5. Store one row per rule per entry in `rule_evaluations` (entry_id, rule_id, status, severity, actual_value, threshold_hit, message).
6. For every WARNING/HIGH/CRITICAL result create an **alert** (Section 10).

### 7.7 Implemented rules and the metric dictionary [P0]
Implement the formulas below in `services/rules_engine.py` as small, separate, tested Python functions registered by `Formula ID`/`Rule ID` in `config/implemented_rules.json`. **Target: at least 25 rules.** Take exact formulas from `FORMULA_LIBRARY`; use the ones whose inputs exist:

`CMN-FIN-002, 003, 004, 005, 006, 007, 008, 009, 010, 011` · `CMN-PRC-001, 002, 003, 006, 008` · `CMN-CST-003, 004, 005, 012` · `CMN-CSH-011, 012` (simulation-based) · `CMN-MKT-001, 002, 006/005 (retention), 009 (CSAT: score×10 → %), 010` · `CMN-INV-009/011 (waste), 002 (shortage)` · `CMN-WRK-002` · `CMN-RSK-001, 002` (simulation-based) · `CMN-FIN-023` (simulation-based)

**Metric dictionary** (monthly, ₹ unless stated). Build it in `services/calc.py` and document each line:
```
gross_revenue        = sales_revenue × factor
units                = units_sold × factor
returns_value        = orders_returned × avg_selling_price × factor   (if orders_returned given)
discounts_value      = gross_revenue × discount_pct/100               (if discount_pct given)
net_revenue          = gross_revenue − returns_value − discounts_value (missing parts count as 0 only if at least one is given; else = gross_revenue)
cogs                 = units × production_cost_per_unit
gross_profit         = net_revenue − cogs
fixed_costs          = fixed_costs × factor
variable_costs       = variable_costs × factor
marketing            = marketing_spend × factor
opex                 = fixed_costs + marketing
operating_profit     = gross_profit − opex
net_profit           = net_revenue − variable_costs − fixed_costs − marketing   (tax and interest are ignored; state this in the UI)
contribution_per_unit= current_price − variable_cost_per_unit
variable_cost_per_unit = variable_costs ÷ units_sold if both exist, else production_cost_per_unit
break_even_units     = (fixed_costs + marketing) ÷ contribution_per_unit
margin_of_safety_pct = (expected_units − break_even_units) ÷ expected_units × 100   (expected_units = expected_demand × factor)
competitor_gap_pct   = (current_price − competitor_avg_price) ÷ competitor_avg_price × 100
salary_share_pct, rent_share_pct, utilities_share_pct, marketing_share_pct = item ÷ net_revenue × 100
cac                  = marketing ÷ new_customers
retention_pct, complaint_pct = complaints ÷ orders_received × 100, csat_pct = satisfaction_score × 10
wastage_pct          = stock_wasted_qty ÷ raw_material_purchased_qty × 100
volume_attainment_pct= units ÷ expected_units × 100
roi_annualised_pct   = net_profit × 12 ÷ total_investment × 100  (total_investment = company setup initial_capital)
```
Rule input names in the Excel use `_m` (₹ **million**). The engine must convert ₹ → million where the formula expects `_m`. Create `field_mapping.json` mapping *every* Excel input name you recognise (e.g. `gross_revenue_m`, `cogs_m`, `net_revenue_m`, `fixed_costs_m`, `selling_price`, `variable_cost_per_unit`, `competitor_avg_price`) to a metric above. Rules with unmapped inputs automatically become `INSUFFICIENT_INFORMATION`. Print a "coverage report" (rules evaluable / insufficient / formula pending) in the import and in `INSTRUCTIONS.md`.

### 7.8 Priority (the "B" in BRE) [P0]
Every alert gets `priority_score = severity_weight × authority_weight + priority_boost`:
- severity_weight: CRITICAL 4, HIGH 3, WARNING 2
- authority_weight: Government 3, Company 2, Internal assumption 1
Alerts are sorted by `priority_score` (desc), then newest. The dashboard shows the top alerts first.

---

## 8. MONTE CARLO SIMULATION ENGINE [P0]

### 8.1 Inputs (Simulation Centre parameters + latest entry + company setup)
| Parameter | Default | Control |
|---|---|---|
| Simulation period | 3 years (12/24/36 months) | dropdown 1/2/3 years |
| Number of simulations | 10,000 | number (1,000–50,000) |
| Annual growth rate | derived from entry: `(expected_demand ÷ current_demand − 1)`, capped −50%..+100%, as annualised guess; user can override | slider |
| Market uncertainty (demand CV) | 20% (from rule book default) | slider 5–60% |
| Customer demand multiplier | 100% | slider 50–150% |
| Marketing budget (₹/month) | entry `marketing_spend` | number |
| Supply cost change | 0% (+ `supplier_cost_change_pct`) | slider −30..+50% |
| **Competitor activity** (competitor price cut %) | 0% | slider 0–30% **(required by the problem statement)** |
| **Available capital** (₹) | company setup `initial_capital + funding` | number **(required by the problem statement)** |
| Selling price (₹) | entry `current_price` (or `proposed_price` if the user ticks "Use proposed price") | number |
| Random seed | optional | number (for repeatable demos) |

### 8.2 Model (per run `i`, month `t = 1..H`)
All random draws are vectorised arrays of shape `N × H`.
```
D_t   = D0 × (1+g)^(t/12) × demand_multiplier × marketing_factor × competitor_factor × S_t
        D0 = expected_demand per month; S_t ~ TruncatedNormal(mean 1, sd = market_uncertainty, 0.3, 1.7)
marketing_factor  = (marketing_param ÷ marketing_base)^0.15      (1 if base is 0)  — assumption, shown in UI
competitor_factor = (1 + gap)^(−1.2), gap = (price − competitor_price×(1−cut)) ÷ (competitor_price×(1−cut)); 1 if no competitor price
Capacity  = production capacity from company setup (units/month), else 1.5 × D0   — assumption
Units_t   = min(D_t, Capacity)
Price_t   = price × Lognormal(median 1, sigma_ln 0.08)
UnitCost_t= variable_cost_per_unit × (1+supply_change) × (1.003)^t × Lognormal(median 1, sigma_ln 0.10)
Revenue_t = Units_t × Price_t × (1 − discount_pct/100)
Variable_t= Units_t × UnitCost_t
Fixed_t   = fixed_costs × Lognormal(median 1, sigma_ln 0.05)
Marketing_t = marketing_param
Net_t     = Revenue_t − Variable_t − Fixed_t − Marketing_t
Cash_t    = Cash_{t−1} + Net_t ,  Cash_0 = available_capital
```
- Use the distributions named in `MONTE_CARLO_VARIABLES` where the sheet provides parameters (V-DEM truncated normal, V-PRICE lognormal, V-RMC lognormal, etc.). The simplified model above is the contract; document any difference in `ASSUMPTIONS.md`.
- Optional **[P2]** correlation between demand and price using a Gaussian copula (rule book: V-DEM vs V-PRICE ≈ −0.4).
- Show an **"Assumptions"** expandable panel in the UI listing every default above.

### 8.3 Outputs (store as JSON in `simulation_runs.results`)
1. **Forecast chart data:** per month, P10 / P50 / P90 of **cumulative revenue** → Worst / Expected / Best lines (Year-end values are labelled).
2. **Expected revenue (horizon)** = mean cumulative revenue.
3. **Modeled success probability** = share of runs where cumulative net profit > 0 **and** minimum cash ≥ 0.
4. **Probability of loss** = share of runs with cumulative net profit < 0.
5. **Maximum potential loss** = 5th percentile of the worst drawdown (min over months of `Cash_t − Cash_0`, shown as a positive ₹ number, 0 if none).
6. **Break-even:** `break_even_units/month` (deterministic) and **break-even/payback month** = median month where cumulative net cash flow ≥ startup cost (company setup `startup_cost`); show "Not reached within horizon" with the % of runs that never reach it.
7. **Insolvency risk** = share of runs where cash < 0 in any month; **cash runway** (months) median.
8. **P10/P50/P90** of net profit and closing cash.
9. **Failure risks and bottlenecks (text, generated from numbers):** e.g., "Cash runs out in {x}% of runs, typically in month {m}"; "Demand exceeds capacity in {y}% of months (capacity bottleneck)"; "Supplier cost increase above {z}% cuts profit by {w}%".
10. **Sensitivity [P1]:** one-at-a-time ±10% on demand, price, supply cost, marketing, competitor activity → effect on expected net profit → tornado bar chart.
11. **Scenario comparison:** Best / Expected / Worst for Revenue, Profit and Risk (tabs).

### 8.4 Rule evaluation inside the simulation [P1]
For rules marked "simulation-based" or whose metrics are computable per run, evaluate vectorised over the `N × H` arrays; a run's severity for a rule = the **worst severity reached in any month**. Report `runs_violated`, `total_runs`, `frequency_pct` (used by message templates `{runs_violated} {total_runs} {frequency_pct}`).

### 8.5 Risk assessment (four indicators)
| Indicator | Source | Colour |
|---|---|---|
| Market demand | P(demand < 70% of plan) (rule CMN-RSK-001) | green/yellow/red from rule thresholds |
| Competition | competitor price gap and competitor factor | from CMN-PRC-003 thresholds |
| Operational costs | COGS % and fixed-cost burden | from CMN-FIN-003/007 thresholds |
| Financial health | insolvency probability and runway | from CMN-CSH-012/011 thresholds |
Overall **risk % = 100 − viability score**. Classification: Low (<30), Moderate (30–60), High (>60).

### 8.6 Viability score (from the rule book README)
`Rule penalty = P(WARNING)×1 + P(HIGH)×3 + P(CRITICAL)×8` where `P(·)` = share of runs whose worst severity for that rule is that level (for non-simulated rules, use 0 or 1).
`Category penalty = mean(rule penalties in category) ÷ 8` (value 0..1).
`Viability = 100 × (1 − Σ category_weight × category_penalty)` using weights: Cash 0.20, Financial 0.18, Sector-specific 0.12, Risk 0.10, Pricing 0.08, Cost 0.08, Operations 0.07, Marketing 0.07, Workforce 0.05, Inventory 0.03, Growth 0.02. Map the sheet's category names (Financial Management, Pricing and Revenue, Cost and Expense, Cash Flow and Survival, Inventory and Resource, Employee and Workforce, Operational Efficiency, Marketing and Customer, Risk Management) to these weights; **skip categories with no evaluated rules and re-normalise the remaining weights**. Show the breakdown per category. Label: "Default weights — configurable assumptions."

### 8.7 Performance and honesty
Simulation of 10,000 runs × 36 months must finish within **5 seconds** on a normal laptop. Show a progress/loading state. Show the disclaimer sentence from 0.3.

---

## 9. API SPECIFICATION [P0]

Base URL `/api`. JSON in/out. Auto-docs at `/docs`.

### 9.1 Security
- Header `X-API-Key` required for all write endpoints (`POST/PUT/DELETE`). The key is set in `.env` (`API_KEY`). The entry form page gets the key from a small config JSON `/api/public-config` **or** is entered once in the form footer ("Connect to master"). Keep it simple and documented.
- CORS: allow origins from `.env` (`ALLOWED_ORIGINS`, default `*` in dev for LAN use).
- Validate and sanitise all inputs. Use parameterised SQL through SQLAlchemy.

### 9.2 Endpoints
| Method & path | Purpose |
|---|---|
| `GET /api/health` | Health check (also DB check) |
| `GET /api/form-schema` | Entry form definition (Section 6) |
| `POST /api/entries` | Submit an entry (full JSON). Validates, saves, auto-creates the team's company if needed, runs rules, creates alerts, **optionally** triggers a simulation (`?run_simulation=true` default true), sends emails. Returns `{entry_id, warnings, derived, alerts, simulation_id?, viability?}` |
| `GET /api/entries?company_id=&limit=` | List entries |
| `GET /api/companies` · `POST /api/companies` · `GET/PUT /api/companies/{id}` | List, create, view and update multiple companies |
| `GET/PUT /api/companies/{id}/setup` | Company setup cards (JSON per card) and progress %; includes `company_state` (`pre_launch` or `launched`) |
| `POST /api/simulations` | Run a simulation `{company_id, params}` for the explicitly selected company → results |
| `GET /api/simulations/{id}` · `GET /api/companies/{id}/simulations/latest` | Fetch results for the specified company |
| `GET /api/alerts?company_id=&since=&status=` | Alerts sorted by priority; `since` supports live polling |
| `POST /api/alerts/{id}/read` · `POST /api/alerts/read-all` | Mark read |
| `GET /api/rules?type=&category=&authority=&q=` | Rule list |
| `POST /api/rules` | Add government/company rule |
| `PUT /api/rules/{rule_id}` | Edit (mutable fields only) |
| `POST /api/rules/{rule_id}/reset` | Reset thresholds to default |
| `DELETE /api/rules/{rule_id}` | Delete — **403 if `is_mandatory`** |
| `GET /api/rules/coverage` | How many rules are evaluable / insufficient / pending |
| `GET /api/settings` · `PUT /api/settings` | Email recipients, alert email threshold, AI links |
| `POST /api/settings/test-email` | Send a test email |
| `POST /api/ai/prompt` | Build the AI prompt `{company_id, simulation_id}` → `{prompt}` |
| `GET /api/ai/web-references?company_id=` | Returns web search links (Section 11.2) |
| `POST /api/demo/entry` | Submit a built-in sample entry (demo helper) |

Error format: `{"error": "...", "fields": [{"field": "...", "message": "..."}]}`.

---

## 10. ALERTS AND EMAIL [P0]

### 10.1 Alert record (`alerts`)
`id, company_id, entry_id, simulation_id, rule_id, severity, title, message, financial_impact, operational_impact, corrective_action, field_link, authority_type, priority_score, status (new|read), email_sent_at, created_at`

- `title` and `message` come from `notification_templates`/rule message templates with placeholders filled ({severity},{actual},{threshold},{difference},{runs_violated},{total_runs},{frequency_pct}).
- **De-duplication:** one alert per (company, rule, severity) per entry. A newer entry for the same company marks older alerts of the same rule as superseded (hidden from the active list but kept in history).
- **`field_link`** = a link that opens the exact place to fix the problem, e.g. `/entry?focus=fixed_costs` (entry form field) or `/company/{id}/setup?card=financial&field=monthly_expenses`. Each rule's `required_inputs` map to a form-field key through `field_mapping.json`.

### 10.2 In-app alerts [P0]
- Bell icon with unread count in the header; an **Alerts panel** with filters (severity, authority) and colour badges (WARNING yellow, HIGH orange, CRITICAL red).
- A **toast/banner** appears on the master dashboard within about 3 seconds of a new entry arriving (polling).
- Each alert card shows: title, message, why it matters, recommended action, and a **"Go to field"** button.

### 10.3 Email alerts [P0]
- Python `smtplib` with STARTTLS; settings from `.env`: `SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD, SMTP_FROM, ALERT_EMAIL_TO`.
- Send **one summary email per entry** (not one per alert) containing: company, viability score, counts by severity, top 5 alerts (title, message, action), and a link back to the dashboard. Only include alerts at or above `email_min_severity` (default HIGH, configurable in Settings).
- Send in a **background task** so the API response is not delayed. If sending fails: log it, store `email_error`, **never crash** the request, and show "Email not sent — see log" in the Settings page.
- Provide `scripts/send_test_email.py` and the **"Send test email"** button.
- If SMTP is not configured, the app works normally and shows "Email disabled" in Settings.

---

## 11. AI SUGGESTIONS — OPTIONAL GUIDANCE AND WEB REFERENCES [P0]

AI guidance and web references are available only inside the **AI Suggestions** panel at the bottom-left of the Simulation Centre (Section 12.3 C). The panel is collapsed by default and is opened only by an explicit user action.

- **Never show an automatic modal or popup** when a simulation completes, when the dashboard loads, or when the user clicks **Run Simulation**.
- When a simulation completes, remain in the Simulation Centre and display the simulation results and map. Do not redirect the user to an AI suggestion dialog.
- When the user opens AI Suggestions, show the following content:

**AI Business Guidance**
1. Button **"✦ Generate AI Prompt ➔"** → calls `POST /api/ai/prompt`.
2. **"Your Prompt Preview"** box (light blue) with an **Edit ✎** action — an editable textarea. Placeholder: *"A detailed prompt will appear here after generation..."*
3. Separate button **"Open ChatGPT ↗"** placed **below** the preview. Behaviour: copy the (possibly edited) prompt to the clipboard, show "Prompt copied", then open the chosen AI site in a new tab. Also try the URL parameter form (`https://chatgpt.com/?q=<encoded prompt>`) when the prompt is shorter than 1,800 characters; otherwise open the plain site. A small dropdown lets the user pick the AI: ChatGPT, Gemini, Claude, **IdeaBuddy/Other (URL from Settings)**.
Do not merge the two buttons. Do not put "Open ChatGPT" above the preview.

**Market Research**
Button **"🔍 Explore Web References ↗"** → opens a small list of ready-made **web search links** (new tab) built from the selected company's industry, location, product and competitor names: competitors, similar business models, industry reports, market trends, startup case studies, regulations. No paid API is required; links are plain Google search URLs. [P0]

### 11.1 Prompt builder (`services/prompt_builder.py`)
A plain template (no AI call needed) that inserts: company name, industry, location, target customers, price and costs, key entry numbers, simulation results (expected revenue, success probability, probability of loss, max loss, break-even, viability score, top risks and top 5 alerts with actions), and the closing ask: *"Act as a startup advisor. Review this simulation, challenge the assumptions, and give me a prioritised 90-day action plan, pricing suggestions, cost-reduction ideas, and the top 5 risks with mitigations. Explain in simple language."* Keep the prompt under 3,500 characters.

### 11.2 Web reference links
Return 6 items `{label, url}`: Competitors; Similar business models; Industry reports; Market trends; Startup case studies; Regulations/licences for the industry in India. URLs are `https://www.google.com/search?q=` + the encoded query.

---

## 12. USER INTERFACE SPECIFICATION

### 12.1 Design system (use one consistent look; product name **VentureMind AI**)
| Token | Value |
|---|---|
| Sidebar | Dark navy `#0B1F3A`, white text/icons |
| Page background | `#F5F8FD` (very light blue-grey); cards white |
| Primary | Royal blue `#2563EB` (buttons, selected tabs) |
| Accent | Teal `#0D9488` (market research) |
| Success / Warning / High / Critical | `#16A34A` / `#EAB308` / `#F97316` / `#DC2626` |
| Text | Navy `#0F172A`; muted `#64748B` |
| Cards | Radius 12–16 px, thin `#DBE7F5` border, soft shadow |
| Font | Inter (fallback system sans) |
| Style | Clean, spacious, enterprise SaaS (Stripe/Linear feel). No glassmorphism, no heavy gradients, no decorative animations, no crowded layouts. |

### 12.2 Navigation (left sidebar)
Logo "VentureMind AI — Startup Intelligence Platform" · **Dashboard** · **Company Setup** · **Simulation Centre** · **Alerts** (badge) · **Reports** · **Settings & Rule Book** · and greyed "Coming soon" items per Section 3.2. The **Update Centre is removed**; do not render an Update Centre navigation item, page, embedded entry form, or update-sender control. Header: searchable company selector with the ability to create a company, switch the active company, and open that company's details; user avatar; bell with unread count.

### 12.3 Screens

**A. Dashboard [P0].** Title + short "what to do next" suggestion message (e.g., "Complete Financial Details to unlock simulation"). Overall **Company Setup Progress** (% and bar). Row of KPI cards from the selected company's latest data (Latest Sales, Expenses, Estimated Profit, Viability score, Open alerts). **Top alerts** list (priority order) and **Run Simulation** button. Clicking **Run Simulation** must navigate directly to the **Simulation Centre** for the currently selected company, display its map immediately, and show the simulation workspace. It must not open, trigger, or display AI Suggestions or any AI popup. "Live" indicator (green dot) showing last refresh.

**B. Company Setup — six cards [P0]** in a two-column grid. Each card: icon, title, short description, **completion % + progress bar**, status (*Completed* green / *Details Pending* amber), and an **"Edit / Open Card"** button. Clicking opens a **large overlay panel** with labelled fields, **Save Details** and **Close**. The **Save button is disabled until all required fields of that card are valid**; after saving, the card's % updates and a level indicator at the bottom of the card fills.

| Card | Fields (★ = required for 100%) |
|---|---|
| Company Details | name★, industry★, location★, business model★ (B2C/B2B/Both), **company state★ (dropdown: Pre-launch / Launched)**, product description, target customers |
| Financial Details | initial_capital★, funding, startup_cost★, marketing_budget★, monthly_expenses★ |
| Market Research | target_customers★, average_order_value★, target_market, **competitors (list of name + average price)★ at least 1** |
| Operations | daily_orders★, production_capacity (units/month)★, suppliers, delivery_capacity |
| Inventory | product_name★, available_stock★, reorder_level★, unit_cost★ |
| Team & Attendance (stub) | total_employees★, required_employees★, shifts, attendance_pct |

Progress % = (filled required fields ÷ total required fields) per card; overall = average. "Run Simulation" is enabled when **Company Details and Financial Details are 100%** and the selected company has sufficient company setup data to run the simulation. All setup data, entries, rules scoped to a company, alerts and simulation runs must be associated with the selected `company_id`; switching companies must load that company's data only. The user can create multiple companies, edit each company's details whenever required, and switch between them without overwriting another company's data. Persist company records and setup data in the backend/database; do not implement the company selector as a frontend-only fixed name.

**C. Simulation Centre [P0].** Opening this page must immediately display the selected company's **map** as the primary/top visual, alongside the Simulation Centre workspace. Show the selected company's saved location as the company marker. Any additional market/risk markers or map overlays must be based only on actual company or simulation data; do not invent locations or results. Left: **Simulation Parameters** card (Section 8.1) + **Run Simulation** button. Right/below: **Financial Forecast** line chart (Best blue, Expected green, Worst orange; Year 1–3 labels; gridlines; legend; end-values). Below: **Results card** with 3 big metrics (Expected Revenue, Modeled Success Probability, Maximum Potential Loss) + break-even line. **Risk Assessment** card (circular gauge, Low/Moderate/High, 4 indicators with traffic-light dots). **Key Insights** card (generated from numbers, 4–6 items, coloured icons). **Scenario Comparison** with tabs Revenue / Profit / Risk and an **Export Report** button [P1]. Place **AI Suggestions** in a compact, collapsed-by-default panel at the **bottom-left** of the Simulation Centre. The user can open it when desired. It must not open automatically on page load or when Run Simulation is clicked. When opened, it may show the AI prompt preview and the market-research web references described in Section 11.

**D. Alerts page [P0].** Table/cards with filters; "Go to field" links; mark as read.

**E. Settings & Rule Book [P0].** Tabs: **Rule Book** (searchable table, filters by type/category/authority/severity, lock icon on mandatory rules, "Add Rule" form, Edit/Reset/Delete rules as allowed, coverage counts), **Notifications** (recipient email, minimum severity for email, Send test email), **AI & Links** (default AI, IdeaBuddy URL), **Employees & Permissions (coming soon, disabled)**.

**F. Reports [P1].** Simple page: four KPI cards from real data and a "Download Report" button generating a **printable HTML/PDF** of the latest simulation (company summary, inputs, results, risk, alerts, assumptions, disclaimer). Friendly empty state when no data: *"No report data yet — submit an entry and run a simulation."*

### 12.4 UX rules
Plain-language labels; helper text under non-obvious fields; inline errors; loading spinners; empty states; no console errors; keyboard-friendly; works at 1366×768 and 1920×1080; usable on tablet width.

---

## 13. BUILD ORDER AND MILESTONES

**M0 — Setup (30–45 min):** repo, MySQL schema, `.env`, `requirements.txt`, FastAPI "health" endpoint, Vite app, DB connection works.
**M1 — Thin vertical slice (target: first 8–10 hours of the hackathon) [P0]:**
`import_rulebook.py` loads rules → `POST /api/entries` validates and saves → rules engine produces alerts → Monte Carlo runs → master dashboard shows alerts + chart → entry form works from a second device on the LAN.
**M2 — Product features [P0]:** Company Setup cards with progress; Simulation Centre complete with map and optional AI Suggestions panel; email alerts; Settings → Rule Book (add rule, mandatory lock).
**M3 — Polish [P1]:** sensitivity chart, report download, live entry result panel, nicer empty states, demo data button, tests.
**M4 — Demo hardening:** run the demo script (Section 15.4) three times; fix everything that breaks.

Priority summary — **P0:** Sections 6, 7 (7.1–7.8), 8.1–8.3, 8.5–8.7, 9, 10.1–10.3, 11, 12.3 A–F. **P1:** 8.4, sensitivity, live panel on entry laptop, reports/PDF, SSE. **P2:** copula correlations, legal compliance checklist, extra sectors, polish animations.

---

## 14. DATABASE AND SCRIPTS

### 14.1 Tables (create `db/schema.sql`; all with `id`/PK, `created_at`, `updated_at` where sensible; InnoDB, utf8mb4)
`companies` · `company_setup` (company_id, card_key, data JSON, completion_pct; Company Details data includes required `company_state` enum `pre_launch|launched`) · `business_entries` (company_id, team, period fields, normalisation_factor, `payload` JSON, plus typed columns for `units_sold, sales_revenue, fixed_costs, variable_costs, current_price, production_cost_per_unit, current_demand, expected_demand`) · `derived_metrics` (entry_id, JSON) · `sectors` · `rules` · `notification_templates` · `formulas` · `mc_variables` · `rule_assumptions` · `rule_evaluations` · `simulation_runs` (company_id, entry_id, params JSON, results JSON, viability, duration_ms) · `alerts` · `app_settings` (key, value) · `audit_log` (who/what: rule added/edited, entry received) [P1].
Indexes: alerts(company_id, status, created_at), rule_evaluations(entry_id), rules(type, category).

### 14.2 Scripts
- `scripts/import_rulebook.py` — Section 7.1.
- `scripts/seed_demo.py` — creates company **"QuickBite" (Food & Beverage, Team A)** with completed setup, and **3 entries**: (1) healthy, (2) rising raw-material cost and supplier delay, (3) a deliberately bad month (high COGS ratio, low demand, high fixed costs). The third should clearly trigger WARNING/HIGH/CRITICAL alerts and a lower viability score so the live demo is dramatic.
- `scripts/send_test_email.py` — sends a sample alert email.

---

## 15. `INSTRUCTIONS.md` — REQUIRED CONTENT (beginner-friendly)

Write it for a student who has **never** set up a full-stack project. Rules for writing it: short numbered steps; every command in a code block; say **what the screen/terminal should show** after each step; explain any term the first time (API, port, virtual environment, `.env`, CORS); give **both Windows and macOS/Linux** commands where they differ; end every phase with a **"✅ Checkpoint"** (a command or URL that proves the phase works) and a **"If something goes wrong"** list.

### 15.1 Required sections
**Phase 0 — Before you start.** Install and verify: Python 3.11+, Node.js 20+, MySQL 8 (+ MySQL Workbench optional), Git, VS Code. Version-check commands. A one-page explanation (with a simple text diagram) of how the pieces connect (browser → frontend → API → database).

**Phase 1 — Database.** Start MySQL; create database `venturemind`, a user and password; run `db/schema.sql`; run `import_rulebook.py`; verify with SQL queries (`SELECT COUNT(*) FROM rules;`, rules by category, mandatory count); read the coverage report; run `seed_demo.py`. Explain each table in one line.

**Phase 2 — Backend.** Create a virtual environment; install requirements; copy `.env.example` to `.env` and fill it (explain every variable); run the server; open `http://localhost:8000/docs`; test `GET /api/health`, `GET /api/form-schema`, and `POST /api/entries` using the `/docs` page **and** a `curl` example; run `pytest`. Explain the folders in plain words.

**Phase 3 — Frontend.** `npm install`; set the API URL; run in dev mode; open each page and what to check; build for production and see it served from port 8000; where to change colours/fonts.

**Phase 4 — Two-laptop connection.** Put both laptops on the same Wi-Fi **or a phone hotspot (recommended at venues because public Wi-Fi often blocks device-to-device traffic)**; find Laptop B's IP (Windows `ipconfig`, macOS/Linux `ifconfig`/`ip a`); allow port 8000 through the firewall; start the server with `--host 0.0.0.0`; open `http://<IP>:8000/entry` on Laptop A; submit an entry; watch the alert appear on Laptop B within seconds. Include a **connection troubleshooting table**.

**Phase 5 — Email setup.** How to get an SMTP login (e.g. a Gmail **App Password** or any provider), filling `.env`, using the test script and the **Send test email** button, what to do if the venue network blocks SMTP (the app keeps working; use the in-app alerts and show the email from a previous test).

**Phase 6 — Using the product.** Walk-through: create/select a company → complete the six setup cards → run a simulation → read the map and results → optionally open AI Suggestions → add a **government rule** and a **company rule** and see them fire → try to delete a mandatory rule (should be blocked).

**Phase 7 — Demo script (5 minutes).** Exact sequence and talking points, including the selected company's simulation and map, optional AI Suggestions opened by the user, and the rule book lock. Add a **backup plan** if the network or email fails.

**Phase 8 — If the problem statement changes.** How to (a) edit `form_schema.json` to add/remove fields, (b) add a rule in the UI or in the DB, (c) map a new input in `field_mapping.json`, (d) change simulation defaults, (e) re-run the importer.

**Appendix.** Troubleshooting table (MySQL won't start, access denied, port already in use, CORS error, module not found, blank page, Excel import errors, email not sending, simulation is slow); glossary; Git commands for saving work every hour; a **hackathon-day checklist** (charge laptops, hotspot, `.env` backup, database dump `mysqldump`, test email, demo data loaded).

### 15.2 Quality bar for the instructions
Test every command yourself before writing it. Do not assume prior knowledge. Do not skip "what you should see".

---

## 16. NON-FUNCTIONAL REQUIREMENTS

| Area | Requirement |
|---|---|
| Performance | Entry submit (without simulation) < 1 s; simulation 10,000×36 < 5 s; dashboard refresh via polling every 3 s without flicker |
| Reliability | One failing component (email, a single rule) never crashes a request; all errors logged |
| Security | API key on writes, input validation, no secrets in the repo, parameterised queries, CORS configurable |
| Usability | Beginner-friendly language; consistent design system; empty and error states |
| Portability | Works on Windows and macOS/Linux; single start command for the backend |
| Maintainability | Modular code, comments, config files for form/rules mapping; unit tests for calculations, validation, threshold parsing, rules engine, simulation sanity (e.g., seed reproducibility, P10 ≤ P50 ≤ P90) |
| Honesty | Estimates, not guarantees; legal content advisory; assumptions visible |

---

## 17. ACCEPTANCE CRITERIA (the team will test these)

1. Submitting the form with **all required fields and no optional fields** succeeds. Missing any required field is blocked with a clear message listing only the missing/invalid required fields, in both frontend and backend.
2. Empty optional fields are stored as `null`, not 0.
3. Entering `orders_cancelled + orders_returned > orders_received` shows an inline error.
4. `import_rulebook.py` loads at least **150 rules** with parsed thresholds, prints a coverage report, and can be re-run without duplicates.
5. Every imported rule has `is_mandatory = true`; `DELETE` on it returns 403 and the UI has no delete option; user-added rules can be edited and deleted.
6. A rule whose inputs are missing shows **Insufficient Information** (no alert, no fake value).
7. At least **25 rules** produce real evaluations on the demo "bad month" entry, and WARNING/HIGH/CRITICAL alerts appear sorted by priority (government rules above company rules at the same severity).
8. Submitting an entry from **Laptop A** shows new alerts on **Laptop B within 5 seconds** without a manual refresh.
9. A summary email is sent for HIGH/CRITICAL alerts (when SMTP is configured); failure to send does not break the entry submission.
10. Every alert has a **Go to field** link that opens the related field.
11. Simulation results change when the user changes demand, price, marketing, supply cost, **competitor activity** or **available capital**, and are **reproducible** with the same seed.
12. The forecast chart shows Best/Expected/Worst derived from simulation data; Worst ≤ Expected ≤ Best at every month.
13. Results show expected revenue, success probability, max potential loss, **break-even/payback timing**, risk gauge, 4 risk indicators and generated insights. The disclaimer is visible.
14. No post-simulation popup or automatic AI suggestion appears. The Simulation Centre displays the selected company's map and results; AI Suggestions is collapsed at the bottom-left and opens only after an explicit user action. When opened, it shows **Generate AI Prompt → Prompt Preview (editable) → separate Open ChatGPT button** in that order, plus Market Research web links.
15. Company Setup cards show per-card progress, include the required **Company State** dropdown (Pre-launch / Launched), lock **Save** until required fields are valid, and update the overall progress.
16. The user can create multiple companies, select/switch between them, and edit each company's details. Company setup, entries, alerts and simulation runs are stored in the backend and remain isolated by `company_id`.
17. The Dashboard **Run Simulation** action navigates directly to the Simulation Centre and displays the map; it does not open AI Suggestions.
18. Adding a government rule via Settings immediately affects the next evaluation and appears in the alert with the "Government" authority.
19. `INSTRUCTIONS.md` exists, is complete per Section 15, and a beginner can follow it from an empty machine to a running two-laptop demo.
20. No console errors on any page; all P0 screens are usable at 1366×768.

---

## 18. KNOWN ASSUMPTIONS AND LIMITATIONS (state these in the UI and ASSUMPTIONS.md)

- The rule book's numeric thresholds are **illustrative defaults** for early-stage Indian businesses and are configurable; they are **not legal values** and not externally benchmarked.
- Several legal/GST rows in the rule book are marked "Requires Verification". They are displayed for awareness only and are not evaluated.
- Tax, interest, depreciation, and loan repayments are not modelled in v1.
- The demand, marketing, and competitor effects in the simulation use simple, transparent elasticities (documented in the Assumptions panel) and should be calibrated with real data.
- Only five sector sheets are imported by default; other sectors can be added with the importer.

---

## 19. FIRST ACTIONS FOR THE AGENT

1. Read this SRS fully and open the rule book to confirm sheet names and columns. If a column name differs slightly from Section 7.1, adapt and note it in `ASSUMPTIONS.md`.
2. Produce a short **implementation plan** (milestones M0–M4) and start immediately; do not wait for approval unless blocked.
3. Build M0 → M1, verify the vertical slice, write the matching sections of `INSTRUCTIONS.md` as you go (Phase 0–4 first), then continue with M2–M4.
4. At the end, give the team a plain-language summary: what is done, what is partially done, what was cut, and the exact commands to start everything.
