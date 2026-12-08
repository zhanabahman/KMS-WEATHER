# KMS Weather — Kurdistan Meteorologist Channel

An independent Kurdish Sorani weather dashboard focused on Sulaymaniyah (Slemani), Kurdistan.

**Created and developed by: Zhanyar Bahman Faiq**

## Dashboard features

- Current model-estimated weather for the Slemani area.
- Hourly outlook and seven-day forecast.
- Temperature, apparent temperature, humidity, sea-level pressure, surface pressure, wind speed, wind gusts, cloud cover, and precipitation.
- Low-, middle-, and high-cloud-layer estimates.
- Forecast charts for temperature/dew point, precipitation/probability, wind/gusts, and humidity/pressure.
- Rainfall totals, precipitation probability, visibility, UV, sunrise, and sunset.
- Educational CAPE and thunderstorm-environment interpretation.
- Embedded Windy weather map centered near Sulaymaniyah.
- Kurdish Sorani right-to-left interface and installable PWA support.

## Understand the data

### Model output — not a live station reading

The main dashboard and forecast charts use the Open-Meteo Forecast API for approximate Slemani coordinates (35.56, 45.44), with the Asia/Baghdad timezone.

The values labelled current/modelled are model output for a grid cell and timestamp. They are not measurements taken by a sensor in the city, airport, or a KMS-operated weather station.

- Precipitation probability is a model probability, not a guarantee.
- Precipitation amounts are forecast estimates; compare them with a properly installed rain gauge for local observed rainfall.
- Cloud-layer coverage, visibility, CAPE, and thunderstorm probability are model-derived fields.
- CAPE describes atmospheric buoyancy/instability. CAPE alone does not predict that a thunderstorm will occur or determine storm severity.
- The KMS model-watch panel is an educational interpretation of forecast fields, not an official warning.

### Personal station observations

Readings from personal or homemade instruments should be recorded separately with the instrument, location, date, and time. They must not be mixed with Open-Meteo model output. The website currently does not claim to receive live measurements from a KMS-operated station or an airport METAR feed.

## Radar and map limitations

The embedded map is provided by Windy and is centered near Sulaymaniyah. The website can confirm only that the embedded map frame has loaded; it cannot verify from the outside whether radar imagery is available or current for the exact location.

Radar availability in Iraq and the wider Middle East may be limited. Depending on the map layer and coverage, displayed precipitation information may not represent direct local Doppler-radar observations. A blank or quiet radar display does not prove that there is no rain or storm. Do not use this map as an official warning service or as verified local storm-velocity data.

For the clearest view, use the **Open Windy** link in the radar section to open the map directly with Windy's own controls and status.

## Data sources

- Open-Meteo Forecast API: https://open-meteo.com/en/docs
- Open-Meteo forecast API variables: https://github.com/open-meteo/open-meteo/blob/main/openapi/forecast.yml
- Windy weather map: https://www.windy.com/?radar,35.56,45.44,6
- Windy community discussion about Middle East radar coverage: https://community.windy.com/topic/29976/middle-east-weather-radar/11

## Publish with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Open the published GitHub Pages address.

## Attribution and limitations

KMS Weather is an independent personal learning project, not a government meteorological agency and not affiliated with NOAA or The Weather Channel. Forecast interpretation is educational and must not replace official weather alerts or local safety instructions.
