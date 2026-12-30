# Motion

## Auto animate (`auto-animate`)

Put it around a list. When items are added, removed, sorted or filtered, they move to their new places. Nothing disappears. It moves to where it went.. On a phone: The same.

Do: To-do lists, baskets, boards, filtered grids, live rankings. A stable `key` on every child. That is all it needs.
Avoid: Lists of more than a few hundred visible items. Dragging. Switch it off while something is held.

**AutoAnimate** Add, remove, sort or filter the children. They travel to their new places by themselves, and can change their mind halfway.
- `as?`: `'div' \| 'ul' \| 'ol' \| 'tbody' \| 'section' \| 'dl'`, default `'div'`. The element around the items. Give every child a stable `key`.
- `ref?`: `React.Ref<HTMLElement>`
- `disabled?`: `boolean`. Switch off while someone drags, or for the first load.

```tsx
const RUN: [string, string, number][] = [['Wanjiru Kamau', 'Nairobi', 214], ['Jonas Eide', 'Bergen', 208], ['Alma Restrepo', 'Medellín', 197], ['Tariq Haddad', 'Amman', 181], ['Mei-Ling Chao', 'Taipei', 176]];
export function Leaderboard() {
  const [rows, set] = React.useState(RUN), run = () => set(r => { const i = 1 + Math.floor(Math.random() * (r.length - 1)); return r.map((x, j) => j === i ? [x[0], x[1], x[2] + 12 + Math.floor(Math.random() * 26)] as typeof x : x).sort((a, b) => b[2] - a[2]); });
  return (
    <div style={{ display: 'grid', gap: 14, maxWidth: 460 }}>
      <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}><div><Text weight="strong">December, kilometres</Text><Text size="sm" ink={2}>5 days left</Text></div><Button variant="plate" iconStart={<ArrowDownWideNarrow />} onClick={run}>Someone runs</Button></div>
      <AutoAnimate as="ol" role="list" className="sz-cut" data-axis="y" data-size="card">{rows.map(([n, c, km], i) => <li key={n} className="sz-card" style={{ borderRadius: undefined, display: 'flex', alignItems: 'center', gap: 12, padding: '11px 18px 11px 14px' }}><Text as="span" num ink={i ? 3 : 1} weight="strong" style={{ width: 20, textAlign: 'center' }}>{i + 1}</Text><Avatar name={n} size="sm" /><div style={{ flex: 1, minWidth: 0 }}><Text weight="medium" clamp={1}>{n}</Text><Text size="sm" ink={2}>{c}</Text></div><NumberRoll value={km} style={{ fontSize: 'var(--sz-t-lg)', fontWeight: 600 }} /></li>)}</AutoAnimate>
    </div>
  );
}
```

## Confetti (`confetti`)

A short burst when something went well. The finish decides what is thrown: offcuts, paper strips, leaves, washers. Each finish throws its own offcuts.. On a phone: The same, with a tap you can feel. Skipped when motion is turned off.

Do: Once, for something that took effort: a goal, a first sale, the last lesson. From the button or thing that caused it.
Avoid: Everyday saves. Bad news with good styling, like a price going up.

**Confetti** The same thing without a function: throws from the middle of its place on the page when `when` turns true.
- `when`: `boolean \| number`
- `count?`: `number`. How many pieces. 60 is a nod, 160 is a party.
- `angle?`: `number`. Degrees. 90 is straight up.
- `spread?`: `number`
- `power?`: `number`. How hard it is thrown. 1 is about half a screen high.
- `colors?`: `string[]`. Your own colours, as CSS colours.

```tsx
export function LastLesson() {
  const party = useConfetti(), [n, set] = React.useState(29), done = n >= 30;
  return <div className="sz-card" style={{ maxWidth: 380, padding: 26, display: 'grid', gap: 18, marginBlockStart: 60 }}><div style={{ height: 52, color: done ? 'var(--sz-accent-text)' : 'var(--sz-ink-3)' }}><DrawIcon key={String(done)} when="mount" size={48}><Trophy /></DrawIcon></div><div><Heading level={3} size="xl">{done ? 'All 30 lessons, done' : '29 of 30 lessons'}</Heading><Text ink={2} style={{ marginBlockStart: 6 }}>{done ? 'Ewa, you can now order dinner in Lisbon and complain about it too.' : 'One left: ordering dinner, and sending it back.'}</Text></div><Button size="lg" onClick={e => { if (done) { set(29); return; } set(30); party(e.currentTarget, { count: 120 }); }}>{done ? 'Do it again' : 'Finish the last one'}</Button></div>;
}
```

## Count badge (`count-badge`)

