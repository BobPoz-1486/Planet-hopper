# Planet Hopper

An astronaut obstacle course across 8 planets (the Moon, Mars, Europa, Venus, Jupiter, Saturn's rings, Uranus and Neptune), with a shuttle flight between them. Made for playing on an iPad, and it works offline once opened.

## Files (all at the top of the repo, no folders)
index.html, three.min.js, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, apple-touch-icon.png, README.md

## First-time setup
1. On GitHub, create a new repository named `Planet-Hopper` (Public).
2. Click "Add file" > "Upload files", drag in all 8 files, then "Commit changes".
3. Go to Settings > Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. Wait a minute or two. The game is at `https://<your-github-name>.github.io/Planet-Hopper/`.
5. On the iPad, open that address in Safari, tap Share > Add to Home Screen.

## Updating later
Upload the new `index.html` and `sw.js` (replace the old ones). The offline cache number in sw.js is planethopper-v1; each update raises it (v2, then v3...) so the iPad picks up the new game.
After uploading, wait a minute or two, then on the iPad open the game from the Home Screen on Wi-Fi, close it completely, and open it again.
The start menu shows the version number, so you can tell which version the iPad is running.
