# 🌤️ Weather Dashboard App

A responsive weather forecast web application that displays real-time weather conditions and a 5-day forecast for any city in the world, or your current location.

🔗 **Live Demo**: [View App](https://meghana-110403.github.io/weather-forecast/)

---

## ✨ Features

- 🔍 **Search by city name** — get instant weather for any city worldwide
- 📍 **Use current location** — auto-detects your location via browser Geolocation API
- 🌡️ **Current weather** — shows temperature (°C), wind speed, humidity, and weather condition
- 📅 **5-day forecast** — displays daily forecast cards with icons and key metrics
- 📱 **Fully responsive** — works seamlessly on desktop, tablet, and mobile devices
- ⌨️ **Keyboard support** — press Enter to search without clicking the button

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | App structure and layout |
| CSS3 | Styling, responsive design, media queries |
| JavaScript (ES6+) | API calls, DOM manipulation, geolocation |
| OpenWeatherMap API | Real-time weather & forecast data |
| Geocoding API | Convert city names to coordinates |

---

## 🚀 Getting Started

### Prerequisites
- A free API key from [OpenWeatherMap](https://openweathermap.org/api)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ABCDEFGHI-LMOPQRSTUVWXYZ/weather-forecast.git
   cd weather-forecast
   ```

2. **Add your API key**

   Open `script.js` and replace the API key on line 6:
   ```js
   const API_KEY = "your_api_key_here";
   ```

3. **Run the app**

   Simply open `index.html` in your browser — no build tools or server required.

---

## 📡 APIs Used

### [OpenWeatherMap Forecast API](https://openweathermap.org/forecast5)
- Endpoint: `https://api.openweathermap.org/data/2.5/forecast`
- Returns weather data in 3-hour intervals for the next 5 days
- Data used: temperature, wind speed, humidity, weather icon, description

### [OpenWeatherMap Geocoding API](https://openweathermap.org/api/geocoding-api)
- Endpoint: `https://api.openweathermap.org/geo/1.0/direct`
- Converts city name → latitude/longitude for weather lookup

### [Reverse Geocoding API](https://openweathermap.org/api/geocoding-api)
- Endpoint: `https://api.openweathermap.org/geo/1.0/reverse`
- Converts GPS coordinates → city name (used for "current location" feature)

---

## 📁 Project Structure

```
weather-forecast/
│
├── index.html       # App layout and structure
├── style.css        # Styling and responsive media queries
└── script.js        # API integration and DOM logic
```

---

## 🔮 Future Improvements

- [ ] Add hourly forecast view
- [ ] Toggle between Celsius and Fahrenheit
- [ ] Add weather background themes based on conditions (sunny, rainy, etc.)
- [ ] Save recently searched cities using localStorage
- [ ] Add loading spinner during API calls

---

## 👩‍💻 Author

**Sree Meghana Nallagatla**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/sree-meghana-nallagatla)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/ABCDEFGHI-LMOPQRSTUVWXYZ)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
