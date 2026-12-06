# PawAir — Check Before Walks 🐾

**Check the air before you grab the leash.**

PawAir is a browser-based air-quality application that helps dog owners make more informed decisions about outdoor walks.

By entering a US ZIP code, users can explore local air-quality conditions, including the US Air Quality Index (AQI) and fine particulate matter (PM2.5).

The application combines location information with environmental data to present an accessible snapshot of current air conditions.

## Live Demo

[Explore PawAir](https://pawair.pages.dev/)

## Application Preview

![PawAir air-quality checker showing results for ZIP code 10003](img/pawair-check-before-walks.png)

## Features

- **ZIP Code Search:** Look up local air-quality information using a US ZIP code.
- **Location-Based Data:** Convert ZIP codes into geographic coordinates.
- **Air-Quality Monitoring:** Retrieve current US AQI and PM2.5 measurements.
- **Condition-Based Guidance:** Display a contextual message based on the retrieved AQI.
- **Dynamic Results:** Update the interface with air-quality information without reloading the page.
- **Multi-API Integration:** Connect location data with environmental measurements from separate services.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Search interface and content structure |
| CSS3 | Responsive styling and visual presentation |
| JavaScript | Application logic, conditional messaging, and DOM manipulation |
| Fetch API | Asynchronous requests to external APIs |
| Zippopotam.us API | ZIP code lookup and geographic coordinates |
| Open-Meteo Air Quality API | Current US AQI and PM2.5 measurements |

## Technical Highlights

### Sequential API Integration

PawAir combines two independent services to deliver location-specific information.

The application first sends the user's ZIP code to Zippopotam.us and retrieves geographic coordinates.

Those coordinates are then incorporated into a second request to Open-Meteo's Air Quality API.

This demonstrates how data returned from one API can be used to construct a subsequent request to another service.

### Asynchronous Data Processing

JavaScript's Fetch API handles both external requests asynchronously.

Once air-quality information is retrieved, the application extracts the current US AQI and PM2.5 measurements.

The results are displayed dynamically without requiring a page refresh.

### Conditional Air-Quality Messaging

PawAir evaluates the returned AQI value and generates one of three messages:

- **AQI 0–50:** Air quality looks good for a walk.
- **AQI 51–100:** Air quality is moderate; keep an eye on sensitive pets.
- **AQI above 100:** Air quality may not be ideal for a long walk.

These messages are simplified informational guidance based on general AQI categories rather than individualized veterinary advice.

### Dynamic Interface Rendering

The application generates a results section containing the searched ZIP code, air-quality measurements, and corresponding message.

Users can enter another ZIP code to retrieve updated results for a different location.

## Product Roadmap

PawAir provides a foundation for a more comprehensive pet-focused environmental awareness experience.

Potential enhancements include:

- **Expanded Environmental Insights:** Incorporate temperature, humidity, pollen, and other outdoor conditions.
- **Location Discovery:** Support searches by city and automatic location detection.
- **Air-Quality Trends:** Display historical conditions and short-term forecasts.
- **Interactive Maps:** Visualize environmental conditions across neighborhoods and walking routes.
- **Pet-Centered Educational Resources:** Provide accessible information about how environmental conditions may affect pets, supported by veterinary and scientific references.
- **Personalized Alerts:** Allow users to monitor selected locations and receive notifications when conditions change.
- **Enhanced Accessibility:** Improve usability across devices and assistive technologies.

These features represent potential future enhancements rather than functionality currently available.

## Getting Started

### Run Locally

1. Clone the repository's `answer` branch:

   ```bash
   git clone --branch answer --single-branch https://github.com/BuilderPlayground/complex-api-veterinary-practice.git
   ```

2. Navigate to the project directory:

   ```bash
   cd complex-api-veterinary-practice
   ```

3. Open the project in VS Code.

4. Launch `index.html` using Live Server.

5. Enter a US ZIP code and select **Check Air**.

The application requires an internet connection to retrieve location and air-quality data.

## Project Structure

```text
complex-api-veterinary-practice/
├── css/
│   ├── normalize.css
│   ├── reset.css
│   └── style.css
├── img/
│   └── pawair-check-before-walks.png
├── js/
│   └── main.js
├── .gitignore
├── index.html
└── README.md
```

## Responsible Use

PawAir is an informational prototype, not a veterinary diagnostic or medical advice service.

General air-quality measurements do not establish whether outdoor activity is safe for an individual animal. Pet owners should consider their pet's health, environmental conditions, and appropriate professional guidance when making care decisions.

## Credits & Acknowledgments

Built using the [Resilient Labs starter repository](https://github.com/Resilient-Labs/complex-api-veterinary-practice).

Location data is provided by [Zippopotam.us](https://www.zippopotam.us/).

Air-quality information is retrieved through the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api).
