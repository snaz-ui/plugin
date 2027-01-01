# Navigation

## App header (`app-header`)

The top of a phone screen: a title, a way back and one or two actions. The big title sinks behind the bar and comes up small inside it, under your finger.. On a phone: Made for phones. The big title folds into the bar as you scroll and stays clear of the clock and the camera.

Do: `large` on the first screen of a section. Small titles on the screens after it. Up to two actions. Put the rest in a menu.
Avoid: Web pages. Use Navbar. Long titles. They are cut after one line.

**AppHeader** The top of a phone screen. Put it first inside whatever scrolls.
- `title`: `React.ReactNode`
- `subtitle?`: `React.ReactNode`
- `large?`: `boolean`. Starts big and folds into the bar as you scroll. For the first screen of a section, not for the ones after it.
- `onBack?`: `() => void`. Shows a way back.
- `backLabel?`: `string`
- `start?`: `React.ReactNode`. Left side, when there is no way back. An avatar or a menu button.
- `actions?`: `React.ReactNode`
- `search?`: `React.ReactNode`. A search field under the title.
- `pinSearch?`: `boolean`
- `children?`: `React.ReactNode`

```tsx
const Inbox = () => <div style={{ padding: '4px 16px 40px' }}><CardStack>{MAIL.map(([n, s, t, w, unread]) => <Card key={n} pad="sm"><div style={{ display: 'flex', gap: 12 }}><Avatar name={n} /><div style={{ flex: 1, minWidth: 0 }}><div style={{ display: 'flex', alignItems: 'baseline', gap: 8 }}><Text weight="medium" clamp={1} style={{ flex: 1 }}>{n}</Text><Text size="xs" ink={2} num>{w}</Text></div><div style={{ display: 'flex', alignItems: 'center', gap: 6 }}><Text size="sm" clamp={1} style={{ flex: 1 }}>{s}</Text>{unread && <Badge tone="accent" variant="solid" size="sm">New</Badge>}</div><Text size="sm" ink={2} clamp={1}>{t}</Text></div></div></Card>)}</CardStack></div>;
const Pair = ({ children }: { children: React.ReactNode }) => <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(min(100%, 330px), 1fr))', gap: 32 }}>{children}</div>;
export function Inboxes() {
  return (
    <Pair>
      <Device bleed height={680}><AppHeader large title="Inbox" subtitle="2 new, 41 in all" start={<Avatar name="Asha Rai" size="sm" />} actions={<><IconButton label="Filter"><SlidersHorizontal /></IconButton><IconButton label="Write"><Pencil /></IconButton></>} search={<Input type="search" aria-label="Search mail" placeholder="Search mail" start={<Search />} clearable />} /><Inbox /></Device>
      <Device bleed height={680} mode="dark"><AppHeader large pinSearch title="Inbox" subtitle="2 new, 41 in all" start={<Avatar name="Asha Rai" size="sm" />} actions={<IconButton label="Write"><Pencil /></IconButton>} search={<Input type="search" aria-label="Search mail" placeholder="Search mail" start={<Search />} clearable />} /><Inbox /></Device>
    </Pair>
  );
}
```

## Ask nav (`ask-nav`)

A menu you can type into. It finds pages, does things and answers short questions. Type where you want to go, and the links that do not fit fold away.. On a phone: The field floats above the thumb and the best result is the one closest to it.

Do: Sites where people arrive with a question: towns, schools, clinics, help pages. `words` for what people say in place of your word. `ask` for opening hours, prices and other short facts.
Avoid: Hiding the main links behind it. They stay in the bar. Pretending to know. Return nothing and it says so.

**AskNav** A menu you can type into. The links stay in the bar, the ones that do not fit fold away while you type, and Enter goes to the best one.
- `brand`: `React.ReactNode`
- `brandHref?`: `string`, default `'#'`
- `links`: `AskLink[]`
- `main?`: `number`, default `4`
- `actions?`: `AskAction[]`, default `[]`
- `ask?`: `(question: string) => React.ReactNode \| Promise<React.ReactNode>`. Answers a question. Return nothing if you do not know. It may take a moment.
- `action?`: `React.ReactNode`
- `placeholder?`: `string`, default `'Where to?'`
- `noneText?`: `(q: string) => React.ReactNode`, default `q => <>Nothing here is called “{q}”.</>`
- `label?`: `string`, default `'Main'`

```tsx
const stay = (e: React.MouseEvent) => { if ((e.target as Element).closest('a')) e.preventDefault(); };
function Pool({ said, set }: { said: string; set: (s: string) => void }) { return <AskNav brand="Badhuis" links={LINKS} ask={answer} action={<Button>Buy a ticket</Button>} actions={[{ label: 'Call the desk', text: '020 555 01 34', words: 'phone telephone contact', run: () => set('Calling 020 555 01 34') }, { label: 'Save a lane for tonight', text: 'Two are free', words: 'book reserve swim', run: () => set('Lane 3 is yours at 19.30') }]} data-said={said || undefined} />; }
const Page = ({ said }: { said: string }) => <div style={{ padding: 'clamp(24px, 6%, 60px) clamp(16px, 3vw, 40px)' }}><Heading level={2} size="4xl" style={{ maxWidth: '9em' }}>The water is 26 degrees</Heading><Text size="lg" ink={2} style={{ marginBlockStart: 12 }} role="status">{said || 'Lanes until six, families until eight.'}</Text></div>;
export function PublicPool() { const [s, set] = React.useState(''); return <div onClickCapture={stay} style={{ height: 560, borderRadius: 'var(--sz-r-card)', overflow: 'clip', position: 'relative', transform: 'translateZ(0)', border: '1px solid var(--sz-line)', background: 'var(--sz-bg)' }}><Pool said={s} set={set} /><Page said={s} /></div>; }
```

## Breadcrumb (`breadcrumb`)

Shows where this page sits, and the way back up. A path cut on the slant. It folds its own middle when it no longer fits.. On a phone: Only the page above stays, as a way back. A whole path is too long for a phone.

Do: Three levels or more. The same words as the titles of those pages. `items` folds the middle into a menu when space runs out.
Avoid: Apps with one or two levels. Showing the steps of a task. Use Steps.

**Breadcrumb** Where this page sits. On a phone it is one way back, to the page above.
- `items?`: `BreadcrumbEntry[]`
- `separator?`: `React.ReactNode`

**BreadcrumbLink**
- `asChild?`: `boolean`
- `render?`: `useRender.RenderProp`

