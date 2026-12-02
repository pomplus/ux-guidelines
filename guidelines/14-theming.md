# 14 Theming

Scope: light and dark mode: how a theme is chosen, stored and applied, how a page avoids a flash on load, and how
images follow the theme. Applies to: all pom+ apps (for PoCs, THM-1 is provisional: G-17).

The colour values of both themes are in [02 Colour](02-colour.md) and in `tokens/`; this chapter is about the
mechanism.

## Rules

**THM-1 (MUST) · provisional (G-17) for PoCs** Every pom+ app has a light and a dark theme. The default is System,
which follows the operating system's setting, also when it changes while the app runs. People can choose System, Light
or Dark in the top bar (a theme menu) and in Settings → Appearance; the choice is kept per browser. Why: people work in
bright offices and dark rooms, and the semantic tokens make the second theme almost free.

**THM-2 (MUST)** A forced theme is an attribute on the root element: `data-theme="light"` or `data-theme="dark"`; no
attribute means System. The dark token values apply in two places with identical values: under
`@media (prefers-color-scheme: dark)` for a root without `data-theme="light"`, and for `data-theme="dark"`. Why: the
browser then picks the right values before any script runs, and a forced theme beats the system setting.

**THM-3 (MUST)** No flash on load. Before any stylesheet or script loads, an inline style in `<head>` paints the page in
the `--bg` colour of each theme, an inline script applies the stored theme and sets `lang` (LNG-2), and
`<meta name="color-scheme" content="light dark">` tells the browser that both schemes exist. Use the snippet in
«Pre-paint snippet» below; it also carries the viewport tag of [LAY-12](05-layout.md). Why: without it, a dark-mode
user sees a white page, or light colours, for a moment on every load.

**THM-4 (MUST)** Each theme sets `color-scheme` on the root (`light` or `dark`). Why: native controls, scrollbars and
the canvas behind the page then match the theme.

**THM-5 (MUST)** A theme switch flips every colour in the same frame: transitions are off while it runs, and where the
platform supports it and motion is allowed, one cross-fade of 180 ms may soften it ([MOT-6](09-motion.md)). A change of
the system setting in System mode flips in one frame as well. Why: otherwise elements with a colour transition fade
while the rest snaps.

**THM-6 (MUST)** Images follow the theme. Inside the app, icons, logos and SVG drawings take their colours from tokens
(`currentColor`, `--logo-pom`, `--logo-plus`). A file used outside the app (an `<img>`, a README, a slide) cannot see
the app's theme: it switches with `prefers-color-scheme` inside the SVG, or it comes as a light and a dark variant. An
SVG that switches may also declare `color-scheme: light dark`, so that the file opened on its own gets a matching
background. Why: a black logo on a dark page disappears.

**THM-7 (MUST)** Check every changed screen in both themes, including its dialogs, drawers, menus, toasts and its empty
and error states. Why: dark-mode faults hide in the states nobody opens by default.

**THM-8 (MUST)** Components get their colours only from semantic tokens and switch with them. A rule for one theme
only is a rare, commented exception, never the way a component gets its colours; never derive the dark theme by
inverting or filtering colours. Why: one set of tokens per theme is what keeps both themes consistent and contrast
checked.

**THM-9 (SHOULD)** An automated check keeps the pre-paint colours in step with the `--bg` tokens. Why: the two live in
different files, and a changed token would otherwise bring the flash back.

## Values

### The root element

| `<html>` | Theme shown | `color-scheme` |
|---|---|---|
| no `data-theme` | System: light, or dark when the system asks for dark | `light` or `dark` with it |
| `data-theme="light"` | Light | `light` |
| `data-theme="dark"` | Dark | `dark` |

### Pre-paint colours

| Theme | Colour | Token |
|---|---|---|
| Light | `#f4f5f7` | `--bg` (`color.bg` in `tokens/light.tokens.json`) |
| Dark | `#08090b` | `--bg` (`color.bg` in `tokens/dark.tokens.json`) |

### Where people choose the theme

| Place | Control | Options |
|---|---|---|
| Top bar | An icon button showing the current choice (`Monitor`, `Sun` or `Moon`) that opens the menu «Theme» | System, Light, Dark |
| Settings → Appearance | A segmented control with the description «System follows the light/dark setting of your operating system.» | System, Light, Dark |

### Pre-paint snippet

Put this at the top of `<head>`, before any stylesheet or script. Replace the two storage keys with the app's own
([PRV-11](13-privacy-in-the-ui.md)); the app writes `light` or `dark` into the theme key and removes it for System,
and writes `en` or `de` into the language key and removes it for «Use device language»
([LNG-1](11-language-and-formats.md)).

