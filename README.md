# KMS Weather — Kurdistan Meteorology Channel

An independent Kurdish Sorani weather dashboard focused on Slemani, Kurdistan.

**Created and developed by: Zhanyar Bahman Faiq**

## What the dashboard shows

- Current and forecast conditions from the Open-Meteo Forecast API: temperature, apparent temperature, humidity, mean-sea-level pressure, surface pressure, wind, gusts, total cloud cover, and precipitation.
- Hourly forecast details including precipitation probability, rain, showers, snowfall, visibility, dew point, UV, CAPE, thunderstorm probability, and low/mid/high cloud layers.
- Twelve-hour outlook and seven-day forecast.
- Daily rainfall total, rain and shower components, precipitation hours, wind gusts, dominant wind direction, UV maximum, sunrise, and sunset.
- Educational interpretation of cloud layers, rainfall type and amount, and modelled thunderstorm ingredients.
- A separate airport-observation panel for the Sulaymaniyah airport METAR archive, querying the legacy ORSU and newer ORSJ identifiers through Iowa Environmental Mesonet (IEM).
- WeatherScope radar embed, with an explicit warning that radar coverage over Slemani has not been independently verified.
- Kurdish Sorani right-to-left interface and installable PWA support.

## Three different kinds of weather data

### 1. Model output — not a live station reading

The main dashboard and forecasts use Open-Meteo model output for approximate Slemani coordinates (35.56, 45.44), timezone Asia/Baghdad. Modelled “current” conditions are estimates for the grid cell and timestamp; they are not measurements taken by a sensor in the city.

- Precipitation probability is a model probability, not a guarantee.
- Hourly precipitation is the forecast amount for the preceding hour; daily precipitation is the forecast daily accumulation.
- Rain and showers are displayed separately where the model provides them.
- Low, middle, and high cloud-cover fields are model estimates. Their derivation can differ between weather models.
- CAPE describes atmospheric buoyancy/instability. CAPE alone does not predict that a thunderstorm will occur, nor does it determine storm severity.
- The KMS model-watch panel is an educational interpretation of forecast fields, not an official warning.

### 2. Airport observations — METAR

The separate station panel requests recent airport observations from the Iowa Environmental Mesonet ASOS/METAR archive for ORSU and ORSJ. It only displays values when it receives a recent report. If there is no recent report, a network error, or a stale report, the panel remains unavailable rather than substituting forecast values.

This is an airport observation, not a city-wide observation and not the user's personal weather station. Airport conditions may differ from other parts of Slemani. The archive's documentation notes that precipitation data are unavailable for non-US sites, so the page does not present an airport precipitation amount as an observed value.

AviationWeather.gov also documents a worldwide METAR API, but its service does not permit browser cross-origin requests. The dashboard therefore does not pretend to fetch that API directly.

### 3. Personal station measurements

Readings from homemade or personal instruments must be recorded and labelled separately as local station observations, with the instrument, location, date, and time. They must never be mixed with Open-Meteo model output or airport METAR reports.

## Radar status

The embedded WeatherScope radar view is a third-party map. KMS has not independently confirmed that operational radar coverage reaches Slemani. A blank or quiet radar map must not be interpreted as proof that there is no rain. Radar imagery, satellite imagery, airport observations, and model forecasts are different data sources.

## Data sources

- Open-Meteo Forecast API: https://open-meteo.com/en/docs
- Open-Meteo API reference / variables: https://github.com/open-meteo/open-meteo/blob/main/openapi/forecast.yml
- Iowa Environmental Mesonet ASOS/METAR archive and station information:
  - https://mesonet.agron.iastate.edu/request/download.phtml?network=IQ__ASOS
  - https://mesonet.agron.iastate.edu/sites/site.php?network=IQ__ASOS&station=ORSU
  - https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?help
- AviationWeather.gov Data API: https://aviationweather.gov/data/api/
- WeatherScope radar: https://weatherscope.com/

## Publish with GitHub Pages

1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. Open the published GitHub Pages address.

## Attribution and limitations

KMS Weather is an independent personal learning project, not a government meteorological agency and not affiliated with NOAA or The Weather Channel. Model interpretation is educational and must not replace official weather alerts or local safety instructions.
