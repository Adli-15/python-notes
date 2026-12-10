# WattShare: Java OOP Project Plan (BITP3113)

Fair electricity bill splitting for a shared household with one TNB meter.

---

## 1. Deadlines and Rules

| Item | Detail |
|---|---|
| Proposal | **Fri 11 Dec 2026, 10:00 PM**: three distinct ideas, submitted by the team leader via Microsoft Form |
| Final submission | **Fri 8 Jan 2027, 10:00 PM**: YouTube video link, slides, public GitHub repo |
| Group | Exactly 3 members, same lab session, equal contribution |
| Approval | Lecturer approves one idea or assigns a different title |
| Video | Max 30 minutes, every member appears; overview, demo, key functions |

---

## 2. Compulsory Specification Checklist

| Requirement | How WattShare satisfies it |
|---|---|
| ≥ 4 database tables | 7 tables (section 6) |
| MVC architecture | `model`, `dao`, `service`, `controller`, `view` packages (section 8) |
| Coding standards | Consistent naming and formatting; one style guide agreed by all 3 members |
| GUI | JavaFX (FXML) screens |
| Search | Residents, appliances and usage logs by name/date |
| Soft delete | `is_active` / `is_deleted` flags; nothing is physically deleted |
| Update/Edit, View/Display | CRUD screens for all main entities |
| Calculation module | Allocation and reconciliation engine (section 5) |
| Third-party library | OpenPDF for per-resident monthly bill statements |
| Unique feature | Appliance-level usage-weighted estimate reconciled to the actual TNB reading |
| Video presentation | Plan in section 10 |

**Risk:** "bill splitting" may look common to the lecturer. Pitch the differentiator: usage-weighted allocation plus reconciliation to the real meter, with an explained per-resident breakdown.

---

## 3. Problem

- One TNB meter and one bill for about 9 housemates (the count is not hardcoded).
- Some appliances are shared equally, some shared unevenly, some personal.
- An equal split is unfair to light users.
- Individual consumption is **estimated** from appliance records. It is not measured.

---

## 4. Technology Stack

| Layer | Choice | Note |
|---|---|---|
| Language | Java 17 | Maven build |
| GUI | JavaFX + FXML | Fallback: Swing if setup is painful |
| Database | SQLite via `sqlite-jdbc` | No install, single file, easy for 3 members. Oracle via JDBC is possible but needs Docker on every machine |
| Third-party library | OpenPDF | Monthly bill PDF per resident |
| Charts | JavaFX built-in charts | Estimated vs actual kWh, per-person comparison |
| Tests | JUnit 5 | Calculation engine |

Dropped from the earlier plan: Flask, Next.js, python-oracledb, Docker, Oracle-specific triggers and indexes.

---

## 5. Business Rules (carried over unchanged)

### Allocation methods

| Method | Used for | Formula |
|---|---|---|
| `EQUAL` | Fridge, common appliances | `total_kWh / eligible_count` |
| `USAGE_BASED` | Washing machine, shared fans | `total_kWh × person_qty / total_qty` |
| `INDIVIDUAL` | Personal PC, fan, TV | `person_kWh = total_kWh` (owner only) |

- Ownership and allocation are separate. A shared appliance has no owner. An `INDIVIDUAL` appliance must have one.
- Each physical appliance is its own record (three living-room fans = three rows).
- Usage quantity can be hours, cycles or another configured unit (`usage_unit`).

### Estimating an appliance's total kWh

| calc_method | Total kWh | Input |
|---|---|---|
| `FIXED_DAILY` | `daily_kwh_estimate × days in period` | none (fridge) |
| `PER_CYCLE` | `kwh_per_unit × cycles` | usage logs, or admin entry for non-USAGE_BASED |
| `RATED_HOURS` | `wattage × machine hours / 1000` | admin enters machine hours (`energy_record`) |

Resident usage quantity is never the same thing as the appliance's total kWh. For fans, resident-hours differ from machine-hours.

### Usage logging

- Residents log usage **events** (quantity > 0); several per day allowed.
- No event means not used.
- Monthly quantity = `SUM(quantity)` per resident per appliance.
- Zero total usage with kWh > 0: the period is flagged. The admin fixes the logs or applies an equal-split fallback.

### Reconciliation (estimated vs actual TNB kWh)

| Case | Rule |
|---|---|
| Actual > estimated | Difference is residual, split equally among eligible residents, shown separately |
| Estimated > actual | `factor = actual / estimated`, applied to every resident |
| Large difference (default 15%) | Flag for admin review; never silently accepted |

### Bill allocation

```
amount_due_i = TNB_total_amount × final_kWh_i / actual_TNB_kWh
```

- Use `BigDecimal`. Round with the **largest-remainder method** in cents so the payments sum exactly to the bill.
- This is a proportional split, not TNB's tiered tariff.

### Worked example (3 residents, 30 days)

| Appliance | Method | kWh | Ali | Ahmad | Siti |
|---|---|---:|---:|---:|---:|
| Fridge | EQUAL | 30 | 10 | 10 | 10 |
| Fans (resident-hrs 30/60/10) | USAGE | 12 | 3.6 | 7.2 | 1.2 |
| Washer (cycles 4/2/0) | USAGE | 3 | 2.0 | 1.0 | 0 |
| Ali's PC | INDIVIDUAL | 20 | 20 | 0 | 0 |
| **Raw total** | | **65** | **35.6** | **18.2** | **11.2** |

