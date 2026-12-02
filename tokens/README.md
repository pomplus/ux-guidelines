# Tokens

The design tokens are the values of the guidelines in a form that tools and coding agents can read: colours,
shadows, typefaces, the type scale, spacing, sizes, radii, layers (z-index), durations, easing curves and
breakpoints. They are values only, not components.

## Files

| File | Holds |
|---|---|
| [`base.tokens.json`](base.tokens.json) | Everything that does not change with the theme: fonts, type scale, spacing, sizes, radii, layers, motion, breakpoints, the brand green |
| [`light.tokens.json`](light.tokens.json) | Colours and shadows of the light theme |
| [`dark.tokens.json`](dark.tokens.json) | Colours and shadows of the dark theme, with the same token paths as the light file |
| [`tokens.css`](tokens.css) | All of them as CSS custom properties, plus the few base rules that make them work |

**The three JSON files are the source of truth.** `tokens.css` is derived from them by hand, and the value tables in
the chapters quote the same values. If two of them ever differ, the JSON files win: report the difference (see
[`AGENTS.md`](../AGENTS.md)).

The values are those of the reference implementation, lotsee 0.6.0 at commit `ffdc458` (`pomplus/lotsee`, private):
the colours and shadows of `src/styles/index.css`, the other values as its components use them.

## Use them in an app

**Any web app (CSS).** Copy `tokens.css` into the app unchanged and load it before the app's own styles. Then style
only through the custom properties: `background: var(--surface)`, `color: var(--fg-muted)`,
`border-radius: var(--radius-lg)`. Three things the file cannot do on its own:

- **Fonts.** Self-host Inter and JetBrains Mono as variable fonts. The Fontsource packages
  `@fontsource-variable/inter` and `@fontsource-variable/jetbrains-mono` register the family names the tokens use
  (`'Inter Variable'`, `'JetBrains Mono Variable'`). If you load the fonts another way, put the family name you load
  first. Never load fonts from a CDN at runtime ([13 Privacy in the UI](../guidelines/13-privacy-in-the-ui.md)).
- **The first paint.** A stylesheet loads too late to prevent a flash of the wrong theme. The inline pre-paint script
  and background in the page's `<head>` are described in [14 Theming](../guidelines/14-theming.md).
- **The theme switch.** The app adds the class `theme-switching` to `<html>` while it changes the theme and removes
  it after the next painted frame; the base rule in `tokens.css` then turns off every transition, so all colours flip
  in the same frame ([14 Theming](../guidelines/14-theming.md)).

**Token tools.** Load `base.tokens.json` with `light.tokens.json` for the light theme and with `dark.tokens.json` for
the dark theme. Each file is self-contained: its only references point into the same file.

**A colour at a percentage.** Where a rule gives a token «at N %» («`--surface-2` at 70 %», «`--bg` at 80 %», «an
`--accent` border at 30 %»), write the token mixed with transparent:

```css
background-color: color-mix(in oklab, var(--surface-2) 70%, transparent);
```

This is the form Tailwind 4 compiles lotsee's opacity modifiers into (`bg-surface-2/70`; checked with Tailwind 4.3.3,
the version lotsee uses). Tailwind also sets the opaque token first and applies the mix inside
`@supports (color: color-mix(in lab, red, red))`, for browsers without `color-mix()`; a second declaration after the
first would not do that, because a value with `var()` is not rejected when the style sheet is read. The mix counts as
the token: it switches with the theme, and it is not a new colour ([AGENTS.md](../AGENTS.md), A.3). Never write the
mixed result as a raw value.

