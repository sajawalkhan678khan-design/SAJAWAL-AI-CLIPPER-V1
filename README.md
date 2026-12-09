# Sajawal Clipper — AI Studio (Frontend)

Responsive, standalone frontend prototype.

## Run
Open `index.html` in a browser, or serve this folder with any static web server.

## Backend connection
The Generate clips button sends:
`POST /api/jobs`
JSON body:
- `video_url`
- `layout`
- `clip_count`
- `duration_seconds`

For a different backend URL, define `window.SAJAWAL_API_URL` before the app script runs.

## Important
This is the frontend only. It does not download/process videos, authenticate users, store jobs, or provide a secured admin panel yet. Those require the backend and database.