```tsx
const PATH = [{ label: 'Studio Okafor', href: '#home', icon: <House /> }, { label: 'Projects', href: '#projects' }, { label: 'Harbour library', href: '#library' }, { label: 'Drawings', href: '#drawings' }, { label: 'Level 2, reading room' }];
export function PageHeader() {
  return <div style={{ display: 'grid', gap: 10 }}><Breadcrumb items={PATH} /><div style={{ display: 'flex', alignItems: 'center', flexWrap: 'wrap', gap: '8px 12px' }}><Heading size="xl">Level 2, reading room</Heading><Badge tone="good">Approved</Badge></div><Text ink={2} size="sm">Revision F, drawn by Ngozi Okafor on 19 December.</Text></div>;
}
```

## Category rail (`category-rail`)

A row of kinds, each with a small picture, to look through a long page of things. The line under the chosen one stretches towards the next while you go. On a phone: Slides under the thumb and brings the chosen one to the middle.

Do: Kinds of homes, dishes or shops above the results.
Avoid: Parts of one page. Use Tabs.

**CategoryRail** Pick one kind. The rest of the page follows.
- `categories`: `readonly Category[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `label`: `string`
- `look?`: `'line' \| 'pill'`, default `'line'`

```tsx
export function Homes() { return <CategoryRail label="Kind of home" defaultValue="lake" categories={[{ value: 'cabin', label: 'Cabins', icon: <House /> }, { value: 'lake', label: 'By the lake', icon: <Waves /> }, { value: 'tent', label: 'Camping', icon: <TentTree />, tag: 'New' }, { value: 'boat', label: 'Boats', icon: <Sailboat /> }, { value: 'peak', label: 'Mountains', icon: <Mountain /> }, { value: 'castle', label: 'Castles', icon: <Castle /> }, { value: 'city', label: 'City', icon: <Building2 /> }, { value: 'wood', label: 'Forest', icon: <Trees /> }]} />; }
```

## Corner nav (`corner-nav`)

Four words in four corners, and nothing in front of the work. The four corners are cut out of the page, and each one holds one thing.. On a phone: The lower two corners are where the thumbs already are. A corner opens over the whole width.

Do: Portfolios, galleries, photographers, one-person studios. Two links and two corners that open, or fewer. Put what people do most in the lower corners.
Avoid: Long names. A corner fits two words. Sites with a cart, a search and an account.

**CornerNav** The four corners are cut out of the page, and each holds one thing. Open one, and the cut grows over the page from there.
- `corners`: `Partial<Record<NavCorner, CornerItem>>`
- `open?`: `NavCorner \| null`
- `onOpenChange?`: `(open: NavCorner \| null) => void`
- `label?`: `string`, default `'Main'`

```tsx
const CORNERS: CornerNavProps['corners'] = {
  'top-start': { label: 'Ines Vargas', href: '#top' }, 'top-end': { label: 'Work', links: [{ label: 'Salt', href: '#salt', text: '2026', current: true }, { label: 'Night bus', href: '#bus', text: '2025' }, { label: 'My father’s chairs', href: '#chairs', text: '2024' }, { label: 'Glass', href: '#glass', text: '2022' }, { label: 'Every cat on Rua das Flores', href: '#cats', text: '2021' }] },
  'bottom-start': { label: 'About', content: <><Text size="lg">I take pictures of things that are about to stop being used. Born in Setúbal, working from a former cannery in Porto.</Text><Text size="lg" style={{ marginBlockStart: 14 }}>Prints are made by hand in editions of nine.</Text></> },
  'bottom-end': { label: 'Write to me', content: <><Text size="lg">I answer on Mondays.</Text><Text size="lg" style={{ marginBlockStart: 12 }}><Link href="mailto:ines@example.com">ines@example.com</Link></Text></> } };
