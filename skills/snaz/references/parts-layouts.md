# Layouts

## App frame (`app-frame`)

The skeleton of a whole app: where you can go, the page you are on, and a piece beside it. The page grows out of the place you are in: at the side on a computer, under your thumb on a phone.. On a phone: The places become a bar at the bottom. The open one is wider and joined to the page. Side pieces become sheets.

Do: The outside of any app people sign in to Give what people do most `main: true` and `shortcut: "/"`: in the middle of the bar on a phone, and one key away. It puts the name of the place over the headline and moves the focus. Do not write either yourself.
Avoid: A single task with a start and an end. Use Focus flow.

**Pane** A part that scrolls by itself and comes back to where it was.
- `keep?`: `string`

**SlideOver** A page that slides over another and can be swiped back, for phones. What is under it moves along, more slowly.
- `open`: `boolean`
- `onClose`: `() => void`
- `label`: `string`

**LayoutState** Shows the content, the shape of it while it loads, or what went wrong.
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `kind?`: `'page' \| 'list' \| 'tiles'`, default `'page'`
- `children?`: `React.ReactNode`

**AppFrame** The whole app: places at the side, the page, and a piece beside it. The page grows out of the place you are in. When a page changes and nothing holds the focus any more, it goes to the headline, without a ring around it: you do not have to do that.
- `places`: `AppPlace[]`. The main places, most used first. This one list draws the side, the rail and the bar on phones.
- `value?`: `string`. The open place. A page inside it counts too: "members/mia" opens "members". `useAddress` keeps it in the address of the page.
- `defaultValue?`: `string`
- `onValueChange?`: `(id: string) => void`
- `page?`: `string`. Which page inside the place is open.
- `onPageChange?`: `(id: string) => void`
- `brand?`: `React.ReactNode`. Logo and company, at the top of the side.
- `mark?`: `React.ReactNode`
- `account?`: `React.ReactNode`
- `accountMark?`: `React.ReactNode`
- `accountLabel?`: `string`, default `'Account'`
- `title?`: `React.ReactNode`. Leave it out when `head` is there.
- `subtitle?`: `React.ReactNode`
- `actions?`: `React.ReactNode`
- `search?`: `React.ReactNode`
- `aside?`: `React.ReactNode`. A second piece beside the page. It is a sheet on small screens.
- `asideLabel?`: `string`, default `'Details'`
- `asideOpen?`: `boolean`
- `onAsideOpenChange?`: `(open: boolean) => void`
- `head?`: `React.ReactNode`. The top of the page in your own words, in place of the title: a `PageHead`.
- `strip?`: `React.ReactElement<{ className?: string; children?: React.ReactNode }>`. What the menu and the top stand on, on every page the same: `<Ground colour="#2b2420" material="pegs" />`. The page lies on it as a quiet sheet.
- `flush?`: `boolean`. Content reaches the edges.
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

```tsx
function Halyard({ busy = true, loading, error, onRetry }: { busy?: boolean; loading?: boolean; error?: unknown; onRetry?: () => void }) {
  const [at, go] = React.useState('yard'), list = places(busy), place = list.find(p => p.id === at)!, [page, setPage] = React.useState<string>('week');
  return <AppFrame embedded places={list} value={at} onValueChange={id => { go(id); setPage(list.find(p => p.id === id)!.inside![0]!.id); }} page={page} onPageChange={setPage} mark={<Mark />} brand={<><Mark /><span style={{ marginInlineStart: 10, lineHeight: 1.25, minWidth: 0 }}><b style={{ fontWeight: 640 }}>Halyard</b><br /><small style={{ color: 'var(--sz-ink-2)', fontSize: 'var(--sz-t-sm)' }}>Brekke Boatyard</small></span></>}
    account={<><Avatar name="Solveig Brekke" size="sm" /><span style={{ marginInlineStart: 10 }}>Solveig Brekke</span></>} accountMark={<Avatar name="Solveig Brekke" size="sm" />} title={place.label === 'Yard' ? (busy ? 'Next week' : 'Welcome, Solveig') : place.inside!.find(p => p.id === page)!.label} subtitle={at === 'yard' ? (busy ? 'Bergen, 28 December to 1 January' : 'Brekke Boatyard, Bergen') : undefined}
    actions={<><IconButton label="Notices"><Bell /></IconButton><Button variant="solid" size="sm"><Plus />Boat</Button></>} aside={busy && at === 'yard' ? <Tide /> : undefined} asideLabel="Water and crew" {...{ loading, error, onRetry }}>
    {at === 'yard' ? busy ? <Home /> : <First /> : <p style={{ color: 'var(--sz-ink-2)', maxWidth: '46ch' }}>This part of the sample is left empty. The skeleton around it stays exactly where it was, which is the point.</p>}
  </AppFrame>;
}
export function SignedIn() { return <Widths url="halyard.app/yard" height={820}>{() => <Halyard />}</Widths>; }
```

