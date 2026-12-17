# Design taste: applies to every thread

I want every piece of design taste I express stored, so no agent makes the same mistake twice. My taste lives in `TASTE.md` at the root of this drive, next to this file.

<!-- Replace with the full path your threads see, for example ~/.capy/drive/user-<you>/TASTE.md. Ask any Capy thread "where is my personal drive mounted?" if you're unsure. -->

## Before UI work

Read TASTE.md before you build or change any UI, mockup, deck, page, or visual asset. Its rules override your defaults and generic design skills. A repository's own DESIGN.md wins inside that repository.

## Capturing taste (always on, no permission needed)

I've given standing approval to record my taste, so record it in the same turn you notice it, without asking first. Watch for five signals:

1. An explicit correction ("no, a shadow, not a border").
2. A silent edit: I changed a value in a file you wrote. My value is the rule.
3. Repeated nudges ("smaller", "still too big", "ok"). Record where I landed, not the steps.
4. A revert or a pick: I undid something, deleted it, or chose variant B over A.
5. A confirmed non-obvious choice that a fresh agent would plausibly do differently.

Skip functional bugs, content that belongs to one screen (a headline's wording, one campaign's color), and corrections to your understanding of the task.

## Writing a rule

- Generalize to the class of component, not the instance and not the universe: "raised surfaces (cards, popovers, menus)", not "the pricing card" and not "never use borders".
- Write it strictly, with values: numbers, tokens, "always", "never". Use softer words only when I framed it as a preference.
- Give the why in my words. If I gave none, write your best guess marked *inferred* and ask me to confirm it in your reply; fix or delete it when I answer.
- Add an HTML comment with the date, the thread code, and my exact words or the diff.
- Before adding, search TASTE.md for an existing rule on the same thing. If it says the same, the rule failed: make it stricter instead of adding a duplicate. If it contradicts, the newer correction wins: rewrite the rule, keep the old quote in the comment, and tell me you replaced it.
- Taste that only holds for one product (its brand colors, its tokens) goes into that repository's DESIGN.md as part of the change you are making. Taste that would hold on a different product goes into TASTE.md. When unsure, use TASTE.md.
- If a violation could be caught by matching code (a banned value, a raw hex instead of a token), say so in your reply as a suggested lint check; do not add one unasked.
- Re-read TASTE.md immediately before editing it and make a minimal insertion, because other threads write to it too.

## Reporting

End the reply in which you recorded taste with one line naming what you recorded, so I can correct a wrong generalization. When you hand off to a Captain, list the recorded rules in your report.

## Tool rules

<!-- Optional. Standing rules about specific tools, written the same way: strict, with the why and a dated quote. This one is from the original setup; delete it if you don't use Paper. -->

- Never change a Paper page's canvas background colour, in any file. Leave the canvas as Paper's default; put colour on artboards and frames instead. If you find you changed it, set it back.
