# Layout

## Accordion (`accordion`)

Several topics on top of each other. People open the one they came for. The open answer steps out of the block, and the sign that opens it is another thing in every look: a cut plus, a bead that drops, a leaf that opens.. On a phone: Same shape, with taller rows. Works with one thumb.

Do: Write titles people can choose from without opening them. Open the most asked one to begin with.
Avoid: Hiding what most people need. Show it. One item on its own. Use a collapsible.

**Accordion** Questions and answers, one above the other. The open one steps away from the block.
- `type?`: `'single' \| 'multiple'`. shadcn's way of saying it. `multiple` does the same.
- `collapsible?`: `boolean`. Kept for shadcn code. The open item can always be closed.
- `value?`: `string \| string[]`. The open item, or items.
- `defaultValue?`: `string \| string[]`
- `onValueChange?`: `(value: string[]) => void`
- `look?`: `'cut' \| 'plain'`, default `'cut'`. `cut` pieces that move apart as they open, or `plain` rows with hairlines.

**AccordionTrigger**
- `icon?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `level?`: `2 \| 3 \| 4`, default `3`

```tsx
const FAQ = [
  { q: 'Can I change the date after booking?', a: 'Yes, up to 48 hours before you arrive, and it costs nothing. Open the booking, choose Change dates, and you will see the new price before you confirm.' },
  { q: 'When do I pay?', a: 'We hold 20% when you book and take the rest on the day you arrive. If the host has to cancel, all of it comes back within three working days.' },
  { q: 'Is there parking near the house?', a: 'There is one space in the courtyard, 2.1 metres high. For a van, use the car park on Rua do Almada, four minutes on foot, €9 a day.' },
  { q: 'Are dogs welcome?', a: 'One dog is fine. Tell the host in your first message and they will leave a bowl and a blanket out.' },
];
export function Questions() {
  return <div style={{ maxWidth: 560 }}><Accordion defaultValue="1">{FAQ.map((f, i) => <AccordionItem key={i} value={String(i)}><AccordionTrigger>{f.q}</AccordionTrigger><AccordionContent>{f.a}</AccordionContent></AccordionItem>)}</Accordion></div>;
}
```

## Card (`card`)

Holds one thing and what you can do with it. On a phone: Same shape, full width. Stacks keep the small gap between pieces.

Do: One subject per card. Use `CardStack` when cards belong together. One outline for the whole app: `forms={{ card: 'ticket' }}` on the provider.
Avoid: Cards inside cards.

**Card**
- `pad?`: `'none' \| 'sm' \| 'md' \| 'lg'`, default `'md'`
- `interactive?`: `boolean`
- `outline?`: `'plain' \| 'tab' \| 'ticket' \| 'stack' \| 'open' \| 'fold' \| 'marks' \| 'slip' \| 'hung'`

**CardStack** Cards cut from one block, with the finish's gap between them.
- `axis?`: `'x' \| 'y'`, default `'y'`

## Collapsible (`collapsible`)

Hides one part until someone asks for it. The text melts away at the exact line where it is cut.. On a phone: Same shape. `CollapsibleText` keeps long reviews short on a small screen.

Do: Say what is inside: "Show 3 fees", not "More". Use `CollapsibleText` for reviews and descriptions.
Avoid: Several in a column. Use an accordion.

**CollapsibleTrigger**
- `arrow?`: `boolean`

**CollapsibleText** Long text that shows its first lines, then the rest. The button only appears when there is more to read.
- `lines?`: `number`, default `3`
- `more?`: `string`, default `'Read more'`
- `less?`: `string`, default `'Show less'`
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`

```tsx
export function LongText() {
  return (
    <Card style={{ maxWidth: 460 }}><div style={{ display: 'flex', gap: 12, alignItems: 'center' }}><Avatar name="Tomas Berg" /><div><Text weight="strong">Tomas Berg</Text><Text size="sm" ink={2}>Stayed four nights in November 2026</Text></div></div>
      <CollapsibleText lines={3}><p>The house is quiet in a way I had forgotten houses could be. We arrived in the rain, and the stove was already warm, with a note telling us which wood burns slowly.</p><p>The kitchen has everything, including a good knife, which is rarer than it should be. The path to the beach takes twelve minutes, and the last part is steep, so bring real shoes.</p><p>We would come back tomorrow.</p></CollapsibleText></Card>
  );
}
```

