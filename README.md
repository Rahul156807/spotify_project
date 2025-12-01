# Spotify Project (Minimal Web Music Player)

A small front-end demo — a Spotify-like (minimal) music player built with plain HTML, CSS and JavaScript. This repository contains a simple UI for listing songs, play/pause controls, progress bar, and basic next/previous song handling.

## Project structure

- index.html — main UI/markup
- style.css — styling for the player
- script.js — player logic (play/pause, next, previous, progress, per-track selection)
- songs/ — local .mp3 files the player uses
- covers/ — album/cover images used in the UI

## Features

- Displays a list of songs with titles and cover images
- Play / Pause using the central control
- Play individual tracks using per-song controls
- Next and Previous buttons to navigate tracks
- Progress bar that follows playback and allows seeking
- Uses only client-side code (no backend required)

## Known behaviors / notes

- Files are expected to live in `songs/` and `covers/` subfolders relative to the repository root. Example file names present in this repo: `songs/1.mp3`, `songs/2.mp3`, ... and `covers/1.jpg` etc.
- Browser autoplay policies are respected — the player starts only when the user clicks play. This prevents autoplay errors in modern browsers.

## How to run locally

1. Open the project folder in a code editor (for example, VS Code).
2. Start a local static server (recommended) or open `index.html` in a browser.

If you have VS Code, install the Live Server extension and click "Go Live", or run a lightweight static server using Node.js, Python, or similar.

Examples:

- Using VS Code Live Server: open `index.html` and click "Go Live".

- Using Python 3 (Windows PowerShell):

  python -m http.server 5500

Visit http://localhost:5500 (or http://127.0.0.1:5500) and open the app.

## How to test

- Open DevTools (Console) to see logging and to verify there are no uncaught errors.
- Click the play button to start playback — the console should not show NotAllowedError (no autoplay). 
- Click next/previous and verify the song and progress bar update.

## Optional improvements / next steps

- Improve UI/UX for mobile and small widths
- Add track duration display and current time
- Persist last played song in localStorage
- Add volume control and mute button
- Add keyboard support and accessibility tweaks

## License

This project is a demo. Add your preferred license (e.g., MIT) if you plan to use or distribute it.

---

If you'd like, I can expand the README with screenshots, badges, or a small contribution guide before you push to GitHub.