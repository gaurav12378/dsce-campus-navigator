# Smart Campus Navigation

A 3D interactive map of **Dayananda Sagar College of Engineering (DSCE), Bengaluru** that finds the shortest walking route between any two buildings and guides you with turn-by-turn instructions.

**Live demo:** https://gaurav12378.github.io/dsce-campus-navigator/

Community Project (1BCP308, 3rd Sem, 2026-27) - Department of Computer Science & Engineering, DSCE
Project domain: Societal Problems (Community Project)

## Team

| Name | USN |
|---|---|
| Divith Gowda | 1DS25CS079 |
| Gaurav U | 1DS25CS083 |
| Rishith D | 1DS25CS207 |

Guide: Dr. Kavitha KS

## What it does

- 3D model of the campus (buildings, roads, stairs, plateau, ground level and the sunken walkway) rendered in the browser with Three.js.
- Pick a start and a destination (or tap on the map) and get the shortest route using Dijkstra's algorithm on a graph of roads, footpaths, stairs and passages.
- Turn-by-turn instructions with distance, time and stair count, plus optional voice guidance.
- Live GPS position on the map (needs `https`, which GitHub Pages provides).
- Minimap and compass.
- Layout editor to correct building positions and paths.

## Files

| File | Purpose |
|---|---|
| `index.html` | Project web page (the landing page) |
| `navigator.html` | The navigation app (single file, works offline) |
| `layout-editor.html` | Layout editor for buildings and paths |
| `app-route.jpg`, `app-steps.jpg` | Screenshots used on the web page |

## Run locally

No build step and no dependencies. Download the folder and open `index.html` (or `navigator.html`) in any modern browser.

## Host it (GitHub Pages)

1. Push these files to a repository.
2. Settings -> Pages -> Build and deployment -> Source: **Deploy from a branch**, Branch: **main**, folder: **/ (root)**.
3. Open `https://<your-username>.github.io/<repo-name>/`.

## Built with

HTML, CSS, JavaScript, Three.js (3D rendering), the Geolocation API (live GPS) and the Web Speech API (voice guidance).
