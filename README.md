# KMS Weather — Kurdistan Meteorologist Channel

An independent personal weather dashboard focused on Slemani, Kurdistan.

**Created and developed by: Zhanyar Bahman Faiq**

## Features
- Current model-based conditions: temperature, feels-like temperature, humidity, sea-level and surface pressure, wind, direction, gusts, cloud cover and precipitation.
- Additional meteorological parameters: dew point, visibility, UV index and hourly precipitation probability.
- 12-hour outlook and 7-day forecast.
- Sunrise, sunset, daily precipitation, daily maximum UV and maximum wind gust.
- Embedded WeatherScope radar map.
- Kurdish Sorani interface and installable PWA support.

## Weather data and interpretation
Forecast data are requested from the Open-Meteo Forecast API for approximate Slemani coordinates (35.56, 45.44), with the Asia/Baghdad timezone. Hourly precipitation probability is a model probability, not a guarantee. Daily precipitation is the forecast daily total. Current model values are not observations from a personal weather station.

Sea-level pressure (pressure_msl) is reduced to mean sea level and is useful for meteorological comparison. Surface pressure (surface_pressure) is the pressure at the local terrain elevation, so the two values should not be treated as interchangeable.

The KMS model-watch messages are simple educational indicators based on forecast fields. They are not official warnings and must not be used as a substitute for official weather alerts.

Radar availability and coverage vary by location. A radar display is different from a numerical weather forecast.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. Open the published GitHub Pages address.

## Attribution
Weather forecast data: https://open-meteo.com/. Radar embed: https://weatherscope.com/.

KMS Weather is an independent personal project, not a government meteorological agency and not affiliated with NOAA or The Weather Channel.