A small number on the corner of an icon or a face. It says so when there is one more, and leaves when it reaches zero. The number bites a piece out of what it sits on.. On a phone: A little larger. Works on tab bars and app icons.

Do: Unread messages, items in a bag, things waiting. Give it a `label` so screen readers say what is counted. `dot` when only "new" matters.
Avoid: Counting things nobody can act on. More than one or two on a screen.

**CountBadge** A number that sits on the corner of something, in a notch cut to fit. Every look says in its own way that there is one more.
- `count`: `number`. The number. At 0 the badge goes away.
- `max?`: `number`, default `99`. Above this it says "99+".
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'bad'`
- `dot?`: `boolean`. Only a dot, for "something is new" when the number does not matter.
- `label?`: `string`. What is counted, read aloud after the number: "unread messages".
- `children?`: `React.ReactNode`. Leave out to use the badge on its own in a row or a tab.
- `corner?`: `'top' \| 'bottom'`, default `'top'`
- `on?`: `'square' \| 'circle'`, default `'square'`

```tsx
export function Bag() {
  const [n, set] = React.useState(2);
  return <div style={{ display: 'grid', gap: 22, justifyItems: 'start' }}>
    <div style={{ display: 'flex', gap: 22, alignItems: 'center', flexWrap: 'wrap' }}><CountBadge count={n} label="items in your bag"><IconButton label="Bag" variant="plate" size="lg"><ShoppingBag /></IconButton></CountBadge><CountBadge count={n * 13} tone="accent" label="unread messages"><IconButton label="Messages" variant="plate" size="lg"><MessageCircle /></IconButton></CountBadge><CountBadge count={n} dot label="New activity"><IconButton label="Activity" variant="plate" size="lg"><Bell /></IconButton></CountBadge><CountBadge count={n} on="circle" corner="bottom" tone="good" label="messages from Ngozi"><Avatar name="Ngozi Eze" size="lg" /></CountBadge></div>
    <ButtonGroup aria-label="Bag"><IconButton label="Take one out" variant="plate" onClick={() => set(Math.max(0, n - 1))}><Minus /></IconButton><IconButton label="Add one" variant="plate" onClick={() => set(n + 1)}><Plus /></IconButton></ButtonGroup>
  </div>;
}
```

## Draw icon (`draw-icon`)

Any icon draws itself, stroke by stroke. Icons are drawn in front of you, stroke by stroke.. On a phone: The same. `hover` has no meaning on a phone, so use `view` or your own switch.

Do: A check after something worked. A large icon in an empty screen. Any icon from lucide. No special versions needed.
Avoid: Rows of small icons in a menu.

**DrawIcon** Draws an icon stroke by stroke, in the order a hand would. Long strokes take longer.
- `children`: `React.ReactElement`. Any lucide icon: `<Check />`. Other line icons work too.
- `when?`: `'view' \| 'mount' \| 'hover' \| boolean`, default `'view'`. `view` when it scrolls in, `mount` at once, `hover` each time someone points at it or at the nearest button. A boolean draws and undraws.
- `duration?`: `number`, default `650`. Milliseconds for the whole drawing.
- `delay?`: `number`, default `0`
- `label?`: `string`. For screen readers. Leave out when text nearby says it.
- `size?`: `number \| string`

```tsx
export function Wall() {
  const [k, set] = React.useState(0), all = [Bike, CloudSunRain, Coffee, Scissors, Fingerprint, TramFront, Sprout, Plane];
  return <div style={{ display: 'grid', gridTemplateColumns: 'minmax(0, 1fr)', gap: 22, justifyItems: 'start' }}><div key={k} style={{ display: 'grid', gridTemplateColumns: 'repeat(4, minmax(0, 1fr))', gap: 'clamp(18px, 4vw, 36px)', width: '100%', maxWidth: 460 }}>{all.map((I, i) => <DrawIcon key={i} size="clamp(48px, 13vw, 76px)" duration={1100} delay={i * 110}><I /></DrawIcon>)}</div><Button size="sm" variant="plate" iconStart={<RotateCcw />} onClick={() => set(k + 1)}>Draw again</Button></div>;
}
```

## Expand card (`expand-card`)

A picture that grows into a full view, and shrinks back to where it came from. The picture opens from its place, and goes home to it.. On a phone: Fills the screen. Pull the picture down to put it back.

Do: Galleries, menus, listings: a quick look without losing the place. A picture with the same shape in both places.
Avoid: Long pages people will want to link to. Open a page.

**ExpandCard** A picture that opens into a full view and goes back where it came from. Press again halfway and it turns round.
- `media`: `React.ReactNode`. The picture. It is the same one in both places, so it has to be one element that fills its box: an img, a video, or your own drawing.
- `title`: `string`
- `subtitle?`: `React.ReactNode`
- `children`: `React.ReactNode`. The full view, below or beside the picture.
- `ratio?`: `string`, default `'1'`. Shape of the small picture, like '1' or '3 / 4'.
- `fullRatio?`: `string`, default `'4 / 3'`. Shape of the large picture. The picture's own shape gives the cleanest journey.
- `bare?`: `boolean`. Hide the words under the small picture.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`

