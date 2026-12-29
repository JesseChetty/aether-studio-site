# Aether Engine Studio

Official studio website for **Aether Engine** — a voice-reactive AI RPG built solo in Unreal Engine 5.8 by Jesse Chetty (`@JellybeanJCC`).

- **Live Studio Site:** https://aetherengine.studio/
- **Playable Web RPG Engine (WIP):** https://aether-ai-engine.netlify.app/
- **Portfolio:** https://jessechetty-my-portfolio.netlify.app/

## What This Project Showcases

- **Live Voice Co-Op (Kael):** An autonomous AI teammate that listens to real-time player voice commands mid-battle and reacts dynamically.
- **Reactive Boss AI (Rampage):** A 12-foot Frost Titan boss that adapts its behavior based on player actions and voice cues.
- **Real-Time World Shaping (Atlas):** An AI Game Master driving unscripted world events and encounters.
- **7-Day Build Log:** A full chronological breakdown of the solo sprint built in South Africa.

## Repository Structure

```text
.
├── index.html       # Single-page studio site with custom CSS, particle snow canvas & sprint log
├── aether-icon.png  # Brand icon and Open Graph preview asset
└── CNAME            # Custom domain configuration (aetherengine.studio)
```

## Tech Stack

- Semantic HTML5, modern CSS (custom properties, responsive layout)
- Vanilla JavaScript (HTML5 Canvas snow atmosphere, smooth scroll & interactive UI)
- Open Graph / Twitter Card metadata for social previews
- Custom domain deployment via `CNAME` (`aetherengine.studio`)

## Local Preview

Open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
