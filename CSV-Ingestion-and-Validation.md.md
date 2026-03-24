# CSV Ingestion and Validation

## Current Import Surfaces

| Method | Path |
|---|---|
| Well inventory (CLI) | `oco well-inventory-csv <file>` |
| Water levels (CLI) | `oco water-levels bulk-upload --file <file>` |
| Water levels (API) | `POST /observation/groundwater-level/bulk-upload` |

---

## Well Inventory Import

Implementation: `services/well_inventory_csv.py` and `schemas/well_inventory.py`

**What it does:**

- Reads a CSV with `csv.DictReader`
- Rejects empty files and files over 2000 rows
- Requires comma delimiters; rejects duplicate headers
- Validates each row with the `WellInventoryRow` schema
- Groups imports by project
- Uses nested transactions so one bad row does not invalidate the whole file (best-effort per row)

**Validation rules:**

| Field | Rule |
|---|---|
| UTM zone | Must be `12N` or `13N` |
| Coordinates | Must resolve to New Mexico bounds |
| Phone | Normalized and validated |
| Email | Format validated |
| Postal codes / state abbreviations | Validated |
| Contact cross-field requirements | Enforced |
| Water-level timestamps | Required when `depth_to_water_ft` is present |

**Behavioral notes:**

- Placeholder well IDs such as `WL-XXXX` or blank IDs trigger auto-generated IDs
- Release status is inferred from `public_availability_acknowledgement`
- Location coordinates are transformed from UTM to WGS84

---

## Groundwater Level Bulk Upload

Implementation: `services/water_level_csv.py`

**What it does:**

- Normalizes header aliases
- Validates required columns and rows with `WaterLevelCsvRow`
- Confirms each `well_name_point_id` exists in the database
- Creates `FieldEvent`, `FieldActivity`, `Sample`, and `Observation` rows

**Validation rules:**

- Required fields: staff, well, event timestamps, sampler, method, MP height, level status, depth, data quality
- Sample method values normalized through an alias map
- Sampler, level status, and data quality validated against allow-lists in code
- The groundwater-level `Parameter` row must already exist

**Behavioral note:**

> This flow is **all-or-nothing** for the file. If validation errors occur, the session is rolled back — in contrast to the well inventory import, which is best-effort per row.

---

## Gaps and Uncertainties

> A commented-out `api/well_inventory.py` exists in the repo but is not part of the registered API surface. The active well inventory workflow is CLI-first.

> The water-level bulk upload stores "level status" and "data quality" in notes text rather than mapping values into dedicated structured columns. If downstream consumers depend on those semantics, confirm whether the current behavior is intentional.
