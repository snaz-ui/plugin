# Snaz plugin

Agent skill for building UIs with [Snaz](https://snaz.dev). Works with Claude Code, Codex, Gemini CLI, Copilot, Lovable, Bolt and other tools that support skills.

It gives your AI tool 468 React components, 12 themes, app layouts and a review step, so you don't have to describe every detail of the design. Every app is dealt its own first screens and its own mix of component shapes, and a project that already has a look keeps it.

## Install

| Tool | How to install |
|---|---|
| Claude Code | `/plugin marketplace add snaz-ui/plugin`, then `/plugin install snaz@snaz` |
| Claude app | Plugins > Add > Add marketplace > `snaz-ui/plugin` |
| Codex | `codex plugin marketplace add snaz-ui/plugin`, then `codex plugin add snaz@snaz`, then start a new session |
| ChatGPT | Plugins > Skills > Add > Upload from your computer (Business, Enterprise, Healthcare and Edu plans) |
| Gemini CLI | `gemini extensions install https://github.com/snaz-ui/plugin` |
| GitHub Copilot | `copilot plugin install snaz-ui/plugin` |
| Kimi Code | `/plugins install https://github.com/snaz-ui/plugin` |
| Antigravity | `agy plugin install https://github.com/snaz-ui/plugin` |
| Devin | `devin plugins install snaz-ui/plugin` |
| Lovable | Settings > Skills > Import skills > GitHub: `https://github.com/snaz-ui/plugin/tree/main/skills/snaz` |
| Bolt | Project settings > Skills > Add skill > From GitHub: `https://github.com/snaz-ui/plugin` |
| Replit | `npx snaz-ui init` in the Shell |
| Base44 | Upload the zip from https://snaz.dev/get/base44 as a skill |
| v0 | Design systems > New import > npm package `@snaz-ui/react` |
| Cursor, OpenCode, Zed, Amp | `npx snaz-ui init` adds the skill to `.agents/skills` in your project |

## Usage

Describe what you want to build:

- "Make a phone app for runners called Pace. They start a run with one thumb and see if this week was better."
- "A booking page for my barber shop Navalha in Porto. People pick a cut, a day and a time."
- "This page looks generic. Make it look like it belongs to a small bakery."

## What it runs

The skill runs `npx snaz-ui@0.1.2` from npm, always this exact version. The CLI reads and writes files in your project and asks before it installs packages. There are no hooks, no MCP server and no background processes.

## Privacy

- Nothing about you, your chat or your project is sent by default.
- The preview link keeps your text after the `#`, so it stays in the browser and never reaches our server. Only the type of app (for example `barbershop`) can be part of the URL.
- Usage notes are opt-in: `npx snaz-ui@0.1.2 learn` prints the exact note, `learn on` turns it on, `learn off` turns it off. Notes contain the components, options, screen types and style you picked, never names, text, code or prices.
- `npx snaz-ui@0.1.2 tell "..."` sends one message that you wrote yourself, after you confirm it.
- Pro components are fetched from our server. That request contains the component name and your license key.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Contributing

The files in this repo are generated from the main Snaz project, so please open an [issue](https://github.com/snaz-ui/plugin/issues) instead of a pull request. Report security problems [privately](https://github.com/snaz-ui/plugin/security).

## License

Free to use in personal and commercial projects. Not open source, redistributing the library itself is not allowed. See [LICENSE](LICENSE).
