# capy-setup

My Capy setup as a template: an AGENTS.md that turns every design correction into a rule, the TASTE.md those rules land in, and the skills and Captain layout I work with every day.

> Disclosure: I'm a Capy ambassador and get Capy for free. Everything here is the setup I actually use on my own projects.

## What's in it

| File | Goes in | What it does |
| --- | --- | --- |
| [personal-drive/AGENTS.md](personal-drive/AGENTS.md) | Your personal drive, root | Every thread records your design taste the moment you show it, without asking first |
| [personal-drive/TASTE.md](personal-drive/TASTE.md) | Your personal drive, root | Where those rules land. Starts with five example rules and the format |
| [org-drive/AGENTS.md](org-drive/AGENTS.md) | Your organization drive, root | Team-wide rules: which tools to reach for first, where things deploy, how to work |
| [captain-drive/CREW.md](captain-drive/CREW.md) | A Captain's drive | Rules every crew thread of that Captain reads on every turn |
| [skills/](skills/README.md) | Organization or personal drive, `skills/` | The 109 skills I run, linked to their sources |

## Why it works

I correct agents all day: "smaller", "no glow", "that's not native". Those corrections are the most precise description of my taste I'll ever write, and I was throwing them away at the end of every thread. This setup keeps them.

- **It's always on.** The personal drive's AGENTS.md loads in every thread I start, in every project, including every crew thread under a Captain. No thread has to remember to do it.
- **It records on the spot.** The agent writes the rule in the same turn I correct it, before the context is gone, and ends its reply with one line saying what it recorded. If it generalized wrong, I fix it right there.
- **Rules are strict and general.** "Raised surfaces (cards, popovers, menus) use a shadow, never a border", not "the pricing card has a shadow" and not "never use borders". Numbers and "never" beat vibes, and a rule about a class of component carries over to screens that don't exist yet.
- **Every rule keeps its receipt.** An HTML comment with the date, the thread and my exact words. It doesn't render, so it costs nothing, and when a rule looks odd six weeks later I can see what I actually said.
- **Guesses are marked.** If I didn't say why, the agent writes its best guess as *inferred* and asks me. My words and its guesses never blur together.
- **Repeats make rules stricter.** If I correct something that already has a rule, the rule failed. The agent tightens it instead of adding a duplicate, and a newer correction replaces an older one, with the old quote kept.
- **Product taste stays in the product.** Brand colors and tokens go into that repo's DESIGN.md. Only taste that would hold on a different product goes into TASTE.md.

## How the pieces fit

```mermaid
flowchart TD
  Org["Organization drive<br/>AGENTS.md + skills/"] --> T
  Me["Personal drive<br/>AGENTS.md + TASTE.md"] --> T
  C["Captain<br/>its drive: AGENTS.md, CREW.md, NOTES.md"] -->|starts and directs| T
  CD["Captain drive CREW.md"] --> T
  Repo["Repository<br/>AGENTS.md, DESIGN.md, .agents/skills/"] --> T
  T["Crew thread"] -->|records taste| Taste["TASTE.md"]
  T -->|report lists recorded rules| C
  C -->|surfaces what needs me| You["Me"]
```

- **Organization drive** `AGENTS.md` and `skills/` reach every thread in the org. Team rules and the shared skills go here.
- **Personal drive** `AGENTS.md` reaches only my threads, across all projects. The taste capture lives here because taste is mine, not the team's.
- **A Captain** is a long-lived agent that runs a crew of threads for one area. I run one per product or job (my terminal, a CMS, a docs site, content). Its own `AGENTS.md` is for the Captain; its `CREW.md` is read by every crew thread on every turn.
- **Crew threads** are full threads, so they load the org and personal instructions too. That's the whole trick: taste capture works in every crew thread without the Captain doing anything, and each crew thread lists the rules it recorded in its report, so the Captain can pass a doubtful one up to me.
- **The repository** still wins inside itself: its `AGENTS.md` for code conventions, its `DESIGN.md` for that product's tokens.

## Install

