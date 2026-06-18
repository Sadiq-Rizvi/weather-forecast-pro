# Weather Forecast Web Application

A real-time weather forecast web application that displays current weather information including temperature, humidity, wind speed, and weather conditions for any city in the world.

## 📋 Introduction

Weather Forecast Project is a web-based application that shows real-time weather information such as:

- **Temperature** (Current and Feels Like)
- **Humidity**
- **Wind Speed**
- **Atmospheric Pressure**
- **Weather Condition** (Sunny, Cloudy, Rainy, etc.)

This project uses the OpenWeatherMap API to fetch data from the internet and displays it to users in a simple, user-friendly format.

## 🎯 Objective

The main objectives of this project are:

- Provide users with real-time weather details
- Allow users to check weather by entering a city name
- Understand API integration concepts
- Learn frontend and backend connection principles
- Practice working with JSON data and asynchronous JavaScript

## 🛠️ Technologies Used

- **HTML** – Structure and layout
- **CSS** – Design, styling, and responsive layout
- **JavaScript** – API integration and dynamic content
- **OpenWeatherMap API** – Real-time weather data source

> This project falls under the category of dynamic web applications.

## 🔄 Working Principle

Step-by-step process:

1. User enters a city name on the website
2. JavaScript sends a request to the Weather API
3. Weather API server responds with data in JSON format
4. JavaScript processes the received data
5. Weather details are displayed on the webpage

📌 **Note:** Data from the API is real-time, so information stays updated.

## 🌐 API (Application Programming Interface)

An API is a bridge that enables communication between:

- Our website ↔️ Weather server

**Example Flow:**
```
City name → API request → Weather server → JSON response → Website
```

## ✨ Features

- ✅ Real-time weather updates
- ✅ City-based search functionality
- ✅ Simple and user-friendly interface
- ✅ Fast response times
- ✅ Internet-based data
- ✅ Responsive design for mobile and desktop
- ✅ Weather icons for visual representation

## 🚀 Setup Instructions

### 1. Get API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Create a free account
3. Generate your API key from the dashboard

### 2. Configure the Application

1. Open `script.js`
2. Replace `YOUR_API_KEY_HERE` with your actual API key:
   ```javascript
   const API_KEY = 'your_actual_api_key_here';
   ```

### 3. Run the Application

1. Open `index.html` in your web browser
2. Enter a city name in the search box
3. Click "Search" or press Enter
4. View the weather information

## 📁 Project Structure

```
weather-forecast-app/
│
├── index.html          # Main HTML file
├── style.css           # CSS styling
├── script.js           # JavaScript logic and API integration
└── README.md           # Project documentation
```

## 💡 Advantages

✔ Accurate weather information  
✔ Easy to use  
✔ Time-saving  
✔ Helpful for travel and planning  
✔ Modern and responsive design  
✔ Free to use

## ⚠️ Limitations

❌ Internet connection required  
❌ Depends on API key  
❌ Free API has limited requests (60 calls/minute)  
❌ Weather data accuracy depends on the API provider

## 🎓 Learning Outcomes

Through this project, you will gain practical knowledge of:

- API integration and HTTP requests
- JavaScript asynchronous programming (async/await)
- DOM manipulation
- Error handling
- JSON data parsing
- Real-time data handling
- Responsive web design
- User interface design principles

## 🔧 Customization

You can customize the application by:

- Changing the color scheme in `style.css`
- Adding more weather parameters (UV index, visibility, etc.)
- Implementing weather forecast for multiple days
- Adding geolocation to detect user's current location
- Storing favorite cities in local storage
- Adding unit conversion (Celsius/Fahrenheit)

## 📝 Conclusion

Weather Forecast Project is a useful real-life web application that utilizes modern web technologies. This project provides practical knowledge of API integration, JavaScript logic, and real-time data handling, making it an excellent learning resource for web development.

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements.

## 📧 Support

For any issues or questions, please refer to the [OpenWeatherMap API Documentation](https://openweathermap.org/api).

---

**Happy Coding! 🌤️**
