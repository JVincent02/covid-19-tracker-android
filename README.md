# COVID-19 Tracker for Android

A historical Android prototype for exploring a COVID-19 tracker interface. The Java app includes an overview, a map with place search, statistics, and profile and help screens.

## Code guide

- `app/src/main/java/com/example/covidtracker/Fragment/` contains the app screens.
- `MapsFragment.java` combines Google Maps, Places search, and Android location services.
- `app/build.gradle` configures the app and dependencies.

## Local setup

Open the project in Android Studio using the checked-in Gradle wrapper. Add `MAPS_API_KEY` and `FACEBOOK_APP_ID` for your own test projects to the root `local.properties` file. Enable Maps SDK for Android and Places for your Google project. The Maps and Places components use the same configured key. Android Studio's default debug signing can be used for a local build.

The original app targets Android SDK 29. The legacy build and service integrations have yet to be reverified. The app's content is preserved as a historical prototype.
