# AuditBench v0.1

**A deterministic, client-side Tri-State completeness auditor for Revit schedules and OpenBIM (`.ifc`) models.**

Live tool: **[built-environment-ai.org/auditbench](https://built-environment-ai.org/auditbench/)**  
Part of the **[Built Environment AI Initiative](https://built-environment-ai.org/)** · Complements **[DynamoBench](https://github.com/built-environment-ai/dynamobench)**

---

## Why AuditBench?

Most BIM validation scripts and spreadsheet checks treat missing parameters as silent zero-values or default pass states—for example, evaluating a door with an unpopulated `Fire Rating` as `0 min` or summing unpriced schedule rows as `$0.00`.

**AuditBench** separates true rule violations from unpopulated model data using a strict **Tri-State Epistemic Model**:

| Verdict | Meaning | Example |
| :--- | :--- | :--- |
| **`VERIFIED`** | Parameter is populated, parsed with physical units, and satisfies the protocol threshold. | `Fire Rating = EI90` (`90 min`), `Flow = 145 L/s` |
| **`RULE_FAILED`** | Parameter is explicitly populated with a non-compliant or zero value. | `Fire Rating = 0 min`, `Unit Cost = $0.00` |
| **`NOT_EVALUATED`** | Parameter is missing or ambiguous (`∅ BLANK`, `TBD`, `N/A`, `<Varies>`) and quarantined from downstream aggregation. | Unrated shaft door, unpriced takeoff line item |

---

## Built-in Verification Protocols

* **`P-01` — Fire-Rating Completeness:** Audits doors, fire partitions, and floor slabs across standard minute/hour notations (`60 min`, `2 hr`) and European/IFC fire-resistance codes (`EI90`, `REI 120`, `FD30`, `F90`), quarantining unrated assemblies instead of defaulting them to `0 min`.
* **`P-02` — MEP Parameter Readiness:** Verifies that air terminals, ducts, and electrical/mechanical equipment carry valid `System Classification` and non-zero `Flow / Load` parameters before downstream sizing.
* **`P-03` — Cost-Schedule Hygiene (*BIM Budget Guard*):** Isolates unpriced schedule rows (`∅ BLANK`, `TBD`, `N/A`) so missing unit costs do not silently deflate early Bills of Quantities (BOQs).

---

## Supported Inputs & Local Privacy

* **100% Client-Side Execution:** All parsing and rule evaluation run locally inside your browser. Zero project geometry, schedules, or metadata ever leave your device.
* **Accepted Formats:**
  * **Revit Schedules (`.csv`, `.xlsx`, `.xls`):** Automatically skips Revit title banner rows, handles comma/semicolon delimiters and decimal commas, and strips physical unit suffixes (`mm`, `m²`, `m³`, `L/s`, `kW`, `USD`, `EUR`, `DZD`).
  * **OpenBIM STEP Files (`.ifc`):** In-memory STEP ASCII parser resolving both instance-level and type-level (`IfcRelDefinesByType`) property sets.
* **Built-in Benchmark:** Includes a preloaded 24-element Revit 2027 multi-discipline dataset so you can inspect Tri-State behavior immediately without uploading a file.

---

## Running Locally

No build step, server, or dependencies required:

```bash
git clone [https://github.com/built-environment-ai/auditbench.git](https://github.com/built-environment-ai/auditbench.git)
cd auditbench
# Open index.html directly in any modern browser
