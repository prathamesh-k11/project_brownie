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
- General promotional campaign — but this game ships as **two variant files**, since it has two real prizes (`SPIN11` = Extra 11% off, `HALA` = Free Delivery) and there's no client-side JS to randomize which one a customer sees within a single render.
- In the scenario, add an **A/B/n variant split** node before the In-App Message action (e.g. 50/50, or whatever weighting you want). In one branch, paste the fragment from `games/spin-the-wheel/variant-spin11.html`; in the other, paste `games/spin-the-wheel/variant-hala.html`.
- Each variant's wheel always visually lands on the segment matching its own result panel (SPIN11 lands on "EXTRA 11%", HALA lands on "FREE DELIVERY") — the wheel's landing spot is decorative (see comment in each file), the result panel underneath is the authoritative source of the prize. If you ever edit the copy, keep the two in sync within each file.

## 4. Real prize randomization via campaign variants (now implemented for Spin the Wheel)

Since there's no client-side JS to compute randomness inside a single HTML file, real prize variation across customers has to happen at the **Bloomreach campaign level**, not inside the fragment itself. This is now built and live for Spin the Wheel — see section 3 above:

1. Two near-identical files exist (`variant-spin11.html`, `variant-hala.html`), differing only in the wheel's landing rotation and the authoritative result panel's prize text/code.
2. In Bloomreach, an **A/B/n variant split** node sits in the scenario before the In-App Message action, weighted however you want (e.g. 50/50).
3. Bloomreach's own traffic-splitting handles the "randomness" — each variant is a fully static, deterministic HTML file, so nothing new needs to be built beyond copy-and-tweak.

Scratch and Win and the Back to School Mystery Box still ship with **one fixed prize** each (`SCRATCH11`, `TRY10`) — every customer sees the same result. If you later want either of those to offer multiple randomized outcomes too, apply the exact same pattern: duplicate the file, change only the placeholder prize text/link/code in each copy, and add an A/B/n split node in Bloomreach.

## 5. QA checklist before every launch

- [ ] Preview at common mobile widths: 320px, 360px, 390px, 430px — confirm no horizontal overflow or clipped text.
- [ ] Grep the fragment you're about to paste for forbidden tags/attributes: `head`, `script`, `link`, `iframe`, `meta`, `title`, `body`, `onclick=`, `href=`. None of these should appear.
- [ ] Tap targets (boxes, foil, spin button, close button) are large enough to tap comfortably (~44px or more).
- [ ] Search the file for `EDITABLE` and confirm every placeholder has been replaced with real copy/links — nothing says "10% OFF" or a `centrepointonline.com` placeholder path by accident.
- [ ] Paste-test in isolation: copy only the marked fragment region into a blank scratch file and confirm it still renders correctly — catches anything outside the markers that was accidentally load-bearing.
- [ ] If you ever render more than one of these games in the same host page/session, double check checkbox/radio `id` and `name` values don't collide between games (each game currently uses its own prefixed IDs, e.g. `br-scratch-toggle`, `br-spin-toggle`, `br-mystery-box`).
- [ ] Run the canary test (§1) in the actual campaign draft at least once per Bloomreach project/account before the first real send — sanitizer behavior can vary by account/version.