```tsx
const ROOMS: [string, string, string, string, string][] = [
  ['room', 'Teresa’s front room', 'Sleeps 2, 14 minutes to the sea', '€86 a night', 'Morning light until eleven, a bath you can lie down in, and a landlady who leaves figs on the step in August. The sofa turns into a second bed.'],
  ['dunes', 'The hut behind the dunes', 'Sleeps 4, no road', '€112 a night', 'You leave the car at the lighthouse and walk the last kilometre. There is a stove, a well, and nothing to charge a phone with.'],
  ['lake', 'Boathouse at Lustrafjord', 'Sleeps 3, with a rowing boat', '€140 a night', 'Built in 1931 to keep nets dry. Marit rebuilt the floor in larch and put the bed where the boats used to be, facing the water.'],
];
export function Stays() {
  return <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(min(100%, 210px), 1fr))', gap: 18, maxWidth: 820 }}>{ROOMS.map(([f, t, s, p, d]) => <ExpandCard key={f} title={t} subtitle={s} media={<img src={`./photos/${f}.jpg`} alt="" draggable={false} />}><Text style={{ marginBlockStart: 8 }}>{d}</Text><div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', gap: 12, marginBlockStart: 'auto', paddingBlockStart: 22 }}><Text weight="strong" num>{p}</Text><Button>See dates</Button></div></ExpandCard>)}</div>;
}
```

## Grain (`grain`)

A fine texture that makes flat colour feel like film, paper, metal or cloth. The texture of the material you chose.. On a phone: The same. It is one small tile, so it costs a phone nothing.

Do: Over a large flat colour or a soft gradient. An `amount` you notice only when it is gone.
Avoid: Under small text. On every surface.

**Grain** A quiet texture over whatever is behind it, in the ink colour of the theme. Drawn once as a small tile, then repeated.
- `kind?`: `'auto' \| 'film' \| 'paper' \| 'brushed' \| 'linen'`, default `'auto'`. `auto` takes the texture of the finish: paper in Press, brushed metal in Lacquer, cloth in Velvet. `film` is even and fine. `paper` has fibres. `brushed` runs in one direction, like metal. `linen` is woven.
- `amount?`: `number`, default `0.35`. 0 to 1. A little is felt, a lot is seen.

```tsx
export function Poster() {
  return <Grain kind="paper" amount={0.7} className="sz-fill" style={{ borderRadius: 'var(--sz-r-card)', maxWidth: 420 }}><div style={{ padding: 'clamp(24px, 7vw, 36px)', minHeight: 440, display: 'flex', flexDirection: 'column', justifyContent: 'space-between' }}><Text weight="medium">Teatro Colibrí</Text><div><Heading level={2} size="4xl" style={{ lineHeight: 0.95 }}>The long table</Heading><Text style={{ marginBlockStart: 14 }}>Nine people, one dinner, no script. 14 to 30 January, 20:30.</Text></div></div></Grain>;
}
```

## Lattice (`lattice`)

A pattern of interlocking pieces, taken from the joints in woodwork. The library’s own signature. Pieces that lock together like joints in wood.. On a phone: No hover needed: a tap sends a wave through the pieces.

Do: `solid` as the picture on a page that has no photo. `quiet` with `fade` behind words. `assemble` once, on the first screen.
Avoid: Behind long text. More than one on a page.

**Lattice** Interlocking pieces cut from one sheet, like the joints in a wooden frame. The gap and the corners belong to the finish.
- `pattern?`: `'dovetail' \| 'butterfly' \| 'scarf' \| 'asanoha' \| 'pinwheel' \| 'offcut'`, default `'butterfly'`. Which joint. Dovetails, butterfly keys, a scarf joint with its peg, hemp leaf, pinwheel, or offcuts of the Snaz mark.
- `look?`: `'quiet' \| 'solid' \| 'line'`, default `'quiet'`. `quiet` sits behind text. `solid` is a picture in its own right. `line` draws only the cuts.
- `size?`: `number`, default `64`. Size of one piece in pixels. It grows by itself on very large areas to stay cheap.
- `fade?`: `'none' \| 'start' \| 'end' \| 'top' \| 'bottom' \| 'center'`, default `'none'`. Lets it dissolve toward one side, where the words are.
- `interactive?`: `boolean`, default `true`. Pieces make room for the pointer, and a press sends a wave through them.
- `assemble?`: `boolean`, default `false`. Pieces slide into their joints the first time it is seen.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `seed?`: `number`

