# QR Code Component

A solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H), built with semantic HTML and modern CSS — no framework, no JavaScript.

## What I focused on

- **Semantic structure:** one `main` landmark, the card as an `article`, a single `h1`, and an `alt` text that states where the QR code leads instead of describing it as decoration.
- **Fluid sizing in `rem`:** the card caps at `20rem` and shrinks with the viewport, so it holds up at 320px wide and with browser text zoom, not just at the design widths.
- **Centering that survives real devices:** `min-height: 100svh` with grid `place-items: center`, so mobile browser chrome does not push the card off-center, and page padding keeps it off the screen edges on short viewports.
- **A real QR code:** the image is a generated SVG that actually resolves to frontendmentor.io, so it stays crisp at any size and the component works when scanned.

## Built with

- Semantic HTML5
- CSS custom properties
- CSS Grid
- Mobile-first workflow

## Author

Pouya Moradzad — Web Designer & Developer
- Website: https://pouyamoradzad.ir/en
- Frontend Mentor: https://www.frontendmentor.io/profile/pouyamoradzad
