# M.I.A. Environmental Intel

Data Sheet 02 of the Miami Intelligence Aggregator. A live dashboard that watches tides, rain and tropical activity around Miami-Dade and flags flood risk before it hits the street.

**Live:** https://mia-environmental-intel.vercel.app

## What it shows

| Panel | What it answers | Source |
|---|---|---|
| Flood outlook | Will the next high tide reach flood level? Combines the predicted tide, how far the water is running above or below prediction (surge), and rain odds around that tide. Reads LOW, WATCH, FLOOD LIKELY or FLOODING NOW. | NOAA, NWS |
| Tide and rain timeline | Observed vs predicted water level for about 42 hours, the flood threshold, a NOW marker, and hourly chance of rain on the same time axis. | NOAA CO-OPS, NWS hourly forecast |
| Conditions now | Temperature, feels like, wind, gusts, pressure and trend, humidity, dew point, visibility, rain chance in the next 6 hours. | NWS station KMIA |
| Radar | South Florida radar loop. | NWS KAMX |
| Tropical recon | NHC Atlantic outlook (quiet, monitoring, watching, active, off season) and tropical alerts anywhere in Florida. | NHC, NWS alerts |
| 7-day water level | Observed water level for the past week, trend, and the week's peak vs the flood threshold. | NOAA CO-OPS |
| Daylight | Sunrise, sunset and time left, calculated for Miami time. | Calculated |
| Forecast | Next six NWS forecast periods with rain odds. | NWS |
| Red alert banner | Any active NWS alert for Downtown Miami. | NWS alerts |

## Data rules

- **No invented numbers.** If a feed fails, the page shows the last good reading with its time (marked "cached"), or says the panel is offline. Feed status dots at the top show live (green), cached (amber) or offline (pink).
- **Tide gauge:** NOAA station 8723214, Virginia Key, Biscayne Bay. Heights are feet above MLLW.
- **Flood threshold:** pulled from NOAA's flood levels API for the station and converted to MLLW. If that lookup fails, the page uses NOAA's published high tide flooding level for this gauge: 0.52 m above MHHW, or 3.95 ft MLLW (NOAA Technical Report 92).
- **Refresh:** every 5 minutes. The clock and daylight panel update continuously.

## Settings

All settings sit in the `CFG` object at the top of the script in `index.html`.

| Setting | Default | Notes |
|---|---|---|
| `returnUrl` | `""` | Where "Close file / Return to station" goes. Set it to the aggregator's address. Blank means the browser back button. |
| `lat`, `lon` | Downtown Miami | Used for forecast, alerts and daylight. |
| `obsStation` | `KMIA` | NWS observation station. |
| `tideStation` | `8723214` | NOAA CO-OPS station. |
| `refreshMs` | 5 minutes | How often feeds reload. |
| `fallbackThresholdFt` | `3.95` | Used only if NOAA's threshold lookup fails. |

## Run and deploy

It is one static file with no build step and no API keys.

- **Locally:** open `index.html` in a browser. Previews inside chat apps or sandboxes usually block the NOAA and NWS servers, so test in a normal browser tab.
- **Vercel:** the project deploys from `main`. Every push to `main` goes live, and every pull request gets its own preview link.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole dashboard: markup, styles and script. |
| `README.md` | This file. |
| `vercel.json` | Clean URLs and short caching so updates show up quickly. |
| `.gitignore` | Keeps local system and editor files out of the repo. |

## Sources

- [NOAA Tides and Currents](https://tidesandcurrents.noaa.gov/stationhome.html?id=8723214), station 8723214
- [National Weather Service API](https://www.weather.gov/documentation/services-web-api)
- [National Hurricane Center](https://www.nhc.noaa.gov/)
- [NOAA Technical Report 92](https://tidesandcurrents.noaa.gov/publications/Techrpt_092_2019_State_of_US_High_Tide_Flooding_with_a_2020_Outlook_30June2020.pdf), high tide flooding thresholds
