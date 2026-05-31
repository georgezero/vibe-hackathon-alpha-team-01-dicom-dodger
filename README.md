# DICOM Dodgers — Dicom Dodger

> Dodge incoming DICOM parsing errors before they crash your radiologist workflow. A fast-paced arcade shooter built with HTML5 Canvas — entirely developed with Claude Code.

**Demo:** [https://georgezero.github.io/vibe-hackathon-alpha-team-01-dicom-dodger](https://georgezero.github.io/vibe-hackathon-alpha-team-01-dicom-dodger)
**Hackathon:** Vibe Hackathon 2025 · Team 01
**License:** MIT

## Team

- **Alex Chen** — Lead Developer
- **Maya Rodriguez** — Design + Prompting

## Installation

```bash
npm install
```

## Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

Or open `index.html` directly — no build step required for the base game.

## Build for Production

```bash
npm run build
```

Output goes to `dist/`.

## How to Play

Dodge DICOM parse errors — arrow keys to move, SPACE to fire.

## Architecture

See [docs/architecture.md](docs/architecture.md) for full design notes.

## Agent Development Notes

See [AGENTS.md](AGENTS.md) for instructions on working with this repo using AI coding agents.

See [docs/prompts.md](docs/prompts.md) for the key prompts used during development.

## Known Limitations

Mobile touch controls not implemented. Only tested in Chrome and Firefox.

## Sample Data

See [sample-data/](sample-data/) for example game states and test fixtures.