```tsx
export function Signature() {
  const [k, set] = React.useState(0);
  return <Lattice key={k} pattern="butterfly" look="solid" assemble size={72} style={{ borderRadius: 'var(--sz-r-card)', height: 'clamp(340px, 46vw, 460px)' }}><div style={{ height: 'clamp(340px, 46vw, 460px)', display: 'flex', alignItems: 'flex-end', padding: 14 }}><div className="sz-float" style={{ padding: '18px 20px 20px', maxWidth: 340, borderRadius: 'var(--sz-r-card-in)' }}><Heading level={2} size="xl">Held together without a single screw</Heading><Text ink={2} size="sm" style={{ marginBlock: '8px 14px' }}>Butterfly keys, the way Hiroko Tanabe cuts them in Takayama.</Text><Button size="sm" variant="plate" iconStart={<RotateCcw />} onClick={() => set(k + 1)}>Put it together again</Button></div></div></Lattice>;
}
```

## Magnet (`magnet`)

A button that leans toward the cursor when it comes near. The button stretches toward you, then snaps back.. On a phone: Does nothing. There is no cursor to follow, and the button works as usual.

Do: The one button a page is about. Round play and contact buttons with space around them.
Avoid: Buttons close together. They would pull at the same time. Forms and tools.

**Magnet** Stretches whatever is inside toward a nearby cursor, like something soft, and lets go with a spring. The label moves a little more than the button.
- `reach?`: `number`, default `56`. How far away it starts to feel the cursor, in pixels from its edge.
- `pull?`: `number`, default `0.28`. How much of the distance it covers, 0 to 1.
- `disabled?`: `boolean`

```tsx
export function Invite() {
  return <div style={{ display: 'grid', gap: 26, justifyItems: 'start', paddingBlock: 16 }}><Heading size="3xl" style={{ maxWidth: '11em' }}>We have room for one more project this spring</Heading><div style={{ display: 'flex', gap: 28, alignItems: 'center' }}><Magnet><Button size="xl" iconEnd={<ArrowUpRight />}>Tell us about it</Button></Magnet><Magnet reach={30}><IconButton label="Call the studio" size="xl" variant="plate" shape="circle"><Phone /></IconButton></Magnet></div></div>;
}
```

## Marquee (`marquee`)

A strip that keeps moving. It stops when someone points at it, and they can drag it. A moving strip you can catch, drag and throw.. On a phone: Drag or flick it with a thumb. Scrolling the page past it still works.

Do: Things worth a glance: photos, places, short facts. Keep it slow enough to read, 30 to 60 pixels a second.
Avoid: Anything people must read or choose from. Use a list. Two strips on one page.

**Marquee** A strip that never ends. Stops for a cursor or keyboard focus, and can be dragged, flicked, or moved with the arrow keys.
- `speed?`: `number`, default `40`. Pixels a second. 30 to 60 can be read.
- `reverse?`: `boolean`. Run the other way.
- `gap?`: `number \| string`, default `32`. Space between items. Any CSS length.
- `fade?`: `boolean`, default `true`. Let the ends dissolve instead of being cut off.
- `label`: `string`. What is moving, for screen readers: "Customers".

```tsx
const PHOTOS: [string, string, string][] = [['lake', 'Lake Tasman', '6 nights'], ['room', 'Casa Benedita', '3 nights'], ['dunes', 'Swakopmund', '4 nights'], ['citrus', 'Mercado de Triana', 'Saturdays'], ['lights', 'Osaka', '2 nights'], ['coffee', 'Café Aurélio', '7:00'], ['cactus', 'Botánico', 'Sundays']];
export function Places() {
  return <Marquee label="Places from the winter list" gap={14} speed={36}>{PHOTOS.map(([f, n, d], i) => <figure key={f} style={{ margin: 0, width: i % 3 === 1 ? 190 : 270 }}><img src={`./photos/${f}.jpg`} alt="" draggable={false} style={{ display: 'block', width: '100%', height: 220, objectFit: 'cover', borderRadius: 'var(--sz-r-card)' }} /><figcaption style={{ display: 'flex', justifyContent: 'space-between', gap: 10, padding: '10px 4px 0' }}><Text as="span" size="sm" weight="medium">{n}</Text><Text as="span" size="sm" ink={2}>{d}</Text></figcaption></figure>)}</Marquee>;
}
```

## Mesh (`mesh`)

A soft background of light, mixed from your own brand colour. The light falls where the sun is at this hour.. On a phone: The same, and it rests when motion is turned off.