const stay = (e: React.MouseEvent) => { if ((e.target as Element).closest('a')) e.preventDefault(); };
export function Portfolio() { return <div onClickCapture={stay} style={{ position: 'relative', height: 560, overflow: 'clip', transform: 'translateZ(0)', background: 'url(./photos/dunes.jpg) center / cover', boxShadow: '0 0 0 10px var(--sz-bg)' }}><CornerNav corners={CORNERS} /></div>; }
```

## Cut menu (`cut-menu`)

A menu that takes the whole screen, with a picture for each page. The page is cut into strips, and every strip is another page.. On a phone: The strips lie down, one above the other, each as tall as a thumb is wide.

Do: Restaurants, hotels, studios, museums, bands. Three to seven pages with a strong picture each. The rest become a list in the last strip.
Avoid: Shops with hundreds of pages. Use `MegaMenu`. Tools people use all day.

**CutMenu** A menu that cuts the page into strips. The cuts run down the page, then open, and every strip is a page with its own picture.
- `brand`: `React.ReactNode`
- `brandHref?`: `string`, default `'#'`
- `links`: `CutLink[]`
- `max?`: `number`, default `6`
- `restTitle?`: `string`, default `'Also here'`
- `action?`: `React.ReactNode`
- `over?`: `boolean`
- `menuLabel?`: `string`, default `'Menu'`
- `closeLabel?`: `string`, default `'Close'`

```tsx
const LINKS: CutLink[] = [{ label: 'Rooms', href: '#rooms', text: 'Fourteen, and no two alike', media: pic('room') }, { label: 'Kitchen', href: '#kitchen', text: 'Open from noon, closed on Mondays', media: pic('citrus') }, { label: 'Bar', href: '#bar', text: 'Ask for the one with quince', media: pic('bottle') }, { label: 'Stage', href: '#stage', text: 'Something plays every Thursday', media: pic('stage') }, { label: 'Find us', href: '#find', text: 'Seven minutes from the station' }];
const stay = (e: React.MouseEvent) => { if ((e.target as Element).closest('a')) e.preventDefault(); };
export function Hotel() { return <div onClickCapture={stay} style={{ height: 520, borderRadius: 'var(--sz-r-card)', overflow: 'clip', background: 'url(./photos/lights.jpg) center / cover' }}><CutMenu over brand="Hotel Lanterne" links={LINKS} action={<Button>Book a room</Button>} /></div>; }
```

## Dock (`dock`)

A row of icons that swells under the pointer. The far icons shrink to make room for the near ones, so it never runs off the screen.. On a phone: Slide a finger along it to see the names, and let go on the one you want. A light tick marks each icon.

Do: Creative tools, launchers and portfolios. Four to nine icons people already know.
Avoid: The main navigation of a serious app. Use Sidebar or Tab bar. Icons that need their name to be understood.

**Dock** A row of icons that swells under the pointer. On a phone, slide a finger along it and let go.
- `label?`: `string`, default `'Dock'`
- `magnify?`: `number`, default `1.65`
- `reach?`: `number`, default `150`

**DockItem** One icon. Put an svg or a picture inside.
- `label`: `string`
- `active?`: `boolean`
- `badge?`: `React.ReactNode`
- `href?`: `string`
- `render?`: `useRender.RenderProp`
- `ref?`: `React.Ref<HTMLElement>`

```tsx
const tile = (hue: number, I: React.ElementType, light = 0.62) => <span style={{ width: '100%', height: '100%', display: 'grid', placeItems: 'center', color: '#fff', background: `linear-gradient(170deg, oklch(${light + 0.1} .15 ${hue}), oklch(${light - 0.07} .17 ${hue + 12}))` }}><I style={{ width: '54%', height: '54%', strokeWidth: 1.8 }} /></span>;
const APPS = [['Files', 245, FolderOpen], ['Notes', 78, NotebookPen], ['Calendar', 22, CalendarDays], ['Messages', 148, MessageCircle, 3], ['Music', 4, Music], ['Camera', 265, Camera]] as const;
export function Desktop() {
  const [open, setOpen] = React.useState<string[]>(['Files', 'Music']), Pic = ({ src }: { src: string }) => <img src={`./photos/${src}.jpg`} alt="" draggable={false} />;
  return (
    <div style={{ position: 'relative', height: 380, borderRadius: 'var(--sz-r-card)', overflow: 'clip', display: 'grid', placeItems: 'end center', paddingBottom: 18, containerType: 'inline-size' }}>
      <img src="./photos/dunes.jpg" alt="" style={{ position: 'absolute', inset: 0, width: '100%', height: '100%', objectFit: 'cover' }} />
      <Dock>{APPS.slice(0, 5).map(([n, h, I, b]) => <DockItem key={n} label={n} active={open.includes(n)} badge={b} onClick={() => setOpen(o => o.includes(n) ? o : [...o, n])}>{tile(h, I)}</DockItem>)}<DockSeparator /><DockItem label="Lake, October"><Pic src="lake" /></DockItem></Dock>
    </div>
  );
}
```

## Floating button (`fab`)

One main action that is always near the thumb. The button grows into one block, then the cuts open between the choices.. On a phone: Sits above the home bar and the tab bar. The words fold away while people read down.

Do: The one thing people come to a screen to make. Two to five choices when it opens a set.
Avoid: More than one on a screen. Actions that remove something. Wide web pages with room for a normal button.

**Fab** The one thing people come to a screen to make: a message, a photo, a trip.
- `label`: `string`. What it does, in one or two words. Shown when `extended`, read out always.
- `icon?`: `React.ReactNode`
- `extended?`: `boolean`
- `children?`: `React.ReactNode`. `FabAction`s. With them the button opens a small set of choices instead of doing one thing.
- `placement?`: `'corner' \| 'center' \| 'inline'`, default `'corner'`. Stays in the corner of the screen. `inline` leaves the place to you.
- `lift?`: `number`, default `0`
- `tone?`: `'accent' \| 'neutral'`, default `'accent'`
- `size?`: `'md' \| 'lg'`, default `'md'`
- `onOpenChange?`: `(open: boolean) => void`

**FabAction** One choice: a piece cut from the button's own block.
- `icon`: `React.ReactNode`
- `label`: `string`. Overrides the text used for keyboard text navigation and filtering. Falls back to the rendered text when not provided.

```tsx
const List = () => <div style={{ padding: 'calc(var(--sz-safe-t) + 14px) 14px 120px' }}><Heading size="2xl" style={{ padding: '6px 6px 14px' }}>Notes</Heading><CardStack>{NOTES.map(([n, t, d]) => <Card key={n} pad="sm"><div style={{ display: 'flex', gap: 12, alignItems: 'center' }}><Avatar name={n!} /><div style={{ minWidth: 0 }}><Text weight="medium" clamp={1}>{t}</Text><Text size="sm" ink={2} clamp={1}>{d}</Text></div></div></Card>)}</CardStack></div>;
export function Phones() {
  return <div style={{ display: 'flex', flexWrap: 'wrap', gap: 28, justifyContent: 'center' }}><Device bleed height={600}><List /><Fab label="New"><FabAction icon={<PencilLine />} label="Note" /><FabAction icon={<Camera />} label="Photo" /><FabAction icon={<Mic />} label="Recording" /></Fab></Device><Device bleed height={600} mode="dark"><List /><Fab extended icon={<PencilLine />} label="Write a note" /></Device></div>;
}
```

## Island nav (`island-nav`)

One floating piece that says where you are on the page, and opens the rest. A small piece that fills up as you read, and grows into the menu.. On a phone: It floats above the thumb. Going down hides the button, going up brings it back.

Do: Long pages with four to ten parts. In place of a bar at the top, when the first screen is a picture. `away` for links to other pages.
Avoid: Together with a tab bar at the bottom. Pages shorter than two screens.

**IslandNav** A small piece that floats over the page. It fills up as you read, names the part you are in, and grows into the menu.
- `links`: `IslandLink[]`. Parts of this page (`#id`) and other pages. The parts say where you are.
- `brand`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `place?`: `'bottom' \| 'top'`, default `'bottom'`
- `scroller?`: `React.RefObject<HTMLElement \| null>`. The box that scrolls. If left out, the nearest one around it, or the window.
- `open?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `label?`: `string`, default `'Page'`

```tsx
function House({ place }: { place?: 'bottom' | 'top' }) {
  const box = React.useRef<HTMLDivElement>(null);
  return <div style={{ position: 'relative', height: '100%', transform: 'translateZ(0)', background: 'var(--sz-bg)', overflow: 'hidden' }}><div ref={box} tabIndex={0} role="group" aria-label="Example page" style={{ height: '100%', overflowY: 'auto', overscrollBehavior: 'contain' }}>
    <div style={{ padding: '74px 24px 34px' }}><Heading level={2} size="3xl">Saltholmen</Heading></div>
    {PARTS.map(([l, t, x, p], i) => <section key={l} id={`isl-${i}`} style={{ minHeight: 420, display: 'grid', alignContent: 'start', gap: 12 }}>{p && <img src={`./photos/${p}.jpg`} alt="" style={{ width: '100%', height: 260, objectFit: 'cover' }} />}<div style={{ padding: '10px 24px 40px', maxWidth: 560 }}><Heading level={3} size="2xl">{t}</Heading><Text ink={2} size="lg" style={{ marginBlockStart: 8 }}>{x}</Text></div></section>)}<div style={{ height: 90 }} /></div>
    <IslandNav links={LINKS} brand="Saltholmen" place={place} scroller={box} action={<Button>Stay the night</Button>} onClickCapture={e => { if ((e.target as Element).closest('a[href="#letters"], a[href="#way"]')) e.preventDefault(); }} /></div>;
}
export function OnPhones() { return <Device height={760} bleed><House /></Device>; }
```

## Link (`link`)

Takes you to another page. The arrow leaves in the direction you are going, and a new one arrives behind it.. On a phone: Same shape. A link on its own line gets a 44px place to tap.

Do: Say where it goes: "See all 24 orders", not "Click here". `standalone` for a link on its own line. Wrap your router’s link with `render`.
Avoid: Starting something. Use a Button. A new tab, unless people would lose their work.

**Link** Goes somewhere. If it does something instead, use a Button.
- `variant?`: `'inline' \| 'standalone' \| 'quiet'`. `inline` sits in a sentence. `standalone` is on its own line and has an arrow that moves. `quiet` shows its line only when you point at it, for footers and lists.
- `tone?`: `'accent' \| 'neutral' \| 'bad'`
- `external?`: `boolean`
- `render?`: `useRender.RenderProp`. Your router's link: `render={<NextLink href="/pricing" />}`.
- `asChild?`: `boolean`

```tsx
export function InText() {
  return (
    <div style={{ maxWidth: 520, display: 'grid', gap: 14 }}>
      <Text>Your parcel left Rotterdam on 24 December and should reach Porto by Tuesday. You can <Link href="#track">follow it on the map</Link>, <Link href="#pickup">change the pick-up point</Link>, or read how <Link href="https://www.postnl.nl" external>PostNL</Link> handles the holidays.</Text>
      <Link variant="standalone" href="#orders">See all 24 orders</Link>
    </div>
  );
}
```

## Mega menu (`mega-menu`)

A large panel with pictures and links, under the whole bar. One panel for every word. The cuts slide, and the same pieces become other pieces.. On a phone: The words fill the page. The one you tap travels up and becomes the title of what is inside it.

Do: Shops and large sites, with ten to sixty pages. A different set of pieces for each word, so people know where they are. `all` for the page that lists everything.
Avoid: Five links. Use `Navbar`. More than four pieces beside each other.

**MegaMenu** One panel under the whole bar. Moving to another word does not swap it: the cuts slide, and the same pieces become other pieces.
- `brand`: `React.ReactNode`
- `brandHref?`: `string`, default `'#'`
- `items`: `MegaItem[]`
- `action?`: `React.ReactNode`
- `over?`: `boolean`
- `label?`: `string`, default `'Main'`
- `menuLabel?`: `string`, default `'Menu'`

## Nav stack (`nav-stack`)

Opens screens one on top of another, the way phone apps do. The title you leave becomes the back button, and follows your finger home.. On a phone: New screens slide in from the side. Swipe from the edge to go back; let go halfway and it follows your speed. With more room, the list stays beside the detail.

Do: Lists that open into details: mail, chats, settings. Keep `path` in the address bar so links and the back button work.
Avoid: Steps of one task. Use Steps in a sheet. Places on the same level. Use Tab bar.

**NavStack** Screens that slide in from the side and can be swiped away, the way phone apps do it.
- `path?`: `string[]`. The screens from the first to the one on top. Keep it in the address bar and links work by themselves.
- `defaultPath?`: `string[]`, default `['home']`
- `onPathChange?`: `(path: string[]) => void`
- `screen`: `(id: string) => NavScreen`. Gives the title and content for an id.
- `split?`: `'auto' \| boolean`, default `'auto'`. `auto` puts the first screen beside the rest when there is room.
- `empty?`: `React.ReactNode`
- `swipe?`: `'edge' \| 'anywhere' \| false`, default `'edge'`. Where a swipe back may start.

**NavStackLink** A row or button that opens a screen.
- `to`: `string`

```tsx
const screen = (id: string): NavScreen => {
  if (id === 'chats') return { title: 'Chats', content: <List />, actions: <IconButton label="New chat"><Pencil /></IconButton> }; const [who, more] = id.split('/'), c = CHATS[who!]!;
  return more ? { title: 'About', content: <About c={c} /> } : { title: c.name.split(' ')[0]!, content: <Talk id={id} c={c} />, actions: <IconButton label={`Call ${c.name}`}><Phone /></IconButton>, footer: <Input aria-label="Message" placeholder={`Message ${c.name.split(' ')[0]}`} end={<IconButton label="Send" size="sm" variant="solid"><ArrowUp /></IconButton>} /> };
};
export function Chats() { return <Device bleed height={660}><NavStack defaultPath={['chats']} screen={screen} /></Device>; }
```

## Navbar (`navbar`)

The bar at the top of a website. One list of links. It becomes a menu the moment it stops fitting, not at a fixed width.. On a phone: The links become a menu that covers the page, with large words and the buttons near the thumb. The most important button stays in the bar.

Do: Every page of a website. One solid button at most. It is the one that stays on phones. `hideOnScroll` for long reading.
Avoid: Apps people work in all day. Use Sidebar. Phone apps. Use App header and Tab bar.

**Navbar** The bar at the top of a website. Turns its links into a menu when they no longer fit, whatever the screen.
- `brand`: `React.ReactNode`. Your logo, already wrapped in a link to the first page.
- `links?`: `NavbarLink[]`, default `[]`
- `actions?`: `React.ReactNode`. Buttons at the end. When there is little room the last one stays, and all of them wait in the menu.
- `menuEnd?`: `React.ReactNode`. Shown at the bottom of the phone menu: language, address, social links.
- `floating?`: `boolean`. A bar that floats with a gap around it.
- `hideOnScroll?`: `boolean`
- `align?`: `'start' \| 'center'`, default `'center'`
- `linkAs?`: `React.ElementType`. Your router's link. Gets `href`, `className` and `children`.

## Navigation menu (`navigation-menu`)

Words in a row that open one shared panel. One panel that changes shape and walks along under the words.. On a phone: The row can be swiped sideways. The panel rises from the bottom and can be pulled down.

Do: Websites with more pages than fit in one row. A picture for the one page most people want. Two to five words in the row.
Avoid: Commands such as Copy and Delete. Use Menubar or Dropdown menu. Switching views on one page. Use Tabs.

**NavigationMenu** Site navigation with one panel that changes shape and place as you move between words. On a phone it rises from the bottom.
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(value: string \| null) => void`
- `align?`: `'start' \| 'center' \| 'end'`, default `'center'`
- `sideOffset?`: `number`, default `10`
- `viewport?`: `boolean`

