# Advanced Weather & Air Quality Dashboard

A full-stack weather dashboard web application built for the EPL425 Internet Technologies course at the University of Cyprus.

## Live Demo
https://students.cs.ucy.ac.cy/~gkasap01/425](https://students.cs.ucy.ac.cy/~gkasap01/425

## Features

### Core Functionality
- **Location Search** — Search by region and city using Nominatim geocoding API
- **Current Weather** — Real-time temperature, humidity, pressure, wind speed, cloud cover, sunrise/sunset
- **Interactive Map** — OpenLayers map with temperature and precipitation weather layers
- **24-Hour Forecast** — Detailed 3-hour interval forecast table with expandable details
- **5-Day Charts** — Interactive line charts for temperature, humidity and pressure
- **Weather Extremes** — Animated gauge charts showing max values over 5 days
- **Air Quality** — Real-time AQI, PM2.5, PM10, CO, NO₂, O₃, SO₂ with color coding
- **Request History** — LOG button showing last 5 searches from database

### Bonus Features
- **User Authentication** — Register/Login system with MySQL database
- **Smooth Animations** — Fade-in on scroll
- **Gauge Animations** — Animated gauges
- **Floating Label** — Animated input label
- **Loading Spinner** — Visual feedback during API calls

## Tech Stack

**Frontend:**
- HTML5, CSS, JavaScript
- Bootstrap 5
- Font Awesome 6.5
- OpenLayers 10.8 (Maps)
- Plotly.js 3.3 (Charts & Gauges)

**Backend:**
- PHP
- MySQL

**APIs:**
- [Nominatim](https://nominatim.org/) — Geocoding
- [OpenWeatherMap](https://openweathermap.org/api) — Weather data & map layers
- [AQICN](https://aqicn.org/api/) — Air quality data

## 📁 Project Structure