Do: Behind one large heading. `hour="now"` on a page people open morning and night. `rich` where a picture would go.
Avoid: As the background of a whole app. Together with other effects.

**Mesh** Light falling across a wall: a few large, soft colours made from the theme.
- `mood?`: `'accent' \| 'warm' \| 'cool' \| 'neutral'`, default `'accent'`. `accent` stays close to your brand colour. `warm` and `cool` lean one way. `neutral` is almost grey.
- `depth?`: `'soft' \| 'rich'`, default `'soft'`. `soft` is for behind text. `rich` is for a picture.
- `hour?`: `'now' \| number`. Where the light comes from. `now` follows the clock of the visitor: low and warm early and late, high and clear at noon, blue at night. Or give an hour, 0 to 24.
- `drift?`: `boolean`, default `true`. Drifts very slowly, about a minute for one round.
- `grain?`: `boolean`, default `true`

```tsx
export function Opening() { return <Mesh style={{ borderRadius: 'var(--sz-r-card)' }}><div style={{ padding: 'clamp(28px, 8vw, 72px)', minHeight: 380, display: 'grid', alignContent: 'end', justifyItems: 'start', gap: 16 }}><Heading level={2} size="4xl" style={{ maxWidth: '10em' }}>Sleep as if nobody needs you</Heading><Text ink={2} size="lg" style={{ maxWidth: '27em' }}>A blanket of two kilos, woven in Guimarães, washed soft before it reaches you.</Text><Button size="lg">Choose a weight</Button></div></Mesh>; }
```

## Morph button (`morph-button`)

One button that shows it is working, then says whether it worked, without anything else on the page moving. The button becomes its own answer.. On a phone: Full width with `block`. A tap you can feel for success and for failure.

Do: Sending, paying, publishing: one press, one answer. Return a promise from `onPress` and it does the rest. `progress` when you know how far along it is.
Avoid: Saving a form that then closes. Use Button with `loading`. Several in a row.

**MorphButton** One button, one shape, four states. It closes to something small while it works and opens again with the answer, so eyes never have to look elsewhere.
- `className?`: `string`
- `children`: `React.ReactNode`. What it does, before it is pressed: "Send invoice".
- `onPress?`: `() => unknown`. Return a promise and the button follows it: busy, then done or failed.
- `state?`: `'idle' \| 'done' \| 'failed' \| 'busy'`. Take over and set the state yourself.
- `doneLabel?`: `string`, default `'Done'`. Short words for afterwards.
- `failedLabel?`: `string`, default `'Try again'`
- `busyLabel?`: `string`, default `'Working'`
- `progress?`: `number`. 0 to 1. Draws real progress round the edge instead of a spinner.
- `resetAfter?`: `number`, default `2200`. Milliseconds before it is ready again after success. 0 keeps it done.
- `onStateChange?`: `(s: MorphState) => void`
- `size?`: `'md' \| 'lg' \| 'xl'`, default `'md'`
- `iconStart?`: `React.ReactNode`
- `block?`: `boolean`

```tsx
const later = (ms: number, fail = false) => () => new Promise<void>((y, n) => setTimeout(fail ? n : y, ms));
export function SendInvoice() {
  const [offline, set] = React.useState(false);
  return <div style={{ display: 'grid', gap: 18, maxWidth: 380 }}><div className="sz-card" style={{ padding: 22, display: 'grid', gap: 18 }}><div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'baseline', gap: 12 }}><div><Text weight="medium">Invoice 2026-118</Text><Text size="sm" ink={2}>Brennan Joinery, due 15 January</Text></div><span className="sz-display-type sz-num" style={{ fontSize: 'var(--sz-t-xl)' }}>£1,840</span></div><MorphButton block size="lg" iconStart={<Send />} doneLabel="Sent to Aoife" failedLabel="Not sent, try again" onPress={later(1500, offline)}>Send invoice</MorphButton></div><Checkbox checked={offline} onCheckedChange={v => set(!!v)} label="Pretend the connection is down" /></div>;
}
```

## Number roll (`number-roll`)

A number that shows its own change, digit by digit, so people see how much and which way. No look changes a digit like another: rolled, counted, struck, dropped, blurred or grown.. On a phone: The same. It keeps up while a finger drags a slider and never falls behind.

Do: Prices, balances, scores and totals that change while someone watches. Pass `format` for money, percent or compact numbers. It follows the language of the reader. `cents="small"` for big prices.
Avoid: Numbers that change many times a second. Use Ticker, or show it still. Counting up for show on numbers nobody asked about.