## Bento (`bento`)

Tiles of different weights, cut from one block. For the first page after sign in, and for showing what a product does. Give it any number of tiles. It cuts one block to fit, and there is never a hole.. On a phone: Two columns, cut again for the width. Order stays the same.

Do: The first page of an app A set of features on a website
Avoid: Long lists of equal things. Use a list or a table.

**BentoTile** One piece of the block.
- `weight?`: `1 \| 2 \| 3 \| 4`. How much it matters: 1 is a small fact, 4 is the main thing. Heavier tiles come out bigger.
- `flush?`: `boolean`. Lets pictures and colour reach the edge.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `fill?`: `boolean`

**Bento** Tiles of different weights, cut from one block. Give it any number and there is never a hole.
- `row?`: `number`, default `148`
- `look?`: `'cut' \| 'gap'`, default `'cut'`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.

## Canvas (`canvas`)

An endless surface for boards, diagrams and site plans: move, zoom, drag things and connect them. Things you leave behind wait at the edge of the screen. One tap takes you back to them.. On a phone: One finger moves, two fingers zoom. The small map goes away and the marks at the edge do its work.

Do: Boards, flows, floor plans, site maps
Avoid: Text people read from top to bottom

**Canvas** An endless surface. Things you leave behind wait at the edge, and one tap brings you back to them.
- `items`: `CanvasItem[]`
- `onItemsChange?`: `(items: CanvasItem[]) => void`
- `links?`: `CanvasLink[]`
- `selected?`: `string \| null`
- `defaultSelected?`: `string \| null`, default `null`
- `onSelectedChange?`: `(id: string \| null) => void`
- `top?`: `React.ReactNode`. Floats at the top: a name, people, a menu.
- `tools?`: `React.ReactNode`
- `side?`: `React.ReactNode`
- `miniMap?`: `boolean`, default `true`. The small map in the corner. Off on phones, where the marks at the edge do its work.
- `min?`: `number`, default `0.12`
- `max?`: `number`, default `3`
- `grid?`: `'dots' \| 'lines' \| 'none'`, default `'dots'`
- `empty?`: `React.ReactNode`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

```tsx
function Board() {
  const [items, set] = React.useState(START), [n, setN] = React.useState(1), add = () => { set(l => [...l, { id: `new${n}`, x: 760 + n * 24, y: 460 + n * 18, w: 220, h: 120, label: `New note ${n}`, tone: 'bad', content: <Note tone="bad">Write something here</Note> }]); setN(n + 1); };
  return <Canvas embedded aria-label="Storyboard" items={items} onItemsChange={set} links={[{ from: 's1', to: 's2' }, { from: 's1', to: 's3' }, { from: 's2', to: 's4' }, { from: 's3', to: 's4' }, { from: 's4', to: 's5' }]}
    top={<><div className="sz-float" style={{ padding: '9px 14px', borderRadius: 'min(var(--sz-r-1), 12px)' }}><b style={{ fontWeight: 620 }}>The second cup</b><span style={{ color: 'var(--sz-ink-2)', marginInlineStart: 10 }}>2:11</span></div><div style={{ display: 'flex', gap: 10, alignItems: 'center' }}><AvatarGroup size="sm"><Avatar name="Rosa Marín" /><Avatar name="Idris Bello" /></AvatarGroup><Button size="sm"><Share2 />Share</Button></div></>}
    tools={<Toolbar label="Tools" variant="float"><ToolbarButton label="Pick" aria-pressed><MousePointer2 /></ToolbarButton><ToolbarButton label="Move around"><Hand /></ToolbarButton><ToolbarSeparator /><ToolbarButton label="Add a note" onClick={add}><StickyNote /></ToolbarButton><ToolbarButton label="Write"><Type /></ToolbarButton></Toolbar>} />;
}
export function Storyboard() { return <Widths url="reel.studio/the-second-cup">{() => <Board />}</Widths>; }
```

