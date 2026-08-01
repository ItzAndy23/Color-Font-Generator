# Color Font Generator

A **Random Aesthetic Generator** — it produces cohesive color palettes and Google Fonts pairings, checks them against WCAG contrast rules, and exports the result as CSS variables or JSON.

One HTML file. No build step, no frameworks, no dependencies.

**[Live demo](https://itzandy23.github.io/Color-Font-Generator/)** · [Report an issue](https://github.com/ItzAndy23/Color-Font-Generator/issues)

<!-- Add a screenshot: drop shot.png in the repo root and uncomment the line below.
![The generator showing a palette, contrast badges, and a live type preview](shot.png)
-->

---

## What it does

- **Generates 4–6 color palettes** from a named harmony (analogous, complementary, triadic, split-complementary, monochrome, accented neutral). Click any swatch to copy its hex.
- **Checks contrast inline.** Every swatch shows its WCAG 2.1 contrast ratio against both white and black, and whether it passes AA for normal text (4.5:1). Ratios round *down*, so 4.49 never displays as a passing 4.50.
- **Pairs typefaces** from 21 curated Google Fonts arranged into 17 hand-checked combinations. Random family × random family produces junk, so the pairings are a fixed list.
- **Previews live.** Headline, subhead, running paragraph, and a sample button, set at real sizes in a real measure.
- **Saves favorites** to `localStorage` — re-apply or delete them at any time.
- **Exports** as a CSS custom-property block or as JSON.
- **Light and dark UI modes**, remembered between visits.

## Getting started

```bash
git clone https://github.com/ItzAndy23/Color-Font-Generator.git
cd Color-Font-Generator
open index.html          # macOS — or just double-click the file
```

That's it. An internet connection is needed for Google Fonts, but nothing else.

If you'd rather serve it locally:

```bash
python3 -m http.server 8000    # then visit http://localhost:8000
```

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Shuffle palette and pairing together |
| <kbd>S</kbd> | Save the current combination |
| <kbd>C</kbd> | Copy CSS variables |

Shortcuts stand down while you're typing in a field, when a modifier is held (so <kbd>Ctrl/Cmd</kbd>+<kbd>C</kbd> still copies a selection), and when a button has focus — <kbd>Space</kbd> belongs to that button.

## Export formats

**CSS variables** — paste straight into a stylesheet:

```css
/* Editorial — triadic palette */
@import url("https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Work+Sans:wght@400;600&display=swap");

:root {
  --color-1: #27161a;
  --color-2: #57342f;
  --color-3: #a0457d;
  --color-4: #c69d77;
  --color-5: #f5ebeb;
  --font-heading: "Playfair Display", serif;
  --font-body: "Work Sans", sans-serif;
  --font-heading-weight: 700;
  --font-body-weight: 400;
}
```

The export uses `@import` because it survives a copy-paste. A `<link>` in your `<head>` is faster — `@import` blocks the stylesheet that contains it.

**JSON** — copy or download:

```json
{
  "palette": ["#27161a", "#57342f", "#a0457d", "#c69d77", "#f5ebeb"],
  "fonts": { "heading": "Playfair Display", "body": "Work Sans" }
}
```

## How the generator works

**Palettes are constrained, not random.** Cohesion comes from three rules rather than luck:

1. every hue derives from one base hue through a named harmony;
2. lightness follows an even ramp from dark to light, so a palette always contains something usable as ink *and* something usable as a surface;
3. saturation eases off at both lightness extremes, where high chroma looks muddy.

The ramp is also why the contrast badges show a realistic mix of pass and fail instead of all green.

**The preview's accent is contrast-led, then character-led.** It takes the most colorful palette member that still passes AA on white. Filtering by contrast alone kept selecting the near-black, which made every palette look greyscale. A vivid color that fails AA never gets used for text — which is the honest outcome, and it agrees with what the badges say.

**The preview surface stays neutral white in both UI modes,** so a palette reads identically whether you're in light or dark mode. The app shell never restyles the preview beyond layout.

**Fonts load lazily.** A `<link>` for a pairing is injected only when that pairing is selected, and each unique stylesheet is requested once.

## Accessibility

- Semantic landmarks, a skip link, and labeled regions
- Every control is keyboard reachable with a visible focus ring
- Contrast badges pair terse visual text with a full spoken sentence, so a screen reader hears "#1F3A5F on white, contrast 12.35 to 1, passes WCAG AA for normal text" rather than "white 12.35 AA"
- Status messages go to an always-present live region, separate from the visual toast
- `prefers-reduced-motion` disables transitions and stagger delays
- The sample button in the preview is a `<span>`, not a `<button>` — it's a specimen, and a real control that does nothing is worse than an honest label
- Responsive down to 320px with no horizontal scrolling

## Browser support

Works in current Chrome, Edge, Firefox, and Safari. Three features degrade gracefully rather than breaking:

| Feature | If unsupported |
| --- | --- |
| `@starting-style` | Swatches appear instantly instead of animating in |
| `popover` | The toast falls back to a class-toggled fixed element |
| `color-mix()` | The sticky header uses a solid background |

Theme colors use paired custom properties with a `prefers-color-scheme` media query rather than `light-dark()`, which keeps support universal.

The Clipboard API is used where available, with a legacy `execCommand` fallback for insecure origins.

## Project structure

```
Color-Font-Generator/
├── index.html      # everything: markup, <style>, and <script>
├── Favicon.png
└── README.md
```

> **Note:** `Favicon.png` isn't referenced yet. To use it, add this inside `<head>`:
> ```html
> <link rel="icon" href="Favicon.png">
> ```

## Deploying to GitHub Pages

1. Go to **Settings → Pages** in this repo
2. Under **Source**, choose **Deploy from a branch**
3. Pick branch `main` and folder `/ (root)`, then **Save**

The site publishes to `https://itzandy23.github.io/Color-Font-Generator/` within a minute or two.

## License

MIT — see [LICENSE](LICENSE).

Typefaces are served by [Google Fonts](https://fonts.google.com) under the SIL Open Font License and are not redistributed in this repo.