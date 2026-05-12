# Toggle Text App
A tiny static demo that shows a single React component which toggles the visibility of a short message.

## Preview
<img width="294" height="155" alt="Screenshot 2026-05-11 at 11 41 11 PM" src="https://github.com/user-attachments/assets/f58a000d-1705-409c-b6f4-5272bf89c1e9" />
<img width="286" height="241" alt="Screenshot 2026-05-11 at 11 41 25 PM" src="https://github.com/user-attachments/assets/545f891e-e57d-4c65-b83a-c2ef3fcec372" />

## Description
This app renders a single interactive component that lets the user show or hide a short piece of text. The interface is a single button labeled either "Show Message" or "Hide Message" depending on the current state; clicking the button flips the visibility and updates the label. The visible message is the text "Hi there!".

Under the hood, the UI is implemented with a tiny React component (`ToggleApp`) that keeps visibility in local component state using the `useState` hook. JSX is compiled in the browser using Babel standalone, so there is no build step — just open the static files in a browser to run the demo.

## Features
- Toggle a short message on and off with a single button.
- Button text updates to reflect the current action ("Show Message" / "Hide Message").
- Small, responsive styling with no external CSS frameworks.

## Technologies
- HTML
- CSS
- React (via CDN)
- Babel standalone (in-browser JSX transform)

## Files of interest
- `index.html` — loads React, ReactDOM, and Babel; mounts the app.
- `index.jsx` — defines and exports the `ToggleApp` React component.
- `styles.css` — basic styling for layout, button, and message.

## Installation & Usage
No build tools or package managers are required — the app runs as static files in any web server.

1. Serve the files from this directory using a simple static server. Examples:

   Using Python (macOS/Linux):
   ```bash
   python3 -m http.server 5173 &
   open http://localhost:5173/
   ```

   Or using Node (if you prefer):
   ```bash
   npx http-server -p 5173
   ```

   Note: the example above uses port 5173 because it's commonly available; adjust the port if needed.

2. Open `http://localhost:5173/` in your browser. Click the button to toggle the message.