```html
<!-- LAY-12: never add maximum-scale or user-scalable=no. -->
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="color-scheme" content="light dark" />
<style>
  /* Before the first paint: the page colour (--bg) of each theme, never the browser's white canvas. */
  html { background: #f4f5f7; }
  html[data-theme='dark'] { background: #08090b; }
  @media (prefers-color-scheme: dark) {
    html:not([data-theme='light']) { background: #08090b; }
  }
</style>
<script>
  // Before the first paint: the stored theme and <html lang> (en-GB or de-CH, see LNG-1 and LNG-2).
  (function (root) {
    try {
      var theme = localStorage.getItem('example-app.theme'); // 'light' | 'dark'; nothing stored = System
      if (theme === 'light' || theme === 'dark') root.dataset.theme = theme;
    } catch (e) {}
    var stored = '';
    try {
      stored = String(localStorage.getItem('example-app.locale') || '').trim().toLowerCase(); // 'en' | 'de'
    } catch (e) {}
    var lang = 'en-GB';
    try {
      var nav = navigator;
      var tags = stored === 'de' || stored === 'en' ? [stored]
        : nav.languages && nav.languages.length ? nav.languages
        : nav.language ? [nav.language] : [];
      for (var i = 0; i < tags.length; i++) {
        var primary = String(tags[i]).trim().toLowerCase().split(/[-_]/)[0];
        if (primary === 'de' || primary === 'gsw') { lang = 'de-CH'; break; }
        if (primary === 'en') break;
      }
    } catch (e) {}
    root.lang = lang;
  })(document.documentElement);
</script>
```

The token blocks themselves (light on `:root`, dark twice as in THM-2) are in `tokens/tokens.css`.

## Do / Don’t

| Do | Don’t |
|---|---|
| Colours from semantic tokens, which switch with the theme. | A component that checks the theme and picks `#ffffff` or `#000000` itself. |
| The pre-paint style and script inline in `<head>`. | Apply the stored theme in a framework effect after the first render. |
| An SVG logo inside the app with fills from `--logo-pom` and `--logo-plus`. | Two `<img>` logos swapped by a script after load. |
| A logo file for a README that switches with `prefers-color-scheme`. | A black-only logo file in a README read in dark mode. |
| Check the dialog you changed in both themes. | Check only the page behind it, in light mode. |

## Open questions

Each question with its facts and status: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md).

- **G-17 Dark mode for proofs of concept.** Is dark mode mandatory for proofs of concept too? Recommendation: yes;
  with the tokens it costs almost nothing.

## Reference implementation

lotsee at commit `ffdc458`; see [01 Principles](01-principles.md#reference-implementation) for files moved in the split.

- THM-1: `src/shell/TopBar.tsx` lines 118–145 (the theme menu); `src/shell/settings/GeneralSettings.tsx` lines 28–55
  (Settings → Appearance); `src/state/settingsStore.ts` lines 26–38 (default `system`, kept in this browser).
- THM-2, THM-8: `src/styles/index.css` lines 5–21 (the theme model: components use semantic tokens, `dark:` only for
  rare exceptions) and 23–172 (the light block and the two identical dark blocks).
- THM-3: `index.html` lines 5–58 (the viewport and colour-scheme tags, the inline style and the pre-paint script that
  the snippet above generalises).
- THM-4: `src/styles/index.css` lines 24, 94 and 135.
- THM-5: `src/shell/useApplyTheme.ts` lines 15–42 (transitions off, the cross-fade) and 87–94 (a system change in
  System mode); `src/styles/index.css` lines 252–268.
- THM-6: `src/components/Logo.tsx` lines 24–39 (fills from tokens); `public/pom-logo.svg` (an embedded style with
  `prefers-color-scheme`) next to `public/pom-logo-light.svg` and `public/pom-logo-dark.svg`; `public/logo.svg` (also
  `color-scheme: light dark`); `docs/LOGO.md` lines 136–155 and 383–385.
- THM-7: `AGENTS.md`, «Validate every change» (light and dark at 390 px).
- THM-9: `src/brand/prepaint.test.ts` (checks the inline style of `index.html` against `src/styles/index.css`, and the
  script against the language rules of `src/i18n`).

## lotsee-specific, not a pom+ rule

- lotsee keeps the theme inside a JSON object of settings (`sgc.settings`, read as `state.theme`), a key name from the
  time the app was called SG Checker; the snippet above uses a plain key instead.
- In lotsee the pre-paint colour is also the backdrop of the splash screen (`index.html` line 10).
