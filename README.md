# Centrepoint Online — Bloomreach In-App Mini-Games

Three lightweight HTML mini-games built for Bloomreach Engagement **In-App Message** campaigns:

| Game | Purpose | File |
|---|---|---|
| Scratch and Win | Fires post-order to incentivize the next purchase (code `SCRATCH11`) | [`games/scratch-and-win/index.html`](games/scratch-and-win/index.html) |
| Back to School Mystery Box | Promotes school categories (uniforms, backpacks, stationery, shoes) (code `TRY10`) | [`games/back-to-school-mystery-box/index.html`](games/back-to-school-mystery-box/index.html) |
| Spin the Wheel | General promotional spin-to-win — 2 variants, distributed via a Bloomreach A/B/n split | [`games/spin-the-wheel/variant-spin11.html`](games/spin-the-wheel/variant-spin11.html) (code `SPIN11`), [`games/spin-the-wheel/variant-hala.html`](games/spin-the-wheel/variant-hala.html) (code `HALA`) |

**Read [`docs/bloomreach-integration-guide.md`](docs/bloomreach-integration-guide.md) before pasting any of these into a live Bloomreach campaign** — it covers a real go/no-go risk (whether `<style>` blocks survive Bloomreach's editor), the button/link conventions Bloomreach requires, campaign setup steps per game, and a QA checklist.

## Why these look the way they do

Bloomreach's In-App Message "HTML" content type is a **fragment editor**, not a full web page — it strips `<head> <script> <link> <iframe> <meta> <title> <body>` tags and `onclick`/`href` attributes. That means **no JavaScript**. Every interaction in these games (scratch reveal, box pick, wheel spin) is built with the CSS-only "checkbox/radio hack": a hidden `<input type="checkbox">` or `<input type="radio">` paired with a `<label>` the customer taps, driving `:checked ~` sibling CSS rules. Links/buttons use Bloomreach's own convention — `data-link` + `data-actiontype="browser|deep-link|close"` — instead of `href`/`onclick`.

Scratch and Win and the Back to School Mystery Box each ship one fixed real promo code (`SCRATCH11`, `TRY10`). Spin the Wheel ships **two** variant files (`SPIN11`, `HALA`) meant to be split-tested via Bloomreach's own campaign-level A/B/n distribution, since there's no client-side JS to randomize an outcome within a single file — see the integration guide for how this works and how to extend the same pattern to the other games later.

## Previewing locally

Each `index.html` is a complete, dependency-free file — no build step, no server needed. Just open it directly in a browser:

```
open games/scratch-and-win/index.html
open games/back-to-school-mystery-box/index.html
open games/spin-the-wheel/variant-spin11.html
open games/spin-the-wheel/variant-hala.html
```

(or drag the file into a browser tab / use "Open File" — works the same on any OS).

Only the content between the `<!-- BLOOMREACH FRAGMENT START -->` and `<!-- BLOOMREACH FRAGMENT END -->` comments in each file is what gets pasted into Bloomreach's HTML editor — the surrounding `<html>/<head>/<body>` is there purely so the file previews correctly in a browser.

## Editing prize copy, links, and text

Every piece of customer-facing copy is wrapped like this so it's easy to find and replace:

```html
<!-- EDITABLE: prize copy -->
<p class="br-prize-value">10% OFF</p>
<!-- END EDITABLE -->
```

Search each file for `EDITABLE` to find every place you can safely change text or a `data-link` URL without touching the CSS/structure.

## Structure

```
project_brownie/
├── README.md
├── docs/
│   └── bloomreach-integration-guide.md
└── games/
    ├── scratch-and-win/index.html
    ├── back-to-school-mystery-box/index.html
    └── spin-the-wheel/
        ├── variant-spin11.html
        └── variant-hala.html
```
