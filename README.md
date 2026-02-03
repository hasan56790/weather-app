# WeatherVue - Animated Weather App

![WeatherVue Screenshot](https://via.placeholder.com/800x450/1a2980/ffffff?text=WeatherVue+App)

A beautiful, animated weather application built with HTML, CSS, and JavaScript that provides real-time weather information with smooth animations and a responsive design.

## 🌟 Features

- **Real-time Weather Data**: Get current weather conditions and 5-day forecasts
- **Beautiful Animations**: Smooth transitions, pulsing icons, and interactive hover effects
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Temperature Unit Toggle**: Switch between Celsius and Fahrenheit
- **City Search**: Search for weather information in any city worldwide
- **Detailed Information**: Wind speed, humidity, feels-like temperature, and more
- **Error Handling**: Graceful error messages when data can't be fetched

## 📋 Prerequisites

All you need is a modern web browser (Chrome, Firefox, Safari, Edge). No additional installations required.

## 🚀 Quick Start

1. Download or copy the `index.html` file
2. Open it directly in your web browser
3. The app will automatically load weather data for London

## 🔧 API Integration

This app uses [WeatherAPI.com](https://www.weatherapi.com/) with the following configuration:

- **API Key**: `c68ee23deb1c43bb8f995742260901`
- **Base URL**: `https://api.weatherapi.com/v1`
- **Endpoints Used**:
  - Current weather: `/current.json`
  - 5-day forecast: `/forecast.json`
- **Update Frequency**: Data updates every 15 minutes

## 📱 How to Use

1. **Search for a City**:
   - Type a city name in the search box (e.g., "New York", "Tokyo", "Paris")
   - Click the "Search" button or press Enter

2. **View Weather Information**:
   - Current temperature with feels-like temperature
   - Weather condition with animated icon
   - Wind speed and humidity
   - Local time at the location

3. **Toggle Temperature Units**:
   - Click "°C" for Celsius
   - Click "°F" for Fahrenheit

4. **Check 5-Day Forecast**:
   - View weather predictions for the next 5 days
   - Each day shows temperature and condition with icons

## 🎨 Design Features

- **Gradient Backgrounds**: Modern gradient color schemes
- **Card-based Layout**: Clean, organized information display
- **Smooth Animations**:
  - Fade-in effects on page load
  - Pulsing weather icons
  - Slide animations for content
  - Hover effects on buttons and forecast cards
  - Loading spinner with rotation animation

- **Responsive Grid**: Adapts layout for different screen sizes
- **Interactive Elements**: Buttons and inputs with visual feedback

## 📁 File Structure

```
weather-app/
├── index.html          # Main application file (contains all HTML, CSS, and JS)
└── README.md           # This documentation file
```

## 🛠️ Built With

- **HTML5**: For structure and semantic markup
- **CSS3**: For styling, animations, and responsive design
- **JavaScript (ES6+)**: For dynamic functionality and API integration
- **Font Awesome**: For beautiful weather icons
- **WeatherAPI**: For reliable weather data

## 🔒 API Key Security

**Note**: The API key is embedded in the client-side code for demonstration purposes only. In a production environment, you should:
1. Use a backend server to make API calls
2. Store API keys in environment variables
3. Implement rate limiting and caching

## 🌐 Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🐛 Troubleshooting

**Issue**: "Could not fetch weather data" error
- **Solution**: Check your internet connection and ensure the city name is spelled correctly

**Issue**: Weather icons not showing
- **Solution**: Ensure you have an active internet connection to load Font Awesome icons

**Issue**: App looks distorted on mobile
- **Solution**: Refresh the page; the responsive design should adapt automatically

## 📝 Customization

You can easily customize the app by modifying the CSS variables in the `<style>` section:

```css
/* Change primary colors */
background: linear-gradient(135deg, #1a2980, #26d0ce);

/* Adjust animation speeds */
animation: fadeIn 1s ease-out;

/* Modify layout spacing */
padding: 25px;
```

## 🔮 Future Enhancements

Potential features to add:
- Geolocation to detect user's current location
- Weather alerts and notifications
- Historical weather data
- More detailed weather charts
- Theme switching (light/dark mode)
- Favorite cities list
- Weather maps integration

## 📄 License

This project is provided for educational and demonstration purposes.

## 🙏 Acknowledgments

- [WeatherAPI.com](https://www.weatherapi.com/) for providing weather data
- [Font Awesome](https://fontawesome.com/) for beautiful icons
- Inspiration from various weather applications

## 📧 Contact

For questions or feedback about this application, please create an issue in the repository.

<img width="1920" height="1080" alt="Screenshot 2026-02-03 212423" src="https://github.com/user-attachments/assets/d79e4fb5-49f8-457d-9e88-dae338061a41" />


---

**Enjoy checking the weather with beautiful animations!** ☀️🌧️⛅
