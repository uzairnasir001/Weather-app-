# Weather App

A modern, responsive weather application built with React and Vite that provides real-time weather information for any city worldwide.

## Features

- 🌍 **City Search**: Search for weather information by entering any city name
- 🌡️ **Temperature Display**: Shows current temperature in Celsius
- 💧 **Humidity**: Displays current humidity levels
- 💨 **Wind Speed**: Shows wind speed in km/h
- 🎨 **Weather Icons**: Dynamic weather icons based on current conditions (clear, clouds, rain, snow, etc.)
- ⚡ **Fast & Responsive**: Built with Vite for lightning-fast development and build times
- 📱 **Mobile Responsive**: Fully optimized for mobile devices (phones, tablets) with responsive layouts for all screen sizes
- 🎯 **Touch Friendly**: Optimized UI controls for touch interactions on mobile devices

## Tech Stack

- **Frontend Framework**: React 19
- **Build Tool**: Vite 8
- **API**: OpenWeatherMap API
- **Styling**: CSS
- **Linting**: ESLint

## Prerequisites

Before running this project, make sure you have:

- Node.js (v14 or higher)
- npm or yarn package manager
- An API key from [OpenWeatherMap](https://openweathermap.org/api)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Weather-app-
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the root directory and add your OpenWeatherMap API key:
```
VITE_APP_ID=your_api_key_here
```

## Running the Application

### Development Mode
Start the development server with hot module replacement:
```bash
npm run dev
```
The app will be available at `http://localhost:5173` (or another port if 5173 is in use).

### Build for Production
Create an optimized production build:
```bash
npm run build
```

### Preview Production Build
Preview the production build locally:
```bash
npm run preview
```

## Project Structure

```
Weather-app-/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images and icons for weather conditions
│   ├── components/
│   │   ├── Weather.jsx # Main weather component
│   │   └── Weather.css # Component styles
│   ├── App.jsx         # Main app component
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── index.html          # HTML template
├── package.json        # Project dependencies and scripts
├── vite.config.js      # Vite configuration
├── eslint.config.js    # ESLint configuration
└── README.md           # This file
```

## Usage

1. Open the application in your browser
2. Enter a city name in the search bar
3. Click the search icon or press Enter
4. The app will display:
   - Current temperature
   - Weather condition with icon
   - Humidity percentage
   - Wind speed

The app loads Lahore weather by default on initial load.

## Linting

Run ESLint to check code quality:
```bash
npm run lint
```

## API Integration

This app uses the [OpenWeatherMap API](https://openweathermap.org/api) to fetch real-time weather data. The API call is made to:
```
https://api.openweathermap.org/data/2.5/weather
```

## Features in Detail

- **Real-time Data**: Fetches current weather information for any city
- **Error Handling**: Displays alerts for invalid city names or API errors
- **Weather Icons**: Shows contextual weather icons (sunny, cloudy, rainy, snowy, etc.)
- **Metric Units**: Temperature displayed in Celsius, wind speed in km/h

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Responsive Design

The Weather App is fully responsive and optimized for all device sizes:

- **Mobile Phones** (up to 480px): Compact layout with stacked weather information, optimized touch controls, and adjusted font sizes
- **Tablets** (480px - 767px): Enhanced layout with better spacing and readable text
- **Desktop** (768px+): Full-featured layout with original sizing and optimal spacing
- **Landscape Orientation**: Special adjustments for landscape viewing on mobile devices

The app automatically adapts its layout, font sizes, and spacing based on screen size and orientation for the best viewing experience across all devices.

## License

This project is open source and available for personal and educational use.

## Contributing

Feel free to fork this repository and submit pull requests for any improvements or bug fixes.

## Troubleshooting

- **Weather data not loading**: Ensure your API key is correctly added to the `.env.local` file
- **Search not working**: Make sure you've entered a valid city name
- **Styling issues**: Clear browser cache or try a hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

## Future Enhancements

- 5-day weather forecast
- Multiple city tracking
- Geolocation support
- Dark/light theme toggle
- Weather alerts and warnings
- Unit toggle (Celsius/Fahrenheit)

---

**Developed with ❤️ using React and Vite**
