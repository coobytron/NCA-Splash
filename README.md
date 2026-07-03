# Text-Driven Life Splash Page

A single-file GitHub Pages splash page inspired by John Conway's Game of Life.

## Concept

The homepage copy is not only displayed as an intro. It also drives the cellular automata system:

- The exact sentence is hashed into a deterministic seed, so the copy itself is the system's starting condition.
- The text is rendered into an invisible pixel map.
- That map seeds the first generation of cells.
- The map continues to bias growth, so the system keeps drifting back toward the language of the page.
- Character codes from the sentence subtly modulate the simulation over time.
- Word pulses periodically inject new living-cell clusters based on the copy.
- Controls are hidden on first load and only become available after entering the page.

## Copy

> Hi, I’m an Art Director utilizing AI to create tooling.  
> Exploring custom visual systems, generative interfaces, and design tools built for real-time creative control.

## Controls

After entering the splash page, click **Controls** or press **C**.

- Cell size
- Speed
- Text gravity
- Mutation
- Persistence / trails
- Seed mode
- Pause, reset, export PNG, invert

Keyboard shortcuts:

- `Enter` — enter the system
- `C` — show/hide controls
- `Space` — pause/resume
- `R` — reset
- `Esc` — close controls

## GitHub Pages setup

1. Create a GitHub repo.
2. Add `index.html` to the root of the repo.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/root`.
6. Save.

GitHub will publish the splash page at your repo's Pages URL.
