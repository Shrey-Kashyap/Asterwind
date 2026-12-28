# Asterwind

**Carry the light.** A quiet, original browser game set above mountain ridges at twilight.

Guide a glowing ember through 18 sky rings. Hold to rise on a thermal; release to descend and restore your wind reserve. The sky changes from twilight to starlight to aurora as the journey progresses.

## Play

[Play Asterwind on GitHub Pages](https://shrey-kashyap.github.io/Asterwind/) (once Pages is enabled).

- **Desktop:** hold Space or Up Arrow to rise; release to glide.
- **Mobile:** press and hold the game area, then release.
- Gather as many stars as possible and cross all 18 rings before losing your three sparks.
- Pause with Escape or the Pause button. Sound effects are optional.
- Your personal best is stored locally on your device.

## Run locally

Download or clone this repository and open `index.html` in a modern browser. No dependencies, build step, API key, backend, or network connection needed.

## Deploy on GitHub Pages

Open **Settings → Pages**, then under **Build and deployment** choose **GitHub Actions** as the source. The included workflow publishes the single-file game automatically on pushes to main. If workflows are disabled or Pages has not been configured, enable them in repository settings and run **Deploy Asterwind** manually from Actions.

## Design

The artwork is generated in Canvas: parallax mountain ridges, a changing night sky, aurora, stars, glowing sky gates and an ember trail. Gameplay uses momentum, a rechargeable thermal reserve and timing. Sound effects are synthesized locally only after the sound toggle is enabled. Reduced-motion preferences remove nonessential trails and ambient movement.

No external image, music or code dependencies. Original gameplay, graphics and interface.