## Ground (`ground`)

A part of the page that stands on any colour you like. Everything on it stays readable. The page has a colour of its own, taken from where the product lives.. On a phone: The same. Give it the full width of the screen.

Do: Take the colour from the place: the winter sky, the water, the felt of the table. `SnazProvider ground` for the whole page, `Ground` for one part of it. `material` for what it is made of: the rubber floor of a gym, the tiles of a kitchen. `clear` when it lies on a drawing of the same colour.
Avoid: Long texts on a middle red, orange or violet. White and black are both weak there, so keep it for a strip with a few large words. `groundFits("#d42a2a")` tells you. A different colour for every section. Two or three from one place are enough. Colours that only the brand book knows.

**Ground** A part of the page that stands on a colour of its own. Buttons, fields, lines and small print on it are worked out again, so nothing has to be fixed by hand.
- `colour`: `string`. Any hex colour, taken from the place this part of the page belongs to.
- `mode?`: `'light' \| 'dark' \| 'system'`. Left out, the colour decides whether it is light or dark.
- `as?`: `'div' \| 'section' \| 'header' \| 'footer' \| 'main' \| 'aside' \| 'nav'`, default `'div'`. The element it is: a footer, a section.
- `material?`: `'tiles' \| 'brushed' \| 'speckle' \| 'ribs' \| 'weave' \| 'boards' \| 'pegs' \| 'ruled'`. What this strip is made of: the floor, the counter, the wall of the place. It lies under everything and takes no room.
- `flecks?`: `string[]`
- `clear?`: `boolean`. Paint nothing. For parts that lie on a drawing or a photo of this colour.
- `brand?`: `string`. Any hex colour. Contrast is handled for you.

```tsx
const Row = ({ children }: { children: React.ReactNode }) => <div style={{ display: 'flex', flexWrap: 'wrap', gap: 10, alignItems: 'center' }}>{children}</div>;
const grid: React.CSSProperties = { display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(min(100%, 270px), 1fr))' };
const Scene = ({ colour, brand, title, line, children, go }: { colour: string; brand: string; title: string; line: string; go: string; children?: React.ReactNode }) => (
  <Ground colour={colour} brand={brand} style={{ minHeight: '100%', padding: 24, display: 'grid', gap: 16, alignContent: 'start' }}>
    <div><Heading level={3} size="xl">{title}</Heading><Text ink={2}>{line}</Text></div>{children}<Row><Button>{go}</Button><Button variant="plate">Not today</Button></Row>
  </Ground>
);
export function Places() {
  return (
    <div style={grid}>
      <Scene colour="#1d4d63" brand="#ff8a5c" title="Night swim" line="Water 4 degrees, 21:15" go="I am coming"><Field label="Towel for" hint="We bring the tea."><Input defaultValue="Ines" /></Field></Scene>
      <Scene colour="#f4c9b8" brand="#8c1c2c" title="First light" line="Bread from 5:40" go="Keep me two"><NumberField aria-label="Loaves" defaultValue={2} min={0} max={9} /></Scene>
      <Scene colour="#0e6b45" brand="#f2c14e" title="Table four" line="Free until 22:00" go="Take the table"><Row><Badge tone="good">Free</Badge><Badge tone="warn">New cloth</Badge></Row><Checkbox label="We bring our own cues" defaultChecked /></Scene>
      <Scene colour="#ffd23f" brand="#1b1b1b" title="Lost umbrellas" line="Eleven this week" go="That is mine"><Card><CardContent>A green one with a wooden duck. Found on tram 28.</CardContent></Card></Scene>
    </div>
  );
}
```

## Masonry (`masonry`)

A wall of pictures of every height, without gaps and in the right order. The keyboard and the screen reader follow the order you gave, not the columns. On a phone: Two columns.

