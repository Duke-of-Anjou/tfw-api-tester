# ⚡ PingPad — API Tester

A tiny Postman-style API tester in a single HTML file. Pick a method, enter a URL, add headers or a JSON body, and see the status code, response time, size and colour-highlighted JSON.

Built during **The Founders' Web — Day 19**.

## Features
- GET, POST, PUT, PATCH and DELETE requests using the browser's **Fetch API**
- Editable request headers and a JSON body with validation
- Status badge (green 2xx / orange 4xx / red 5xx), response time and size
- Pretty-printed, syntax-highlighted JSON and response headers
- One-click example requests (JSONPlaceholder, httpbin)
- Request history saved in `localStorage`

## Tech
HTML · CSS · vanilla JavaScript (Fetch API, async/await, localStorage)

## Run it
Open `index.html` in a browser. No install needed.

## Deploy
Any static host works: Vercel (root directory = this folder) or GitHub Pages (Settings → Pages → deploy from `main`).
