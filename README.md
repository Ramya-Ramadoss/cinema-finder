<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:FF00CC,50:333399,100:00DBDE&text=CINEMA%20FINDER&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=40"/>
</p>

# Cinema Finder

Cinema Finder is a React app for browsing cinema locations across Australia and New Zealand. It displays cinemas on an interactive map, groups them by franchise, and includes a nearby-cinemas view that uses the user's location.

## Features

- Interactive map view powered by Leaflet/MapLibre-related mapping components
- Cinema lists grouped by franchise and country
- Nearby cinema lookup using geolocation
- Australia and New Zealand cinema datasets
- Tests for cinema and franchise data helpers

## Domain

This project belongs to the cinema discovery and location-search domain. It helps users explore cinema chains and individual cinema locations in Australia and New Zealand through a map-first interface.

The app focuses on:

- Finding cinemas by franchise
- Browsing cinemas by country
- Viewing cinema locations on a map
- Finding cinemas near the user's current location

## Tech Stack

- React 18 for the frontend application
- Create React App / `react-scripts` for local development, testing, and builds
- React Router for page routing
- Material UI for layout and interface components
- Leaflet, React Leaflet, MapLibre GL, React Map GL, and Mapbox GL for map rendering
- Turf.js for geographic distance calculations
- Lodash for data utilities
- Notistack for notifications
- React Testing Library and Jest DOM for tests
- JSON files for cinema datasets

## Getting Started

Install dependencies:

```sh
npm install
```

Start the development server:

```sh
npm start
```

The app will run at `http://localhost:3000` by default.

## Available Scripts

Run the test suite:

```sh
npm test
```

Create a production build:

```sh
npm run build
```

Analyze the bundle:

```sh
npm run analyse
```

## Project Structure

```text
public/                 Static app assets
src/App.js              Main application routes and layout
src/components/         React UI and map components
src/data/               Cinema datasets, franchise matching, and tests
src/assets/franchises/  Franchise logos and images
```

## Data

Cinema data lives in `src/data/auCinemas.json` and `src/data/nzCinemas.json`. The combined data is prepared in `src/data/cinemas.js`, where each cinema is tagged with a country code and matched to a franchise.

## Notes

This project uses Create React App scripts. The `prebuild` script removes the existing `build/` directory before creating a new production build.