**NavigationMenuLink**
- `icon?`: `React.ReactNode`
- `title?`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `active?`: `boolean`. Whether the link is the currently active page.
- `asChild?`: `boolean`

## Page dots (`page-dots`)

Shows which page of a short row you are on. Hold it and slide. The dots at the ends shrink to say there is more.. On a phone: Tap a dot, or slide a finger along them to move quickly. The place to touch is 44px tall.

Do: Photos, onboarding and cards people swipe. `capsule` when it sits on a picture.
Avoid: Long lists. Use Pagination. As the only way to move. People should also be able to swipe or press arrows.

**PageDots** Where you are in a short row of pages. Tap a dot, or slide along them.
- `count`: `number`
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(value: number) => void`
- `max?`: `number`, default `7`. Dots shown at once. Longer lists shrink at the ends.
- `variant?`: `'plain' \| 'capsule'`, default `'plain'`. `capsule` sits on photos.
- `label?`: `(value: number, count: number) => string`, default `(v, n) => `Page ${v + 1} of ${n}``

```tsx
const SHOTS: [string, string][] = [['lake', 'Lago di Braies, first light'], ['dunes', 'Merzouga, late afternoon'], ['cactus', 'Jardin Majorelle'], ['stage', 'Primavera, Friday night'], ['coffee', 'Hafen Coffee, table six'], ['lights', 'Osaka, after the rain'], ['citrus', 'Mercado do Bolhão'], ['stars', 'Atacama, 3 in the morning'], ['room', 'The flat on Rua da Rosa']];
export function OnPhotos() {
  const [i, set] = React.useState(0), from = React.useRef(0);
  return (
    <figure style={{ margin: 0, maxWidth: 560 }}>
      <div style={{ position: 'relative', aspectRatio: '4 / 3', overflow: 'clip', borderRadius: 'var(--sz-r-card)', cornerShape: 'var(--sz-corner)' } as React.CSSProperties} onPointerDown={e => { from.current = e.clientX; }}>
        {SHOTS.map(([f, t], n) => <img key={f} src={`./photos/${f}.jpg`} alt={n === i ? t : ''} style={{ position: 'absolute', inset: 0, width: '100%', height: '100%', objectFit: 'cover', opacity: n === i ? 1 : 0, scale: n === i ? '1' : '1.05', transition: 'opacity .3s linear, scale var(--sz-dur-enter) var(--sz-ease-enter)' }} />)}
        <div style={{ position: 'absolute', insetInline: 0, bottom: 14, display: 'flex', justifyContent: 'center' }}><PageDots variant="capsule" count={SHOTS.length} value={i} onValueChange={set} label={(v, n) => `Photo ${v + 1} of ${n}: ${SHOTS[v]![1]}`} /></div>
      </div>
      <figcaption style={{ display: 'flex', justifyContent: 'space-between', marginTop: 12 }}><Text size="sm" weight="medium">{SHOTS[i]![1]}</Text><Text size="sm" ink={2} num>{i + 1} of {SHOTS.length}</Text></figcaption>
    </figure>
  );
}
```

## Pagination (`pagination`)

Moves through a long list one page at a time. One marker goes from number to number in the way of the look, and it all turns into a picker when space runs out.. On a phone: Becomes two big buttons with "Page 4 of 28" between them. Tap that to pick any page. For feeds, `PaginationMore` adds to the list instead.

Do: Tables and search results people come back to. `PaginationMore` for feeds and phone apps. Give `href` when each page has its own address.
Avoid: Fewer than two pages. Endless scrolling when there is something in the footer.

**Pagination** Moves through a long list one page at a time. On a phone it becomes two big buttons and a picker.
- `count?`: `number`. How many pages there are. Give this and the numbers draw themselves.
- `page?`: `number`
- `defaultPage?`: `number`, default `1`
- `onPageChange?`: `(page: number) => void`
- `around?`: `number`, default `1`. Neighbours shown on each side of the current page.
- `href?`: `(page: number) => string`

**PaginationLink**
- `isActive?`: `boolean`
- `href?`: `string`
- `variant?`: `ButtonProps['variant']`
- `ref?`: `React.Ref<HTMLElement>`
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `asChild?`: `boolean`

**PaginationMore** For phones and feeds: adds to the list instead of replacing it, so people keep their place.
- `shown`: `number`
- `total`: `number`
- `step?`: `number`, default `20`
- `onMore`: `() => void`
- `loading?`: `boolean`
- `noun?`: `string`, default `'results'`

**PaginationPrevious**
- `isActive?`: `boolean`
- `href?`: `string`
- `variant?`: `ButtonProps['variant']`
- `ref?`: `React.Ref<HTMLElement>`
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `asChild?`: `boolean`
- `text?`: `string`

**PaginationNext**
- `isActive?`: `boolean`
- `href?`: `string`
- `variant?`: `ButtonProps['variant']`
- `ref?`: `React.Ref<HTMLElement>`
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `asChild?`: `boolean`
- `text?`: `string`

```tsx
function Row({ i }: { i: number }) { const o = order(i); return <Card pad="sm"><div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><Avatar name={o.who} size="sm" /><div style={{ flex: 1, minWidth: 0 }}><Text size="sm" weight="medium" clamp={1}>{o.who}</Text><Text size="xs" ink={2} num>No. {o.id}, {o.city}</Text></div>{o.late && <Badge tone="warn">Late</Badge>}<Text size="sm" num weight="medium">${o.sum}</Text></div></Card>; }
export function Orders() {
  const [p, set] = React.useState(4);
  return <div style={{ maxWidth: 560, display: 'grid', gap: 16 }}><CardStack>{[0, 1, 2, 3].map(n => <Row key={n} i={(p - 1) * 4 + n} />)}</CardStack><Pagination count={28} page={p} onPageChange={set} /></div>;
}
```

## Pick up (`pick-up`)

Go on where you stopped: the last thing large, the others beside it. Every card says what is left, not what is done. On a phone: Slides under the thumb.

Do: Courses, books, films, drafts, orders not finished.
Avoid: Things never started. Use Carousel.

**PickUp** The door back in. The first one is where they were last.
- `title?`: `string`, default `'Pick up where you stopped'`
- `items`: `readonly PickUpItem[]`
- `onPick?`: `(id: string) => void`

```tsx
const pic = (id: string) => <img src={`/photos/${id}.jpg`} alt="" />;
export function Lessons() { return <PickUp items={[{ id: 'a', title: 'Espresso, from the start', note: 'Lesson 4: the grind', left: '6 minutes left', at: 0.62, picture: pic('coffee') }, { id: 'b', title: 'Seeing in black and white', note: 'Lesson 2', left: '18 minutes left', at: 0.2, picture: pic('lights') }, { id: 'c', title: 'Walks near water', note: 'Chapter 9 of 11', left: '40 pages left', at: 0.84, picture: pic('lake') }]} />; }
```

## Rack nav (`rack-nav`)

A menu that shows the pages themselves, standing on the lower edge of the window. Pages stand in a holder like magazines, and the one you point at is pulled up.. On a phone: The top edges stick out above a small bar. Pull them up and flick through the covers with a thumb.

Do: Sites with something to look at: food, travel, fashion, magazines. A picture for each page. Without one, the cover is set in type. `place="inline"` as an index in the middle of a page.
Avoid: Settings and admin tools. The same picture on two covers.

**RackNav** Pages stand in a holder like magazines. You read the top edges, and the one you point at is pulled up. On a phone you flick through the covers.
- `pages`: `RackPage[]`
- `brand?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `place?`: `'bottom' \| 'inline'`, default `'bottom'`. `bottom` stands on the lower edge of the window. `inline` stands where you put it, as the index of a page.
- `label?`: `string`, default `'Pages'`
- `openLabel?`: `string`, default `'Pages'`
- `onGo?`: `(page: RackPage) => void`