**Tailwind 4.** This repository ships no Tailwind adapter ([G-10](../OPEN-QUESTIONS.md#g-10-tailwind-adapter)). A
Tailwind 4 app imports `tokens.css` after Tailwind and maps the colours in an `@theme inline` block, as lotsee does
(`src/styles/index.css`, lines 174 to 224 at `ffdc458`): `--color-surface: var(--surface);` and so on. Then
`bg-surface`, `text-fg`, `text-accent-text` and `border-border` work. lotsee names the three secondary text colours
`--color-muted`, `--color-subtle` and `--color-faint` (utilities `text-muted`, `text-subtle`, `text-faint`) and the glow
`--shadow-glow`.

## Names

A CSS custom property is the token path with the dots replaced by hyphens, after `--`. Tokens in the `color` group
drop the group name.

| Token path | CSS custom property |
|---|---|
| `color.surface`, `color.fg-muted`, `color.accent-text` | `--surface`, `--fg-muted`, `--accent-text` |
| `shadow.sm`, `shadow.md`, `shadow.lg` | `--shadow-sm`, `--shadow-md`, `--shadow-lg` |
| `glow.accent` | `--glow-accent` |
| `font.sans`, `font.mono` | `--font-sans`, `--font-mono` |
| `font.weight.medium`, `font.size.14`, `font.line-height.20` | `--font-weight-medium`, `--font-size-14`, `--font-line-height-20` |
| `font.leading.relaxed`, `font.tracking.tight` | `--font-leading-relaxed`, `--font-tracking-tight` (the em unit added) |
| `space.16`, `size.control.md`, `size.icon.18`, `size.drawer.md` | `--space-16`, `--size-control-md`, `--size-icon-18`, `--size-drawer-md` |
| `radius.lg`, `z.dialog`, `duration.control`, `easing.out` | `--radius-lg`, `--z-dialog`, `--duration-control`, `--easing-out` |

These tokens have no custom property:

- `breakpoint.*`: custom properties do not work in media queries. Write the pixel values (640, 768, 1024, 1280,
  1536).
- `brand.green`: the brand value behind the role tokens. In UI code use `--accent` for fills, `--accent-text` for green
  text and `--logo-plus` in logos.
- `font.logotype`: a build-time input for logotypes; an app never loads it.

**Unprefixed names.** The colour names are lotsee's (`--bg`, `--surface`, `--border` …), so the reference conforms as
it is. Other UI kits define some of the same names (shadcn/ui, for example, defines `--border` and `--accent` with
other meanings); an app that combines such a kit with these tokens has to map one onto the other. Whether to prefix the
names (`--pom-*`) is open question [G-9](../OPEN-QUESTIONS.md#g-9-token-prefix).

**Next to Tailwind 4.** `--font-sans`, `--font-mono` and `--shadow-sm`, `--shadow-md`, `--shadow-lg` replace
Tailwind's values on purpose, as in lotsee. `--font-weight-*` and `--radius-sm` to `--radius-2xl` have Tailwind's names
and the same values (Tailwind's radii are in rem, equal at the default text size). The easing curves are
`--easing-out` and `--easing-in-out`, not Tailwind's `--ease-out` and `--ease-in-out`, so Tailwind's own `ease-out`
utility keeps its curve (lotsee's buttons and cards use it).

**Spelling.** Identifiers keep the spelling of CSS and of the token format (`color`); the text around them is British
English.

## Format

The JSON files follow the **Design Tokens Format Module 2025.10** of the W3C Design Tokens Community Group (Final
Community Group Report of 28 October 2025, <https://www.designtokens.org/TR/2025.10/format/>), with colours as the
**Color Module 2025.10** defines them (<https://www.designtokens.org/TR/2025.10/color/>). It is a community group
report, not a W3C standard. The value shapes used:

| Type | Shape | Used for |
|---|---|---|
| `color` | `{ "colorSpace": "srgb", "components": [r, g, b], "alpha": a, "hex": "#rrggbb" }` | all colours |
| `dimension` | `{ "value": 16, "unit": "px" }` | font sizes, fixed line heights, spacing, sizes, radii, breakpoints |
| `duration` | `{ "value": 150, "unit": "ms" }` | durations, delays, toast times |
| `cubicBezier` | `[x1, y1, x2, y2]` | easing curves |
| `number` | a JSON number | relative line heights, letter spacing (em), z-index |
| `fontFamily` | an array of family names, the first choice first | typefaces |
| `fontWeight` | a number from 1 to 1000 | weights |
| `shadow` | `{ color, offsetX, offsetY, blur, spread }`, or an array of them for a layered shadow | shadows and the glow |

- Colour components are sRGB values from 0 to 1, rounded to four decimals; they round back to the exact 8-bit values.
  `alpha` appears only where it is below 1. `hex` is the six-digit fallback the Color Module allows (without alpha).
- `$type` sits on a group and is inherited by its tokens. Where a group mixes types (`font`, `brand`), it sits on each
  sub-group or token instead.
- `color.focus-outline` is a reference: `{color.accent-ring}` in the light theme, `{color.accent}` in the dark theme.
- `$description` gives the use of every token that has a rule; plain spacing steps have none.

### Where the files differ from the reference or the plan

1. **Font features are not tokens.** The format has no type for OpenType feature settings, and a token whose type
   cannot be determined is invalid. The features (`cv11`, `ss01`, `ss03` for Inter; `zero` on and `calt` off for
   JetBrains Mono) are in the base rules of `tokens.css` and in the descriptions of `font.sans` and `font.mono`.
2. **Letter spacing is a number in em** (`-0.025`, `0.025`): a dimension may only be px or rem, and the reference's
   tracking scales with the font size.
3. **Two kinds of line height**, as in the reference: fixed ones in px (`font.line-height.*`) and relative ones as
   multiples of the font size (`font.leading.*`).
4. **Pixels, not rem.** The reference gets these values from Tailwind's rem-based scale (1 rem = 16 px); they are equal
   at the browser's default text size.
5. **No modes in one file.** The format has none: light and dark are two files with the same paths. A resolver
   document (Resolver Module 2025.10) could combine the three files; 0.1.0 ships none.
6. **Left out:** lotsee's `--seg-*` colours (colour-coded group names and code highlighting, lotsee-specific;
   [G-12](../OPEN-QUESTIONS.md#g-12-categorical-palette)), its `--logo-shade` (lotsee's logo only) and its Tailwind
   mapping ([G-10](../OPEN-QUESTIONS.md#g-10-tailwind-adapter)).
7. **Three colour roles the reference does not have**, each the same in both themes:
   - `color.knob` (`#ffffff`) names the white of the switch knob, which lotsee writes as a raw colour (Tailwind's
     `bg-white`).
   - `color.danger-strong` (`#b82a33`, the light theme's `--danger-text`) and `color.danger-fg` (`#ffffff`) are
     **provisional** ([G-1](../OPEN-QUESTIONS.md#g-1-danger-button-contrast)): the fill of the danger button and the
     text on it, 6.15:1. lotsee fills its danger button with `--danger` and white text, 3.91:1. If the owner decides
     otherwise, these two tokens change or go.

## Notes on the values

- The `font.size.*` tokens are the sizes of the roles in [03 Typography](../guidelines/03-typography.md). Three sizes
  of its scale have no token yet: 12.5 px for code blocks and 9 and 10 px for the initials in small avatars. lotsee
  also uses sizes outside the scale, a few in its shared parts (such as the 18 px title of its crash screen) and more
  in module screens; [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md#known-gaps-of-the-reference-implementation) lists them.
- lotsee draws the checkbox box and the key caps of keyboard hints with a 5 px radius, between `radius.sm` and
  `radius.md`. That is a known gap: new apps use `radius.sm`.
- Where a duration's description names a second value («tooltips and suggestion lists 80 ms»), the reference uses that
  value for the same purpose in a smaller element.
- `size.mobile-nav` is the phone navigation's width up to 85 % of the viewport: `min(300px, 85vw)`.

## Changing a token

Change the JSON file, `tokens.css`, every chapter table that quotes the value and [`CHANGELOG.md`](../CHANGELOG.md) in
the same change ([`AGENTS.md`](../AGENTS.md), part B). There is no generator and no CI: compare the files by reading,
or with a throwaway script outside the repository, and say in the change what you compared and how.
