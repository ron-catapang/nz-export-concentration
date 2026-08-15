# Data

Raw files are not committed - they are around 47 MB each uncompressed. Download them from Stats NZ.

Source: https://www.stats.govt.nz/large-datasets/csv-files-for-download/overseas-merchandise-trade-datasets/

Under "Yearly datasets of imports and exports from 2015 onward", download:

| File | Description |
|---|---|
| 2019_Exports_HS10_by_Country.csv | Full year 2019, exports by HS10 code and destination |
| 2025_Exports_HS10_by_Country.csv | Full year 2025, same structure |

Extract both into this folder. The workbook in /analysis reads them from here.

## Notes on the source

- The yearly files and the monthly files use different column names. Yearly files use lowercase headers (month, hs, hs_desc, country, total_export_FOB) with plain integers. Monthly files use title-case headers and quote their values as text with thousands separators.
- Stats NZ re-runs its confidentiality review each September and republishes these files, so figures can shift slightly between downloads.
- Retrieved August 2026.
