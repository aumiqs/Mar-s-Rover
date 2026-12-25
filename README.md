# ER-6 Mars Rover Simulator

An interactive Mars rover simulator that runs in the browser. Drive a six-wheel rocker-bogie rover across procedural Martian terrain with autonomous navigation, working suspension, and real NASA Perseverance rover audio.

![ER-6 Mars Rover Simulator](./og.png)

## Live Demo

Deploy with GitHub Pages (instructions below) and open the site on desktop or mobile.

## Features

- **Real rover driving** - 6-wheel rocker-bogie rover with physics-based suspension and steering
- **Autonomous navigation** - rover scans terrain, plans a route, and avoids hazards
- **Manual control** - drive with keyboard or on-screen mobile controls
- **Mobile support** - touch D-pad (right) + AUTO/TURN (left), responsive layout
- **Real Mars audio** - NASA Perseverance (Sol 16) driving sound, with subtle ambient wind
- **Interactive systems** - solar arrays, reactor/radiator, LiDAR, scout rotorcraft, floodlights
- **Multiple terrains/views** - dunes, channel, yardangs, lava flow; ISO/front/side/top/rear views

## Controls

### Desktop
| Key | Action |
|---|---|
| `G` | Toggle autonomy |
| `N` | Next target |
| `W A S D` / Arrow keys | Manual drive |
| `Space` | Stop |
| `T` | Turn in place |
| `Double-click ground` | Drive to point |
| `X` / `R` | Reactor / radiator wings |
| `P` | Solar wings |
| `L` / `I` | LiDAR / soil imager |
| `U` | Scout rotorcraft |
| `F` | Floodlights |
| `[` `]` | Time -/+ 1 hour |
| `1-5` | Camera views |
| `?` | Help |

### Mobile
- **D-pad (right):** Forward / Left / Stop / Right / Reverse
- **Left side:** AUTO, TURN, Sound toggle
- **Top bar:** SYSTEMS / VEHICLE panels

## Run Locally

Because the app uses ES modules, serve it over HTTP (not `file://`):

```bash
# Python
python -m http.server 8765
# then open http://127.0.0.1:8765/
```

Or use any static server (VS Code Live Server, `npx serve`, etc.).

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. In **Settings -> Pages**, set Source to **GitHub Actions** (or "Deploy from a branch" / `main` / root).
3. The included workflow (`.github/workflows/pages.yml`) publishes the site automatically on push to `main`.

## Project Structure

```text
.
??? index.html              # App shell, UI, mobile controls, audio logic
??? assets/
?   ??? index-*.js          # Built application bundle
?   ??? index-*.css         # Built styles
?   ??? rover-drive.mp3     # NASA Perseverance driving audio
??? favicon.svg
??? favicon-32.png
??? apple-touch-icon.png
??? og.png
??? site.webmanifest
??? .github/workflows/pages.yml
??? LICENSE
??? README.md
```

## Audio Credit

Driving audio: NASA/JPL-Caltech - *Sounds of Perseverance Mars Rover Driving (Sol 16)*.  
Source: https://science.nasa.gov/resource/sounds-of-perseverance-mars-rover-driving-sol-16-90-second-highlights/

## Notes

- Best experienced in a modern WebGL2-capable browser (Chrome/Edge/Firefox/Safari).
- On mobile, use landscape for the widest view; touch the screen once to enable audio.
