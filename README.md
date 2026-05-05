# Vue Weather Forecast App

A Vue 3 application built with Vite that displays weather forecast data from a backend API.

## Features

- Fetches weather forecast data from `http://localhost:8080/weatherforecast`
- Displays temperature in Celsius and Fahrenheit
- Shows weather summary for each day

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- Backend API running at `http://localhost:8080/weatherforecast`

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser to `http://localhost:5174` (or the port shown in the terminal)

The app uses a Vite proxy to handle CORS issues during development, routing `/api/*` requests to `https://localhost:7183/*`.

## Project Structure

- `src/App.vue` - Main application component
- `src/main.js` - Application entry point
- `src/style.css` - Global styles

## API Endpoint

The app expects a GET endpoint at `https://localhost:7183/weatherforecast` that returns an array of forecast objects with the following structure:

```json
[
  {
    "date": "2023-01-01T00:00:00",
    "temperatureC": 25,
    "temperatureF": 77,
    "summary": "Warm"
  }
]
```
