# IP App

An Android app that looks up information about an IP address: location, network, country details, currency, and time zone. Every lookup is saved locally, so you keep a history of the addresses you have checked.

Data comes from the free [ipapi.co](https://ipapi.co) JSON API. No API key is required.

## Features

- **Look up any IPv4 or IPv6 address** from the search field (press the search key on the keyboard).
- **Details returned by ipapi.co**, including:
  - city, region, postal code, latitude and longitude
  - country name and code, capital, population, area, calling code, top-level domain, EU membership
  - currency, languages, time zone, and UTC offset
  - network, ASN, and organisation (ISP)
- **Lookup history** saved in a local Room database and shown as a list (IP and country).
- Loading indicator, and a snackbar when a lookup fails.

## Tech stack

| Area | Library |
| --- | --- |
| UI | Jetpack Compose, Material 3 |
| Architecture | MVVM, repository pattern (data / domain / presentation) |
| Dependency injection | Hilt |
| Networking | Retrofit, OkHttp with logging interceptor, Gson |
| Local storage | Room |
| Logging | Timber |
| Async | Kotlin coroutines and Flow |

## Project structure

```text
app/src/main/java/com/example/ipapp/
├── common/           Constants (BASE_URL) and the Resource wrapper
├── data/
│   ├── local/        Room database, DAO, and IpAddressEntity
│   └── remote/       Retrofit IpApi, DTO, mapper, repository interface
├── di/               Hilt AppModule
├── domain/           IpAddress model and IpAddressRepositoryImpl
└── presentation/     MainActivity (Compose UI), ViewModel, and UI state
```

The API call is a single endpoint:

```text
GET https://ipapi.co/{ip}/json/
```

## Getting started

### Requirements

- Android Studio (Hedgehog or newer recommended)
- JDK 17
- An Android device or emulator with Android 8.0 (API 26) or newer, with internet access

### Build and run

Open the project in Android Studio and press **Run**. Android Studio downloads the right Gradle version on the first sync.

From the command line, note that the Gradle wrapper files (`gradle/wrapper/`) are not in the repository. Generate them once with a locally installed Gradle 8.0 or newer, then build:

```bash
gradle wrapper --gradle-version 8.0
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

The project uses Android Gradle Plugin 8.1.1, which needs Gradle 8.0 or newer.

## Notes and limitations

- ipapi.co's free tier is rate limited. When it is exceeded, the lookup fails and the app shows an error.
- The detail view prints the full result as plain text; there is no formatted detail screen yet.
- Dependencies date from 2023 (Compose BOM 2023.03, compile SDK 33). Android Studio may suggest upgrades; the project builds as is with JDK 17.

This is a learning project that demonstrates Retrofit, Room caching, and Hilt in a Compose app.
