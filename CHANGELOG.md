# Changelog

`snaz-ui`, `@snaz-ui/core`, `@snaz-ui/guide`, `@snaz-ui/react`, `@snaz-ui/native` and the AI plugin share one version number.

## 0.1.1

### Security

- cli: don't follow symlinks when reading `--from` files and logos
- cli, guide: strip all invisible Unicode characters from user text before it goes into a brief
- guide: fix a slow regex that could hang `brief` for about 30 seconds on crafted input

Everyone on 0.1.0 should update.

### Added

- react: `SignInButton` for Google, Apple and email, and `AuthStage`
- native: `SignInButton`, `SignInWays` and `SignInStage`
- cli: `logo` command to add your own logo or generate a simple one
- cli: `vibes` prints a link where you can try your app in all 18 scenes and pick colors, pages and interactions
- cli: `brief` reads the line copied from that page (`Vibe:`, `Design:`, `Colour:`, `Pages:`, `Touch:`)
- cli: `first-screen.json` describes the first screen of an app that no built-in template covers
- cli: `connect supabase` and `connect server` set up Google and Apple sign-in

### Changed

- cli: `init` in an empty folder asks what you are building (phone app, web app or website) instead of exiting
- cli: generated sign-in pages use the scene, logo and colors of the app
- core: brand colors keep their hue and get dark text when white text would not be readable

### Fixed

- core: orange and yellow brand colors turning brown
- cli: `--brand` being ignored when used together with `--look`
- react: inputs being invisible on cards in the `sheet` and `two-halves` scenes

## 0.1.0

First public release.
