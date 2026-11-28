# holiday-lightbox

One paste-in promotional lightbox: festive string lights, a gift-tag deal card,
JSON-LD `Product` structured data, and a date window that opens and expires
itself. Zero dependencies, one HTML block, no build step.

This is the production popup behind the [soundcore Space One Pro Christmas
Special](https://bryanhamilton.info/) on bryanhamilton.info - shipped as a
single block injected before `</body>` by a self-deleting deploy worker.

## The sell

The popup exists to sell headphones, but not with a discount code. The pitch is
**cashback-to-buyer**: buy through the affiliate link, forward your order
receipt, and the site owner sends his entire affiliate commission back to you.
The deal is the honesty, not the price. That framing lives in a plain
`mailto:` link with a pre-filled subject and body - no forms, no backend.

## Features

- **Date-window aware** - opens only during its campaign window (November 1 to
  December 24, 2026 in the shipped config), then goes dark on its own. No
  takedown deploy needed (though one exists anyway, because takedowns are fun).
- **Delays itself** - opens 1.4s after load, not on first paint, so it never
  fights the LCP. The product image is preloaded with `fetchpriority="high"`,
  so the delayed open never turns the image into a slow LCP either.
- **Three ways out** - close button, backdrop click, Escape key.
- **Accessible shell** - `role="dialog"`, `aria-modal`, labelled, and
  `prefers-reduced-motion` disables every animation (card entry, light glow,
  bulb blink).
- **Hanging string lights, built in JS** - a sagging multicolor bulb string
  along the card's top edge, drop heights on a sine curve, re-spaced on
  resize. Each bulb picks one of three irregular flicker patterns at a random
  1.1-3.3s duration with a negative random delay, so the string reads like
  real christmas lights instead of a metronome.
- **JSON-LD `Product`** - name, brand, price, availability and the offer URL
  are machine-readable from day one.
- **Zero dependencies** - inline `<style>`, inline `<script>`, no framework,
  no fetch, no cookies.

## Honest notes

- It reopens on **every load** during the window. That is deliberate for a
  short campaign; add a `sessionStorage` guard if yours runs longer.
- The design assumes a dark site. The card colors are inline, so retheming is
  a find-and-replace job, not a framework.

## Usage

Paste the contents of [`src/lightbox.html`](src/lightbox.html) immediately
before `</body>`. Then edit the knobs, all in that one block:

| Knob | Where | Default |
| --- | --- | --- |
| Campaign window | the `on` check in the script | Nov 1 - Dec 24, 2026 |
| Product name / price / image | the card markup + JSON-LD | Space One Pro, $113.99 |
| Offer link | the CTA `href` (and JSON-LD `url`) | affiliate referral URL |
| Cashback pitch | the `.sc-lb-disc` mailto | pre-filled receipt email |
| Open delay | `setTimeout(open, 1400)` | 1400 ms |

A standalone demo lives in [`docs/index.html`](docs/index.html) - open it and
the lightbox runs (the shipped window is still open, or edit the year/month
check to test).

## Provenance

Extracted from production on bryanhamilton.info, November 2026 (three style
blocks, the dialog markup, the open/close script and the hanging-bulbs script;
whitespace normalized; re-synced from production November 28, 2026 for the
LCP preload and the randomized bulb flicker). Deployed by one human with self-deleting PHP patch
workers - see [deploy-log](https://github.com/bryanhamiltondev/deploy-log) for
the receipt per change.

## License

MIT