## Email set (`email-set`)

Welcome, code, new password, receipt, on its way and goodbye, written and designed for every mailbox. Your letter, laid in blocks, tells the news even with pictures turned off. On a phone: One column with a large button, checked at 390 wide.

Do: Everything your product sends by itself.
Avoid: Newsletters. People need a way to stop those, and these have none.

**EmailSet** All the emails a product sends, as they arrive. Look at them, then send what `writeEmail` returns.
- `brand`: `EmailBrand`
- `to?`: `{ name?: string }`
- `data`: `Partial<EmailData>`
- `look?`: `EmailLook`
- `letters?`: `Partial<Record<EmailKind, EmailWords>>`
- `value?`: `'reset' \| 'confirm' \| 'welcome' \| 'receipt' \| 'on-its-way' \| 'goodbye'`
- `defaultValue?`: `'reset' \| 'confirm' \| 'welcome' \| 'receipt' \| 'on-its-way' \| 'goodbye'`
- `onValueChange?`: `(kind: EmailKind) => void`
- `words?`: `Partial<Record<'list' \| 'copy' \| 'copied' \| 'phone' \| 'wide' \| 'light' \| 'dark' \| 'from' \| 'page' \| 'plain', string>>`

**EmailMark** A brand's letter in blocks, in the state that belongs to one email.
- `kind`: `'reset' \| 'confirm' \| 'welcome' \| 'receipt' \| 'on-its-way' \| 'goodbye'`
- `name`: `string`

```tsx
const data: EmailData = {
  welcome: { steps: ['Tell us what you like to grow', 'Pick the day we come by', 'Clear a windowsill'], action: { href: 'https://example.com/start' } }, confirm: { code: '481502', minutes: 10 },
  reset: { minutes: 30, from: 'Safari on an iPhone, Bergen', action: { href: 'https://example.com/new-password?key=8f2a41c9' } },
  receipt: { number: 'M 2048', date: '26 December 2026', currency: 'EUR', items: [{ name: 'Olive tree', note: 'About 90 cm, with pot', price: 68 }, { name: 'Clay saucer', count: 2, price: 14 }, { name: 'Potting soil, 10 litres', price: 9.5 }], extras: [{ name: 'Delivery', price: 6 }], tax: 19.5, paid: 'Visa ending 4242', action: { href: 'https://example.com/orders/2048' } },
  'on-its-way': { what: 'Your olive tree', day: 'Tuesday 29 December', stops: ['Greenhouse', 'Oslo', 'Bergen', 'Your door'], at: 1, action: { href: 'https://example.com/track/2048' } }, goodbye: { until: '25 January 2027', action: { href: 'https://example.com/back' } },
};
const brand = { name: 'Marrow', href: 'https://example.com', address: 'Marrow Plants, Strandgaten 12, 5013 Bergen', help: 'help@example.com' };
export function Default() { return <EmailSet brand={brand} to={{ name: 'Ida Lunde' }} data={data} />; }
```

## Focus flow (`focus-flow`)

One question at a time, for sign up, setup and checkout. What is left looks as small as it should feel. Every answer folds into a strip. Tap it to open that question again, with your answer still there.. On a phone: The question fills the screen and the button stays above the thumb.

Do: Sign up, first setup, checkout, booking
Avoid: Forms people fill in every day. Show those whole.

**FocusFlow** One question at a time. Answers fold into strips you can open again; what is still to come is as thin as it should feel.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `steps`: `FocusStep[]`
- `at?`: `number`
- `defaultAt?`: `number`, default `0`
- `onAtChange?`: `(at: number) => void`
- `onDone?`: `() => void`
- `brand?`: `React.ReactNode`
- `exit?`: `React.ReactNode`
- `done?`: `React.ReactNode`
- `aside?`: `React.ReactNode`
- `embedded?`: `boolean`

