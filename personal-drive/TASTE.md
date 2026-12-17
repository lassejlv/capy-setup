# Design taste

Rules learned from my own corrections. Every rule here traces to something I said, edited, picked, or confirmed. Read this file before building or changing any UI, and treat its rules as overriding your own defaults and any generic design skill. A repository's own DESIGN.md wins over this file inside that repository, because it is more specific.

## Format

One bullet per rule, under the matching section:

```md
- **Raised surfaces (cards, popovers, menus) use a semi-transparent shadow, never a solid border.**
  Why: a solid border makes a raised surface look flat and heavy; a shadow adapts to both themes.
  <!-- 2026-11-12, ABC-123: "no, semi-transparent shadow, not a border" -->
```

- **The rule** is bold, strict and has values. It names a class of component, not one screen.
- **Why** is in my words. A why I didn't give is marked *inferred* until I confirm it.
- **The comment** holds the date, the thread code and my exact words (or the diff). It never renders, so it costs nothing to keep. When a rule changes, the old comment stays and a new one is added below it, so the history of a rule is readable in place.

The rules below are starter examples adapted from a real file. Keep the ones you agree with, delete the rest, and let your threads fill this in from your own corrections.

## Surfaces

- **Buttons, toasts, menus and tooltips use flat fills: never vertical gradients, inset white highlight rims or `hover:brightness`. Hover is a 4–6% foreground surface step.**
  Why: *inferred*: glossy gradients read as generated skeuomorphism; flat fills keep the chrome quiet.
  <!-- Example. Original: confirmed "Yeah fix them all" on a dashboard audit (button had a three-stop blue gradient, an inset white rim and hover:brightness-110) -->

## Color

- **Never put decorative radial glows, color washes or blurred color blobs behind content, not even one faint glow on a single screen.**
  Why: *inferred*: they read as AI filler; depth and mood should come from the content and surfaces.
  <!-- Example. Original: picked "Remove all glows" over "Keep a faint one on Tonight only" (sleep tracker in Paper) -->

## Typography

- **Never set text in full uppercase: no `text-transform: uppercase` and no typed all-caps words in eyebrows, section labels, table headers or theme labels ("LIGHT", "DARK"). Use sentence case with the same size and colour, and letter-spacing 0. Acronyms (AI, MCP, PR) stay as they are.**
  Why: *inferred*: all-caps labels shout and read as template chrome; sentence case keeps the page calm.
  <!-- Example. Original: "Remove all full uppercase words and mono font" (UI kit eyebrows and LIGHT/DARK labels) -->

## Spacing & layout

- **Controls that sit in one row share one height. A button beside an input or select, square icon buttons included, takes the field's height and aligns to the field's box, never to its label or the row's bottom. Never mix button sizes in one row.**
  Why: "many buttons are smaller than the others and some posttion issues". *inferred*: a row of mismatched heights looks unfinished.
  <!-- Example. Original: screenshots of a page bar with Edit / New invoice / … / Start timer at different heights -->

## Motion

<!-- Empty until a thread records the first rule here. -->

## Interaction

- **Copy-to-clipboard never shows a toast, anywhere (menus, buttons, shortcuts, share links). Any confirmation lives on the control itself, at most a brief "Copied" or check in place. Only a failed copy may surface a message.**
  Why: "Remove the toasts that comes when clicking copy to clipboard, in all places." *inferred*: copying is instant and expected to work; a toast is noise.
  <!-- Example. Original: asked to remove copy toasts across a whole app -->

## Copy

<!-- Empty until a thread records the first rule here. -->