```tsx
const PAGES: RackPage[] = [{ label: 'Winter', href: '#winter', text: 'Citrus, smoke and long tables', media: pic('citrus'), current: true }, { label: 'The room', href: '#room', text: 'Forty chairs, one fire', media: pic('chair') }, { label: 'Coffee', href: '#coffee', text: 'Roasted on Tuesdays', media: pic('coffee') }, { label: 'Wine', href: '#wine', text: 'Nine growers we know', media: pic('bottle') }, { label: 'Evenings', href: '#evenings', text: 'Music from half past eight', media: pic('stage') }, { label: 'Find us', href: '#find', text: 'Rua do Sol 14, Porto' }];
const stay = (e: React.MouseEvent) => { if ((e.target as Element).closest('a')) e.preventDefault(); };
const Window = ({ photo, children, h = 560 }: { photo: string; children: React.ReactNode; h?: number }) => <div style={{ position: 'relative', height: h, borderRadius: 'var(--sz-r-card)', overflow: 'clip', transform: 'translateZ(0)', background: `url(./photos/${photo}.jpg) center / cover` }}>{children}</div>;
export function OnTheEdge() { return <Window photo="room"><RackNav pages={PAGES} brand="Lume" action={<Button>Book a table</Button>} onClickCapture={stay} /></Window>; }
```