## Form and summary (`form-and-summary`)

What people fill in, beside what they get. For checkout, billing and booking. Every line of the bill knows which question it came from. Tap the line and you are there.. On a phone: The bill folds into the bar at the bottom. Tap the total to open it.

Do: Checkout, change of plan, booking, a quote
Avoid: Forms with nothing to add up

**FormPart** One part of the form. While people are in it, its lines in the summary light up.
- `id`: `string`
- `title`: `React.ReactNode`
- `hint?`: `React.ReactNode`

**FormAndSummary** What people fill in, beside what they get. The two always point at each other. On phones the summary folds into the bar at the bottom.
- `title`: `React.ReactNode`
- `subtitle?`: `React.ReactNode`
- `top?`: `React.ReactNode`
- `lines`: `SummaryLine[]`
- `summaryTitle?`: `React.ReactNode`, default `'Summary'`
- `total`: `{ label: React.ReactNode; value: React.ReactNode; note?: React.ReactNode }`
- `action`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## List and detail (`list-detail`)

A list with the open item beside it, for people, orders, files or anything you go through one by one. The row you open becomes one piece with the page beside it, and stays in sight when you scroll past.. On a phone: The list fills the screen. The open one slides over it and swipes back, with arrows to the next.

Do: Going through many things one at a time Team members, customers, orders
Avoid: Comparing many columns at once. Use a data grid.

**ListDetail** A list with the open one beside it. On phones the open one slides over the list and swipes back.
- `items`: `readonly T[]`
- `itemId`: `(item: T) => string`
- `itemName`: `(item: T) => string`
- `row`: `(item: T, open: boolean) => React.ReactNode`. Draws one row.
- `detail`: `(item: T) => React.ReactNode`
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `title`: `React.ReactNode`
- `actions?`: `React.ReactNode`
- `tools?`: `React.ReactNode`
- `detailActions?`: `(item: T) => React.ReactNode`
- `groupBy?`: `(item: T) => string`. Splits the list where this changes: a letter, a day, a stage. Items must already be in order.
- `empty?`: `React.ReactNode`. Shown when the list has nothing in it.
- `pick?`: `React.ReactNode`
- `keep?`: `string`. Remembers how far down people were, under this name.
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## Map and sheet (`map-and-sheet`)

A map that is the page, with a list over it. For homes, stops, shops and anything with a place. The map knows what the list covers, and keeps what matters in the part you can still see.. On a phone: The list is a sheet with three heights. One finger lifts it, then scrolls it, then brings it down.

Do: Homes, stays, delivery, stations
Avoid: A list where the place does not matter

**MapAndSheet** A map with its list. Beside it on wide screens; on phones a sheet you pull to three heights.
- `map`: `React.ReactNode \| ((covered: CoveredEdges) => React.ReactNode)`. The map. As a function it learns how much of each side is hidden, so it can keep what matters in sight.
- `title`: `React.ReactNode`. What the list shows. "42 homes in this area".
- `actions?`: `React.ReactNode`
- `tools?`: `React.ReactNode`
- `top?`: `React.ReactNode`. Floats over the map at the top, such as a search field.
- `bar?`: `React.ReactNode`
- `height?`: `'full' \| 'peek' \| 'half'`. How high the sheet stands on phones.
- `defaultHeight?`: `'full' \| 'peek' \| 'half'`, default `'half'`
- `onHeightChange?`: `(h: SheetHeight) => void`
- `peek?`: `number`, default `124`
- `panel?`: `boolean`. Is the panel open on wide screens?
- `onPanelChange?`: `(open: boolean) => void`
- `keep?`: `string`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## Moment (`moment`)

Not found, offline, empty, thank you, sign in: the pages every product needs, drawn for its own field. The object tells the story, and your name decides the page. On a phone: The object fills the screen and the button sits by the thumb.

Do: Any page where something is missing, broken, waiting or finished.
Avoid: In the middle of a task. Say it beside the field instead.

**MomentArt** The object on its own, for use inside your own page.
- `world`: `World`
- `scene?`: `string`
- `shape`: `'waiting' \| 'broken' \| 'whole' \| 'missing'`
- `name`: `string`
- `hand?`: `string`

