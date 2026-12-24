# World Explorer Android

A mobile-first country discovery app packaged as an Android WebView application.

## Features
- Interactive Leaflet world map; tap a country to open its profile.
- Country search, flags, capital, region, population, area, currencies, languages, calling codes, time zones, borders, driving side and other public country data.
- Save favourites locally, compare two countries, country quiz and world facts.
- Responsive UI designed for Android phones.
- GitHub Actions builds a debug APK on every push to main.

## Build
Open this repository in Android Studio, or use GitHub Actions. Download the World-Explorer-debug-apk artifact and extract the APK.

## Data and connectivity
Map tiles, map boundaries and country records are loaded from public online services (Leaflet/OpenStreetMap/CARTO, GeoJSON and REST Countries). Internet is required for map and fresh country data. Favourites and recently viewed country records are stored locally in the app's WebView storage. Verify travel, visa, legal and economic details with official sources before relying on them.

## Install
On Android, download app-debug.apk, allow installation from your browser/files app when prompted, and install.