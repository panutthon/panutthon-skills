# Styling and fonts

## Tokens

- Every colour, radius, shadow, spacing step and font stack is a CSS variable declared once in the global stylesheet (`apps/web/src/styles`), with a light set and a dark set (switched by a `data-theme` attribute or class on the root).
- Tailwind's theme maps to those variables, so utility classes and custom CSS read the same values.
- Components and pages use tokens only. A hex colour or a font name inside a component is a bug.
- Status colours (success, warning, danger, info, plus any domain statuses) come from one map, not from each page.

## Control-height scale

- One scale (for example small, medium, large) defines the height and text size of inputs, selects, date pickers and buttons.
- A filter bar or toolbar mixes these controls and must line up without per-page tweaks.
- Touch layouts may raise the minimum height; do it in the scale, not per page.

## Fonts

**Defaults** (all under the SIL Open Font License, so the files may live in the repo):

| Role | Font | Weights |
|---|---|---|
| Thai | Sarabun | 300, 400, 500, 600, 700, 800 |
| Latin (English) | Hanken Grotesk | variable, plus italic |
| Monospace | JetBrains Mono | 400 to 700 |

A project may choose other fonts at setup. The storage rules below still apply.

**Storage rules**

1. **One folder.** All font files live in `apps/web/public/fonts/`. No second copy anywhere else in the repo.
2. **Self-hosted only.** Fonts load from that folder with `@font-face`. No link to Google Fonts or any other CDN, and no font CSS fetched at runtime. Internal systems often run on intranets or offline, and the look must not depend on a third party.
3. **Formats.** WOFF2 for the web. Keep the TTF of each weight that PDF export uses, in the same folder.
4. **Declared once.** All `@font-face` rules live in the global stylesheet, each with font display set to swap and the correct weight and style.
5. **Tokens.** `--font-sans` lists the Latin font first, then the Thai font, then system fallbacks, so English text uses the Latin font and Thai falls through to the Thai font. `--font-mono` for code and IDs. Components use the tokens, never a font name.
6. **PDF export uses the same files.** The PDF helper loads the TTFs from `public/fonts` and registers **both regular and bold** of the Thai font. Without bold, bold Thai headers fall back to a font with no Thai glyphs.
7. **Licence.** Keep each font's licence file in the same folder.

**Verify**
- The built web app contains no URL to an external font host. Search the build output for `fonts.googleapis`, `fonts.gstatic` and other CDN hosts.
- A Thai and English sample renders in the right fonts in light and dark mode.
- An exported PDF shows Thai in regular and bold.

## Dark mode

- The theme attribute is set before first paint, so there is no light flash.
- The user's choice persists, and the system preference is the default.
- Every primitive is checked in both themes when it is built.

## Responsive

- Design mobile behaviour into each primitive (see shared-ui.md), not as page-level patches.
- Layout breakpoints are tokens or theme settings, used consistently.
