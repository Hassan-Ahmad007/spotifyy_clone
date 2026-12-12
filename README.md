# Spotify Clone

A responsive Spotify-inspired music player built with HTML, CSS, and vanilla JavaScript.

## Features

- Browse playlist cards for Calm, Angry, Beats, and Popular Songs
- Play, pause, skip, and return to previous tracks
- Seek through the current track
- Adjust volume or mute playback
- Responsive layout with a slide-out library on mobile screens

## Tech Stack

- HTML5
- CSS3
- JavaScript
- HTML5 Audio API

## Getting Started

Because the app loads playlists and audio through HTTP requests, open it from a local web server rather than by opening `index.html` directly.

1. Clone the repository:

   ```bash
   git clone https://github.com/Hassan-Ahmad007/spotifyy_clone.git
   cd spotifyy_clone
   ```

2. Start a local server on port 3000:

   ```bash
   python3 -m http.server 3000
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```text
.
├── index.html       # Application markup
├── index.css        # Layout, player styles, and responsive breakpoints
├── script.js        # Playlist, audio, and player controls
├── musics/          # Playlist folders, cover art, metadata, and MP3 files
├── *.svg            # Interface icons
└── favicon.ico
```

## Adding a Playlist

Add a new folder inside `musics/` containing:

- `info.json` with a `title` and `description`
- `cover.jfif` for the playlist artwork
- One or more `.mp3` tracks

Example `info.json`:

```json
{
  "title": "My Playlist",
  "description": "A collection of my favorite tracks"
}
```

The folder name becomes the playlist identifier automatically.
