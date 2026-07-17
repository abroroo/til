# Urgench Weather Dashboard

A single-file, dependency-free dashboard showing the **last 10 days** of weather for
**Urgench, Xorazm, Uzbekistan** — daily high/low temperatures, precipitation, wind,
humidity and conditions.

👉 **[`index.html`](./index.html)** — open it in any modern browser.

![Dashboard preview](./preview.png)

## How it works

The page fetches live data **in your browser** from the free
[Open-Meteo](https://open-meteo.com/) forecast API — **no API key, no build step,
no external libraries**. Everything (charts, tooltips, theming) is vanilla HTML/CSS/JS
in one file.

```
GET https://api.open-meteo.com/v1/forecast
      ?latitude=41.55&longitude=60.63
      &past_days=10&forecast_days=1
      &daily=temperature_2m_max,temperature_2m_min,temperature_2m_mean,
             precipitation_sum,windspeed_10m_max,winddirection_10m_dominant,
             weathercode,relative_humidity_2m_mean
      &timezone=Asia/Samarkand
```

`past_days=10` returns the ten most recent days; the page takes the last 10 entries and
renders them. Because the fetch happens client-side, the numbers are **fresh every time
you open the page** — nothing is hard-coded or cached in the file.

## What's on it

- **Stat tiles** — latest high, 10-day average high/low, total precipitation, peak wind.
- **Daily temperature** — high & low lines with the daily range shaded between them, plus a
  crosshair tooltip (high / low / mean / humidity / condition per day).
- **Precipitation** and **max wind** column charts.
- **Day-by-day cards** with a weather icon per day (mapped from WMO weather codes).
- **Data table** (collapsible) with every value, and a **light/dark theme** toggle.

## Change the city

Edit the `PLACE` constant near the top of the `<script>` in `index.html`:

```js
const PLACE = { name: "Urgench, Xorazm, Uzbekistan", lat: 41.55, lon: 60.63, tz: "Asia/Samarkand" };
```

## TIL notes

- **Open-Meteo needs no key** and supports historical/recent days via `past_days`, which
  makes it perfect for a static, client-only dashboard.
- **WMO weather interpretation codes** (0 = clear, 61 = rain, 95 = thunderstorm, …) are how
  most weather APIs encode "conditions" — a small lookup table turns them into icons + labels.
- You can build clean, responsive line/bar charts with **plain inline SVG** — no chart
  library required — by computing simple linear scales and drawing `<path>`/`<rect>` yourself.
- Because the API call runs in the browser, a sandbox/agent with no outbound network access
  can still ship a working dashboard: the data fetch is the *user's* browser, not the builder's.
