# Plan: Make programme billing dynamic from Fee Master (Q1S1–Q1S4)

## Goal
Programme billing charges on `board.php` should be driven dynamically by the Fee Master UI (`admin/patientflowsetting/setting?group=fee_master`, fee_type=STAGE, codes Q1S1–Q1S4) instead of always showing the hardcoded seed value 5000.

## Root cause (verified against code)
- Programme fee amounts originate from `patient_flow_programme_fee_stage_allocation.standard_amount` and `patient_flow_programme_fee_milestone.amount`, both seeded with hardcoded defaults in `Patientflow_model::ensure_schema()`:
  - `patient_flow_programme_fee_stage_allocation`: FSC_SSC_CHC/PER_PATIENT Q1S1=5000, Q1S2=2000, Q1S3=4000, Q1S4=4000 (lines 872-873)
  - `patient_flow_programme_fee_milestone`: FSC_SSC_CHC/PER_PATIENT Q1_INITIAL=5000 (line 842)
- These seed rows insert only when the tables are empty; they are static defaults, not admin-configurable per case.
- `generate_payment_schedule_for_enrollment()` (Patientflow_model.php:6731) builds payment schedules from milestone/stage-allocation tables via `Fee_engine`.
- `generate_programme_bill()` (Patientflow.php:4797) reads `payable_amount` from `patient_flow_programme_payment_schedule`.
- The board's "Charge Amount" column (`board.php:442-450`) shows `$v->charge_amount`, which is synced from the OPD's `patient_charges.amount` via `sync_visit_amount_from_opd()` — NOT from programme fee master.

## Affected files
- `application/controllers/admin/Patientflowsetting.php` — `save_fee_item()` (~line 192)
- `application/models/Patientflow_model.php` — `save_fee_item()` (~line 7205), `ensure_schema()` seed (~lines 830-883)
- `application/controllers/admin/Patientflow.php` — board controller (`index()`/`board()`, ~lines 100-291)
- `application/views/admin/patientflow/board.php` — charge column display (~lines 306-308 header, 440-450 cell)

## Decisions

### D1: Fee Master STAGE items are the source of truth
`patient_flow_fee_master` rows with `fee_type='STAGE'`, `code` ∈ {Q1S1,Q1S2,Q1S3,Q1S4}, `group_code`, `coverage`, `amount` define the dynamic programme stage fee.

### D2: save_fee_item syncs to stage_allocation
After inserting/updating a STAGE fee item in `patient_flow_fee_master`, `save_fee_item` must upsert a matching row into `patient_flow_programme_fee_stage_allocation`:
- `group_id`: resolve `fee_master.group_code` → `patient_flow_programme_group.code` → `id`
- `coverage`: copy from fee_master
- `stage_id`: resolve fee_master `code` (Q1S1..Q1S4) → `stage_master.code` → `id`
- `standard_amount`: fee_master `amount`
- `effective_from`/`effective_to`: copy or use fee_master dates
This keeps the existing `Fee_engine` schedule generation working dynamically.

### D3: Board reads programme STAGE fee for programme visits
In `Patientflow::index()`/`board()`, after loading visits (which already have `stage_code` backfilled at lines 198-208), for each visit where `programme_status === 'enroll'` and `ct_programme_id` is set:
- resolve visit's programme → `patient_flow_programme.group_id` → `patient_flow_programme_group.group_code`
- resolve visit's coverage from its active enrollment (`patient_flow_patient_programme_enrollment.coverage`)
- look up `patient_flow_programme_fee_stage_allocation` (synced from fee_master) matching group_id+coverage+stage_id, OR query fee_master directly where fee_type='STAGE', code=stage_code, group_code, coverage, is_active=1
- set `$v->charge_amount` (or a dedicated `programme_fee_amount`) to that amount so the board charge column reflects the programme fee.
- Non-programme visits fall back to existing OPD charge behavior.

### D4: Board charge column precedence
For programme-enrolled visits, display the programme STAGE fee as the charge amount (replacing OPD charge for that column). Keep OPD charge as fallback when no programme fee exists.

## Open questions (to confirm before implementation)
1. Does `stage_master` contain codes `Q1S1`, `Q1S2`, `Q1S3`, `Q1S4`? (Seed references them; confirm.)
2. Should the board display BOTH OPD charge and programme fee (two columns), or replace the single charge column with programme fee when enrolled? Recommendation: replace single charge column with programme fee when enrolled, else OPD charge.
3. Is `ct_programme_id` on `patient_flow_visits` the programme primary key (numeric) or a code? (Seed logic treats it as numeric id; confirm.)

## Implementation tasks (for implementation-capable agent)
1. Add model method `sync_fee_item_to_stage_allocation($feeItemData)` in `Patientflow_model` to upsert `patient_flow_programme_fee_stage_allocation` from a saved STAGE fee item.
2. Call it from `Patientflowsetting::save_fee_item()` after successful save/update when `fee_type === 'STAGE'`.
3. Add model method `get_programme_stage_fee_for_visit($visit_id)` returning the dynamic STAGE fee amount (group_code + coverage + stage_code lookup).
4. In `Patientflow::board()`, backfill each programme-enrolled visit's charge amount from the dynamic STAGE fee (after the existing stage_code backfill at lines 198-208).
5. Update `board.php` charge cell (lines 440-450) to display the programme fee when applicable; keep fallback to OPD charge.
6. Lint all modified PHP files (`php -l`).

## Validation
- `php -l` passes on all modified files.
- Creating/editing a STAGE fee item (code Q1S1, group HFT, coverage PER_PATIENT, amount 7500) in fee_master updates `patient_flow_programme_fee_stage_allocation.standard_amount` to 7500.
- Board shows 7500 as charge amount for a programme-enrolled visit on stage Q1S1 with matching group/coverage; non-programme visits still show OPD charge.
- `generate_programme_bill()` still produces invoices from the now-dynamic schedule amounts (no longer hardcoded 5000).

## Rollout / rollback
- No DB migration needed (tables already exist via ensure_schema).
- Seed defaults remain as fallback when no fee_master STAGE row exists; behavior degrades gracefully to previous 5000 default.
- Rollback: revert `save_fee_item` sync and board backfill; seed values remain.