## Segmented (`segmented`)

Picks one of two to five things, and it happens at once. Grab the thumb and pull it. It gives under your finger and settles in the next slot.. On a phone: Tap a piece, or take hold of the thumb and slide it. You feel a tick at each stop.

Do: Ranges, views, units and themes. Words of about the same length.
Avoid: More than five choices. Use a select. On and off. Use a switch. Moving between pages. Use Tabs.

**Segmented** Two to five choices that take effect at once. Tap one, or take hold of the thumb and slide it.
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`
- `options?`: `readonly SegmentedOption<V>[]`. The short way: `options={['Day', 'Week', 'Month']}`. Or put `SegmentedItem`s inside.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `block?`: `boolean`
- `fit?`: `boolean`. Pieces as wide as their words, instead of all the same.
- `variant?`: `'plate' \| 'fill'`, default `'plate'`. `fill` paints the chosen piece in your colour.

**SegmentedItem**
- `icon?`: `React.ReactNode`

```tsx
const DATA: Record<Range, { total: string; note: string; bars: number[]; at: string[] }> = {
  Day: { total: '6,412', note: 'Steps today, until 15:20', bars: [4, 0, 2, 22, 61, 38, 44, 80, 52, 71, 33, 12], at: ['06:00', '12:00', '15:00'] },
  Week: { total: '58,930', note: 'Steps, 20 to 26 December', bars: [71, 64, 88, 42, 30, 97, 52], at: ['Sat', 'Tue', 'Fri'] },
  Month: { total: '241,077', note: 'Steps, 1 to 26 December', bars: [52, 60, 48, 71, 66, 80, 41, 58, 77, 90, 62, 55, 70, 84, 47, 39, 68, 72, 88, 61, 50, 43, 30, 97, 52, 36], at: ['1', '13', '26'] },
  Year: { total: '3,104,880', note: 'Steps in 2026', bars: [48, 52, 61, 70, 82, 91, 86, 88, 79, 68, 57, 54], at: ['Jan', 'Jun', 'Dec'] },
};
export function Steps() {
  const [r, set] = React.useState<Range>('Week'), d = DATA[r];
  return (
    <Card style={{ maxWidth: 420 }}>
      <Segmented block aria-label="Range" options={['Day', 'Week', 'Month', 'Year']} value={r} onValueChange={set} />
      <div><Heading size="2xl" className="sz-num">{d.total}</Heading><Text size="sm" ink={2}>{d.note}</Text></div>
      <div aria-hidden="true" style={{ display: 'flex', alignItems: 'end', gap: d.bars.length > 14 ? 3 : 6, height: 132 }}>{d.bars.map((b, i) => <i key={`${r}${i}`} style={{ flex: 1, height: `${Math.max(3, b)}%`, borderRadius: 'min(4px, var(--sz-r-1))', background: b === Math.max(...d.bars) ? 'var(--sz-tone)' : 'color-mix(in oklab, var(--sz-tone) 26%, var(--sz-card-bg))', transformOrigin: '50% 100%', animation: `sz-rise .32s ${i * 12}ms var(--sz-ease-out) backwards` }} />)}</div>
      <div style={{ display: 'flex', justifyContent: 'space-between' }}>{d.at.map(t => <Text key={t} size="xs" ink={2} num>{t}</Text>)}</div>
    </Card>
  );
}
```

## Sidebar (`sidebar`)

The main places of an app, down the side. The page reaches into the sidebar and holds the row you are on. Icons never move.. On a phone: Slides in from the edge. Swipe from the edge to open it, swipe back to close it. Rows are 46px tall.

Do: Apps with more than five places, or places inside places. `collapsible="icon"` when people need the width. The icons stay where they were. The workspace at the top, the account at the bottom.
Avoid: Websites. Use Navbar. Phone apps with up to five places. Use Tab bar. Rows without an icon at the top level.

**SidebarProvider** Holds the sidebar and the page. Put `Sidebar` and `SidebarInset` inside.
- `defaultOpen?`: `boolean`, default `true`
- `open?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `shortcut?`: `string \| false`, default `'b'`
- `storageKey?`: `string`

**Sidebar** The main places of an app, down the side. On a phone it slides in from the edge.
- `side?`: `'left' \| 'right'`, default `'left'`
- `variant?`: `'sidebar' \| 'floating' \| 'inset'`, default `'sidebar'`
- `collapsible?`: `'icon' \| 'offcanvas' \| 'none'`, default `'icon'`. What closing does: shrink to `icon`s, leave the page, or `none` to keep it always open.
- `label?`: `string`, default `'Sidebar'`

**SidebarTrigger** Opens and closes the sidebar. On a phone, slides it in.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `label?`: `string`
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl'`