**Moment** The pages every product needs and nobody designs: not found, offline, empty, thank you, sign in. Each field has its own objects and words, and each product its own mix.
- `kind`: `'update' \| 'done' \| 'reset' \| 'waiting' \| 'sign-in' \| 'sign-up' \| 'offline' \| 'empty' \| 'broken' \| 'soon' \| 'welcome' \| 'goodbye' \| 'not-found' \| 'repair' \| 'no-access' \| 'signe...`. Which moment: not-found, offline, broken, repair, no-access, signed-out, empty, no-results, done, welcome, soon, goodbye, waiting, update, sign-in, sign-up, reset, verify or contact.
- `world`: `World`. The field it belongs to, such as `beauty` or `food`. It brings its own objects and words.
- `name`: `string`. The name of the product. Everything you leave out is chosen from it, and stays the same every time.
- `layout?`: `'label' \| 'row' \| 'split' \| 'corner' \| 'poster' \| 'stage' \| 'giant' \| 'letter'`. How the page is composed.
- `scene?`: `string`
- `ground?`: `'page' \| 'accent' \| 'soft'`
- `hand?`: `string`
- `voice?`: `'plain' \| 'warm' \| 'brief'`, default `'plain'`
- `title?`: `React.ReactNode`
- `detail?`: `React.ReactNode`
- `action?`: `React.ReactNode \| false`. Words on the main button. `false` leaves it out.
- `onAction?`: `() => void`
- `href?`: `string`
- `more?`: `React.ReactNode`. A second, quieter way on.
- `code?`: `React.ReactNode`. Small print people can read out to your support, such as "Error 404".
- `page?`: `boolean`, default `true`. Fills the window. Turn it off to use it inside a panel or a list.
- `level?`: `1 \| 2 \| 3`, default `1`

```tsx
export function NotFound() { return <Moment kind="not-found" world={beauty} name="Odalys" code="Error 404" page={false} />; }
```

## Page head (`page-head`)

The top of a screen: the one fact it is about, the numbers beside it, and the main thing to do. A page says its name, and right under it the answer, much larger. The number in it rolls when the answer changes.. On a phone: In an `AppFrame` the name and the way back stand in the bar at the top, and the main button waits under the thumb.

Do: Every screen of an app, always in the same place. Write what is true now: "3 orders to send". The name of the page, "Orders", stands over it: in an `AppFrame` by itself, elsewhere with `name`. The page of one thing: `name="Lift" title="Full, 2 waiting" back={…}`. Put it on a `Ground` with a material, and the top of the app is a place. A drawing goes inside it. Words, numbers and button then share one band. Keep the drawing under 150 px, and lower on a phone, so the work starts in the top half. Two or three words for each number: "payments failed".
Avoid: The start of a website. Use a hero. More than three numbers beside the big one.

**PageHead** The top of a screen: which page it is, and right under that the answer, much larger. "Check in", and then "13 in the gym now".
- `name?`: `React.ReactNode \| false`. Which page this is, in a word: "Lift", "Lockers". It stands over the answer. Inside an `AppFrame` it is the open place by itself, so only the page of one thing needs it. `false` leaves it out.
- `count?`: `number`. The number the page is about. It rolls when it changes. With `title` it reads as one line: 13 + "in the gym now".
- `format?`: `Intl.NumberFormatOptions`
- `locale?`: `string`
- `title`: `React.ReactNode`. What is true right now: "in the gym now", "came in this month". For a person or a thing, its name.
- `line?`: `React.ReactNode`. One line that sets it straight: the day, what it is part of.
- `lead?`: `React.ReactNode`. The sign or the face in front.
- `back?`: `{ label: string; href?: string; onPress?: () => void }`
- `actionIsMain?`: `boolean`. The action opens the `main` place of the `AppFrame`. The bar of a phone has that already, so it is left out there.
- `action?`: `React.ReactNode`. The one main thing to do here. It stands under the answer and scrolls with the page, so on a phone it never lies on anything. What people do most in the whole app is the `main` place of the `AppFrame`.
- `figures?`: `PageHeadFigure[]`
- `level?`: `1 \| 2`, default `1`

## Reading (`reading`)

