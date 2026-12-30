# Six vibes to let people choose from

Show the names and what you see, and ask for their colour. Two or three that suit the product come first. "You choose" is an answer too. Install `@snaz-ui/react`, load `@snaz-ui/react/styles.css` once, before Tailwind, and put one of these around everything, with their colour as `brand`:

## Calm and light

A nearly white page, white cards and thin lines. Colour only in small things, so it is easy on the eyes.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="plane" mode="light" ground="#f6f7f8" brand="#0b5440">
```

## Warm and friendly

A cream page, round corners and soft edges. Colour in the drawing and on the main button.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="plane" mode="light" ground="#faf5ec" roundness={1.4} brand="#0b5440">
```

## Loud and bold

Thick outlines, flat colour and very large words. Your colour fills the top. The lists under it stay calm.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="block" mode="light" ground="#fff3ea" brand="#0b5440">
```

Here `ground` is white with a breath of orange. Take a breath of their colour instead.

## Dark and glowing

A nearly black page, with sheets one step lighter. Your colour shines in small, bright things.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="plane" mode="dark" ground="#111315" brand="#0b5440">
```

## Playful and bouncy

Fat round shapes that squash under your finger. Bright colour on everything you can press.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="candy" mode="light" ground="#fff0e5" brand="#0b5440">
```

Here `ground` is white with a breath of orange. Take a breath of their colour instead.

## Elegant, like print

Fine lines, no boxes, and letters like in a good magazine. One colour, used seldom.

```tsx
import { SnazProvider } from '@snaz-ui/react/lib';

<SnazProvider finish="press" mode="light" ground="#f8f5ef" brand="#0b5440">
```

# The twelve looks

Choose by who will use it and how it should feel. `brand` takes any colour; it is kept readable.

## Plane (`finish="plane"`)

Precise and calm. Pieces cut from one block, with an exact gap between them.
Good for: SaaS, dashboards, banking, developer tools, productivity, any product that needs to be trusted.
Feels: precise, calm, trusted, modern. Made for light first. Fonts: @fontsource-variable/mona-sans/wght.css, @fontsource/commit-mono/400.css, @fontsource/commit-mono/600.css.

## Press (`finish="press"`)

Ink on paper. Hairlines instead of boxes, and type does all the work.
Good for: news, magazines, blogs, books, documentation, research, law.
Feels: literate, quiet, serious, timeless. Made for light first. Fonts: @fontsource-variable/schibsted-grotesk, @fontsource-variable/newsreader/opsz.css, @fontsource-variable/sometype-mono.

## Signal (`finish="signal"`)

Dense, instant, monospaced. For people who live in the keyboard.
Good for: developer tools, trading, monitoring, security, infrastructure, databases.
Feels: fast, dense, technical, exact. Made for dark first. Fonts: @fontsource-variable/jetbrains-mono.

## Block (`finish="block"`)

Thick outlines, flat colour, heavy type. Loud, honest and impossible to ignore.
Good for: events, creators, indie products, youth brands, campaigns, shops.
Feels: loud, bold, cheeky, direct. Made for light first. Fonts: @fontsource-variable/archivo/wdth.css, @fontsource-variable/spline-sans-mono.

## Candy (`finish="candy"`)

Bright flat shapes full of bounce. Everything squashes under your finger.
Good for: learning, games, kids, fitness streaks, rewards, quizzes.
Feels: joyful, bouncy, encouraging, bright. Made for light first. Fonts: @fontsource-variable/nunito, @fontsource-variable/baloo-2, @fontsource-variable/geist-mono.

## Grid (`finish="grid"`)

Swiss order. Heavy rules, flat colour, everything flush left and on the line.
Good for: architecture, museums, transport, public service, portfolios, agencies.
Feels: ordered, graphic, public, clear. Made for light first. Fonts: @fontsource-variable/host-grotesk, @fontsource-variable/red-hat-mono.

## Frost (`finish="frost"`) **Pro**

Layers of clear glass over light. Bright rims, deep blur, big round corners.
Good for: weather, travel, smart home, photo and video, wellness, mobile apps.
Feels: airy, luminous, light, fluid. Made for light first. Fonts: @fontsource-variable/hanken-grotesk, @fontsource-variable/geist-mono.

## Lacquer (`finish="lacquer"`) **Pro**

Deep colour with one soft light on it. Pills, and long quiet shadows.
Good for: music, nightlife, cars, consumer hardware, crypto, product launches.
Feels: glossy, rich, confident, after dark. Made for dark first. Fonts: @fontsource-variable/onest, @fontsource-variable/geist-mono.

## Clay (`finish="clay"`) **Pro**

Soft, thick and squeezable. Every control looks like it would take a fingerprint.
Good for: kids, habits, pets, friendly consumer apps, community, onboarding.
Feels: friendly, soft, warm, playful. Made for light first. Fonts: @fontsource-variable/google-sans-flex/rond.css, @fontsource-variable/geist-mono.

## Velvet (`finish="velvet"`) **Pro**

Low light and long pauses. High-contrast serif, wide small labels, no rush.
Good for: fashion, hotels, jewellery, fine dining, real estate, private banking, beauty.
Feels: luxurious, slow, private, elegant. Made for dark first. Fonts: @fontsource-variable/hanken-grotesk, @fontsource-variable/bodoni-moda/opsz.css, @fontsource-variable/geist-mono.

## Console (`finish="console"`) **Pro**

Matte hardware. Flat keys set edge to edge, sunk screens, engraved labels.
Good for: audio, cameras, iot, maker tools, timers, creative tools.
Feels: tactile, mechanical, nerdy, exact. Made for light first. Fonts: @fontsource-variable/instrument-sans/wdth.css, @fontsource-variable/martian-mono/wdth.css.

## Meadow (`finish="meadow"`) **Pro**

Leaf-shaped corners and slow, breathing motion. For products that care for people.
Good for: health, meditation, food, gardening, nonprofit, sustainability, therapy.
Feels: gentle, natural, hopeful, unhurried. Made for light first. Fonts: @fontsource-variable/rethink-sans, @fontsource-variable/fraunces/full.css, @fontsource/commit-mono/400.css.

## Make it one of a kind

The same look can be mixed further on `SnazProvider`: `opening` (how things open), `tags` (the shape of small labels), `roundness` (0 is square, 1 as designed, 2 very round), `density` (0.85 to 1.2), `fonts` and `behave`. Change two or three of these for every product. Give the product's name to parts that take `name`: the name decides how they are drawn.