**SidebarInput** A search box. When the sidebar is small it is a button that opens the sidebar and puts you in the box.
- `size?`: `'sm' \| 'md' \| 'lg'`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `clearable?`: `boolean`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`

**SidebarMenuButton** One place to go: an icon, then words.
- `isActive?`: `boolean`. This is the page people are on.
- `size?`: `'sm' \| 'md' \| 'lg' \| 'default'`
- `tooltip?`: `React.ReactNode`
- `href?`: `string`
- `render?`: `useRender.RenderProp`
- `ref?`: `React.Ref<HTMLElement>`
- `asChild?`: `boolean`

**SidebarIdentity**
- `media`: `React.ReactNode`
- `name`: `string`
- `detail?`: `string`
- `menu?`: `boolean`

**SidebarMenuSkeleton**
- `showIcon?`: `boolean`, default `true`

**SidebarMenuFold** A row that opens to show more rows. Put `SidebarMenuSubItem`s inside. When the sidebar is small, it opens the sidebar first.
- `icon?`: `React.ReactNode`
- `label`: `string`
- `defaultOpen?`: `boolean`, default `false`
- `open?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `badge?`: `React.ReactNode`

**SidebarMenuSubButton**
- `asChild?`: `boolean`
- `isActive?`: `boolean`
- `size?`: `'sm' \| 'md'`
- `render?`: `useRender.RenderProp`

**SidebarInset** The page beside the sidebar. It is the `main` of the page, or whatever you give to `render`.
- `render?`: `useRender.RenderProp`

**SidebarSeparator**
- `orientation?`: `'horizontal' \| 'vertical'`

**SidebarMenuAction**
- `showOnHover?`: `boolean`

## Spine nav (`spine-nav`)

The parts of a long page, on its edge, with a small live picture of the one you point at. The page as the spine of a book: every part is as thick as it is long.. On a phone: Hold the edge and slide. The page runs along, and you feel a tick at each part.

Do: Long stories, manuals, terms, case studies. Four to thirty parts. Beside a normal menu. It is for this page only.
Avoid: Pages of two screens. As the only menu of a site.

**SpineNav** The page as the spine of a book. Every part is a slab as thick as it is long, and pointing at one shows it before you go.
- `parts`: `SpinePart[]`
- `scroller?`: `React.RefObject<HTMLElement \| null>`
- `side?`: `'start' \| 'end'`, default `'end'`
- `preview?`: `boolean`, default `true`
- `label?`: `string`, default `'On this page'`

```tsx
function Story() {
  const id = React.useId().replace(/\W/g, ''), box = React.useRef<HTMLDivElement>(null);
  return <div style={{ position: 'relative', height: '100%', transform: 'translateZ(0)', overflow: 'hidden', background: 'var(--sz-bg)' }}><div ref={box} tabIndex={0} role="group" aria-label="Example page" style={{ height: '100%', overflowY: 'auto', overscrollBehavior: 'contain' }}>{TEXT.map(([t, x, n, p], i) => <section key={t} id={`${id}${i}`} style={{ padding: '44px clamp(22px, 7%, 80px)', display: 'grid', gap: 14, alignContent: 'start' }}><Heading level={2} size="3xl">{t}</Heading><Text size="lg" ink={2} style={{ maxWidth: '34em' }}>{x}</Text>{p && <img src={`./photos/${p}.jpg`} alt="" style={{ width: '100%', maxWidth: 620, height: 150 + n * 70, objectFit: 'cover', borderRadius: 'var(--sz-r-card)' }} />}{n > 1 && <Text style={{ maxWidth: '38em' }}>Marta keeps a book of every year since 1961: when they started, how many crates, who was there, what they ate. The wet years are short. The good years go on for pages, and in 1994 somebody drew the dog.</Text>}</section>)}</div>
    <SpineNav parts={TEXT.map(([t], i) => ({ id: `${id}${i}`, label: t }))} scroller={box} /></div>;
}
export function LongStory() { return <div style={{ height: 560, borderRadius: 'var(--sz-r-card)', overflow: 'clip', border: '1px solid var(--sz-line)' }}><Story /></div>; }
```

## Steps (`steps`)

Shows how far along a task is and what comes next. One block cut into steps. The colour pours from each piece into the next.. On a phone: Side by side steps become one title and a row of bars. Stacked steps stay stacked.

Do: Three to six steps that must happen in order. Name the step after what people do in it: "Delivery", not "Step 2".
Avoid: One or two steps. Views people can open in any order. Use Tabs.

**Steps** How far along a task is.
- `value`: `number`. The current step. The first is 0. One past the last means everything is done.
- `onValueChange?`: `(value: number) => void`. Lets people go back to steps they have finished.
- `orientation?`: `'horizontal' \| 'vertical'`, default `'horizontal'`
- `compact?`: `boolean`

**Step**
- `title`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `icon?`: `React.ReactNode`
- `state?`: `'error' \| 'busy'`. `error` when it needs fixing, `busy` while it works. Otherwise it follows `value`.
- `optional?`: `boolean`
- `children?`: `React.ReactNode`. What to do in this step. Shown under the title while the step is current, in a vertical list.

```tsx
const ORDER = [['Basket', '3 things, $118.40'], ['Delivery', 'Home or a pick-up point'], ['Payment', 'Card, Apple Pay or invoice'], ['Check', 'One last look']] as const;
export function Checkout() {
  const [at, set] = React.useState(1);
  return (
    <div style={{ maxWidth: 760, display: 'grid', gap: 24 }}>
      <Steps value={at} onValueChange={set}>{ORDER.map(([t, d]) => <Step key={t} title={t} description={d} />)}</Steps>
      <div><Button onClick={() => set(a => Math.min(4, a + 1))} disabled={at === 4}>{at < 3 ? `Continue to ${ORDER[at + 1]![0].toLowerCase()}` : 'Place order'}</Button></div>
    </div>
  );
}
```

## Tab bar (`tab-bar`)

The three to five main places in a phone app, always one tap away. Shrinks out of the way while you read, and its mark walks to what you tap in the way of the look.. On a phone: Sits at the bottom, clear of the home bar. Shrinks while you scroll down and comes back when you scroll up. On wide screens it becomes a rail down the side.

Do: One word under every icon. Badges for things that wait for an answer. `TabBarAction` for the one thing people do most.
Avoid: More than five places. Things that are not places, like Delete. Hiding the words. Icons alone are a guess.

**TabBar** The three to five main places in a phone app.
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `onReselect?`: `(value: string) => void`. The place that is already open was pressed again: back to its first page, or up to the top.
- `variant?`: `'attached' \| 'floating'`, default `'attached'`. `floating` hovers over the content with a gap around it.
- `layout?`: `Layout \| 'auto'`, default `'auto'`. `auto` is a bar on phones and a rail down the side on wide screens.
- `minimize?`: `boolean`, default `true`. Gets smaller while people scroll down, and comes back when they scroll up.
- `fixed?`: `boolean`, default `true`. Stays at the bottom of the screen. Turn off to place it yourself.
- `railStart?`: `React.ReactNode`. Top of the rail: a logo or the main action. Not shown in the bar.
- `railEnd?`: `React.ReactNode`

