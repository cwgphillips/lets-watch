# lets-watch Specification

## Overview
`lets-watch` is a Single Page Application (SPA) designed to help users discover films based on custom filters and real-time streaming availability.

## Tech Stack
- **Build Tool:** Vite
- **Framework:** React
- **Language:** TypeScript
- **Styling:** Tailwind CSS (recommended)
- **Routing:** React Router
- **Hosting:** Google Firebase Hosting

## Data Sources
The application will query client-side data from:
1. **Semantic Data:** SPARQL endpoints (Wikidata / DBpedia) for advanced custom filtering.
2. **Movie Databases:** TMDB, OMDb for metadata, posters, and ratings.
3. **Streaming Availability:** JustWatch / Watchmode APIs for real-time streaming info.

## Core Features
1. **Advanced Discovery:** Filter movies using a variety of criteria. **Important:** External queries should only be made when the user explicitly clicks the "Search" button. Available filters should include:
   - **Multi-select:** Genre, Country of first release, Key actors, Places available to stream (e.g., Prime, Netflix, Disney+, BBC iPlayer), Age rating.
   - **Range Sliders (no min, no max, or either/both defined):** Release date, Film duration, Rotten Tomatoes score, IMDb score.
2. **Streaming Availability:** Check where a movie is currently streaming based on the user's location.
3. **Movie Details:** View rich metadata, ratings, related media, and an embedded YouTube player for film trailers.
4. **Settings:** Configure API keys for external services (TMDB, OMDb, JustWatch) and user preferences.

## Architecture
- Client-side heavy, minimal backend.
- Service layers for interacting with SPARQL and REST APIs.
- Global state management (e.g., Zustand) for user preferences (streaming services, location).
- **Data Persistence:** 
  - **User Data:** The "My List" feature and application preferences (such as selected "Places Available" for streaming) will be saved locally using the browser's `localStorage` (via Zustand's `persist` middleware). This ensures data is retained seamlessly between sessions.
  - **API Keys:** If users are required to provide their own credentials/API keys (e.g., TMDB, OMDb, JustWatch) to query sources, these will also be securely stored in `localStorage`. This ensures keys remain entirely on the client side and never touch a backend server.
