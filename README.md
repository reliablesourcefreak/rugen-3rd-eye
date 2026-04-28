# Rugen's 3rd Eye

> *Awareness is cybernetic.*

**Live:** [reliablesourcefreak.github.io/rugen-3rd-eye](https://reliablesourcefreak.github.io/rugen-3rd-eye)  
**Stack:** Vanilla HTML · CSS · JavaScript · Web Audio API · Canvas API  
**Author:** Mohammed Makki (Konvana)  
**Role in Ecosystem:** Verbal Cortex — worldview hub, transmission centre, twin kernel alongside Rubiculous

---

## Overview

Rugen's 3rd Eye is the verbal cortex of the Konvana ecosystem. Not a blog. Not a portfolio. An inhabitable transmission space — visitors enter, orient, and leave changed.

Think HackerNoon merged with a cybernetic think tank: raw signal, philosophy, and systems thinking delivered through a terminal-aesthetic environment. You come. You use it. You leave. Like using an AI — you arrive with a question and leave with clarity.

Twin kernel alongside Rubiculous — where Rubiculous is the motor cortex (the builder), Rugen is the verbal cortex (the thinker). Neither is above the other. Different outputs of the same mind.

---

## Architecture

Single-file monolithic HTML. All CSS, JavaScript, and content in one file.

### Pages / Sections

| Section | Description |
|---|---|
| Home | Hero, The Void terminal feed, post feed |
| Article | Single post reader with related posts |
| Neural Network | Interactive Canvas node-link graph of ideas, draggable |
| About | Identity and philosophy |
| Category pages | Per-category post filtering |
| Admin | Password-protected post management |

### Key Features

**Boot Sequence** — Full animated terminal boot screen on first load. System initialisation lines, progress bar, title reveal.

**The Void** — Live terminal feed auto-generating transmission lines. Atmospheric signal noise.

**Neural Network Visualiser** — Canvas-based interactive node-link diagram. Nodes draggable. Built with raw Canvas API, no libraries.

**Jukebox / Music Bar** — Web Audio API music player with VU meter visualisation. Generative ambient audio.

**Operator Shell** — Fixed bottom terminal shell panel for navigation.

**System Health Monitor** — htop-style simulated system metrics panel.

**Operator Log** — Live event log with session stats, tabbed interface.

**AI Chatbot** — Fixed chat widget, ready for live API connection.

**Admin Panel** — Password-protected post management via localStorage.

---

## Design System

| Property | Value |
|---|---|
| Background | `#070c10` — near-black |
| Primary | `#00FF41` — terminal green |
| Accent 1 | `#00E5FF` — cyan |
| Accent 2 | `#FF0080` — magenta |
| Font | JetBrains Mono, Fira Code |
| Grid | 50px × 50px green grid overlay |
| Scanlines | CSS repeating-linear-gradient overlay |

---

## Post Structure

```javascript
{
  id: "unique-id",
  title: "POST TITLE",
  excerpt: "Short description",
  category: "SYSTEMS",
  tags: ["tag1", "tag2"],
  readTime: "N min",
  createdAt: "YYYY-MM-DD",
  status: "published",
  content: `Markdown body with ## headings`
}
```

### Categories
- `SYSTEMS` — systems thinking, complexity, cybernetics
- `PHILOSOPHY` — epistemology, ontology, phenomenology  
- `TECHNOLOGY` — AI, software, infrastructure
- `CULTURE` — society, media, language

---

## Deployment

**Platform:** GitHub Pages — free, no credit limits  
**URL:** reliablesourcefreak.github.io/rugen-3rd-eye  
**Method:** Upload index.html → Settings → Pages → Deploy from main  
**Build step:** None. Single file serves the entire application.

---

## Roadmap

- [x] Initial build on Replit
- [x] Rebuilt and redesigned in Claude
- [x] Deployed to GitHub Pages
- [ ] Link to Makki Writes and Atelier from hub navigation
- [ ] Extract posts into external JSON for easier content updates
- [ ] Connect AI chatbot to live API endpoint
- [ ] Add more transmissions and posts

---

## Ecosystem Position

```
        OCTOPUS METHOD
        (meta-layer blueprint)
               |
       ┌───────┴───────┐
       │               │
  RUBICULOUS     RUGEN'S 3RD EYE
  Motor Cortex   Verbal Cortex
  Builder        Thinker
       │               │
       └───────┬───────┘
               │
       ┌───────┼───────┐
       │       │       │
  Makki    Atelier  Octopus
  Writes   Archive  Method
                   (product)
```

---

*Part of the Konvana ecosystem. Built by Mohammed Makki.*  
*"Pain is information. Orbits absorb evolution. Core stays inert."*
