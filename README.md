# Maison Arc Gallery

A one-page landing page for a fashion label, built as a walk through a warm 3D museum hall with three.js.

Scrolling walks the visitor in from the entrance, past arched ceiling lights, then tracks sideways past five framed pieces, each hung over a walnut and leather bench under its own spotlight. Stopping at a piece shows a wall card with its name, price, sizes, Add to bag and View details. Hovering a piece zooms the camera in, and clicking opens a full product panel with description, fabric, origin, sizes and Add to bag. A walk rail jumps to any piece, the bag counter and drawer update as pieces are added, and on phones the card docks at the bottom of the screen. Reduced-motion and no-WebGL fallbacks are included.

## Run

Open `index.html` in a browser, or serve the folder with any static file server:

```bash
npx serve .
```

No build step and no dependencies to install. The page is a single self-contained HTML file.

## Customize

Product names, prices, sizes, fabrics and descriptions live in the product data inside `index.html`. Edit those values and reload. Colours and lighting are defined in the same file.

## Deploy

Deploy the folder as a static site on Vercel, Netlify, GitHub Pages or any static host. On Vercel, import this repository and use the default settings with no build command and the root directory as the output.
