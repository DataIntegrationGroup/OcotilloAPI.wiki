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

The well inventory importer reads a CSV, validates each row against the `WellInventoryRow` schema, and persists a well along with its location, contacts, field event, status history, notes, and an optional groundwater-level observation — all in a single outer transaction with per-row savepoints. Validation is best-effort: one bad row does not abort the rest of the file.

**Key behaviors at a glance:**

- File limit: 2000 rows, comma-delimited, no duplicate headers
- Required fields: `project`, `well_name_point_id`, `date_time`, `field_staff`, `utm_easting`, `utm_northing`, `utm_zone`
- Coordinates are transformed from UTM (zone `12N` or `13N`) to WGS84
- `well_name_point_id` auto-generates when blank or a placeholder token is provided
- Rerun behavior is **skip existing**, not update — re-importing does not backfill already-imported rows

For full field mapping, transaction semantics, validation rules, lexicon considerations, and known gaps, see **[Well Inventory Import Reference](Well-Inventory-Import-Reference.md)**.

---

## Groundwater Level (Water Level) Import

Implementation: `services/water_level_csv.py`

The groundwater-level importer validates each row against the `WaterLevelCsvRow` schema and links measurements to existing wells — it does not create wells, locations, contacts, or notes. Records are created or updated using a deterministic sample identity key, so reruns update existing observations rather than skipping them.

**Key behaviors at a glance:**

- Required fields: `well_name_point_id`, `field_event_date_time`, `field_staff`, `water_level_date_time`, `measuring_person`, `sample_method`
- At least one of `depth_to_water_ft` or `level_status` must be present per row
- Rerun behavior is **update existing**, not skip — re-uploading corrects records in place
- Partial success is supported via per-row savepoints
- All imported samples are assigned `sample_matrix = groundwater` and `qc_type = Normal`

For full field mapping, alias tables, transaction semantics, and known gaps, see **[Water Level Bulk Upload Reference](Water-Level-Bulk-Upload-Reference.md)**.

---

## Gaps and Uncertainties

> A commented-out `api/well_inventory.py` exists in the repo but is not part of the registered API surface. The active well inventory workflow is CLI-first.

> The water-level bulk upload stores "level status" and "data quality" in notes text rather than mapping values into dedicated structured columns. If downstream consumers depend on those semantics, confirm whether the current behavior is intentional.