Do: Ideas, looks, photos, recipes.
Avoid: Things people compare. Use a grid of equal cards.

**Masonry** Everything goes to the shortest column. The page keeps the order.
- `items`: `readonly T[]`
- `getKey`: `(item: T) => string`
- `children`: `(item: T, index: number) => React.ReactNode`
- `min?`: `number`, default `190`
- `gap?`: `number`, default `12`
- `ratio?`: `(item: T) => number`

```tsx
const wall = [['chair', 1.3, 'Reading corner, oak and wool'], ['citrus', 0.8, 'Winter citrus'], ['lake', 1.1, 'Cabin by the water'], ['cactus', 1.5, 'Hard to kill'], ['coffee', 1, 'Slow Sunday'], ['room', 0.75, 'A room for two'], ['glass', 1.4, 'Blown by hand'], ['dunes', 0.9, 'Colours of sand'], ['cat', 1.2, 'She lives here']] as const;
export function Ideas() { return <Masonry items={wall} getKey={x => x[0]} ratio={x => x[1] + 0.2}>{([id, r, words]) => <figure style={{ margin: 0 }}><img src={`/photos/${id}.jpg`} alt="" loading="lazy" style={{ aspectRatio: `1 / ${r}`, objectFit: 'cover' }} /><figcaption style={{ padding: '8px 4px 4px', fontWeight: 600, lineHeight: 1.3 }}>{words}</figcaption></figure>}</Masonry>; }
```

## Resizable (`resizable`)

Panels people can resize. The gap between them is the handle. The gap between two panels is the handle.. On a phone: Side by side panels go on top of each other, and the grip is always visible.

Do: Mail, editors and file browsers, where people know best how much room they need. Give it `saveAs`, so it is the same tomorrow.
Avoid: Pages people visit once. Choose good sizes for them.

**ResizablePanelGroup** Panels people can resize. The gap between two panels is the handle.
- `orientation?`: `'horizontal' \| 'vertical'`
- `direction?`: `'horizontal' \| 'vertical'`
- `stackOnPhone?`: `boolean`, default `true`. Side by side panels go on top of each other on phones.
- `saveAs?`: `string`. Remembers the sizes in this browser under this name.
- `onLayoutChange?`: `(sizes: number[]) => void`. Called with sizes in percent when a drag ends.
- `look?`: `'cut' \| 'plain'`, default `'cut'`. `cut` gives every panel a surface, with a gap between them. `plain` only divides the space.

**ResizablePanel**
- `defaultSize?`: `Size`. Percent of the space, or a text such as `240px`.
- `minSize?`: `Size`, default `10`
- `maxSize?`: `Size`, default `100`
- `collapsible?`: `boolean`. Snaps shut when squeezed past half its smallest size.
- `collapsedSize?`: `Size`, default `0`
- `onCollapse?`: `() => void`
- `onExpand?`: `() => void`

**ResizableHandle**
- `withHandle?`: `boolean`

```tsx
const MAIL = [['Salma Haddad', 'Seat map for the 14th', '09:41', 'The hall gave us two more rows. I moved the choir to the left side, so the piano can stay where it is. Could you look at row F before noon? The printer wants the file today.'], ['Tomas Berg', 'Tuner is booked', '08:20', 'He comes on Friday at 11. Please leave the side door open.'], ['Lin Wei', 'Photos from last night', 'Fri', 'The ones from the balcony are the best. 48 in total.'], ['Kwame Mensah', 'Invoice 2041', 'Thu', 'Paid this morning, thank you for waiting.']] as const;
export function Mail() {
  const [at, set] = React.useState(0), m = MAIL[at]!;
  return (
    <div style={{ height: 460, maxWidth: 860 }}><ResizablePanelGroup><ResizablePanel defaultSize={38} minSize={26} collapsible><ScrollArea style={{ height: '100%' }}><List look="plain" label="Inbox">{MAIL.map((x, i) => <ListRow key={x[1]} leading={<Avatar name={x[0]} />} title={x[0]} subtitle={x[1]} meta={x[2]} current={i === at} onClick={() => set(i)} />)}</List></ScrollArea></ResizablePanel>
      <ResizableHandle withHandle aria-label="Resize the inbox" />
      <ResizablePanel defaultSize={62} minSize={35}><ScrollArea style={{ height: '100%' }}><article style={{ padding: 24, display: 'grid', gap: 14, maxWidth: 520 }}><Heading level={3}>{m[1]}</Heading><Text size="sm" ink={2}>{m[0]}, {m[2]}</Text><Text>{m[3]}</Text></article></ScrollArea></ResizablePanel></ResizablePanelGroup></div>
  );
}
```