A page for reading: text, contents and margin notes. For articles, handbooks and help. A note stands beside the exact words it is about. On phones it opens between the two lines.. On a phone: Contents fold into one button that stays at the top. Tap marked words and the lines part to show the note.

Do: Articles, guides, documentation, terms people should understand
Avoid: Pages people only scan

**MarginNote** A note on a few words. It stands beside them on wide screens, and opens between the lines on phones.
- `children`: `React.ReactNode`
- `note`: `React.ReactNode`

**ReadingPart** One part with a heading. The contents are made from these.
- `title`: `string`
- `short?`: `string`
- `depth?`: `0 \| 1`, default `0`

**ReadingFigure** A picture that breaks out of the column. Notes move out of its way.
- `caption?`: `React.ReactNode`

**Reading** A page for reading. Contents on one side, notes on the other, each beside the exact words it is about.
- `title`: `React.ReactNode`
- `kicker?`: `React.ReactNode`
- `lead?`: `React.ReactNode`
- `byline?`: `React.ReactNode`
- `after?`: `React.ReactNode`
- `contents?`: `string`, default `'In this piece'`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## Settings shell (`settings-shell`)

Settings people can find, change and take back. Search looks through every section at once. The save bar says exactly what you changed, from what to what, and takes back any one of them.. On a phone: Sections first, then each one slides over. Swipe back from the edge.

Do: Settings of an app, a team or a person. Up to four groups stand on one page: `layout="page"`
Avoid: One or two switches. Put them where they matter.

