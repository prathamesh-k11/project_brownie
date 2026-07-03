# Bloomreach Integration Guide

How to take the 3 mini-games in `/games` and turn them into live Bloomreach Engagement In-App Message campaigns.

## 1. Read this first: the `<style>`-tag risk (go/no-go gate)

Bloomreach's official docs confirm that the In-App Message **HTML content type** strips these tags: `head`, `script`, `link`, `iframe`, `meta`, `title`, `body`, and these attributes: `onclick`, `href`. That much is documented and confirmed.

**What is *not* confirmed either way is whether `<style>` blocks survive.** All three games depend on a `<style>` block, because the `:checked ~` sibling-selector CSS that drives every interaction (scratch reveal, box pick, wheel spin) cannot be expressed through inline `style="..."` attributes — inline styles can't react to a sibling element's checked state.

**In other words: if Bloomreach strips `<style>` blocks, none of these games will be interactive at all** — not "less polished," but non-functional. This isn't a cosmetic risk, it's the single blocking assumption behind the whole approach. We have no access to your Bloomreach account, so this has to be verified on your side before rolling anything out broadly.

### Canary test — do this before pasting a full game

1. Create a throwaway In-App Message campaign in Bloomreach (draft, don't activate), HTML content type.
2. Paste this ~10-line snippet:

```html
<div class="canary-test">
<style>
  .canary-test .canary-box { padding:16px; background:#eee; border-radius:8px; text-align:center; }
  .canary-test #canary-toggle { position:absolute; opacity:0; }
  .canary-test #canary-toggle:checked ~ .canary-box { background:#7CFC7C; }
</style>
<input type="checkbox" id="canary-toggle" style="position:absolute;opacity:0;">
<label for="canary-toggle" class="canary-box">Tap me — should turn green</label>
</div>
```

3. Use Bloomreach's preview (mobile app preview / web widget preview) and tap the box.
   - **Turns green on tap → `<style>` and the checkbox/label hack both work.** You're clear to paste in the full games as-is.
   - **Nothing happens / stays grey → `<style>` (or the `id`/`for` pairing) is being stripped.** CSS-only interactivity isn't viable in this content type. Don't invest further polish time — come back and we'll redesign around a different mechanism (e.g. chaining multiple static in-app messages via campaign/scenario logic, or using Bloomreach's Weblayers campaign type instead, which does support full JavaScript and is what Bloomreach's own built-in Scratchcard/Deal Wheel "Gamified Banners" are built on).

## 2. `data-link` / `data-actiontype` cheat sheet

Since `href` and `onclick` are forbidden, Bloomreach uses its own attributes on `<a>` tags:

| Attribute | Values | Behavior |
|---|---|---|
| `data-link` | any URL | Destination when tapped. **If left empty, Bloomreach generates no `<a>` tag at all** — always fill this in before publishing. |
| `data-actiontype` | `browser` | Opens the URL in an external browser. Default if `data-link` starts with `http`/`https` and this attribute is omitted. |
| | `deep-link` | Opens an app deep link (non-http scheme). |
| | `close` | Dismisses the in-app message. No `data-link` needed. |

Example from the games:
```html
<a class="br-cta" data-link="https://www.centrepointonline.com/" data-actiontype="browser">Shop Now</a>
<a class="br-close" data-actiontype="close" aria-label="Close">&times;</a>
```

All placeholder URLs in the games (e.g. `centrepointonline.com/school-uniforms`) are marked `EDITABLE` — replace with real category/collection URLs before launch.

## 3. Campaign setup per game

**Scratch and Win**
- Scenario trigger: the event fired when an order/purchase completes in your Bloomreach project. **Confirm the exact tracked event name in your project** (e.g. `purchase`, `order_completed`) — don't assume, check your existing tracking setup.
- Scenario → wait/delay node if you want a pause after order (e.g. a few minutes) → In-App Message action → HTML content type → paste everything between the `BLOOMREACH FRAGMENT START/END` markers in `games/scratch-and-win/index.html`.

**Back to School Mystery Box**
- General promotional campaign — audience filter or one-time send to your Back to School target segment.
- Scenario → In-App Message action → HTML → paste the fragment from `games/back-to-school-mystery-box/index.html`.
- Before launch, replace the 4 category `data-link` placeholder URLs with your real collection pages, and decide whether to keep the "Surprise Me" 5th box.

**Spin the Wheel**
- General promotional campaign, same setup pattern as above.
- Paste the fragment from `games/spin-the-wheel/index.html`.
- The wheel's landing spot is decorative (see comment in the file) — the prize text customers actually see is the separate result panel underneath. Keep the two in sync when you edit copy.

## 4. Future enhancement: real prize randomization

All three games ship with **one static placeholder prize** per game (per your choice for this v1) — every customer sees the same result. If you later want different customers to win different prizes with real odds, the recommended pattern (since there's no client-side JS to compute randomness) is:

1. Duplicate the game file 2-3 times, changing only the placeholder prize text/link in each copy (e.g. one copy says "10% OFF", another "Free Shipping", another "Try Again").
2. In Bloomreach, add an **A/B/n variant split** node in the scenario before the In-App Message action, weighted however you want (e.g. 40/40/20).
3. Bloomreach's own traffic-splitting handles the "randomness" — each variant is a fully static, deterministic HTML file, so nothing new needs to be built beyond copy-and-tweak.

This isn't built now since it wasn't part of the v1 scope, but the file structure (one self-contained `index.html` per game) makes it a simple copy-paste exercise later.

## 5. QA checklist before every launch

- [ ] Preview at common mobile widths: 320px, 360px, 390px, 430px — confirm no horizontal overflow or clipped text.
- [ ] Grep the fragment you're about to paste for forbidden tags/attributes: `head`, `script`, `link`, `iframe`, `meta`, `title`, `body`, `onclick=`, `href=`. None of these should appear.
- [ ] Tap targets (boxes, foil, spin button, close button) are large enough to tap comfortably (~44px or more).
- [ ] Search the file for `EDITABLE` and confirm every placeholder has been replaced with real copy/links — nothing says "10% OFF" or a `centrepointonline.com` placeholder path by accident.
- [ ] Paste-test in isolation: copy only the marked fragment region into a blank scratch file and confirm it still renders correctly — catches anything outside the markers that was accidentally load-bearing.
- [ ] If you ever render more than one of these games in the same host page/session, double check checkbox/radio `id` and `name` values don't collide between games (each game currently uses its own prefixed IDs, e.g. `br-scratch-toggle`, `br-spin-toggle`, `br-mystery-box`).
- [ ] Run the canary test (§1) in the actual campaign draft at least once per Bloomreach project/account before the first real send — sanitizer behavior can vary by account/version.
