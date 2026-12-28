# Modelled Groundwater Dataset

Expected file: `tiruvallur_groundwater_modelled_dataset.csv`

The supplied CSV contains 181 rows including a units-definition row, and 57 columns. It contains 180 model-generated scenario records covering site metadata, seasonal labels, physicochemical measurements, hydrochemical indices, quality-control metadata, and data provenance.

## Critical interpretation

- These are **model-generated scenarios**, not field observations or laboratory measurements.
- Do not merge them with measured pre-monsoon or post-monsoon records without an explicit provenance distinction.
- Retain `data_provenance`, `qualifiers`, `analyst_notes`, and `source_ref`.
- Exclude the `#UNITS#` row before numeric analysis.
- Do not use synthetic scenarios as independent real-world validation data.

Place the CSV in this directory.