- **Actual 80 kWh, RM48.00:** residual 15 kWh, 5.0 each, so final 40.6 / 23.2 / 16.2 kWh, amounts **RM24.36 / 13.92 / 9.72**.
- **Actual 52 kWh, RM31.20:** factor 0.8, so final 28.48 / 14.56 / 8.96 kWh. Naive rounding totals RM31.21, which is wrong. Largest-remainder gives **RM17.09 / 8.74 / 5.37** = RM31.20.

These examples double as JUnit test cases.

---

## 6. Database Schema (7 tables)

```
resident(resident_id PK, full_name, room_number, is_admin, is_active)

appliance(appliance_id PK, name, category, owner_id? FK -> resident,
          allocation_method, calc_method, rated_wattage?, daily_kwh_estimate?,
          kwh_per_unit?, usage_unit?, is_active)

usage_log(log_id PK, appliance_id FK, resident_id FK, usage_date,
          quantity CHECK > 0, is_deleted, created_at)

energy_record(appliance_id FK, period_id FK, hours)     -- UK (appliance_id, period_id)

bill_period(period_id PK, start_date, end_date,
            status OPEN | PROCESSING | FINALIZED,
            actual_kwh?, total_amount?, scale_factor?, residual_kwh?)

allocation(period_id FK, appliance_id FK, resident_id FK, method,
           total_kwh, usage_qty, raw_kwh, adjusted_kwh)  -- UK (period, appliance, resident)

bill_summary(period_id FK, resident_id FK, final_kwh, amount_due)  -- UK (period, resident)
```

Key points:
- `allocation` stores the method and totals used, so a finalized month does not change when an appliance is edited later.
- Residents and appliances are deactivated, never deleted.
- Enable `PRAGMA foreign_keys = ON` in SQLite.
- Finalized periods are read-only, enforced in the service layer. Reopening requires the admin.
- Dropped from the Oracle design: `BILL_RUN`, `RUN_APPLIANCE` and multi-version revisions, with `ELEC_BILL` merged into `bill_period`.

---

## 7. OOP Design

| Concept | Where |
|---|---|
| Abstraction and polymorphism | `AllocationStrategy` interface with `EqualAllocation`, `UsageBasedAllocation`, `IndividualAllocation` |
| Polymorphism | Abstract `EnergyCalculator` with `RatedHoursCalculator`, `FixedDailyCalculator`, `PerCycleCalculator` |
| Inheritance | Abstract `BaseEntity` (id, active/deleted flag, `createdAt`) extended by `Resident`, `Appliance`, `UsageLog` |
| Encapsulation | Private fields, validated setters (e.g. `quantity > 0`), `BigDecimal` for money |

Supporting classes: `AllocationStrategyFactory`, `ReconciliationService`, `MoneyAllocator` (largest-remainder), `BillingService`, `PdfStatementGenerator`.

---

## 8. MVC Package Layout

```
src/main/java/wattshare/
  model/        BaseEntity, Resident, Appliance, UsageLog, BillPeriod, ...
  dao/          ResidentDao, ApplianceDao, UsageLogDao, BillPeriodDao, ...
  service/      BillingService, ReconciliationService, MoneyAllocator,
                allocation/ (strategies), energy/ (calculators)
  controller/   ResidentController, ApplianceController, UsageController, BillingController
  view/         FXML files + CSS
  util/         DbConnection, validators
src/test/java/  JUnit tests for service/
```

---

## 9. Screens

- Residents: list, search, add, edit, deactivate
- Appliances: list, search, add, edit, deactivate
- Usage log: add event, search by resident/appliance/date, edit, soft delete
- Billing: create period, enter TNB bill, enter machine hours, run calculation, review flags, finalize
- Results: per-resident breakdown, estimated vs actual chart, export PDF statement

---

## 10. Plan to 8 Jan 2027

| Week | Focus |
|---|---|
| 1 (to 18 Dec) | Schema, entities, DAOs, project skeleton |
| 2 | Calculation engine plus JUnit tests (worked examples above) |
| 3 | GUI screens and compulsory features (search, soft delete, edit, view) |
| 4 | PDF export, charts, full testing, video, slides, repo cleanup |

### Suggested split

| Member | Responsibility |
|---|---|
| A | Database, DAOs, DbConnection |
| B | Calculation engine, services, JUnit tests |
| C | JavaFX GUI, controllers, PDF export |

Everyone shares the presentation video. Commit history on GitHub should show all three contributing.

---

## 11. Risks

- **Only 4 weeks:** cap scope; the engine and the compulsory features come before charts and PDF polish.
- **Self-reported usage is zero-sum:** under-logging shifts cost to others. Mitigate with a logging cutoff, admin review and a household agreement.
- **Fan machine-hours need someone to enter them:** fall back to `FIXED_DAILY` if nobody will.
- **JavaFX setup friction:** agree on the Maven setup in week 1, or switch to Swing.
- **Lecturer may assign a different title:** keep the engine design reusable.
