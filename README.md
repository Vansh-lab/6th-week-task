# Weather Dashboard (Week 6)

A command-line Weather Dashboard that fetches current weather and 5-day forecasts using OpenWeatherMap API. Demonstrates API integration, caching, JSON handling, environment variables, and modular Python design.

## Features

- Current weather for any city worldwide
- 5-day forecast (daily summary from 3-hour data)
- Temperature unit conversion (°C / °F)
- Weather details: humidity, wind speed, pressure, description
- API error handling and retries
- Response caching to reduce API calls
- Favorite cities support
- Beginner-friendly, well-documented code

## API

This project uses OpenWeatherMap (https://openweathermap.org/).

## Folder structure

```
week6-weather-dashboard/
│── weather_app/
│   ├── __init__.py
│   ├── config.py
│   ├── weather_api.py
│   ├── weather_parser.py
│   ├── weather_display.py
│   └── main.py
│── data/
│   ├── cache/
│   └── favorites.json
│── tests/
│   ├── test_api.py
│   ├── test_parser.py
│   └── test_display.py
│── requirements.txt
│── .env.example
│── README.md
└── .gitignore
```

## Setup

1. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Copy `.env.example` to `.env` and set your OpenWeather API key:

```
OPENWEATHER_API_KEY=your_api_key_here
```

4. Run the app:

```bash
python -m weather_app.main
```

Or install locally to get `weather-dashboard` command:

```bash
pip install .
weather-dashboard
```

## Sample output

```
Weather Dashboard
1) Search city
2) View favorites
3) Add favorite
4) Remove favorite
5) Change units (current: metric )
6) Refresh cache for a city
0) Exit
Choose an option:
```

When viewing weather you'll see current conditions and a 5-day summary.

## What I learned

- How to use `requests` and handle network errors
- Managing API keys with `.env` and `python-dotenv`
- Implementing simple file caching to reduce API usage
- Parsing JSON responses and summarizing forecast data
- Building a beginner-friendly CLI

## Challenges & Solutions

- Forecast data is in 3-hour chunks: solved by picking midday entries per day.
- API limits: caching reduces repeated requests.

## Tests

Run tests with:

```bash
python -m pytest tests/
```
