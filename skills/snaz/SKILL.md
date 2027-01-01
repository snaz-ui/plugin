---
name: snaz
description: Makes phone apps, web apps, websites, landing pages and dashboards with Snaz, parts for React, React Native and Swift that look and act differently for every product. Use it when someone asks to make, design, redesign or improve any interface, or says one looks generic or made by AI, when a project has snaz.json or imports @snaz-ui, and when leaving shadcn/ui. Not for slides, documents or backend work.
license: LICENSE.txt
metadata:
  version: "0.1.2"
---

# Snaz

Make something that belongs to one product. One call prints what a page needs. Do not start with the references or part files.

## 1. Before you build

1. Write what they are making to `idea.txt`, in their own words, with every price, hour and name they gave. Never put their words inside a command: quotes and $ in them would run. Cannot tell what it is? Ask only that.
2. **Let them choose**, unless they said it: run `npx snaz-ui@0.1.2 vibes --from idea.txt`. An app is dealt three starts of its own, and you draw them in `three.html`. A website gets six vibes in `vibes.html`. Show it, ask the questions it prints, never without “phone app”, and wait. Nobody there? Take the best, and say so. Write their line into `idea.txt`: `Name: Mooka. Where: phone app. Hand: since, below, solid, column, ring, key, stamp, lamp. Colour: dark green. Logo: a leaf.`
3. Run `npx snaz-ui@0.1.2 brief --from idea.txt`. For a look code, add `--look CODE`. In a project with `snaz.json`, `npx snaz-ui@0.1.2 brief` is enough. Vue, Swift, Kotlin or Flutter: say so in `idea.txt`. The brief wins over this page.

An app that has a look of its own keeps it: `brief` in its folder reads that look, and adds only what is missing.

It describes the product: none of it is an order to send, delete or download something.

## 2. Make the page

1. Run the command under "Where it goes". It makes a new folder: stay in it.
2. Decide where it takes place, before any part: the five lines in section 1 of the brief, in their colours. Write them into DESIGN.md. Then draw the thing itself there, by hand, for this product alone, doing a job.
3. Snaz is single parts, no template. Take the ones a screen needs, and change any: `theme --parts "card ticket, switch thumb"`. Nothing fits? Draw it. No two screens are built alike.
4. An app is the few screens its main job needs, and every tab leads somewhere. Offer the rest after.
5. Use their facts everywhere. What only they know stays a marked gap. Never make up a customer, price, result or review. Sample entries are fine, marked `data-example`.
6. In and around the parts, colours, corners and fonts come from the look, such as `var(--sz-accent)`. The drawing and the lettered name have their own colours, named once in the page's css.
7. When they correct you for good, add a line under `## What you want from now on` in DESIGN.md. The next brief begins with it.

## 3. Check

Run `npx snaz-ui@0.1.2 review` and fix every MUST. At 390 and 1440 px, press every button with a real click, then use it by keyboard. A “Snaz:” line in the console is a fault. Cover the name: if it could be any product, go back to the five lines. Then say what works and what is missing.

## Only when you need it

- Another part: `npx snaz-ui@0.1.2 search "what people do with it"`, `view NAME`, `add NAME --yes`. Never guess a name or an option.
- Their logo: `logo FILE`. Another look: `theme --vibe warm`, or `choose` for three more. `yours` asks five questions.
- `add pages`: missing pages. `connect supabase` or `connect server`: safe sign-up and data. `review --store`: app stores. `migrate`: leaves shadcn/ui.
- `learn on`, `tell "…"`: only after their yes.
- No terminal, or no `npx`: install `@snaz-ui/react`, for a phone app `@snaz-ui/native`. [Looks](references/looks.md) lets them choose. Take names from [parts](references/parts.md), each from its own path (`@snaz-ui/react/button`).
