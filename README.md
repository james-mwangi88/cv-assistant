# CV Assistant — Frontend

Responsive static website for the CV Assistant prototype. Host this frontend on GitHub Pages while the Python/Flask agent runs locally and is exposed through an ngrok HTTPS tunnel.

## Structure

```
cv-assistant/
├── index.html
├── css/style.css
├── js/app.js
├── assets/logo.svg
└── README.md
```

## Run locally

Open `index.html` in a browser, or run:

```powershell
py -m http.server 8000
```

Visit `http://localhost:8000`.

## Connect the backend

1. Start the Flask backend and ngrok tunnel.
2. Click **Connect** in the page header.
3. Paste the HTTPS ngrok base URL (for example, `https://example.ngrok-free.app`).
4. The page checks `GET /api/state`, sends chat messages to `POST /api/chat`, and polls `GET /api/jobs/<job_id>`.

The frontend currently expects these backend routes:
- `GET /api/state`
- `POST /api/chat` with JSON `{"message":"..."}`
- `GET /api/jobs/<job_id>`
- `POST /api/reset`

We will align the exact job and confirmation response formats when integrating with the backend. Confirmation controls are not yet fully wired to the backend.

## GitHub Pages

In repository **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.

## Important

GitHub Pages hosts only the static frontend. Python, Flask, the agent and PDF generation remain on the computer running the backend.

The Flask backend must allow cross-origin requests from the published GitHub Pages origin (CORS). The ngrok URL is publicly reachable while the tunnel is running. Do not use this prototype with sensitive personal information until access control and per-user session isolation are implemented and tested. The existing backend may currently share agent memory between visitors.
