# From the Other Side

A Node.js static server for sharing paranormal sightings, reading visitor-submitted reports, and receiving live news-style story updates.

## Installation

1. Clone or download the repository.
2. Install dependencies:

```bash
npm install
```

## Running the App

- Start the server:

```bash
npm start
```

- For development with auto-reload:

```bash
npm run dev
```

The server listens on port `8000` by default.

## Usage

- Open `http://localhost:8000/` to view the homepage.
- Visit `http://localhost:8000/sightings.html` to read saved sightings.
- Visit `http://localhost:8000/upload-sighting.html` to submit a new sighting.
- Visit `http://localhost:8000/news.html` to see live news updates via SSE.

## API Endpoints

- `GET /api`
  - Returns all stored sightings as JSON.
- `POST /api`
  - Accepts JSON payloads for new sightings.
  - Example body:

```json
{
  "location": "Abandoned house",
  "timeStamp": "2026-04-14 21:00",
  "text": "Shadows moving in the hallway.",
  "title": "Night Watch"
}
```

- `GET /api/news`
  - Opens a server-sent events stream that emits random story updates.

## Project Structure

- `server.js` - Node.js server entry point
- `public/` - Static HTML, CSS, and client-side JavaScript
- `data/` - Stored sightings and story data
- `handlers/` - Route handling logic for API requests
- `utils/` - Helper modules for reading data, sanitizing input, parsing JSON, and serving static files
- `events/` - Event emitter logic for sighting events

## Dependencies

- `sanitize-html` - sanitize incoming submission data
- `nodemon` (dev) - automatic restart during development

