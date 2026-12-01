# Local Service – free Tailwind CSS landing page template

A one-page Tailwind CSS v4 template for local service businesses: plumbers, electricians, cleaners, repair and renovation crews, salons.

**Live demo:** https://ello-lithuania.github.io/tailwind-local-service-template/

## What is inside

- Sticky header with phone number and a "Get a quote" button
- Hero with three trust numbers
- Services grid (3–6 cards)
- Price cards with a highlighted "most booked" option
- Customer reviews
- FAQ built with `<details>` (no JavaScript)
- Contact section with a simple form

One `index.html` file. Tailwind is loaded from the CDN browser build, so you can open the file and start editing. Colours are set once in the `@theme` block at the top.

## Use it in production

The CDN build is fine for prototypes. For a live site, compile the CSS with the Tailwind CLI (`npx @tailwindcss/cli -i input.css -o style.css --minify`) and replace the `<script>` tag with a `<link>` to the compiled file.

Point the form `action` at your form handler (Formspree, Netlify Forms, your own backend).

## Licence

MIT. Made by [KokybiskaSvetaine.lt](https://kokybiskasvetaine.lt/) – a small web design studio in Lithuania.
