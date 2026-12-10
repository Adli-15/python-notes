---
marp: true
theme: default
paginate: true
title: WattShare — Project Overview
---

# WattShare

**Fair electricity bill splitting for a shared household**

Oracle Database Free · Flask · Next.js · Chart.js

Status: Phase 1 (design), ERD revised and awaiting approval

---

## The Problem

- One TNB meter, about 9 housemates, one bill
- Usage is uneven:
  - Some appliances are shared equally
  - Some are shared but used at different rates
  - Some belong to one person
- Splitting the bill equally is unfair to light users

**Goal:** estimate each resident's consumption and allocate the bill fairly.

---

## What WattShare Is (and Is Not)

| Is | Is not |
|---|---|
| Appliance-based **estimate** of each person's kWh | Per-person metering (only one physical meter) |
| Proportional split of the actual bill | A recreation of TNB's tiered tariff |
| Reconciled to the real TNB reading every month | Day-based charging (no join/leave proration) |
| Auditable: every RM can be explained | Hardcoded to 9 residents |

---

## Technology Stack

```
Next.js frontend  →  Flask REST API  →  Oracle Database Free
   (Chart.js)        (Python services)     (Docker Desktop)
```

- **Database:** Oracle Database Free, DBeaver for management
- **Backend:** Python + Flask, `python-oracledb`, parameterized SQL, credentials in env vars
- **Frontend:** Next.js, Chart.js
- **Rule:** calculation logic lives in Python service modules, not in route handlers

---

## Residents and Appliances

- **Residents:** `is_admin`, `is_active`. Move-outs are deactivated, never deleted.
- **Appliances:** each physical appliance is one record (e.g. three living-room fans = three rows).
- **Ownership is separate from allocation:**
  - Shared appliance → no owner
  - `INDIVIDUAL` appliance → owner required
  - Category (fan, PC, fridge, etc.) is a column, not a table

---

## Three Allocation Methods

| Method | For | Formula |
|---|---|---|
| **EQUAL** | Fridge, shared common items | `total_kWh / eligible_count` |
| **USAGE_BASED** | Washing machine, living-room fans | `total_kWh × person_qty / total_qty` |
| **INDIVIDUAL** | Personal PC, fan, TV | `person_kWh = total_kWh` (owner only) |

Usage quantity can be hours, cycles or another configured unit (`usage_unit` on the appliance).

---

## Estimating Appliance kWh

| calc_method | Total kWh | Input needed |
|---|---|---|
| `FIXED_DAILY` | `daily_kwh_estimate × days in period` | none (fridge) |
| `PER_CYCLE` | `kwh_per_unit × cycles` | usage logs (or admin entry if not USAGE_BASED) |
| `RATED_HOURS` | `wattage × machine hours / 1000` | admin enters machine hours |

- Fridge: fixed daily estimate, never rated wattage × 24 h
- Washing machine: per cycle, configurable
- Fan resident-hours are **not** machine-hours. Total kWh is calculated separately from usage quantities.

---

## Recording Usage

- Residents log **usage events** (quantity > 0), several per day allowed
- No event = not used. Nothing to submit on unused days
- Monthly quantity = `SUM(quantity)` per resident per appliance
- Each log stores `entered_by`, `entry_source` (SELF / ADMIN), `created_at`
- After `usage_deadline`, only the admin can add logs
- Admin can correct entries until the period is finalized

**Total usage = 0 but kWh > 0:** run is flagged. Fix the logs or apply `fallback_equal`.

---

## Monthly Reconciliation

Estimated total vs actual TNB kWh:

| Case | Rule |
|---|---|
| **A. Actual > estimated** | Difference is residual; split equally among eligible residents (shown separately in reports) |
| **B. Estimated > actual** | Scale everyone: `factor = actual / estimated` |
| **C. Large difference** | Flag for admin review (default 15%, configurable); never silently accepted |

---

## Bill Allocation

```
amount_due_i = TNB_total_amount × final_kWh_i / actual_TNB_kWh
```

- Sum of all payments must equal the TNB bill exactly
- Rounding: **largest-remainder method** in cents; adjustment stored per resident
- Proportional split, not the TNB tariff

---

## Database Design: 10 Tables