## Scroll area (`scroll-area`)

Scrolls inside the page, with edges that fade only when there is more to see. An edge melts only where there is more to see.. On a phone: Uses the phone's own scrolling. The bar stays out of the way and the fade does the talking.

Do: Give it a height and a `label`. Add `arrows` to rows that scroll sideways, for people with a mouse.
Avoid: Scrolling inside scrolling in the same direction.

**ScrollArea** Scrolls inside the page. The edges only fade when something is hidden there.
- `orientation?`: `'vertical' \| 'horizontal' \| 'both'`, default `'vertical'`
- `fade?`: `boolean \| number`, default `true`. Softens an edge only while there is more behind it. A number sets the size in pixels.
- `scrollbar?`: `'auto' \| 'always' \| 'never'`, default `'auto'`. `auto` shows it while scrolling or on hover.
- `arrows?`: `boolean`. Buttons at the sides for people with a mouse. For rows that scroll sideways.
- `snap?`: `boolean`. Stops each time at the start of a child.
- `label?`: `string`. Read by screen readers. Also lets the keyboard scroll it.
- `viewportRef?`: `React.Ref<HTMLDivElement>`
- `viewportClassName?`: `string`. Class for the part that scrolls.

```tsx
const PEOPLE = ['Asha Rai', 'Ines Duarte', 'Kwame Mensah', 'Lin Wei', 'Mateus Oliveira', 'Salma Haddad', 'Tomas Berg', 'Yuki Tanaka', 'Noor Aziz', 'Piotr Zielinski', 'Rosa Ferreira', 'Sven Lindqvist'];
export function People() { return <Card pad="none" style={{ maxWidth: 380 }}><ScrollArea label="People" style={{ height: 300 }}><List look="plain" label="People">{PEOPLE.map((p, i) => <ListRow key={p} leading={<Avatar name={p} />} title={p} subtitle={['Design', 'Site', 'Accounts', 'Structures'][i % 4]} onClick={() => {}} />)}</List></ScrollArea></Card>; }
```

## Separator (`separator`)

A thin line between two things. As thin as the cut between the other parts, in every finish.. On a phone: The same on every screen.

Do: Between groups that sit close together. With a word in it, for two ways to do the same thing. Upright, between short facts in a row.
Avoid: Between every row of a list. Use Card stack. Where space alone would do.

**Separator**
- `orientation?`: `'horizontal' \| 'vertical'`, default `'horizontal'`

```tsx
export function Recipe() {
  return (
    <div style={{ maxWidth: 420, marginInline: 'auto', display: 'grid', gap: 16 }}>
      <div><Heading size="xl">Lemon soup for a cold day</Heading><Text ink={2}>From Rana Haddad, Beirut</Text></div><Separator />
      <div style={{ display: 'flex', alignItems: 'center', height: 42 }}>{[['35 min', 'Time'], ['4 people', 'Serves'], ['€6.20', 'Costs']].map(([v, k], i) => <React.Fragment key={k}>{i > 0 && <Separator orientation="vertical" style={{ marginInline: 18 }} />}<div><Text weight="medium" num>{v}</Text><Text size="sm" ink={2}>{k}</Text></div></React.Fragment>)}</div><Separator />
      <Text>Soften two onions in butter. Add the rice, one litre of stock and a bay leaf, and leave it alone for twenty minutes. Stir in the juice of two lemons at the very end.</Text>
    </div>
  );
}
```
