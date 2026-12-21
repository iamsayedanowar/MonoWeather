![MonoWeather](https://sayedanowar.vercel.app/project-ss/MonoWeather.png)

# MonoWeather

MonoWeather is a monochrome weather web app built with React 18, TypeScript, Vite, Tailwind CSS, and Radix UI primitives. It fetches current weather, 5-day / 3-hour forecasts, and air quality data directly from the OpenWeatherMap API in the browser, with no backend server.

Use it as a self-hosted weather dashboard if you have an OpenWeatherMap API key, or as a client-side React and TypeScript starter using TanStack React Query, Recharts, and MapLibre GL.

## Features

- **Current weather** (`src/components/current-weather.tsx`): Live temperature, feels-like temperature, daily low and high, humidity, Beaufort wind scale label, 16-point compass wind direction, peak gusts, barometric pressure, visibility, cloud cover, wet-bulb calculation (Stull 2011 formula, labeled Heat index), and a sunrise/sunset daylight progress bar.
- **5-day / 3-hour forecast** (`src/components/hourly-temprature.tsx`): Horizontally scrollable 3-hour cards grouped by day (`Today`, `Tomorrow`, then weekday), with mouse-wheel scrolling and 7 metric tabs (`Temperature`, `Wind`, `Humidity`, `Pressure`, `Clouds`, `Visibility`, `Heat Index`).
- **Forecast charts** (`src/components/hourly-temperature-chart.tsx`): Toggleable Recharts area chart (`View chart` / `Hide chart`, hidden by default) with `24h` (8 intervals, default below `640px` width) and `5d` (all 40 intervals, default on wider screens) ranges and tooltips showing precipitation probability when above `0%`.
- **Air quality and pollutants** (`src/components/air-pollution.tsx`): 5-tier AQI score (`1` Good to `5` Very poor) with health guidance and concentration bars for 8 pollutants (PM₂.₅, PM₁₀, NO₂, O₃, SO₂, CO, NO, and NH₃ in `µg/m³`) labeled `WHO / CAQI`.
- **Interactive map** (`src/components/weather-map.tsx`, `src/components/ui/map.tsx`): MapLibre GL vector map using CARTO `dark-matter-gl-style` and `positron-gl-style` basemaps matched to the active theme, with zoom, compass, fullscreen controls, and a city marker with tooltip and popup.
- **City search and history** (`src/components/city-search.tsx`, `src/hooks/use-search-history.ts`): Command palette (`Cmd+K`, `Ctrl+K`, or `/`) using `cmdk` and debounced (`250 ms`) OpenWeatherMap Direct Geocoding for queries of 3 or more characters, plus up to 10 recent searches saved in `localStorage`.
- **Geolocation and preset cities** (`src/hooks/use-geolocation.ts`, `src/pages/weather-dashboard.tsx`): Reads browser coordinates via `navigator.geolocation`, or falls back to 6 preset cities (New Delhi, Moscow, Washington, D.C., London, Paris, Beijing) when location access is denied or unavailable.
- **Saved cities** (`src/components/favorite-cities.tsx`, `src/components/favorite-button.tsx`, `src/hooks/use-favorite.ts`): Bookmarks cities by coordinates in `localStorage` for quick access on the dashboard and in the search dialog.
- **Unit and theme settings** (`src/components/settings-dialog.tsx`, `src/context/unit-settings-provider.tsx`, `src/context/theme-provider.tsx`): Saves temperature (`C` / `F`), time format (`12h` / `24h`), wind speed (`km/h`, `mph`, `m/s`, `knots`), pressure (`hPa`, `psi`, `mmHg`), distance (`km` / `mph`), and theme (`light`, `dark`, `system`) in `localStorage`.
- **Caching and lazy loading** (`src/App.tsx`, `src/components/header.tsx`, `src/components/layout.tsx`): Uses TanStack React Query (5-minute `staleTime`, 10-minute `gcTime`, `retry: false`), lazy-loads secondary routes, charts, and the map, and shows a live UTC clock in the header and a query status panel in the footer.

## Tech Stack

**Frontend & UI**
- React 18 & TypeScript (~5.6)
- Vite 5.4
- Tailwind CSS 3.4 (`tailwindcss-animate`)
- Radix UI (`@radix-ui/react-dialog`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-scroll-area`, `@radix-ui/react-separator`, `@radix-ui/react-slot`, `@radix-ui/react-tooltip`)
- `class-variance-authority`, `clsx`, `tailwind-merge`, `lucide-react`, `cmdk`, `sonner`, `next-themes`

**Data Fetching & Routing**
- TanStack React Query v5 (`@tanstack/react-query` + `@tanstack/react-query-devtools` in development)
- React Router DOM v6
- `date-fns`

**Visualization & Mapping**
- MapLibre GL (`maplibre-gl`) with CARTO GL Vector Basemaps
- Recharts (`AreaChart`, `ResponsiveContainer`)

**Upstream APIs & Tooling**
- OpenWeatherMap API v2.5 & Geocoding API v1.0
- ESLint 9, TypeScript ESLint, PostCSS, Autoprefixer

## Getting Started

### Prerequisites

- **Node.js and npm**: Required to install dependencies and run the Vite scripts (no minimum Node.js version is pinned in `package.json`)
- **OpenWeatherMap API key**: Required for weather, forecast, air pollution, and geocoding requests ([openweathermap.org](https://openweathermap.org/api))

### Clone and Install

```bash
git clone https://github.com/iamsayedanowar/MonoWeather.git
cd MonoWeather
npm install
```

### Configure Environment Variables

Copy `.env.example` to `.env` in the project root:

```bash
cp .env.example .env
```

Add your OpenWeatherMap API key to `.env`:

```env
# OpenWeather API Key (https://openweathermap.org/api)
VITE_OPENWEATHER_API_KEY=your_openweather_api_key_here
```

| Variable                   | Required | Client-Exposed          | Description                                                                                                                        |
| -------------------------- | -------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `VITE_OPENWEATHER_API_KEY` | Yes      | Yes (`import.meta.env`) | Your OpenWeatherMap API key passed as the `appid` query parameter across weather, forecast, air pollution, and geocoding requests. |

> [!WARNING]
> Because MonoWeather is a client-side Vite app, variables prefixed with `VITE_` are bundled into the built JavaScript. Restrict or monitor key usage from your OpenWeatherMap account if you deploy publicly.

### Run Locally

Start the development server:

```bash
npm run dev
```

Vite binds to `0.0.0.0` (accessible at `http://localhost:5173` and your local network IP).

1. Open `http://localhost:5173` in a browser.
2. Allow location access when prompted to load weather, the map, the 5-day forecast, and air quality for your coordinates (`/`).
3. If you block location access, click one of the 6 preset cities (such as London or New Delhi), or press `Cmd+K`, `Ctrl+K`, or `/` and enter at least 3 characters (for example, `Tokyo`) to open `/city/Tokyo`.
4. Click **View chart** in the hourly forecast card to toggle the 24-hour or 5-day area graph, or click the settings button in the header to switch units and theme.

### Build and Preview

Type-check with `tsc -b` and write the production bundle to `dist/`:

```bash
npm run build
```

Serve the `dist/` build locally:

```bash
npm run preview
```

## API Endpoints & Integrations

MonoWeather calls OpenWeatherMap REST endpoints and loads CARTO basemap styles directly from the browser:

| Integration / Endpoint | Provider       | Path / Identifier                            | Query Parameters                      | Purpose                                                                          |
| ---------------------- | -------------- | -------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------- |
| Current Weather        | OpenWeatherMap | `/data/2.5/weather`                          | `lat`, `lon`, `units=metric`, `appid` | Live temperature, wind, pressure, visibility, clouds, and solar timestamps       |
| 5-Day Forecast         | OpenWeatherMap | `/data/2.5/forecast`                         | `lat`, `lon`, `units=metric`, `appid` | 3-hour interval forecasts (40 data points) and precipitation probability (`pop`) |
| Air Pollution          | OpenWeatherMap | `/data/2.5/air_pollution`                    | `lat`, `lon`, `appid`                 | 5-tier AQI score and 8 gas/particulate concentrations (`µg/m³`)                  |
| Direct Geocoding       | OpenWeatherMap | `/geo/1.0/direct`                            | `q`, `limit=5`, `appid`               | City autocomplete search (`query.trim().length >= 3`)                            |
| Reverse Geocoding      | OpenWeatherMap | `/geo/1.0/reverse`                           | `lat`, `lon`, `limit=1`, `appid`      | Resolves coordinates to city, state, and country labels                          |
| Vector Map Styles      | CARTO Basemaps | `dark-matter-gl-style` / `positron-gl-style` | —                                     | Theme-synchronized dark and light vector map tiles for MapLibre GL               |

> [!NOTE]
> Weather data is fetched in metric units (`units=metric`, wind in `m/s`, pressure in `hPa`, visibility in meters) and converted in the browser by `UnitSettingsProvider` (`src/context/unit-settings-provider.tsx`), so changing units does not trigger new API requests.

## Browser Storage & Geolocation

MonoWeather has no backend database or analytics. Preferences, bookmarks, and search history stay in `localStorage`:

| `localStorage` Key          | Source Module                            | Data Type / Shape                                                                                                                                                                            | Limits & Defaults                             |
| --------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `monoweather_unit_settings` | `src/context/unit-settings-provider.tsx` | JSON Object: `{ tempUnit: "C" \| "F", timeFormat: "12h" \| "24h", windSpeedUnit: "km/h" \| "mph" \| "m/s" \| "knots", pressureUnit: "hPa" \| "psi" \| "mmHg", distanceUnit: "km" \| "mph" }` | Defaults: `C`, `24h`, `km/h`, `hPa`, `km`     |
| `vite-ui-theme`             | `src/context/theme-provider.tsx`         | String Enum: `"dark" \| "light" \| "system"`                                                                                                                                                 | Default: `"dark"` (passed via `App.tsx`)      |
| `favorites`                 | `src/hooks/use-favorite.ts`              | JSON Array of `FavoriteCity`: `[{ id, name, lat, lon, country, state?, addedAt }]`                                                                                                           | Deduplicated by `lat-lon` ID                  |
| `search-history`            | `src/hooks/use-search-history.ts`        | JSON Array of `SearchHistoryItem`: `[{ id, query, lat, lon, name, country, state?, searchedAt }]`                                                                                            | Capped at the 10 most recent unique locations |

Geolocation (`src/hooks/use-geolocation.ts`) uses `navigator.geolocation` with a 10-second timeout and falls back to the preset cities grid when permission is denied or unavailable.

## Deployment

### Cloudflare Pages (Primary Target)

Canonical tags in `index.html`, `public/robots.txt`, and `public/sitemap.xml` point to `https://mono-weather.pages.dev/`:

1. Connect the repository in **Cloudflare Dashboard → Workers & Pages → Create → Pages**.
2. Set the build options:
   - **Framework preset**: `Vite`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
3. Add `VITE_OPENWEATHER_API_KEY` under **Settings → Environment variables**.
4. Deploy.

> [!NOTE]
> `public/_redirects` omits `/* /index.html 200` on purpose. Cloudflare Pages serves `/index.html` for unknown SPA routes (such as `/city/London`) as long as `dist/` has no `404.html` file; adding a catch-all rewrite rule on Cloudflare Pages triggers error code `10021` (infinite loop).

### Other Static Hosts

If you deploy to another static host, set the build command to `npm run build`, the output directory to `dist`, and configure SPA rewrites so direct visits to `/city/:cityName`, `/privacy`, `/privacy-policy`, `/terms`, `/terms-and-conditions`, `/disclaimer`, or `/legal` resolve to `/index.html`:

- **Vercel** (`vercel.json` at project root):
  ```json
  {
    "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
  }
  ```
- **Netlify**: Add `/* /index.html 200` to `public/_redirects`.

## Project Structure

```text
MonoWeather/
├── public/
│   ├── branding/               # Compact & icon SVG logo variants (light/dark)
│   ├── favicon/                # SVG favicon, PWA manifest.json, and PNG icons
│   ├── icons/                  # Local SVG weather condition icons (01d–50n)
│   ├── _redirects              # Cloudflare Pages routing configuration note
│   ├── logo.svg / logo2.svg    # Header logos for dark and light themes
│   ├── og.png                  # Open Graph social preview card
│   ├── robots.txt              # Search crawler directives
│   └── sitemap.xml             # Static XML sitemap
├── src/
│   ├── api/
│   │   ├── config.ts           # OpenWeatherMap base URLs & VITE_OPENWEATHER_API_KEY
│   │   ├── types.ts            # TypeScript interfaces for API payloads
│   │   └── weather.ts          # WeatherAPI client methods
│   ├── components/
│   │   ├── ui/                 # Reusable Radix/shadcn UI primitives & MapLibre wrapper
│   │   ├── air-pollution.tsx   # AQI spectrum & 8-pollutant grid
│   │   ├── city-search.tsx     # Command palette search modal (Cmd+K / Ctrl+K / /)
│   │   ├── current-weather.tsx # Current conditions card, 8-tile grid & solar bar
│   │   ├── favorite-button.tsx # Toggle favorite status for active city
│   │   ├── favorite-cities.tsx # Saved cities shelf
│   │   ├── header.tsx          # Sticky navbar with live UTC clock & controls
│   │   ├── hourly-temperature-chart.tsx # Lazy-loaded Recharts area chart
│   │   ├── hourly-temprature.tsx        # 5-day / 3-hour forecast deck & metric tabs
│   │   ├── layout.tsx          # App shell, React Query status panel & footer
│   │   ├── loading-skeleton.tsx         # Dashboard loading placeholders
│   │   ├── scroll-to-top.tsx   # Route navigation scroll reset
│   │   ├── settings-dialog.tsx # Theme and unit configuration modal
│   │   ├── temperature-toggle.tsx # Legacy temperature toggle (unused)
│   │   ├── theme-toggle.tsx    # Legacy theme toggle (unused)
│   │   ├── weather-details.tsx # Legacy sunrise/sunset card (unused)
│   │   ├── weather-forecast.tsx # Legacy forecast card (unused)
│   │   ├── weather-icon.tsx    # Local SVG weather icon renderer
│   │   └── weather-map.tsx     # Lazy-loaded MapLibre GL map card
│   ├── context/
│   │   ├── temperature-provider.tsx   # Legacy temperature context wrapper
│   │   ├── theme-provider.tsx         # Light / Dark / System theme state
│   │   └── unit-settings-provider.tsx # Unit conversion & formatting context
│   ├── hooks/
│   │   ├── use-favorite.ts       # Favorites state synced with localStorage
│   │   ├── use-geolocation.ts    # Browser Geolocation API hook
│   │   ├── use-local-storage.ts  # Generic JSON localStorage hook
│   │   ├── use-search-history.ts # Recent searches manager (max 10 entries)
│   │   └── use-weather.ts        # React Query hooks & query key factory
│   ├── lib/
│   │   ├── forecast-groups.ts  # Day-grouping helpers for forecast cards
│   │   ├── pressure.ts         # hPa / psi / mmHg conversion utilities
│   │   └── utils.ts            # Tailwind class merging helper (cn)
│   ├── pages/
│   │   ├── legal/              # Privacy Policy, Terms, Disclaimer, and layout wrapper
│   │   ├── city-page.tsx       # Dynamic /city/:cityName route view
│   │   └── weather-dashboard.tsx # Primary local dashboard
│   ├── App.tsx                 # Router, QueryClientProvider & lazy route splits
│   ├── index.css               # Tailwind base styles & CSS theme variables
│   ├── main.tsx                # React DOM mount
│   └── vite-env.d.ts           # Vite client type definitions
├── .env.example                # Environment variable template
├── components.json             # shadcn/ui & @mapcn registry config
├── eslint.config.js            # ESLint 9 flat configuration
├── index.html                  # HTML entry, fonts, SEO & OG meta tags
├── LICENSE                     # MIT License
├── package.json                # Dependencies and npm scripts
├── postcss.config.js           # PostCSS configuration
├── schema.json                 # JSON schema for components.json
├── tailwind.config.js          # Tailwind theme tokens
├── tsconfig.app.json           # TypeScript application compiler options
├── tsconfig.json               # Root TypeScript project references
├── tsconfig.node.json          # TypeScript config for Vite tooling
└── vite.config.ts              # Vite bundler & @ path alias configuration
```

## Available Scripts

| Script    | Command           | Description                                                                                          |
| --------- | ----------------- | ---------------------------------------------------------------------------------------------------- |
| `dev`     | `npm run dev`     | Starts the Vite dev server on `0.0.0.0:5173` with React Query Devtools enabled                       |
| `build`   | `npm run build`   | Runs `tsc -b` and builds the production bundle into `dist/`                                          |
| `preview` | `npm run preview` | Serves the `dist/` production build locally                                                          |
| `lint`    | `npm run lint`    | Runs ESLint (`eslint .`) across TypeScript and TSX files                                             |
| `test`    | `npm run test`    | Runs Node's test runner (`node --test tests/**/*.test.ts`; no `tests/` directory is in the repo yet) |

## License

This project is licensed under the [MIT License](LICENSE).
