![MonoWeather](https://sayedanowar.vercel.app/project-ss/MonoWeather.png)

# MonoWeather

**MonoWeather** is a monochrome, client-side weather telemetry dashboard built using **React 18**, **TypeScript**, **Vite**, **Tailwind CSS**, and **Radix UI**, powered by the **OpenWeatherMap API** and **MapLibre GL**. It delivers real-time atmospheric telemetry, 5-day / 3-hour synoptic forecasts with interactive **Recharts** visualizations, 8-pollutant WHO/CAQI air quality monitoring, and persistent unit/theme customization with zero backend dependencies.

## Features

- **Real-Time Weather Telemetry**: Displays live temperature, feels-like, daily low/high, humidity, Beaufort wind scale, compass wind bearing, peak gusts, barometric pressure, visibility, cloud cover, wet-bulb heat index (Stull 2011 approximation), and a live solar daylight progress bar (`src/components/current-weather.tsx`).
- **5-Day / 3-Hour Forecast Deck**: Horizontally scrollable 3-hour forecast cards grouped by day with wheel-scrubbing support and 7 selectable metric tabs (`Temperature`, `Wind`, `Humidity`, `Pressure`, `Clouds`, `Visibility`, `Heat Index`).
- **Interactive Synoptic Area Charts**: Toggleable **Recharts** area visualizations supporting `24h` (8 intervals) and `5d` (40 intervals) time ranges with precipitation probability tooltips (`src/components/hourly-temperature-chart.tsx`).
- **Air Quality Index (AQI) & Pollutant Breakdown**: 5-tier WHO/CAQI AQI scoring (`Good` to `Very poor`) with health advisories and threshold progress bars across 8 pollutants (**PM₂.₅**, **PM₁₀**, **NO₂**, **O₃**, **SO₂**, **CO**, **NO**, and **NH₃**).
- **Theme-Aware Interactive Radar Map**: Vector map rendered via **MapLibre GL** using CARTO Dark Matter and Positron GL basemaps with zoom, compass, fullscreen controls, and interactive station markers (`src/components/weather-map.tsx`).
- **Command-Palette City Search**: Keyboard-accessible search dialog (`Cmd+K` / `Ctrl+K` / `/`) powered by `cmdk` and debounced (250 ms) OpenWeatherMap Direct Geocoding (`>= 3` characters), paired with up to 10 recent searches.
- **Geolocation & Benchmark Fallback Stations**: Automatic browser GPS detection (`navigator.geolocation`) with quick-access preset stations (**New Delhi**, **Moscow**, **Washington, D.C.**, **London**, **Paris**, **Beijing**) when location access is denied or unavailable.
- **Pinned Favorite Cities**: Bookmark any searched or viewed city to `localStorage` for instant access from the dashboard shelf and command palette.
- **Granular Unit & Theme Settings**: Persistent client-side preferences for Temperature (`°C` / `°F`), Time Format (`12h` / `24h`), Wind Speed (`km/h`, `mph`, `m/s`, `knots`), Atmospheric Pressure (`hPa`, `psi`, `mmHg`), Distance (`km` / `mph`), and Theme (`Light`, `Dark`, `System`).
- **Smart Caching & Code Splitting**: Configured with **TanStack React Query** (5-minute `staleTime`, 10-minute `gcTime`) and lazy-loaded routes, charts, and map chunks for minimal initial payload.

## Tech Stack

**Frontend & UI**
- React 18 & TypeScript (~5.6)
- Vite 5.4
- Tailwind CSS 3.4 (`tailwindcss-animate`)
- Radix UI Primitives (`Dialog`, `Dropdown Menu`, `Scroll Area`, `Separator`, `Switch`, `Tooltip`)
- Lucide React, `cmdk`, Sonner

**Data Fetching & Routing**
- TanStack React Query v5 (`@tanstack/react-query` + Devtools in development)
- React Router DOM v6
- `date-fns`

**Visualization & Mapping**
- MapLibre GL (`maplibre-gl`) with CARTO GL Vector Basemaps
- Recharts (`AreaChart`, `ResponsiveContainer`)

**Upstream APIs & Tooling**
- OpenWeatherMap API v2.5 & Geocoding API v1.0
- ESLint 9, TypeScript ESLint, PostCSS, Autoprefixer

## API Endpoints & Integrations Matrix

MonoWeather communicates directly with OpenWeatherMap REST endpoints and CARTO basemap styles from the browser:

| Integration / Endpoint | Provider       | Path / Identifier                            | Query Parameters                      | Purpose                                                                          |
| ---------------------- | -------------- | -------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------- |
| **Current Weather**    | OpenWeatherMap | `/data/2.5/weather`                          | `lat`, `lon`, `units=metric`, `appid` | Live temperature, wind, pressure, visibility, clouds, and solar timestamps       |
| **5-Day Forecast**     | OpenWeatherMap | `/data/2.5/forecast`                         | `lat`, `lon`, `units=metric`, `appid` | 3-hour interval forecasts (40 data points) and precipitation probability (`pop`) |
| **Air Pollution**      | OpenWeatherMap | `/data/2.5/air_pollution`                    | `lat`, `lon`, `appid`                 | 5-tier AQI score and 8 gas/particulate concentrations (`µg/m³`)                  |
| **Direct Geocoding**   | OpenWeatherMap | `/geo/1.0/direct`                            | `q`, `limit=5`, `appid`               | City/location autocomplete search (`query.trim().length >= 3`)                   |
| **Reverse Geocoding**  | OpenWeatherMap | `/geo/1.0/reverse`                           | `lat`, `lon`, `limit=1`, `appid`      | Resolves GPS coordinates to city, state, and country labels                      |
| **Vector Map Styles**  | CARTO Basemaps | `dark-matter-gl-style` / `positron-gl-style` | —                                     | Theme-synchronized dark and light vector map tiles for MapLibre GL               |

> [!NOTE]
> All weather data is fetched in metric units (`units=metric`, wind in `m/s`, pressure in `hPa`, visibility in meters) and converted client-side by `UnitSettingsProvider` (`src/context/unit-settings-provider.tsx`) so switching units never triggers redundant API requests.

## Project Structure

```text
MonoWeather/
├── public/
│   ├── branding/               # Compact & icon SVG logo variants (light/dark)
│   ├── favicon/                # SVG favicon, PWA manifest.json, and PNG icons
│   ├── icons/                  # Local SVG weather condition icons (01d–50n)
│   ├── _redirects              # Cloudflare Pages routing configuration note
│   ├── GRP.png                 # README banner preview image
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
│   │   ├── current-weather.tsx # Hero conditions card, 8-tile grid & solar arc
│   │   ├── favorite-button.tsx # Toggle favorite status for active city
│   │   ├── favorite-cities.tsx # Pinned favorite stations shelf
│   │   ├── header.tsx          # Sticky navbar with live UTC clock & controls
│   │   ├── hourly-temperature-chart.tsx # Lazy-loaded Recharts area chart
│   │   ├── hourly-temprature.tsx        # 5-day / 3-hour scrub deck & metric tabs
│   │   ├── layout.tsx          # App shell, React Query status monitor & footer
│   │   ├── loading-skeleton.tsx         # Dashboard loading placeholders
│   │   ├── scroll-to-top.tsx   # Route navigation scroll reset
│   │   ├── settings-dialog.tsx # Theme and unit configuration modal
│   │   └── weather-map.tsx     # Lazy-loaded MapLibre GL radar card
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
│   │   ├── legal/              # Privacy Policy, Terms, and Disclaimer pages
│   │   ├── city-page.tsx       # Dynamic /city/:cityName route view
│   │   └── weather-dashboard.tsx # Primary local station dashboard
│   ├── App.tsx                 # Router, QueryClientProvider & lazy route splits
│   └── main.tsx                # React DOM mount
├── .env.example                # Environment variable template
├── eslint.config.js            # ESLint 9 flat configuration
├── index.html                  # HTML entry, fonts, SEO & OG meta tags
├── LICENSE                     # MIT License
├── package.json                # Dependencies and npm scripts
├── tailwind.config.js          # Tailwind theme tokens
├── tsconfig.app.json           # TypeScript application compiler options
└── vite.config.ts              # Vite bundler & @ path alias configuration
```

## Getting Started

### Prerequisites

Make sure you have the following installed and ready:

- **Node.js**: `v18.0.0+` (`v20+` or `v22+` recommended)
- **npm**: Included with Node.js (or compatible package manager)
- **OpenWeatherMap Account**: Free-tier account for an API key at [openweathermap.org](https://openweathermap.org/api)

### Clone the Repository

```bash
git clone https://github.com/iamsayedanowar/MonoWeather.git
cd MonoWeather
```

## Installation

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory (or copy the provided `.env.example`):

```bash
cp .env.example .env
```

Add your OpenWeatherMap API key to `.env`:

```env
# OpenWeather API Key (https://openweathermap.org/api)
VITE_OPENWEATHER_API_KEY=your_openweather_api_key_here
```

#### Environment Variable Reference

| Variable                   | Required | Client-Exposed          | Description                                                                                                                        |
| -------------------------- | -------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `VITE_OPENWEATHER_API_KEY` | Yes      | Yes (`import.meta.env`) | Your OpenWeatherMap API key passed as the `appid` query parameter across weather, forecast, air pollution, and geocoding requests. |

> [!WARNING]
> Because MonoWeather is a static client-side Vite SPA, variables prefixed with `VITE_` are embedded into the built JavaScript bundle. Restrict or monitor key usage from your OpenWeatherMap dashboard if deploying publicly.

### Run the Development Server

```bash
npm run dev
```

Vite binds to `0.0.0.0` (accessible on `http://localhost:5173` and your local network IP).

### Build for Production

```bash
npm run build
```

Type-checks the codebase via `tsc -b` and outputs the production bundle to `dist/`.

### Preview Production Build

```bash
npm run preview
```

## Configuration Guide

### 1. Obtain an OpenWeatherMap API Key

MonoWeather uses OpenWeatherMap's **Current Weather Data**, **5 Day / 3 Hour Forecast**, **Air Pollution API**, and **Geocoding API**—all available on the Free tier.

- **Create an Account**
  - Navigate to [home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up) and register an account.
  - Confirm your email address via the verification link sent by OpenWeatherMap (API keys will return `401 Unauthorized` until email verification is complete).
- **Generate & Copy Your API Key**
  - Sign in and open **Dashboard → My API keys** ([home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)).
  - Copy the default generated key, or enter a name (e.g., `MonoWeather`) and click **Generate**.
  - Paste the key into `VITE_OPENWEATHER_API_KEY` inside your `.env` file.

> [!IMPORTANT]
> Newly created OpenWeatherMap API keys take **10 minutes to 2 hours** to activate on their edge servers. If you immediately receive `401 Unauthorized` (`Weather API Error: Unauthorized`) on startup, wait for activation to finish and retry.

### 2. Client-Side Storage & Data Persistence Schema

MonoWeather intentionally operates with **zero backend database** and zero telemetry tracking. All user preferences, bookmarks, and search history persist locally in the browser's `localStorage`:

| `localStorage` Key          | Source Module                            | Data Type / Shape                                                                                                                                                                            | Limits & Defaults                                 |
| --------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `monoweather_unit_settings` | `src/context/unit-settings-provider.tsx` | JSON Object: `{ tempUnit: "C" \| "F", timeFormat: "12h" \| "24h", windSpeedUnit: "km/h" \| "mph" \| "m/s" \| "knots", pressureUnit: "hPa" \| "psi" \| "mmHg", distanceUnit: "km" \| "mph" }` | Defaults: `C`, `24h`, `km/h`, `hPa`, `km`         |
| `vite-ui-theme`             | `src/context/theme-provider.tsx`         | String Enum: `"dark" \| "light" \| "system"`                                                                                                                                                 | Default: `"dark"` (passed via `App.tsx`)          |
| `favorites`                 | `src/hooks/use-favorite.ts`              | JSON Array of `FavoriteCity`: `[{ id, name, lat, lon, country, state?, addedAt }]`                                                                                                           | Deduplicated by `lat-lon` ID                      |
| `search-history`            | `src/hooks/use-search-history.ts`        | JSON Array of `SearchHistoryItem`: `[{ id, query, lat, lon, name, country, state?, searchedAt }]`                                                                                            | Capped at the **10 most recent** unique locations |

### 3. Browser Geolocation Setup

- Local weather detection relies on the browser `navigator.geolocation` API (`src/hooks/use-geolocation.ts`).
- Geolocation works automatically on `http://localhost` during development and requires **HTTPS** in production environments.
- If location permission is denied or timed out, the dashboard gracefully falls back to the **Popular cities** benchmark grid (`New Delhi`, `Moscow`, `Washington, D.C.`, `London`, `Paris`, `Beijing`) and the `Cmd+K` / `Ctrl+K` city search.

## Deployment

### Cloudflare Pages (Primary Target)

MonoWeather is pre-configured for **Cloudflare Pages** (canonical tags in `index.html` point to `https://mono-weather.pages.dev/`):

1. Connect your repository in **Cloudflare Dashboard → Workers & Pages → Create → Pages**.
2. Configure the build settings:
   - **Framework preset**: `Vite`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
3. Add environment variable under **Settings → Environment variables**:
   - `VITE_OPENWEATHER_API_KEY`: `<your_openweather_api_key>`
4. Deploy.

> [!NOTE]
> `public/_redirects` is intentionally kept free of `/* /index.html 200` rules. Cloudflare Pages natively serves `/index.html` for unknown SPA routes (such as `/city/London`) as long as no `404.html` file is emitted in `dist/`. Adding a catch-all rewrite rule on Cloudflare Pages triggers error code `10021` (infinite loop).

### Vercel / Netlify

If deploying to **Vercel** or **Netlify** instead:
- Set the **Build Command** to `npm run build` and **Output Directory** to `dist`.
- Add `VITE_OPENWEATHER_API_KEY` in the platform's project environment variables dashboard.
- Configure SPA fallback routing so direct visits to `/city/:cityName`, `/privacy`, `/terms`, or `/disclaimer` resolve to `/index.html`:
  - **Vercel**: Add a `vercel.json` at the project root:
    ```json
    {
      "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
    }
    ```
  - **Netlify**: Add `/* /index.html 200` to `public/_redirects`.

## Available Scripts

| Script    | Command           | Description                                                                                                    |
| --------- | ----------------- | -------------------------------------------------------------------------------------------------------------- |
| `dev`     | `npm run dev`     | Starts the Vite development server on `0.0.0.0:5173` with React Query Devtools enabled                         |
| `build`   | `npm run build`   | Runs TypeScript project build (`tsc -b`) followed by Vite production bundling into `dist/`                     |
| `preview` | `npm run preview` | Serves the production `dist/` build locally for verification                                                   |
| `lint`    | `npm run lint`    | Runs ESLint (`eslint .`) across all TypeScript/TSX source files                                                |
| `test`    | `npm run test`    | Executes the Node.js native test runner (`node --test tests/**/*.test.ts`, requires test files under `tests/`) |

## License

This project is licensed under the [MIT License](LICENSE).