**NumberRoll** Numbers that change in the way of the look: they roll, count, get struck, drop, blur or grow. Only the digits that changed move.
- `value`: `number`
- `locale?`: `string`. Any language tag: 'en-US', 'de-DE', 'hi-IN', 'ar-EG'. Left out, it follows the reader.
- `format?`: `Intl.NumberFormatOptions`. The same options as `Intl.NumberFormat`: currency, percent, compact, units, decimals.
- `prefix?`: `string`. Text before and after the number, for things a format cannot say.
- `suffix?`: `string`
- `from?`: `number`. Start here and roll to `value` the first time it is seen.
- `trend?`: `'auto' \| 'up' \| 'down'`, default `'auto'`. Which way the digits turn. `auto` rolls up when the number grows.
- `cents?`: `'normal' \| 'small'`, default `'normal'`. Makes cents small and quiet, the way prices are printed.
- `spring?`: `Spring`. Replaces the spring that comes from the finish.
- `still?`: `boolean`, default `false`. Jump without rolling.

```tsx
export function Balance() {
  const [v, set] = React.useState(1284.5), add = (n: number) => set(x => Math.max(0, +(x + n).toFixed(2)));
  return (
    <Card pad="lg" style={{ maxWidth: 460 }}>
      <div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><Avatar name="Leilani Kahale" size="sm" /><Text size="sm" ink={2}>Holiday fund with Leilani</Text></div>
      <NumberRoll value={v} locale="en-US" format={{ style: 'currency', currency: 'USD' }} cents="small" className="sz-display-type" style={{ fontSize: 'clamp(3rem, 15cqi, var(--sz-t-6xl))', lineHeight: 1.1 }} />
      <div style={{ display: 'flex', gap: 8, flexWrap: 'wrap' }}><Button onClick={() => add(25)}>Add $25</Button><Button variant="plate" onClick={() => add(740.25)}>Add $740.25</Button><Button variant="ghost" onClick={() => add(-310.5)}>Take out $310.50</Button></div>
    </Card>
  );
}
```

## Reveal (`reveal`)

Things arrive as you scroll to them, and go back if you scroll back. Things step back when you scroll back.. On a phone: The same, driven by the thumb. The browser does the work, so it stays smooth on old phones.

Do: Pictures and big moments in a long page. `cut` for photographs, `rise` for text, `settle` for products. `index` to stagger a row.
Avoid: Every block on the page. If everything moves, nothing matters. Content at the top, which people should see at once.

**Reveal** Brings something in as it is scrolled to. The browser runs it with scroll timelines, so it costs nothing. Older browsers play it once.
- `kind?`: `'rise' \| 'cut' \| 'settle' \| 'slide'`, default `'rise'`. `rise` moves up and fades. `cut` opens from one edge like a blade going through. `settle` comes forward. `slide` comes from the side.
- `scrub?`: `boolean`, default `true`. Tied to the scroll position, so people can move it back and forth. When off, it plays once.
- `index?`: `number`, default `0`. Place in a row of things. Each number starts a little later.

## Scroll progress (`scroll-progress`)

Shows how far someone has read. Cut it into the parts of the page and it becomes a way to move around. The reading bar is cut into the parts of the page.. On a phone: Only the part you are in shows its name. Every piece can still be tapped.

Do: Long reads: articles, recipes, reports, terms. `parts` when the page has 3 to 7 clear sections. `ring` in a corner to get back to the top.
Avoid: Pages that fit in two screens.

**ScrollProgress** Shows how far someone has read, and with `parts`, where they are.
- `target?`: `React.RefObject<HTMLElement \| null>`. The box that scrolls. Leave out for the page.
- `kind?`: `'bar' \| 'ring'`, default `'bar'`. `bar` is a thin line. `ring` is a round button that also takes you back to the top.
- `parts?`: `ScrollPart[]`. Cuts the bar into the parts of the page, each as wide as it is long. Press one to go there.

```tsx
function Read({ children, box }: { children?: React.ReactNode; box: React.RefObject<HTMLDivElement | null> }) {
  const id = React.useId();
  return <div style={{ position: 'relative', maxWidth: 560 }}><div ref={box} tabIndex={0} role="region" aria-label="Recipe" className="sz-card" style={{ height: 460, overflowY: 'auto', overscrollBehavior: 'contain' }}><div><div style={{ position: 'sticky', top: 0, zIndex: 2, background: 'var(--sz-card-bg)', padding: '10px 24px 4px' }}><ScrollProgress target={box} parts={TEXT.map(([l]) => ({ id: id + l, label: l }))} /></div>
    <div style={{ padding: '10px 24px 40px' }}><Heading level={2} size="2xl" style={{ marginBlock: '14px 8px' }}>White beans, properly</Heading><Text ink={2}>From Nadia Benali, who has made them every Sunday since 1998.</Text>{TEXT.map(([l, h, ps]) => <section key={l} id={id + l} style={{ paddingBlockStart: 34, scrollMarginTop: 56 }}><Heading level={3} size="lg">{h}</Heading>{ps.map(p => <Text key={p} size="lg" style={{ marginBlockStart: 12 }}>{p}</Text>)}</section>)}</div></div></div>{children}</div>;
}
export function Parts() { const box = React.useRef<HTMLDivElement>(null); return <Read box={box}><div style={{ position: 'absolute', insetInlineEnd: 18, bottom: 18 }}><ScrollProgress target={box} kind="ring" /></div></Read>; }
```

