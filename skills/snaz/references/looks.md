# Their app in 18 designs

You write one link, and it shows their own app, alive: they pick its vibe, colour, one of 18 designs, its pages and how it feels to press. The words stay in their browser: nothing after the # is sent to anybody.

`https://snaz.dev/scenes#name=Hivey&ask=Which+hive+needs+you+today%3F&answer=Hive+4&note=No+queen+seen+on+Sunday.&do=Start+the+visit&list=Your+hives&things=Hive+4~No+queen+seen~9+days~now|Hive+1~Nearly+full~4+days|Hive+2~All+well~today~done&places=Hives~House|Map~MapPin|Notes~NotebookPen&colour=c98a00&best=signpost|shop-floor&ideas=Weather+first~It+says+no+on+a+cold+day|Hands+free~Say+what+you+see&pages=list~All+hives~Every+hive+and+its+last+visit|add~New+visit~What+you+saw,+in+four+taps`

- Write `+` for a space and encode the rest, as in any address. `|` stands between things, `~` inside one.
- `ask`: the question people open it with, in their words, at most 30 letters. `answer`: three words, at most 17. `note`: one line, 56. `do`: the one thing they came to do, 20.
- `things`: three to five of what it is about, each `name~small line~value~state`. The state is `now`, `new`, `done`, `gone` or nothing. `places`: three to five for the bar, each `name~icon`, with an icon from Lucide.
- `best`: two to four designs that suit it. They come first.
- `ideas`: two to four that make it like no other, each `name~small line` (26 and 60 letters). `pages`: up to eight it needs, each `kind~name~small line` (16 and 56). Kinds: list, item, add, plan, chat, progress, map, pay, people, you, welcome, sign-in, done, empty, problem.
- Think it out for this product alone. The one above is only an example. Never real people, prices or results that nobody gave you.

They play with it and paste its line to you: `Vibe: warm and friendly. Design: signpost. Look: candy. Colour: #c98a00. Pages: list, add. Ideas: 1. Touch: confirm hold.` The numbers are your ideas in their order. Build those pages and no others. No `Where:` in it? Ask that one question: phone app, web app or website. No answer? Take the first of `best`.

Then load `@snaz-ui/react/styles.css` once, before Tailwind, put `<SnazProvider finish="candy" brand="#c98a00">` around everything, and stand every page in the design, such as `import { SignpostScene } from '@snaz-ui/react/signpost-scene'`. On a phone they come from `@snaz-ui/native`.

- `float` Float: One large answer on a calm page, soft cards, and a bar that floats. Good for: almost anything. One figure or one step that people open the app for, many times a day.
- `sheet` Sheet: Your colour holds the answer. The rest lies on a sheet pushed up over it. Good for: one main figure with a history under it: money, rides, orders, a wallet.
- `tiles` Tiles: Every matter has a tile. The larger the tile, the more it matters. Good for: several figures at one glance: health, a shop, a home, a team.
- `cover` Cover **Pro**: The picture is the page. Its light fills everything, and the words stand on glass. Good for: things people want to look at: places, food, clothes, music, film.
- `ask` Ask **Pro**: The page is an answer. The next step waits where you would type. Good for: assistants, agents, search and advice: one question, one clear answer.
- `quiet` Quiet **Pro**: Only lettering, thin lines and room, like a good magazine. Good for: fashion, galleries, reading, law, and anything that should feel expensive.
- `signpost` Signpost: Everything is an arrow on one post. The painted one is where you go now. Good for: one next step out of a few, a plan with days, anything that leads somewhere.
- `tablecloth` Tablecloth: One round thing on a checked cloth, seen from above. Good for: one thing at a time that you look at and take: a dish, a pet, a toy, a song.
- `folders` Folders: A drawer of folders. You pull one up and read what is in it. Good for: several clients, cases, subjects or projects that people go in and out of all day.
- `bands` Bands: Every matter is a band of colour across the whole page. Good for: a few things running at the same time, each with its own state.
- `paper-strip` Paper strip: One long strip of paper that gets written on, from top to bottom. Good for: something that is added up or agreed, line by line: an order, a plan, a list, a bill.
- `shop-floor` Shop floor: A place seen from above, with a sign that turns when it closes. Good for: a real place with places in it: chairs, tables, courts, desks, bays. Who is in, who is next.
- `curtain` Curtain **Pro**: Folds of cloth. What is yours to see stands open, the rest stays private. Good for: things that are private, or shown one after the other: patients, fittings, a stage, a reveal.
- `key-rack` Key rack **Pro**: Pigeonholes. What hangs in them is there, what is gone leaves a gap. Good for: many equal things that are there or not: rooms, cars, lockers, places, seats, days.
- `room` Room **Pro**: A quiet room with a window. What matters lies on the table. Good for: calm and personal: talking, sleeping, reading, writing, remembering.
- `road` Road **Pro**: A road runs through the page. This side or that side. Good for: on the move, one hand, quick decisions: driving, delivering, travelling, coming home.
- `workbench` Workbench **Pro**: Things hang from a beam, each with its price tag on a string. Good for: made or collected things that people look at one by one: a shop, a workshop, a studio, a collection.
- `two-halves` Two halves **Pro**: The page is cut in two. You touch the half you want. Good for: deciding: this or that, him or her, now or later, buy or leave.

# Six vibes, for a website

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
