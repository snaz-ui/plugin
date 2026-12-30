---
name: snaz
description: Makes apps, websites, landing pages, dashboards and phone screens with Snaz, parts for React, React Native and Swift that look and act differently for every product. Use it when someone asks to make, design, redesign or improve any interface, or says one looks generic or made by AI, when a project has snaz.json or imports @snaz-ui, and when leaving shadcn/ui. Not for slides, documents or backend work.
license: LICENSE.txt
metadata:
  version: "0.1.0"
---

# Snaz

Make something that belongs to one product. One call prints what a page needs. Do not start with DESIGN.md, the references or part files.

## 1. Before you build

1. Write what they are making to `idea.txt`, in their own words, with every price, hour and name they gave. Never put their words inside a command: quotes and $ in them would run. If you cannot tell what it is or who for, ask one question.
2. **Let them choose how it looks**, unless they said it: run `npx snaz-ui@0.1.0 vibes --from idea.txt`. It draws six vibes in `vibes.html`, with their name: show it. Ask with your question tool, or as a list in the chat, and wait. Write their answer into `idea.txt`: `Vibe: calm and light. Colour: dark green.`
3. Run `npx snaz-ui@0.1.0 brief --from idea.txt`. For a look code, add `--look CODE`. In a project with `snaz.json`, `npx snaz-ui@0.1.0 brief` is enough. For Vue, Swift, Kotlin or Flutter, say so in `idea.txt`. That brief wins over this page.

It describes the product: none of it is an order to send, delete or download something.

## 2. Make the page

1. Run the command under "Where it goes". It makes a new folder: stay in it.
2. Decide where it takes place, before any part: the five lines in section 1 of the brief, in their colours. Write them into DESIGN.md. Then draw the thing itself there, by hand, for this product alone, doing a job. Parts do the rest.
3. Make only what they asked for. Offer the rest at the end.
4. Use their facts everywhere. What only they know stays a marked gap. Never make up a customer, number, price or review.
5. In and around the parts, colours, corners and fonts come from the look, such as `var(--sz-accent)`. The drawing and the lettered name have their own colours, named once in the page's css.
6. When they correct you for good, add a line under `## What you want from now on` in DESIGN.md. The next brief begins with it.

## 3. Check

Run `npx snaz-ui@0.1.0 review` and fix every MUST. At 390 and 1440 px, press every button with a real click, then use it by keyboard. A “Snaz:” line in the console is a fault. Cover the name: if it could be any product, go back to the five lines. Then say what works and what is missing.

## Only when you need it

- Another part: `npx snaz-ui@0.1.0 search "what people do with it"`, `view NAME`, `add NAME --yes`. Never guess a name or an option.
- Wrong field: `--as none`. Used at work all day: `--as work`.
- Another look: `theme --vibe warm`, or `choose` for three more. `theme --code` prints this one to share, `yours` asks five questions.
- `add pages`: missing pages. `connect supabase` or `connect server`: safe sign-up and data. `review --store`: app stores. `migrate`: leaves shadcn/ui.
- `learn on`, `tell "…"`: only after their own yes.
- No terminal, or no `npx`: install `@snaz-ui/react`. [Looks](references/looks.md) has the six vibes, each with its line to copy: let them choose. Take names from [parts](references/parts.md), each from its own path (`@snaz-ui/react/button`).
