# Changelog

`snaz-ui`, `@snaz-ui/core`, `@snaz-ui/guide`, `@snaz-ui/react`, `@snaz-ui/native` and the AI plugin share one version number.

## 0.1.2

### Added

- core, react, native: `forms` on the provider sets how a single component, or a family of them, looks and moves, for example `forms={{ card: 'ticket', switch: 'thumb' }}`
- react, native: `outline` on `Card` (nine shapes, six on native), `Button` and `Input` (seven shapes each). `Textarea`, `Select`, `PasswordField` and the other fields follow `forms={{ field: 'line' }}`
- react, native: `strong` on `HoldToConfirm`, for when holding is the main action
- react, native: tabs in `TabBar` work without an icon
- cli: `theme --parts "card stack, switch thumb"` changes single components without touching the rest
- cli: `vibes` writes `three.html`, a page with three first screens to draw, dealt for this project only
- guide: `review` reports example texts of ours that were left in an app (`our-example`), and class names that Tailwind already uses (`tailwind-name`)
- guide: shared homes and split costs are two kinds of app of their own

### Changed

- cli: new projects no longer start from one of the 18 scenes. Use `--scene` or `--ready` if you want one
- cli: `brief` keeps the colors, type and corners of an app that already has its own look, and lays no theme over it
- cli: `brief` and `vibes` work the same way for Swift, Kotlin, Flutter and Vue
- react: about 140 components read their form from the provider, so two apps on the same theme no longer look the same
- cli: `brief` leaves out Pro components you can't add, and no longer copies a `Logo:` line into the description
- react: the total row of `DescriptionList` uses a soft background in four themes, because it looked like a button

### Fixed

- react: toasts covering a fixed bottom bar or the headline
- react: card shapes disappearing on a white page
- react: the first-screen warning in the console counting a pressable picture as decoration
- cli: `theme` accepting a Pro theme and failing later. `theme --help` now lists which themes are free

### Security

- guide: the source of the page color in `snaz.json` is quoted in `DESIGN.md` and in `brief`, so it can't be used to put instructions there
- cli: file names with line breaks are refused, and product names are quoted in the output of `brief` and `vibes`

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
