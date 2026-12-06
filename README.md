[![Live Demo](https://img.shields.io/badge/demo-live%20on%20GitHub%20Pages-brightgreen)](https://msizi-mlaba.github.io/travel_recommodation/)

# TravelBloom — Travel Recommendation Web App

A responsive front-end travel recommendation web application that lets users browse and search destinations, view recommendations dynamically from a local JSON dataset, and navigate across informational pages.

## Live Demo

Deployed via **GitHub Pages**:  
`https://msizi-mlaba.github.io/travel_recommodation/`

## Features

- **Destination Recommendations:** Fetches and renders travel recommendations dynamically from `travel_recommendation_api.json`.
- **Search & Filtering:** Allows visitors to search for destinations or categories and display matching results.
- **Multi-Page Navigation:** Includes dedicated views for the home/recommendation explorer (`index.html`), team/mission (`about_us.html`), and inquiries (`contact_us.html`).

## Tech Stack

- **HTML5** (`index.html`, `about_us.html`, `contact_us.html`)
- **CSS3** (`travel_recommendation.css`)
- **JavaScript (ES6+)** (`travel_recommendation.js` using `fetch()` and DOM manipulation)
- **JSON** (`travel_recommendation_api.json`)
- **GitHub Pages** for static hosting

## Project Structure

```text
travel_recommodation/
├── index.html
├── about_us.html
├── contact_us.html
├── Jetset.png
├── travel_recommendation.css
├── travel_recommendation.js
├── travel_recommendation_api.json
├── LICENSE
└── README.md
