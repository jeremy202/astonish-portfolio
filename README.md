# Abraham Owunaka Astonish — Portfolio

**Interactive Motion Designer · Director · Creative Founder @ AIMVFX**

A cinematic, motion-driven portfolio built with Next.js 14 + Framer Motion.

---

## Stack

- **Next.js 14** (App Router)
- **TypeScript**
- **Framer Motion** — page transitions, scroll reveals, staggered animations
- **Canvas API** — custom WebGL-inspired particle field with mouse interaction
- **Custom cursor** — magnetic lag effect, hover morph
- **CSS animations** — grid drift, orb float, marquee, scanlines, ring pulse

---

## Features

- 🎬 Cinematic intro loader with staggered letter reveal + progress bar
- 🖱️ Custom cursor with lagging ring and magnetic hover distortion
- ⚡ Canvas particle system with connection lines and mouse repulsion
- 🔴 Hero with massive Bebas Neue display type, parallax orbs, scanline overlay
- 🎞️ Animated red ticker marquee
- 🃏 Project cards with per-card gradient worlds, animated shapes, scan-line sweep
- 🔍 Filter system for work categories
- 👥 Clients grid with hover sweep underline
- 💜 About section with rotating conic ring, concentric pulse rings
- 🔲 Services cards with expand-on-hover reveal
- 📩 Contact form with success state animation
- 🦶 Footer with oversized ghost typography

---

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Customize

### Add real projects
Edit `src/components/Work.tsx` — update the `projects` array with real titles, descriptions, and swap gradient backgrounds for actual project images.

### Add real images
```tsx
// In Work.tsx, replace gradient bg with:
import Image from 'next/image'
<Image src="/projects/aimvfx.jpg" alt="AIMVFX" fill style={{ objectFit: 'cover' }} />
```

### Connect contact form
In `Contact.tsx`, replace the `setSubmitted(true)` with a real API call:
```tsx
const res = await fetch('/api/contact', {
  method: 'POST',
  body: JSON.stringify(form),
})
```

### Lenis smooth scroll (optional)
```bash
npm install lenis
```
Then wrap in `layout.tsx`:
```tsx
import { ReactLenis } from 'lenis/react'
// wrap children with <ReactLenis root>
```

---

## Design System

| Token | Value |
|-------|-------|
| `--red` | `#ff2800` — Primary accent |
| `--teal` | `#00e8b5` — Secondary accent |
| `--violet` | `#6b2bff` — Tertiary |
| `--black` | `#050507` — Background |
| `--white` | `#ede9e3` — Warm white |

**Fonts:** Bebas Neue (display) · Syne (body) · DM Mono (labels/mono)

---

*Built for Abraham Owunaka Astonish — nothing is meant to be still.*
