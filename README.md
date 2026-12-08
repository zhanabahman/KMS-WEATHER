# KMS Weather — Kurdistan Meteorology Channel

An independent Kurdish Sorani weather dashboard focused on Sulaymaniyah (Slemani), Kurdistan.

**Created and developed by: Zhanyar Bahman Faiq**

## Dashboard features

- Current modelled conditions: temperature, apparent temperature, humidity, mean-sea-level pressure, surface pressure, wind, gusts, cloud cover, and precipitation.
- Hourly forecast details: precipitation probability and amount, rain, showers, snowfall, visibility, dew point, UV, CAPE, thunderstorm probability, and low/mid/high cloud layers.
- Twelve-hour outlook and seven-day forecast.
- Daily forecast summaries including precipitation totals, precipitation hours, wind gusts, dominant wind direction, UV maximum, sunrise, and sunset.
- Educational interpretation of cloud layers, rainfall, and modelled thunderstorm ingredients.
- Four forecast charts for temperature/dew point, precipitation/probability, wind/gusts, and humidity/pressure.
- Embedded Windy map centred near Sulaymaniyah, with a reload control and an explicit radar-data limitation notice.
- Kurdish Sorani right-to-left interface and installable PWA support.

## Understand the data sources

### 1. Forecast model output — not a live station reading

The dashboard requests Open-Meteo forecast data for approximate Sulaymaniyah coordinates (35.56, 45.44), using the Asia/Baghdad timezone. The displayed “current” values are model estimates for a grid cell and timestamp. They are not measurements from a sensor in the city.

- Precipitation probability is a model probability, not a guarantee.
- Hourly precipitation is a forecast amount for the relevant hour; daily precipitation is a forecast accumulation.
- Rain and showers are shown separately where available.
- Low, middle, and high cloud-cover fields are model estimates; their derivation can vary by weather model.
- CAPE describes atmospheric buoyancy/instability. CAPE alone does not predict that a thunderstorm will occur or determine storm severity.
- The KMS model-watch panel is an educational interpretation of forecast fields, not an official warning.
- If an API value is unavailable, the dashboard should show it as unavailable rather than treating missing data as zero.

### 2. Airport and personal station observations

The current website does **not** contain a live airport METAR observation panel. It therefore does not currently display verified airport observations.

Personal weather-station measurements should be recorded and labelled separately as local observations, with the instrument, location, date, and time. They must not be mixed with Open-Meteo model output. An airport METAR, when added in a future version, would represent conditions at the airport and not necessarily across the whole city.

## Radar map: important limitation

The embedded map uses Windy's radar layer and is centred near Sulaymaniyah. The page can report that the map iframe loaded, but that does **not** verify that radar imagery or operational Doppler-radar coverage is available over Sulaymaniyah.

Radar coverage in Iraq and the wider Middle East may be limited. Some map areas may show model-derived precipitation rather than direct radar observations. A blank or quiet radar map must not be interpreted as proof that there is no rain or storm. The map is a third-party display, not an official warning service, and KMS does not independently verify its radar data.

Open the map directly: https://www.windy.com/?radar,35.56,45.44,6

## Data sources

- Open-Meteo Forecast API: https://open-meteo.com/en/docs
- Open-Meteo forecast API variable reference: https://github.com/open-meteo/open-meteo/blob/main/openapi/forecast.yml
- Windy map: https://www.windy.com/
- Windy radar coverage discussion: https://community.windy.com/topic/29976/middle-east-weather-radar/11

## Publish with GitHub Pages

1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch `main` and folder `/(root)`, then Save.
4. Open the published GitHub Pages address.

## Attribution and limitations

KMS Weather is an independent personal learning project, not a government meteorological agency and not affiliated with NOAA or The Weather Channel. Forecast interpretation is educational and must not replace official weather alerts or local safety instructions.
