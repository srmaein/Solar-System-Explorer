# Solar System Explorer

An interactive Solar System explorer built with **pure CSS** — no JavaScript, no frameworks. Click any planet to explore it, with animated orbits, moons, and detailed fact panels.

---

## Live Preview

Open directly in any browser:

```
index.html
```

Zero setup. Zero dependencies. Just HTML + CSS.

---

## What's Inside

### 9 Celestial Bodies
| Planet | Type | Moons Shown |
|--------|------|-------------|
| Mercury | Rocky planet | — |
| Venus | Rocky planet | — |
| Earth | Rocky planet | Moon |
| Mars | Rocky planet | Deimos, Phobos |
| Jupiter | Gas giant | Io, Europa, Ganymede |
| Saturn | Gas giant | Titan, Dione, Enceladus |
| Uranus | Ice giant | Miranda, Ariel, Umbriel |
| Neptune | Ice giant | Triton, Proteus, Nereid |
| Pluto | Dwarf planet | — |

### Features
- Animated **orbital rings** for each planet
- **Moon trajectories** orbiting their planets
- Click planet → **info card** with distance from Sun (AU)
- Click "Read More" → **full detail panel** slides in
- Sidebar **planet menu** for quick navigation

---

## How It Works (Pure CSS Magic)

The entire interactivity is built using:

### Radio Input Hack
```html
<input type="radio" id="mercury" name="planet">
<label for="mercury">Mercury</label>
```

CSS `:checked` state drives all animations and panel visibility — no JavaScript needed.

### Orbital Animation
```css
/* Planets rotate around the sun via CSS transform */
@keyframes orbit {
  from { transform: rotate(0deg) translateX(radius) rotate(0deg); }
  to   { transform: rotate(360deg) translateX(radius) rotate(-360deg); }
}
```

### Detail Panel Reveal
```css
input:checked ~ .panel {
  transform: translateX(0);  /* slides in */
}
```

---

## Tech Stack

| | |
|---|---|
| **HTML** | Semantic structure, radio inputs for state |
| **CSS** | Animations, transitions, `:checked` selector magic |
| **Font Awesome** | Icons via CDN |
| **JavaScript** | None |

---

## File Structure

```
Soler/
├── index.html    ← Full app structure + planet content
└── style.css     ← All animations, layout, and interactions
```

---

## Planet Facts Included

Each planet has a detailed panel with:
- Historical discovery info
- Physical characteristics
- Orbital data
- Interesting facts

Covers Mercury through Pluto — 9 celestial bodies total.

---

## Browser Support

Works in all modern browsers that support:
- CSS animations
- CSS `:checked` pseudo-class
- CSS transforms

No polyfills needed.

---

*Built with HTML + CSS only · No JavaScript · No frameworks*
