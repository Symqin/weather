# Flutter Weather App (`cuaca`)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B?style=flat-square)

A minimalist mobile weather application built with **Flutter** that detects your current city via GPS and displays real-time temperature and weather conditions with **Lottie** animations.

## Features

- **Automatic Location Detection:** Uses `geolocator` and `geocoding` to resolve the user's current city.
- **Real-Time Weather Data:** Fetches live temperature and weather condition details from the OpenWeatherMap REST API (`http`).
- **Animated Weather UI:** Displays dynamic weather visuals powered by `lottie`.
- **Clean Architecture:** Organized into `models/`, `services/`, and `pages/`.

## Project Structure

```text
lib/
├── main.dart                     # Application entry point
├── models/
│   └── weather_model.dart        # Weather JSON data model
├── services/
│   └── weather_service.dart      # OpenWeatherMap API & location service
└── pages/
    └── weather_page.dart         # Main weather display screen
```

## Getting Started

1. Ensure [Flutter SDK](https://docs.flutter.dev/get-started/install) (`^3.10.8`) is installed.
2. Clone the repository and install packages:
   ```bash
   git clone https://github.com/Symqin/weather.git
   cd weather
   flutter pub get
   ```
3. Configure your OpenWeatherMap API key in `lib/pages/weather_page.dart`.
4. Run the app:
   ```bash
   flutter run
   ```
