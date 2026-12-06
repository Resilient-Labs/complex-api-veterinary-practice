# Veterinary Practice API App

A front-end app that helps veterinary teams give location-specific dog-walking advice. Enter a US ZIP code to look up its location, retrieve the current temperature for that area, and see a weather-based recommendation for walking a dog safely.

## Demo

![Allergen Check demo](image/vet.png)
https://dagmawitesfay.github.io/api-veterinary-app/

## Overview

Users enter a US ZIP code to get a location-specific dog-walking recommendation. The app converts the ZIP code into coordinates, retrieves the current temperature for those coordinates, and compares it with a practical temperature guide:

- Below 32°F: keep walks short and consider a coat for small or short-haired dogs
- 32–75°F: normal walks are generally safe
- 76–85°F: shorten the walk and provide water
- Above 85°F: walk early in the morning or evening and avoid hot pavement

This gives veterinary staff or pet owners a quick weather check that supports safer walking decisions rather than presenting raw forecast data alone.

## Tech Stack

This project is a lightweight front-end app using:

- HTML / CSS / JavaScript
- Zippopotam.us for ZIP code location data
- Open-Meteo for the current temperature

## Getting Started

1. Clone the repository.
2. Open `index.html` in a browser, or serve the project with a local static server.

## How It Works

The app follows this workflow:

```text
Enter a US ZIP code
  -> Zippopotam.us resolves the location and coordinates
  -> Open-Meteo returns the current temperature
  -> The app applies the walking-safety temperature guide
  -> A location, temperature, and recommended walking action are displayed
```

## Project Goal

The project demonstrates how a veterinary-facing front-end can combine geolocation and weather data to turn an environmental condition into clear, actionable pet-care guidance.

## License

This project is for learning and demonstration purposes.

