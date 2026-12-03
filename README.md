
<div align="center">

# ☁️ Weather App

**A Weather Forecast Application Built with Flutter**

Search for any city and explore its current weather conditions and a three-day forecast through a simple and clean interface.

![Flutter](https://img.shields.io/badge/Flutter-Mobile%20Development-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-SDK%20%3E%3D3.4.0-0175C2?logo=dart&logoColor=white)
![State Management](https://img.shields.io/badge/State%20Management-Riverpod-blue)
![API](https://img.shields.io/badge/API-WeatherAPI-orange)

</div>

---

## 📱 App Showcase

<div align="center">

![Weather App Showcase](https://github.com/user-attachments/assets/b5c3dce0-a062-4c1a-b450-0482f4ac657e)

</div>

## ✨ Features

- **City Search:** Search for weather information by entering a city name.
- **Current Weather:** Display the current temperature and weather condition.
- **Three-Day Forecast:** View weather forecasts for the upcoming three days.
- **Temperature Details:** Display daily minimum and maximum temperatures.
- **Weather Conditions:** Show weather descriptions and corresponding icons.
- **Location Information:** Display the city, region, and country associated with the weather data.
- **Splash Screen:** A simple splash screen displayed when the application starts.
- **Dark Interface:** A dark-themed interface with a custom Google Font.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter & Dart | Application development |
| Riverpod | State management |
| Dio | HTTP requests and API communication |
| WeatherAPI | Weather data provider |
| AutoRoute | Application navigation |
| Google Fonts | Custom typography |
| Intl | Date formatting |

## 🏗️ Project Structure

The project follows a feature-oriented structure, separating weather data handling, services, providers, and UI components.

```text
lib/
├── app.dart
├── main.dart
│
├── core/
│   ├── constant/
│   │   └── image_manger.dart
│   └── router/
│       ├── router.dart
│       └── router.gr.dart
│
└── features/
    ├── data/
    │   ├── models/
    │   │   └── weather_model.dart
    │   ├── provider/
    │   │   ├── provider.dart
    │   │   └── weather_provider/
    │   │       └── weather_provider.dart
    │   ├── service/
    │   │   └── weather_service.dart
    │   └── weather_provider/
    │
    ├── home_page/
    │   ├── views/
    │   │   └── home_page.dart
    │   └── widget/
    │       ├── min_and_max_temp_widget.dart
    │       ├── temp_info_widget.dart
    │       ├── today_weather_widget.dart
    │       ├── weather_list_view_widget.dart
    │       ├── weather_search_detail_widget.dart
    │       └── weather_text_field_widget.dart
    │
    └── splash_page/
        └── splash_page.dart
```

## 🌦️ Weather API Integration

The application uses [WeatherAPI](https://www.weatherapi.com/) to retrieve weather information.

The `WeatherService` class uses Dio to send requests to the forecast endpoint.

The application requests:

- Current weather information.
- Location details.
- A three-day weather forecast.
- Daily minimum and maximum temperatures.
- Weather conditions and icons.

The API response is converted into Dart objects using `WeatherModel` and its related model classes.

## 🔄 State Management

The application uses **Riverpod** to manage weather data and search state.

- `searchProvider`: Stores the city name entered by the user.
- `weatherModelProvider`: Fetches weather information asynchronously.
- `dioProvider`: Provides a Dio instance.
- `weatherServiceProvider`: Provides the weather service.

The UI reacts to asynchronous states, including loading, success, and error.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK.
- Dart SDK `>=3.4.0 <4.0.0`.
- Android Studio or VS Code.
- A WeatherAPI API key.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/elsankary02/weather_app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd weather_app
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure your WeatherAPI key in the weather service before running the application.

5. Run the application:

   ```bash
   flutter run
   ```

## 👨‍💻 Developer

**Mohamed Ibrahim**

Flutter Developer

- GitHub: [@elsankary02](https://github.com/elsankary02)

---

<div align="center">

**Built with Flutter 💙**

</div>
