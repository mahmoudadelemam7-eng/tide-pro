MIRSAD — Marine & Hydrographic Intelligence
By Mahmoud Adel

Current application capabilities
- Regional coastal model-point catalog for Egypt, Saudi Arabia, Bahrain, Qatar, UAE, Kuwait and Iraq.
- Country / sea-region / location selectors.
- Date selection with marine and atmospheric hourly model values where the API has coverage.
- Sea-level, wave, wave-period, wind and sea-surface-temperature displays.
- SVP estimator using Mackenzie (1981), with linear temperature/salinity interpolation from surface to seabed and CSV export.

Important data-quality statement
The current 44 catalog entries are approximate coastal model reference points, NOT a verified inventory of official tide gauges. Their coordinates identify coastal localities for gridded model lookup. They must not be presented as surveyed gauge locations. Saudi GEOSA publishes an official National Tide Gauge Network Station Information dataset; import and validate its XLSX records before marking any Saudi site as an official gauge.

Tide and datum limitations
Open-Meteo sea_level_height_msl is model output relative to mean sea level, not Chart Datum or LAT. Its Marine API documentation warns that tide/current resolution is about 0.08 degrees and coastal accuracy is limited. It is not a replacement for official tide tables, harmonic constituents, nautical publications, or survey-grade observations. No official HW/LW predictions are currently embedded.

Date coverage
The app requests a specific day from the model APIs and blocks dates outside an approximate 92-day past / 16-day forecast window. Exact availability can vary by endpoint/model. It must show unavailable rather than synthesizing values.

SVP limitations
The SVP panel calculates an estimated profile using Mackenzie 1981 and linearly interpolated surface/bottom temperature and salinity. It is not a measured CTD cast. Use measured CTD/SVP data for operational MBES sound-velocity corrections. CSV output is explicitly labeled estimated.

Sources
- GEOSA Open Data: https://geosa.gov.sa/ar/Pages/Open_data.aspx
- GEOSA Saudi Tide Tables: https://www.geosa.gov.sa/En/Products/Pages/SaudiTideTablesBook.aspx
- Open-Meteo Marine API: https://open-meteo.com/en/docs/marine-weather-api

Licensing
GEOSA tide-table books have reuse/redistribution restrictions. Do not copy their published tables into this app without permission or an appropriate licence. Attribute Open-Meteo and upstream model providers when using its data.