| Table | Purpose |
|---|---|
| `RESIDENT` | Housemates (active/inactive) |
| `APPLIANCE` | Physical appliances, method and settings |
| `USAGE_LOG` | Usage events (USAGE_BASED only) |
| `ENERGY_RECORD` | Per-period inputs for non-derivable totals |
| `BILL_PERIOD` | Billing periods and status |
| `ELEC_BILL` | Actual TNB bill (one per period) |
| `BILL_RUN` | One finalization version, reconciliation results |
| `RUN_APPLIANCE` | Appliance settings snapshot per run |
| `APPLIANCE_ALLOC` | kWh per appliance per resident per run |
| `BILL_SUMMARY` | Final kWh and amount due per resident per run |

---

## Key Constraints

- `INDIVIDUAL` ⇒ owner required; `USAGE_BASED` ⇒ `usage_unit` required
- Usage logs only for USAGE_BASED appliances (composite FK on `appliance_id, allocation_method`)
- `quantity > 0`; no unique on (appliance, resident, date), since events repeat
- One bill per period; one ACTIVE run per period (function-based unique index)
- `APPLIANCE_ALLOC (run_id, resident_id)` → `BILL_SUMMARY`: anyone with usage must be in the run
- Oracle specifics: identity columns, `NUMBER(1)` + CHECK, `VARCHAR2`, triggers for locks

---

## Audit and Finalization

- **Eligibility snapshot** = the `BILL_SUMMARY` rows of a run (no extra table)
- **Settings snapshot** = `RUN_APPLIANCE` (method, wattage, kWh/unit, totals, days)
- Finalized periods reject edits to usage logs, energy records and bills (triggers)
- Run tables are immutable once final, except `ACTIVE → SUPERSEDED`
- **Corrections:** reopen with a reason → fix → finalize as run 2; run 1 is kept
- Historical bills never use the current active-resident count

---

## Worked Example (3 residents, 30 days)

| Appliance | Method | kWh | Ali | Ahmad | Siti |
|---|---|---:|---:|---:|---:|
| Fridge | EQUAL | 30 | 10 | 10 | 10 |
| Fans (resident-hrs 30/60/10) | USAGE | 12 | 3.6 | 7.2 | 1.2 |
| Washer (cycles 4/2/0) | USAGE | 3 | 2.0 | 1.0 | 0 |
| Ali's PC | INDIVIDUAL | 20 | 20 | 0 | 0 |
| **Raw total** | | **65** | **35.6** | **18.2** | **11.2** |

---

## Worked Example: Reconciliation

**A. Actual 80 kWh, RM48.00:** residual 15 kWh → 5.0 each
Final 40.6 / 23.2 / 16.2 kWh → **RM24.36 / 13.92 / 9.72** = RM48.00

**B. Actual 52 kWh, RM31.20:** factor 0.8
Final 28.48 / 14.56 / 8.96 kWh
Naive rounding: 17.09 + 8.74 + 5.38 = RM31.21 ✗
Largest-remainder: **RM17.09 / 8.74 / 5.37** = RM31.20 ✓

---

## Dashboards and Analytics

- **Household:** current period, actual vs estimated kWh, reconciliation difference, bill, trend
- **Individual:** equal / usage-based / individual kWh, residual, final kWh, amount due, appliance breakdown
- **Appliance:** registered appliances, methods, monthly kWh, usage trends
- **Chart.js:** household trend, per-person comparison, appliance breakdown, allocation-method split, estimated vs actual, monthly bill comparison

---

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 1 | Requirements and database design | **In progress**, ERD revised, awaiting approval |
| 2 | Oracle schema, constraints, triggers, 9-resident test data | Not started |
| 3 | Calculation engine and Python unit tests | Not started |
| 4 | Flask REST API | Not started |
| 5 | Next.js frontend | Not started |
| 6 | Charts and analytics | Not started |

Rule: no phase starts until the previous one is tested.

---

## Risks and Open Decisions

- **Self-reported usage is zero-sum.** Under-logging shifts cost to others. Mitigations: audit fields, deadline, admin review warnings, household agreement
- **Fan machine-hours need someone to enter them.** Fallback: `FIXED_DAILY` estimate
- **Eligibility** is admin-edited when starting a run (no day proration)
- **Review threshold** defaults to 15%, to be confirmed
- Single-household scope; keep complexity university-appropriate

**Next step:** approve the ERD → write the Oracle schema