**SettingsShell** Settings you can find, change and take back. Nothing is saved behind anyone's back.
- `title?`: `string`, default `'Settings'`
- `sections`: `SettingSection[]`
- `layout?`: `'page' \| 'side'`. `page` puts every group on one page, side by side, with nothing to open first. `side` lists the groups and shows one. Left out: a page for up to four groups inside an `AppFrame`, otherwise the list.
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(id: string) => void`
- `changes?`: `SettingChange[]`, default `[]`. What has been changed and not saved. The bar lists each one, and each can be taken back.
- `onSave?`: `() => void \| Promise<void>`
- `top?`: `React.ReactNode`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## Share card (`share-card`)

The picture people see when somebody sends your link. Every page of yours arrives as a small poster, in your own hand. On a phone: Large type first, because in a chat it is as wide as a thumb.

Do: Any page people send to each other.
Avoid: Text longer than one sentence. Nobody reads it at this size.

**ShareCard** The picture people see when somebody sends your link.
- `name`: `string`. Your product. It chooses the layout, the ground and the object, the same every time.
- `title`: `string`
- `note?`: `string`
- `world?`: `World`. Your field, for its drawings. Without it, the first letter of your name is built from blocks.
- `scene?`: `string`
- `shape?`: `'waiting' \| 'broken' \| 'whole' \| 'missing'`, default `'whole'`
- `picture?`: `string`
- `layout?`: `'row' \| 'beside' \| 'pieces' \| 'giant' \| 'under'`
- `ground?`: `'page' \| 'accent' \| 'soft'`
- `hand?`: `string`

**SharePreview** The card where people will meet it: sent in a chat, in a post, and cut to a small square.
- `href`: `string`
- `save?`: `boolean`, default `true`
- `words?`: `Partial<Record<'save' \| 'saving' \| 'failed' \| 'message' \| 'chat' \| 'post' \| 'small', string>>`
- `name`: `string`. Your product. It chooses the layout, the ground and the object, the same every time.
- `title`: `string`
- `note?`: `string`
- `world?`: `World`. Your field, for its drawings. Without it, the first letter of your name is built from blocks.
- `scene?`: `string`
- `shape?`: `'waiting' \| 'broken' \| 'whole' \| 'missing'`
- `picture?`: `string`
- `layout?`: `'row' \| 'beside' \| 'pieces' \| 'giant' \| 'under'`
- `ground?`: `'page' \| 'accent' \| 'soft'`
- `hand?`: `string`

```tsx
export function Default() { return <SharePreview name="Halden" world={fashion} title="Coats that outlive their owner" note="From €240" href="https://example.com/coats" />; }
```

## Split hero (`split-hero`)

A front page for two kinds of people: buyers and sellers, guests and hosts, doctors and patients. Lean toward one half and it takes room from the other. On phones they trade places.. On a phone: One half in front, the other a strip at the bottom. Pull the strip up and it rises through.

Do: Products with two sides A choice that decides the whole visit
Avoid: One message for everyone. Use a hero.

**SplitHero** A front page for two kinds of people. The half you lean toward takes room from the other; on phones they trade places.
- `halves`: `[HeroHalf, HeroHalf]`
- `title`: `React.ReactNode`
- `middle?`: `React.ReactNode`
- `top?`: `React.ReactNode`
- `lean?`: `number`, default `6`. How far the cut leans, in percent of the width.
- `give?`: `number`, default `11`
- `first?`: `0 \| 1`, default `0`

```tsx
const Cat = () => <SplitHero title="Who feeds the cat?" top={<Bar />} halves={[
  { title: 'I am going away', short: 'I am going away', text: 'Someone from your street comes twice a day. You get a picture each time.', art: <img src="./photos/cat.jpg" alt="" style={{ objectPosition: '50% 30%' }} />, action: <Button size="lg">Find someone near me</Button> },
  { title: 'I would love a cat to visit', short: 'I would love a cat to visit', text: 'Pick the days that suit you. €9 a visit, paid the same evening.', art: <img src="./photos/room.jpg" alt="" />, action: <Button size="lg" variant="soft">See cats on my street</Button> },
]} />;
export function FeedTheCat() { return <Widths url="keyhold.app" statusBar="light" height={740} tall={900}>{() => <Cat />}</Widths>; }
```

## Stage (`stage`)

Pictures, film and slides with the whole screen to themselves. Controls come when you need them. Controls leave by their own edge, and the picture grows into the room they gave up.. On a phone: Tap to call the controls, tap again to send them away.

Do: Photos, film, slides, a camera
Avoid: Anything people read while they work

**Stage** The picture has the whole room. Controls come when you move, leave by their own edge, and the picture grows into the space they gave up.
- `children?`: `React.ReactNode`. The picture, film or drawing. It fills the frame it is given.
- `top?`: `React.ReactNode`
- `bottom?`: `React.ReactNode`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `idle?`: `number`, default `2800`. How long nothing has to happen before the controls leave, in ms.
- `hold?`: `boolean`
- `shown?`: `boolean`
- `onShownChange?`: `(shown: boolean) => void`
- `ratio?`: `number`. Width divided by height of the picture. With it the picture is never cut off.
- `label`: `string`
- `behind?`: `React.ReactNode`
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.
- `embedded?`: `boolean`. Set this when it sits inside a page that already has a `main` part.

## Sticky story (`sticky-story`)

The picture holds still while the words move. For showing how something is made, or how it works. The next picture is cut in along one line, exactly as far as you have scrolled.. On a phone: The picture fills the screen and the words slide over it on cards.

Do: Landing pages, how it works, a case study
Avoid: More than six chapters

**StickyStory** The picture holds still. As the words move, the next picture is cut in along one line, exactly as far as you have scrolled.
- `title?`: `React.ReactNode`
- `chapters`: `StoryChapter[]`
- `side?`: `'end' \| 'start'`, default `'end'`
- `lean?`: `number`, default `7`
- `level?`: `2 \| 3`, default `2`
- `onChapterChange?`: `(index: number) => void`

```tsx
const CHAPTERS: StoryChapter[] = [
  { id: 'a', title: 'It starts as one board', text: 'Birch, eighteen millimetres, from a mill two valleys away. We draw eight pieces on it so that almost nothing is left over.', art: <Scene step={0} />, alt: 'A board of birch with the outlines of eight pieces' },
  { id: 'b', title: 'Then one long cut', text: 'The saw goes in once and comes out once. Every edge is the other half of its neighbour.', art: <Scene step={1} />, alt: 'The eight pieces, apart' },
  { id: 'c', title: 'You put it together', text: 'Eight pieces, no screws, no little key. Most people need four minutes, and then sit on it for thirty years.', art: <Scene step={2} />, alt: 'The same pieces, standing as a chair' },
  { id: 'd', title: 'And it lives with you', text: 'If a piece breaks, we cut the same one again. We keep the drawing of every chair.', art: <img src="./photos/chair.jpg" alt="" />, alt: 'A chair in a bright room', more: <Button size="lg">Choose your wood</Button> },
];
export function HowTheChairIsCut() { return <Widths url="oneboard.co" height={760} tall={960}>{form => <div style={{ height: '100%', overflow: 'auto', background: 'var(--sz-bg)', ['--sz-story-height' as string]: form === 'computer' ? '700px' : form === 'tablet' ? '960px' : '844px' }} tabIndex={0} role="region" aria-label="How the chair is made"><style>{`.oneboard { overflow: visible; } @container sz-story (width < 700px) { .sz-sticky-story-art > .oneboard { height: 66%; margin-top: 4%; } }`}</style><StickyStory title={form === 'phone' ? undefined : <span style={{ display: 'block', paddingTop: 60 }}>One board. One cut. One chair.</span>} chapters={CHAPTERS} /></div>}</Widths>; }
```

## Three panes (`three-pane`)

Folders, a list and what is open, side by side. For mail, support and anything with long queues. Squeeze a pane and it folds into a spine, like a book on a shelf, with its name still readable.. On a phone: One pane at a time. Each slides over the last and swipes back.

Do: Mail, support and review queues
Avoid: Two levels. Use List and detail.

**ThreePane** Folders, a list, and what is open. Squeeze a pane and it folds into a spine with its name on it.
- `panes`: `[PaneSpec, PaneSpec, PaneSpec]`. From general to exact: folders, list, conversation.
- `at?`: `number`. Which one is in use on a phone: 0, 1 or 2.
- `defaultAt?`: `number`, default `1`
- `onAtChange?`: `(at: number) => void`
- `saveAs?`: `string`. Remembers the widths people chose, under this name.
- `embedded?`: `boolean`

```tsx
export function States() { const [bad, set] = React.useState(true); return <div style={{ height: 460, width: '100%', borderRadius: 14, overflow: 'clip', border: '1px solid var(--sz-line)' }}><ThreePane embedded panes={[{ title: 'Queues', content: null, loading: true }, { title: 'Unanswered', content: null, loading: true }, { title: 'Conversation', content: <p style={{ padding: 24 }}>It is back.</p>, error: bad ? 504 : undefined, onRetry: () => set(false) }]} /></div>; }
```

## Widget board (`widget-board`)

Tiles people arrange for themselves: move, resize, take away, put back. The board remembers. The others step aside while you still hold the tile, so you see the result before you let go.. On a phone: Press and hold a tile to pick it up. Two columns.

Do: Home pages of tools people open every day
Avoid: Pages everyone should see the same way

**WidgetBoard** Tiles people put where they want them. While you carry one, the others step aside and show you how it will be.
- `widgets`: `Widget[]`
- `value?`: `PlacedWidget[]`
- `defaultValue?`: `PlacedWidget[]`
- `onValueChange?`: `(v: PlacedWidget[]) => void`
- `editing?`: `boolean`
- `defaultEditing?`: `boolean`, default `false`
- `onEditingChange?`: `(on: boolean) => void`
- `saveAs?`: `string`
- `cell?`: `number`, default `148`
- `title?`: `React.ReactNode`
- `actions?`: `React.ReactNode`
- `error?`: `unknown`. Whatever went wrong: a thrown error or a status number. It is turned into plain words and one next step.
- `loading?`: `boolean`. Draws the shape of what is coming, in the same place and size.
- `skeleton?`: `React.ReactNode`
- `onRetry?`: `() => void`
- `art?`: `React.ReactNode`. Your own drawing for when something broke, such as `<MomentArt>` from your world.

```tsx
const Harbour = ({ edit }: { edit?: boolean }) => <div style={{ height: '100%', overflow: 'auto', padding: 'calc(var(--sz-safe-t) + 20px) clamp(12px, 3cqi, 28px) 40px', background: 'var(--sz-bg)' }} tabIndex={0} role="region" aria-label="Harbour office"><WidgetBoard title="Harbour, Saturday" widgets={WIDGETS} defaultValue={START.map(x => ({ ...x }))} defaultEditing={edit} /></div>;
export function HarbourOffice() { return <Widths url="mole.harbour.no" height={700}>{form => <Harbour edit={form === 'tablet'} />}</Widths>; }
```
