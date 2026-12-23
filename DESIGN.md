# Design System — Neerav Babel Portfolio (Phase 2)

## Visual Concept
**Architectural Light-Mode Engineering Studio.** Instead of generic dark-mode neon templates or flat SaaS grids, the interface uses a warm alabaster light canvas, crisp elevated white surfaces, expressive display typography, studio-lit **Three.js** WebGL 3D sculptures, and **Lenis + GSAP ScrollTrigger** scroll choreography.

## Semantic Color Tokens
### Light Mode (Default)
- `--bg-canvas`: `#F7F5F0` (Warm Alabaster — reduces glare and anchors 3D lighting)
- `--bg-surface`: `#FFFFFF` (Elevated cards & interactive containers)
- `--bg-tinted`: `#EFECE4` (Stone-tinted bands, marquee strips, footer canvas)
- `--bg-accent-soft`: `#EEF1FF` (Soft cobalt tint for focus banners)
- `--ink-primary`: `#11131A` (Deep graphite ink for high-contrast copy)
- `--ink-muted`: `#525768` (Secondary copy & metadata)
- `--border-subtle`: `rgba(17, 19, 26, 0.09)`
- `--accent-primary`: `#2B44FF` (Electric Cobalt — primary brand action)
- `--accent-secondary`: `#FF4D2E` (Signal Vermilion — kinetic highlight)
- `--accent-success`: `#0E9F6E` (Live production status)

### Dark Mode (Optional Toggle via `[data-theme="dark"]`)
- `--bg-canvas`: `#0D0F14`
- `--bg-surface`: `#151821`
- `--bg-tinted`: `#1C202B`
- `--ink-primary`: `#F4F5F8`
- `--ink-muted`: `#A0A7B8`
- `--border-subtle`: `rgba(244, 245, 248, 0.11)`

## Typography
- **Display (`--font-display`)**: `'Syne', sans-serif` (700, 800) — tight tracking (`-0.03em`) for sculptural headlines.
- **Body (`--font-body`)**: `'Plus Jakarta Sans', sans-serif` (400, 500, 600, 700) — clean geometric readability.
- **Mono / Telemetry (`--font-mono`)**: `'JetBrains Mono', monospace` (400, 500, 600) — metrics, route counts, timestamps, and code tags.

## 3D Architecture & Fallbacks (`Three.js` + `cannon-es`)
1. **Hero Scroll-Scrubbed 3D Engineering Core (`#hero-webgl`):**
   - *Purpose:* Communicates systems architecture depth (layered glassmorphic compute slabs, anodized cobalt rings, vermilion core crystal, orbiting pipeline nodes) in physical studio lighting (`RoomEnvironment` + `HemisphereLight` + `DirectionalLight`).
   - *Scroll & Pointer Sync:* Hero pins via `position: sticky` inside `.hero-walk`; scrolling scrubs camera position along a `CatmullRomCurve3` path and rotates layers while fading hero UI cleanly into the main flow.
   - *Performance & Fallback:* Pixel ratio capped at `Math.min(devicePixelRatio, 2)`, render loop paused when off-screen or modal-open, and static CSS/SVG architectural fallback when WebGL is unavailable or `prefers-reduced-motion: reduce` is enabled.
2. **Skills Interactive 3D Physics Stage (`#physics-3d-canvas`):**
   - *Purpose:* Replaces static tag clouds with real `cannon-es` rigid-body 3D tech blocks (`RoundedBoxGeometry`) that collide, stack, react to pointer impulses, and remix when switching engineering roles.
3. **Contact Interactive 3D Extruded `NB.` Emblem (`#emblem-3d-canvas`):**
   - *Purpose:* Lazy-loaded via `IntersectionObserver`; `ExtrudeGeometry` beveled emblem with `MeshPhysicalMaterial` clearcoat, idle bob, periodic 180° flips, cursor tilt, click spin-bounce, and drag-to-orbit inertia snapping.

## Motion Choreography (`Lenis` + `GSAP ScrollTrigger`)
- **Preloader Curtain:** 2-layer curved-cap curtain slides away using Web Animations API (`cubic-bezier(0.87, 0, 0.13, 1)`), with an instant safety fallback so content is never trapped.
- **Masked Line-Split Headlines:** Hero & statement copy reveal upward out of `overflow: hidden` line masks (`expo.out`, `0.09s` stagger).
- **Buttons & Cards:** Magnetic pointer pull, dual-span rolling text (`-100%` Y translate), outline bottom-up fill curtain, `perspective(900px)` 3D card tilt (`[data-tilt]`), and `clip-path` image wipes (`[data-clip]`).
- **Pinned Horizontal Project Track (Desktop):** Vertical scroll translates the project showcase horizontally while keeping filter controls accessible; degrades cleanly to a standard grid on `< 900px` and when `prefers-reduced-motion: reduce` is active.
- **Reduced Motion:** `prefers-reduced-motion: reduce` disables Lenis momentum, 3D idle loops, sticky horizontal pinning, and scroll-scrubbing, keeping every section immediately readable.