1. **Personal drive: AGENTS.md.** Open Drive, pick your personal scope, and upload [personal-drive/AGENTS.md](personal-drive/AGENTS.md) as the root `AGENTS.md`. If you already have one, ask a thread instead: *"Add the contents of this file to AGENTS.md in my personal drive. Preserve existing instructions."*
2. **Point it at TASTE.md.** The file says TASTE.md sits next to it. If your threads can't find it, replace that with the full path they see, like `~/.capy/drive/user-<you>/TASTE.md`. Ask any thread *"where is my personal drive mounted?"* if you're not sure.
3. **Personal drive: TASTE.md.** Upload [personal-drive/TASTE.md](personal-drive/TASTE.md) to the same drive root. Keep the starter rules you agree with and delete the rest. An empty section is fine; your threads will fill it.
4. **Organization drive: AGENTS.md (optional).** Fill in the placeholders in [org-drive/AGENTS.md](org-drive/AGENTS.md) and upload it to the organization drive root. Skip it if you work alone; the personal drive is enough.
5. **Tools.** Connect MCP servers in Settings → MCP & plugins. I put most of mine (Paper, Firecrawl, Gmail, Google Calendar) behind [Personal Agent Proxy](https://github.com/personalagentproxy/proxy) (open source, self-hostable, MIT), so Capy sees a single server and each agent gets granular, audited permissions, and I generate images with my own [ai-image-mcp](https://github.com/lassejlv/ai-image-mcp). Name whatever you use in the org AGENTS.md so threads check it first.
6. **Skills.** Pick from [skills/README.md](skills/README.md) and ask a thread to install them, for example *"Install the skills from github.com/lassejlv/skills-stack into our organization drive."*
7. **A Captain (optional).** Ask any thread *"Make a Captain called Design for my app's UI work"* and tell it what it's for. Then add [captain-drive/CREW.md](captain-drive/CREW.md) in the Captain's settings under Instructions.
8. **Test it.** Ask a thread for a small UI change, then correct it ("the title is too big"). The reply should end with one line naming the rule it recorded, and TASTE.md should have a new bullet with today's date and your words.

## How I actually use it

My TASTE.md started on 2026-11-20. Four weeks later it has 69 rules across eight sections (surfaces, color, typography, layout, icons, motion, interaction, copy) and 100 dated quotes. They were written by plain threads and by the crews of at least six Captains (my terminal, a CMS, a docs site, a launcher, a design Captain and others). Here's what that looks like. Thread IDs are shortened; everything else is copied from my file.

**A correction becomes a rule.** In a thread building a UI kit I said *"Remove all full uppercase words and mono font"*. The thread fixed the kit and wrote:

```md
- **Never set text in full uppercase: no `text-transform: uppercase` and no typed all-caps words in eyebrows, section labels, table headers, theme labels ("LIGHT", "DARK") or kit documentation. Use sentence case with the same size and colour, and letter-spacing 0. Acronyms (AI, MCP, PR) stay as they are.**
  Why: *inferred*: all-caps labels shout and read as template chrome; sentence case keeps the page calm.
  <!-- 2026-11-25, Notra UI kit thread: "Remove all full uppercase words and mono font" (Notra kit eyebrows "CORE COMPONENTS · 01 · ACTIONS", LIGHT/DARK labels, uppercase section headers) -->
```

**A pick becomes a rule.** Designing a sleep tracker, the agent offered two options. I picked one, and the pick became a rule:

```md
- **Never put decorative radial glows, color washes or blurred color blobs behind content, not even one faint glow on a single screen.**
  Why: *inferred*: they read as AI filler; depth and mood should come from the content and surfaces.
  <!-- 2026-11-20, sleep tracker thread: picked "Remove all glows" over "Keep a faint one on Tonight only" (sleep tracker in Paper) -->
```

**A rule that failed gets stricter.** My terminal's Captain recorded a tab bar rule on December 11. Six days later another thread shipped native macOS tabs that still sat in a grey strip under the titlebar. It didn't add a second rule; it tightened the first one and kept both quotes:

```md
- **Tab bars in desktop apps look native to their platform (on macOS: the tabs sit in the titlebar row itself, beside the traffic lights, never in a separate strip or band below it; they blend with the window chrome, the active tab as a subtle raised fill tinted from the app's own theme colours, not the system's grey; no custom pill styling) and sit flush on the content below: never a border, divider or hairline between the tab bar and the content.**
  Why: Lasse: "Remove the border line below tabs and make them look more native". *inferred*: a divider under the tabs reads as a web-style toolbar bolted onto the window, not part of it.
  <!-- 2026-12-11, termy captain (TERB-28, termy rewrite titlebar tabs): "Remove the border line below tabs and make them look more native liook like." -->
  <!-- 2026-12-17, TERA-11 (termy native macOS tabs): rule failed (AppKit's tab bar showed in a grey strip below the titlebar); Lasse: "looks a bit wierd lol", then "Please make sure the tabs is in the title bar. Tabs, and please make sure the colors of the tabs adapts from the user's theme." Made stricter. -->
```

**A scope gets narrowed.** One rule makes app windows translucent by default. When my terminal turned up blurry without being configured, I said *"idk why its transparent/blurry without its enabled / configured"*. The rule wasn't thrown out. It got one exception, "terminal windows are opaque by default", and a third dated quote.

**Tool annoyances go into AGENTS.md directly.** Not everything is visual taste. When agents kept recoloring my Paper canvas, I said *"Please tell all agents to never change the paper canvas background its so anoying"*, and that went straight into my personal AGENTS.md. It's in the template under Tool rules.

**Batch capture after a long session.** Sometimes a design thread runs long and I just react. At the end I ask it to run [learn-taste](https://github.com/emilkowalski/skills/tree/main/skills/learn-taste), which collects every correction from the session and proposes rules. I answered one of those with *"write all rules"*, and three rules went in at once: alpha-based neutral colors, light and dark artboards side by side, and text-row lists on personal sites.

## Layout

```
.
├── README.md
├── LICENSE
├── personal-drive/
│   ├── AGENTS.md      taste capture, always on
│   └── TASTE.md       starter rules and the format
├── org-drive/
│   └── AGENTS.md      team-wide tool and working rules
├── captain-drive/
│   └── CREW.md        rules for a Captain's crew threads
└── skills/
    └── README.md      the skills I use, linked to their sources
```

## License

[MIT](LICENSE). The skills listed in [skills/](skills/README.md) belong to their authors and keep their own licenses.
