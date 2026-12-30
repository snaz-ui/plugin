# Snaz for AI tools

One skill that teaches an AI to build apps and websites with Snaz: 467 React parts and twelve looks. It decides a whole app for the kind of product: the bottom bar, the pictures, the rows, the one main action and the screens. It is the same folder for every tool; the other files only help each tool find it.

## Try it

- "Make a phone app for runners called Pace. They start a run with one thumb and see if this week was better."
- "A booking page for my barber shop Navalha in Porto. People pick a cut, a day and a time."
- "This page looks generic. Make it look like it belongs to a small bakery."

## How to add it

| Tool | How to add it |
|---|---|
| Claude Code | `/plugin marketplace add snaz-ui/plugin`, then `/plugin install snaz@snaz` |
| Claude app | Plugins, Add, "Add marketplace", `snaz-ui/plugin` |
| Codex | `codex plugin marketplace add snaz-ui/plugin`, then `codex plugin add snaz@snaz`, then a new session |
| ChatGPT | Plugins, Skills, Add, "Upload from your computer". Business, Enterprise, Healthcare and Edu plans |
| Kimi Code | `/plugins install https://github.com/snaz-ui/plugin` |
| Gemini CLI | `gemini extensions install https://github.com/snaz-ui/plugin` |
| Antigravity | `agy plugin install https://github.com/snaz-ui/plugin` |
| GitHub Copilot | `copilot plugin install snaz-ui/plugin` |
| Devin, once Windsurf | `devin plugins install snaz-ui/plugin` |
| Lovable | Settings, Skills, Import skills, GitHub: `https://github.com/snaz-ui/plugin/tree/main/skills/snaz` |
| Bolt | Project settings, Skills, Add skill, From GitHub: `https://github.com/snaz-ui/plugin` |
| Replit | `npx snaz-ui init` in the Shell, or Use a skill and the address above |
| Base44 | Upload the zip from snaz.dev/get/base44 as a skill |
| v0 | Design systems, new import, give the npm package `@snaz-ui/react` |
| Cursor, OpenCode, Zed, Amp and every tool that reads `.agents/skills` | `npx snaz-ui init` puts it in your project |

## What it runs, sends and fetches

- **It runs one program:** `npx snaz-ui@0.1.0`, from npm, always this exact version. It reads and writes files in your project, and asks before it installs packages. It has no hooks, no server and no program that starts by itself.
- **It fetches** npm packages when you agree, and Pro parts from our server when you ask for one. Then the name of the part and your licence go there, nothing else. Everything free works without our server.
- **It sends nothing about you, your chat or your project**, unless you turn on `npx snaz-ui@0.1.0 learn on` yourself. It is off, and an AI is told to ask you first. Then a small note, at most once a day, says which parts you have and how you changed them, such as "Button: more corners", and which kinds of screens you asked for, such as "payments and sales". Names, text, code, colours and prices have no place in it, and neither has your chat. We add it to totals and throw it away. `npx snaz-ui@0.1.0 learn` shows the exact note, and `snaz learn off` stops it. `npx snaz-ui@0.1.0 tell "…"` sends us one message that you wrote yourself, after you have seen every word of it and said yes.

## What you may do with it

Build anything with it, also for money. Do not pass on the kit itself. It is not open source: the rules are in [LICENSE](LICENSE).

Questions and problems: https://github.com/snaz-ui/plugin/issues. Weak spots: https://github.com/snaz-ui/plugin/security.

Written by `scripts/build-plugin.mjs`. Change it there.