## Text reveal (`text-reveal`)

A heading or a short paragraph that rises out of a cut in the page, by line, word or letter. Words rise out of a cut in the page.. On a phone: The same. Lines are measured again when the phone turns.

Do: One heading per page, the first time it is seen. By line for paragraphs, by word for headings, by letter for a single name.
Avoid: Body text people came to read. More than one at a time on screen.

**TextReveal** Text that rises out of a cut in the page.
- `children`: `string`. Plain text. Screen readers hear it once, as written.
- `by?`: `'line' \| 'word' \| 'letter'`, default `'word'`. What moves as one piece. Lines are found after layout, so they are always the real lines.
- `as?`: `keyof React.JSX.IntrinsicElements`, default `'p'`
- `when?`: `'view' \| 'mount' \| boolean`, default `'view'`. `view` waits until it is on screen. `mount` starts at once. A boolean lets you decide.
- `delay?`: `number`, default `0`. Milliseconds before the first piece.
- `step?`: `number`. Milliseconds between pieces.
- `onDone?`: `() => void`

```tsx
function Again({ children }: { children: (k: number) => React.ReactNode }) { const [k, set] = React.useState(0); return <div style={{ display: 'grid', gap: 20, justifyItems: 'start' }}>{children(k)}<Button size="sm" variant="plate" iconStart={<RotateCcw />} onClick={() => set(k + 1)}>Play again</Button></div>; }
export function ByWord() { return <Again>{k => <TextReveal key={k} as="h2" by="word" className="sz-display-type" style={{ fontSize: 'clamp(2.2rem, 7.4vw, var(--sz-t-6xl))', maxWidth: '12em', textWrap: 'balance' }}>Bread baked before six, gone by noon</TextReveal>}</Again>; }
```

## Ticker (`ticker`)

A live value that lights up when it goes up or down, then goes quiet. Lights up when it moves, then goes quiet.. On a phone: The same. The change moves under the value when there is no room.

Do: Prices, exchange rates, waiting times, sensor readings. `lowerIsBetter` when down is good news. Set `base` so people see the change since a moment they know.
Avoid: Values that never change while someone looks. Colour as the only sign. The arrow is always there.

**Ticker** A live value. It lights up when it moves, green or red with an arrow, then goes quiet again.
- `value`: `number`
- `base?`: `number`. What it is compared with: yesterday's close, last month. Shows the difference beside it.
- `change?`: `'percent' \| 'amount'`, default `'percent'`. Show the difference as a share or as an amount.
- `lowerIsBetter?`: `boolean`. For waiting times, costs and errors, where going down is good.
- `locale?`: `string`
- `format?`: `Intl.NumberFormatOptions`
- `roll?`: `boolean`, default `true`. Digits turn. Switch off when values arrive many times a second.

```tsx
const FISH: [string, string, number, number][] = [['Turbot, line caught', 'Ondarroa', 31.4, 30.2], ['Hake', 'Celeiro', 9.85, 10.1], ['Red mullet', 'Sète', 18.2, 17.95], ['Sardines', 'Matosinhos', 3.1, 3.1], ['Blue lobster', 'Roscoff', 44.6, 47.3]];
export function Auction() {
  const [rows, set] = React.useState(FISH), [run, setRun] = React.useState(true);
  React.useEffect(() => { if (!run) return; const t = setInterval(() => set(r => { const i = Math.floor(Math.random() * r.length); return r.map((x, j) => j === i ? [x[0], x[1], +Math.max(1, x[2] * (1 + (Math.random() - 0.48) * 0.05)).toFixed(2), x[3]] as typeof x : x); }), 1000); return () => clearInterval(t); }, [run]);
  return (
    <div className="sz-card" style={{ maxWidth: 520, padding: '18px 20px 8px' }}>
      <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', gap: 12, marginBlockEnd: 6 }}><Heading level={3} size="md">Morning auction</Heading><Button size="sm" variant="ghost" iconStart={run ? <Pause /> : <Play />} onClick={() => setRun(!run)}>{run ? 'Pause' : 'Resume'}</Button></div>
      <ul role="list">{rows.map(([n, p, v, b], i) => <li key={n} style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', gap: 12, padding: '11px 0', borderBlockStart: i ? '1px solid var(--sz-line)' : 0 }}><div style={{ minWidth: 0 }}><Text weight="medium" clamp={1}>{n}</Text><Text size="sm" ink={2}>{p}</Text></div><Ticker value={v} base={b} locale="en-IE" format={{ style: 'currency', currency: 'EUR' }} style={{ flexDirection: 'column', alignItems: 'flex-end', gap: 0 }} /></li>)}</ul>
    </div>
  );
}
```

