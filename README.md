# KeepMeAwake

An Android application built with Kotlin targeting Android 16 (API 36, Baklava).

## Project Structure

This is a standard Android project with the following structure:

```
KeepMeAwake/
├── app/                          # Main application module
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/keepmeawake/
│   │       │   └── MainActivity.kt
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml
│   │       │   └── values/
│   │       │       └── strings.xml
│   │       └── AndroidManifest.xml
│   ├── build.gradle.kts          # App module build configuration
│   └── proguard-rules.pro        # ProGuard rules
├── gradle/                       # Gradle wrapper files
├── build.gradle.kts              # Root build configuration
├── settings.gradle.kts           # Project settings
├── gradle.properties             # Gradle properties
├── gradlew                       # Gradle wrapper script (Unix)
└── gradlew.bat                   # Gradle wrapper script (Windows)
```

## Build Configuration

- **Target SDK**: Android 16 (API 36, Baklava)
- **Min SDK**: API 26 (Android 8.0)
- **Compile SDK**: API 36
- **Language**: Kotlin 2.1.0
- **Gradle**: 8.9
- **Android Gradle Plugin**: 8.7.3
- **Java Version**: 17

## Dependencies

- AndroidX Core KTX 1.15.0
- AndroidX AppCompat 1.7.0
- Material Components 1.12.0
- ConstraintLayout 2.1.4

## Building the Project

### Using Android Studio

1. Open the project in Android Studio
2. Click "Sync Project with Gradle Files"
3. Run the app using the Run button or `Shift + F10`

### Using Command Line

Build the debug APK:
```bash
./gradlew assembleDebug
```

Install on connected device:
```bash
./gradlew installDebug
```

Run tests:
```bash
./gradlew test
```

## Getting Started

The project includes a basic MainActivity with a simple layout. You can start adding features by modifying:

- `MainActivity.kt` - Main activity logic
- `activity_main.xml` - Main activity layout
- `strings.xml` - String resources
- `AndroidManifest.xml` - App configuration

## License

[Add your license here]
