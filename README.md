# capy-setup

This is my Capy setup. The main thing in it is small: every time I correct an agent ("smaller", "no glow", "that's not native"), it writes the correction down as a rule, so no agent makes the same mistake twice.

I correct agents all day, and I used to lose all of it when a thread ended. Now it lands in a file called TASTE.md, and every new thread reads it before it touches any UI.

> I'm a Capy ambassador and get Capy for free. This is the setup I actually use on my own projects.

assembled by my capy threads. a real run start to finish: [lassejlv/runtion#1](https://github.com/lassejlv/runtion/pull/1)

## Install

1. Upload [personal-drive/AGENTS.md](personal-drive/AGENTS.md) to the root of your personal drive. If you already have one, ask a thread to merge it into yours.
2. Upload [personal-drive/TASTE.md](personal-drive/TASTE.md) next to it. Delete the starter rules you don't agree with.
3. Ask a thread for a small UI change and correct it. The reply should end with one line saying which rule it recorded.

That's it. It works in every thread you start, also crew threads under a Captain.

## What it looks like

My TASTE.md started on November 20. The rule I like most is one that failed.

On December 11 my terminal's Captain wrote a tab bar rule after I told it to remove the border under the tabs and make them look more native. Six days later another thread shipped native macOS tabs that still sat in a grey strip under the titlebar. It didn't add a second rule. It made the first one stricter and kept both quotes:

```md
- **Tab bars in desktop apps look native to their platform (on macOS: the tabs sit in the titlebar row itself, beside the traffic lights, never in a separate strip or band below it; they blend with the window chrome, the active tab as a subtle raised fill tinted from the app's own theme colours, not the system's grey; no custom pill styling) and sit flush on the content below: never a border, divider or hairline between the tab bar and the content.**
  Why: Lasse: "Remove the border line below tabs and make them look more native". *inferred*: a divider under the tabs reads as a web-style toolbar bolted onto the window, not part of it.
  <!-- 2026-12-11, termy captain (TERB-28, termy rewrite titlebar tabs): "Remove the border line below tabs and make them look more native liook like." -->
  <!-- 2026-12-17, TERA-11 (termy native macOS tabs): rule failed (AppKit's tab bar showed in a grey strip below the titlebar); Lasse: "looks a bit wierd lol", then "Please make sure the tabs is in the title bar. Tabs, and please make sure the colors of the tabs adapts from the user's theme." Made stricter. -->
```

If I have to say something twice, the rule wasn't strict enough. So it gets stricter instead of getting a duplicate.

A smaller one. Designing a sleep tracker, the agent gave me two options and I picked one. The pick became a rule:

```md
- **Never put decorative radial glows, color washes or blurred color blobs behind content, not even one faint glow on a single screen.**
  Why: *inferred*: they read as AI filler; depth and mood should come from the content and surfaces.
  <!-- 2026-11-20, sleep tracker thread: picked "Remove all glows" over "Keep a faint one on Tonight only" (sleep tracker in Paper) -->
```

The comments don't render, but they keep my exact words. When a rule looks weird a month later, I can see what I actually said. When I didn't say why, the agent marks its guess as *inferred*.

## The rest

- [org-drive/AGENTS.md](org-drive/AGENTS.md) has team rules for the organization drive. Skip it if you work alone.
- [captain-drive/CREW.md](captain-drive/CREW.md) is an example of the rules every crew thread under a Captain reads.
- [skills/README.md](skills/README.md) lists the skills I run, linked to where they come from.

Most of my MCP servers sit behind [Personal Agent Proxy](https://github.com/personalagentproxy/proxy), so Capy only sees one server.

## License

[MIT](LICENSE). The skills belong to their authors and keep their own licenses.
