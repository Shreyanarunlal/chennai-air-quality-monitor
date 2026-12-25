# Chennai Air Quality Monitoring Dashboard

A simple, browser-based dashboard that visualizes air-pollution indicators for selected locations in Chennai. The interface displays estimated AQI, PM2.5, PM10, and CO₂ values, with a comparison chart and a detailed view for each location.

> **Important:** This is an academic/demo project. The values in the dashboard are hard-coded sample data, not live measurements. The AQI is estimated using the project's simplified formula (`PM2.5 × 3`) and should not be treated as an official AQI reading or used for health decisions.

## Features

- Overview cards for five Chennai locations
- Estimated AQI derived from PM2.5
- PM2.5, PM10, and CO₂ readings for each location
- Interactive comparison chart
- Individual location detail view
- Glassmorphism-style interface

## Locations included

- Easwari Engineering College
- DLF IT Park, Manapakkam
- Porur – Ram Nagar
- KK Nagar
- LIC Area

## Built with

- HTML5
- CSS3
- Vanilla JavaScript
- [Apache ECharts](https://echarts.apache.org/) for charts
- [Font Awesome](https://fontawesome.com/) for icons
- Google Fonts (Poppins)

## Run locally

No build tools or installation are required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Ensure you have an internet connection for the externally hosted chart, icon, and font libraries.

Or run a local server from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```text
chennai-air-quality-monitor/
├── index.html       # Dashboard structure, styles, data, and JavaScript
├── download.jfif    # Dashboard background image
├── README.md        # Project documentation
└── .gitignore       # Git ignore rules
```

## Data and calculation

The sample readings are defined in the `locationsRaw` array in `index.html`. The dashboard calculates an approximate AQI using:

```js
function approxAQI(pm25) {
  return Math.round(pm25 * 3);
}
```

This simplified calculation is included only to demonstrate the dashboard interface; it is not an official AQI calculation method.

## Possible future improvements

- Connect to a trusted, real-time air-quality data API
- Use an official AQI calculation method appropriate to the selected standard
- Add date/time stamps and historical trends
- Add more monitoring locations
- Improve accessibility and mobile responsiveness
- Add threshold-based alerts

## License

No license is currently specified. Add a license before allowing others to reuse, modify, or distribute this project.