## Tilt (`tilt`)

A card that turns toward the pointer and catches the light, the way the material would. Every finish catches the light in its own way.. On a phone: Follows the way the phone is held. iPhones ask first, on a tap.

Do: One object people should want: a membership card, a cover, a product. `TiltLayer` lifts parts above the surface.
Avoid: Cards with buttons and long text. A whole grid of them.

**Tilt** A card you can catch the light on. Turns toward the pointer, or with the phone in your hand.
- `max?`: `number`, default `9`. Most it can turn, in degrees.
- `shine?`: `boolean`, default `true`. Light that moves across the surface. Each finish has its own: gloss, paper, brushed metal, glass.
- `gyro?`: `boolean`, default `true`. Follow the way the phone is held. iPhones ask permission on the first tap.

**TiltLayer** Something that floats above the card. Higher numbers move more.
- `lift?`: `number`, default `30`

```tsx
export function MemberCard() {
  return (
    <Tilt style={{ maxWidth: 400 }}>
      <div className="sz-fill" data-tone="accent" style={{ borderRadius: 'var(--sz-r-card)', aspectRatio: '1.586', padding: 'clamp(18px, 6%, 28px)', display: 'flex', flexDirection: 'column', justifyContent: 'space-between', transformStyle: 'preserve-3d' }}>
        <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'start', transformStyle: 'preserve-3d' }}><TiltLayer lift={36}><span className="sz-display-type" style={{ fontSize: 'var(--sz-t-2xl)' }}>Halvorsen</span></TiltLayer><Nfc style={{ width: 26, height: 26 }} aria-label="Contactless" /></div>
        <TiltLayer lift={22}><div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'end', gap: 12 }}><div><div style={{ fontWeight: 560 }}>Priya Raghunathan</div><div className="sz-num" style={{ fontSize: 'var(--sz-t-sm)' }}>Member since 2019</div></div><span className="sz-num" style={{ fontFamily: 'var(--sz-font-mono)', fontSize: 'var(--sz-t-sm)' }}>0417</span></div></TiltLayer>
      </div>
    </Tilt>
  );
}
```

## Typewriter (`typewriter`)

Text that types itself the way a person would, pauses included, and corrects only what changed. Deletes only the words that change, like a person would.. On a phone: The same. The space is kept from the start, so the page never jumps.

Do: Showing what people can ask for or search. Texts that start the same: only the end is retyped.
Avoid: Text people need to read quickly. Several at once.

**Typewriter** Text typed the way people type: uneven, with pauses, and corrected from the end. Takes up its full space from the start, so nothing below it jumps.
- `text`: `string \| string[]`. One text, or several that take turns.
- `as?`: `keyof React.JSX.IntrinsicElements`, default `'span'`
- `speed?`: `number`, default `16`. Characters a second. People type at 6 to 9.
- `hold?`: `number`, default `1900`. Milliseconds a finished text stays.
- `loop?`: `boolean`, default `true`. Start over after the last one.
- `caret?`: `boolean`, default `true`
- `onDone?`: `() => void`

```tsx
export function AskAnything() {
  return <div style={{ display: 'grid', gap: 24, maxWidth: 620 }}><h2 className="sz-display-type" style={{ margin: 0, fontSize: 'clamp(2rem, 7vw, var(--sz-t-5xl))', textWrap: 'wrap' }}>Plan a weekend <Typewriter text={['in Ghent by train', 'in Ghent with a baby', 'without a phone', 'for under 200 euros']} /></h2>
    <div className="sz-well" style={{ display: 'flex', alignItems: 'center', gap: 10, borderRadius: 'var(--sz-r-float)', padding: '8px 8px 8px 20px', minHeight: 60 }}><Typewriter speed={22} hold={2600} text={['Two nights, one museum, no early trains', 'Two nights, somewhere with a garden']} style={{ flex: 1, color: 'var(--sz-ink-2)' }} /><IconButton label="Ask" variant="solid"><ArrowUp /></IconButton></div></div>;
}
```
