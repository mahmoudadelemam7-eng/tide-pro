TIDE PRO — MAHMOUD ADEL
Initial PWA prototype for Egyptian coastal marine conditions.

Files:
- index.html: app interface and API integration
- manifest.webmanifest: install metadata
- sw.js: offline shell cache
- icon.svg: temporary Tide Pro app icon

Run locally with a static web server (service workers require localhost or HTTPS).
Data sources:
- Open-Meteo Marine API: sea_level_height_msl, wave height/direction/period, sea surface temperature.
- Open-Meteo Forecast API: wind speed/direction, pressure, air temperature.

Important: sea_level_height_msl is a modelled sea-level height relative to global mean sea level, not LAT/Chart Datum. It is not an authoritative tide-table substitute and is not for navigation/UKC/hydrographic survey decisions. Current prototype displays the modelled hourly sea-level series, not official HW/LW predictions. Real high/low tide tables require validated harmonic constituents or official station predictions with datum metadata.
