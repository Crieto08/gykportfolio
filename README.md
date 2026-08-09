# Gyula Komróczki — portfolio (Direction D)

Plain, self-contained website. No build step, no framework.

## Files
- `index.html` — the whole site: markup, CSS and JS in one readable file
- `img/` — 10 project images + the portrait

## Run it
Open `index.html` in a browser. Everything works from the file system;
three.js loads from a CDN (`esm.sh`) so the 3D background needs an internet
connection. Without it the page still renders fine, just without the canvas.

## How it is put together
- **CSS** — one `<style>` block at the top, organised by section, with design
  tokens (colours, fonts, spacing) as CSS custom properties in `:root`.
- **Content** — the project list lives in two arrays near the bottom of the
  file: `PROJECTS` (9 entries) and `CATEGORIES` (the three collapsible groups).
  Edit those, not the markup.
- **Work section** — three groups, all closed by default. Only the `+` button
  opens one, and one at a time.
- **3D background** — the last `<script type="module">`. A morphing faceted
  icosahedron with a glowing wireframe, a plexus of drifting nodes linked by
  additive lines, dust, and UnrealBloom post-processing. Scroll position drives
  rotation, scale and the teal → magenta colour shift; the pointer adds parallax.
  Three constants at the top of that script (`ACCENT`, `SECONDARY`, `INTENSITY`)
  control colour and motion.
- **Reveals** — CSS scroll-driven animations (`animation-timeline: view()`).
  Browsers without support get a `.no-scroll-timeline` class that shows
  everything immediately.
- **Reduced motion** — `prefers-reduced-motion: reduce` disables all CSS
  animation and skips the 3D scene entirely.

## Still to do
- **Mobile / responsive** — the media queries at the bottom of the CSS are a
  first pass only. Breakpoints at 900px and 620px collapse the main grids and
  hide the desktop nav links; there is no mobile menu yet.
- Nav has no mobile menu (links are hidden below 900px).
- The contact form opens the visitor's mail client; there is no backend.