**TabBarItem**
- `value`: `string`
- `label`: `string`
- `icon?`: `React.ReactNode`
- `activeIcon?`: `React.ReactNode`
- `badge?`: `number \| string \| boolean`. A number, or `true` for a dot.
- `badgeTone?`: `'bad' \| 'accent' \| 'neutral'`
- `render?`: `useRender.RenderProp`
- `asChild?`: `boolean`

**TabBarAction** The one thing people do most, raised in the middle.
- `label`: `string`
- `icon`: `React.ReactNode`

## Tabs (`tabs`)

Shows one view at a time of the same thing. The marker travels in the way of the look: wiped, stamped, hopped, stepped, or pulled like a thread.. On a phone: Swipe left or right to change the view. The marker follows your finger. A long row of tabs scrolls and keeps the chosen one in the middle.

Do: One or two words per tab, all of the same kind. `underline` at the top of a page, `plate` inside a card or panel, `block` when it is the main control. Wrap the views in `TabsPanels` to allow swiping.
Avoid: Steps that must be done in order. Use Steps. More than about seven tabs. Use a sidebar or a select. Choosing a setting. Use Segmented.

**TabsList**
- `variant?`: `keyof typeof KIND`, default `'plate'`. `plate` slides a raised piece inside a track. `underline` is quiet, for the top of a page. `block` cuts the tabs from one piece.
- `grow?`: `boolean`. Every tab gets the same width and the row fills the space.
- `size?`: `'sm' \| 'md'`, default `'md'`

**TabsTrigger**
- `count?`: `React.ReactNode`

**TabsPanels**
- `swipe?`: `boolean`, default `true`
- `bleed?`: `number`, default `0`

## Table of contents (`toc`)

The headings of a long page, and where you are in it. A light runs along the bent line to where you are reading. Line and light are drawn anew in every look.. On a phone: One button with the current heading and how much is left. It opens the list from the bottom.

Do: Guides, articles and long settings pages. Three headings or more. `offset` when a bar stays at the top of the page.
Avoid: Moving between pages. Use Sidebar. Steps that must be done in order. Use Steps.

**Toc** The headings of a long page, with a light that travels along the line to where people are reading.
- `items`: `TocItem[]`
- `label?`: `string`, default `'On this page'`
- `offset?`: `number`, default `24`
- `compact?`: `boolean`
- `onActiveChange?`: `(id: string) => void`

```tsx
const idOf = (p: string, t: string) => `${p}-${t.toLowerCase().replace(/\W+/g, '-')}`, itemsOf = (p: string): TocItem[] => DOC.map(([label, depth]) => ({ id: idOf(p, label), label, depth }));
const Article = ({ p }: { p: string }) => <article style={{ display: 'grid', gap: 26, paddingBottom: 40 }}><Heading level={2} size="3xl">Bread on a Sunday</Heading>{DOC.map(([t, d, body]) => <section key={t} style={{ display: 'grid', gap: 8 }}><Heading level={d ? 4 : 3} size={d ? 'md' : 'xl'} id={idOf(p, t)} style={{ outline: 'none' }}>{t}</Heading><Text ink={2}>{body}</Text></section>)}</article>;
export function Guide() {
  const phone = useIsMobile(), items = React.useMemo(() => itemsOf('a'), []);
  return phone
    ? <div style={{ height: 520, display: 'flex', flexDirection: 'column', border: '1px solid var(--sz-line)', borderRadius: 'var(--sz-r-card)', overflow: 'clip' }}><div style={{ padding: 10, borderBottom: '1px solid var(--sz-line)' }}><Toc items={items} style={{ display: 'grid' }} /></div><div tabIndex={0} role="group" aria-label="Article" style={{ overflowY: 'auto', padding: 20, flex: 1 }}><Article p="a" /></div></div>
    : <div style={{ display: 'grid', gridTemplateColumns: 'minmax(0, 1fr) 210px', gap: 40, height: 520 }}><div tabIndex={0} role="group" aria-label="Article" style={{ overflowY: 'auto', paddingInlineEnd: 20 }}><div style={{ maxWidth: 520 }}><Article p="a" /></div></div><Toc items={items} style={{ paddingTop: 10 }} /></div>;
}
```

## Toolbar (`toolbar`)

Tools for the thing you are working on. One block of tools, cut where one kind ends and the next begins.. On a phone: Tools are 44px. When they do not fit, the row can be swiped and fades where there is more.

Do: Text editors, drawing, tables with selected rows. A `label` and `keys` on every icon, so people learn the shortcut.
Avoid: Moving between pages. Use Tabs or Navbar. One or two buttons. Use Button group.

**Toolbar** Tools for the thing people are working on. One block, cut where one kind of tool ends and the next begins. One stop for Tab, arrow keys inside.
- `label`: `string`
- `variant?`: `'plate' \| 'float' \| 'plain'`, default `'plate'`
- `size?`: `'sm' \| 'md'`, default `'md'`

**ToolbarButton** A tool. Give it a `label` when it is only an icon.
- `label?`: `string`
- `keys?`: `string`

**ToolbarToggle** A tool that stays on. Alone, or in a `ToolbarToggleGroup`.
- `label?`: `string`
- `keys?`: `string`

**ToolbarSeparator** Cuts the bar here. Put it directly inside `Toolbar`.
- `className?`: `string`

## Where bar (`where-bar`)

The big round search of a travel or delivery app: a question, what is set so far, and the filter. On a wide page the same bar opens into its parts, so each answer can be changed on its own. On a phone: One pill to press. Your own page or sheet opens from it.

Do: The start of anything people look for by place, day and number.
Avoid: Typing on the spot. Use Search field.

**WhereBar** Not a field but the door to one. What people already said stays readable in it.
- `title`: `string`
- `parts`: `readonly WherePart[]`
- `onOpen`: `(part?: string) => void`
- `onFilter?`: `() => void`
- `filters?`: `number`, default `0`
- `words?`: `{ filter?: string; on?: string; search?: string }`

```tsx
export function Trip() { const [n, set] = React.useState(0); return <WhereBar title="Where to?" filters={n} onOpen={() => {}} onFilter={() => set(n ? 0 : 2)} parts={[{ id: 'where', label: 'Where', empty: 'Anywhere' }, { id: 'when', label: 'When', empty: 'Any week' }, { id: 'who', label: 'Who', empty: 'Add guests' }]} />; }
```
