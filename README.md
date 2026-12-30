# Weather Dashboard · حالة الطقس

A single-page Arabic (RTL) weather dashboard. Search any city in Arabic or English, see current conditions and a five-day forecast, with no API key and no backend.

![Screenshot of the weather dashboard](screenshot.png)

## What it does

- City search in Arabic or English, resolved through the Open-Meteo geocoding API.
- Six quick-city chips for one-tap switching (Cairo, Alexandria, Mansoura, Riyadh, Dubai, London).
- Current conditions: temperature, feels-like, humidity, wind speed and rain.
- A five-day forecast with daily high, low and rainfall.
- Weather codes are mapped to Arabic descriptions and inline SVG icons.
- Every request goes through `AbortController` with a 9-second timeout, so a hung network cannot leave the page spinning.
- If the network or the API fails, the page shows a clear Arabic message and renders demo data through the same render function, so it is never blank.

## Built with

Plain HTML, CSS and JavaScript in one file. Data from [Open-Meteo](https://open-meteo.com/), which needs no API key.

## How to run

Open `index.html` in any modern browser. Or serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The page needs an internet connection for live data; without one it falls back to the demo data and says so.

## APIs used

- Geocoding: `https://geocoding-api.open-meteo.com/v1/search?name=<city>&count=5&language=ar`
- Forecast: `https://api.open-meteo.com/v1/forecast?latitude=..&longitude=..&current=..&daily=..&timezone=auto`

## Notes

- Temperatures are Celsius and wind is km/h.
- The first paint loads Cairo, so the page has content immediately.
