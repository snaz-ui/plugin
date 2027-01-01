# Media

## Audio player (`audio-player`)

A small bar that plays music or podcasts, and opens into a full player with a list. The bar is the timeline: drag across it to move through the song, pull it up to open. On a phone: The cover travels from the bar to its place on the full page, under your thumb. Pull down to put it back. Works from the lock screen too.

Do: Music, podcasts, audio books, guided walks. Give it `peaks` and the line opens into the shape of the sound.
Avoid: Short voice messages. Use `WaveformPlayer`.

**AudioPlayer** A player that waits at the bottom. The bar is its own timeline: drag across it to move, pull it up to open it.
- `tracks`: `AudioTrack[]`
- `onTracksChange?`: `(tracks: AudioTrack[]) => void`
- `index?`: `number`
- `defaultIndex?`: `number`, default `0`
- `onIndexChange?`: `(index: number) => void`
- `from?`: `string`. Where the music comes from: "Playing from Slow mornings".
- `onPlayingChange?`: `(playing: boolean) => void`
- `defaultOpen?`: `boolean`, default `false`
- `start?`: `number`, default `0`
- `queueLabel?`: `string`, default `'Up next'`

```tsx
const TRACKS: AudioTrack[] = ([['Salt on the window', 'Low Tide Choir', 'lake', 74, 147], ['Second cup', 'Oda Fjeld', 'coffee', 58, 165], ['Nobody at the pool', 'The Paper Lanterns', 'lights', 66, 131], ['Warm engine', 'Kofi Asante Trio', 'dunes', 81, 110], ['Counting to nine', 'Mirela Popa', 'stars', 62, 196], ['Miso', 'Oda Fjeld', 'cat', 49, 175]] as const).map(([title, by, cover, duration, root], i) => ({ id: i + 1, title, by, cover: `./photos/${cover}.jpg`, duration, peaks: peaksOf(i, duration), src: () => { let p = made.get(i); if (!p) made.set(i, (p = song(i, duration, root))); return p; } }));
export function InTheApp() {
  return <Device height={720}><div style={{ minHeight: '100%', display: 'flex', flexDirection: 'column', padding: '4px 16px 0' }}><Heading size="xl">Slow mornings</Heading><div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '18px 12px', marginTop: 16, paddingBottom: 24 }}>{TRACKS.slice(0, 4).map(t => <div key={t.id}><img src={t.cover} alt="" style={{ width: '100%', aspectRatio: 1, objectFit: 'cover', display: 'block', borderRadius: 'var(--sz-r-card)' }} /><Text size="sm" weight="medium" style={{ marginTop: 8 }}>{t.title}</Text><Text size="xs" ink={2}>{t.by}</Text></div>)}</div><div style={{ position: 'sticky', bottom: 34, marginTop: 'auto', marginBottom: 34 }}><AudioPlayer tracks={TRACKS} from="Slow mornings" start={26} /></div></div></Device>;
}
```

## Carousel (`carousel`)

A row of things to flick through, one stop at a time. The dots are cut from one line, and the long piece travels under your finger. On a phone: It is real scrolling, so it feels like the phone. The next card peeks in to show there is more. The arrow buttons go away and the dots stay.

Do: Set `perView` to something like 1.15 so people see there is more. Keep the most important thing first. Few people reach the fifth.
Avoid: Moving by itself. Hiding things people need to compare.

**Carousel** Real scrolling with snap points, so fingers and trackpads feel native. Mice can grab and throw it.
- `perView?`: `number`. How many to show at once. 1.15 lets the next one peek in from the side.
- `gap?`: `number`, default `12`. Pixels between them.
- `inset?`: `number`, default `0`. Lets the row run to the edge of the screen while the first one stays in line with the page. Use the page padding.
- `align?`: `'start' \| 'center'`
- `loop?`: `boolean`
- `orientation?`: `'horizontal' \| 'vertical'`, default `'horizontal'`
- `onIndexChange?`: `(index: number) => void`
- `opts?`: `{ align?: 'start' \| 'center' \| 'end'; loop?: boolean }`. As in shadcn/ui: `align` and `loop` are read from here too.
- `setApi?`: `(api: CarouselApi) => void`

**CarouselPrevious**
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `label?`: `string`, default `'Previous slide'`

**CarouselNext**
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `label?`: `string`, default `'Next slide'`

## Gallery (`gallery`)

Many pictures, each in its own shape, with no holes and no jumping. Choose many in one stroke, and the gap widens around everything you pick. On a phone: Press and hold a picture, then slide over the others to choose them all. It scrolls when you reach the edge.

Do: Give every picture its `ratio`, so the page never jumps. Thousands are fine: only the ones near the screen are drawn.
Avoid: Pictures people must compare one by one. Use `Carousel`.

**Gallery** Pictures in their own shapes, with no holes. Choose many in one stroke: the gap widens around everything you pick.
- `items`: `GalleryItem[]`
- `layout?`: `'masonry' \| 'rows'`, default `'masonry'`
- `size?`: `number`
- `gap?`: `number`, default `6`
- `selectable?`: `boolean`. Turns on choosing. Press and hold, then slide over others.
- `selecting?`: `boolean`
- `onSelectingChange?`: `(on: boolean) => void`
- `selected?`: `number[]`
- `defaultSelected?`: `number[]`, default `[]`
- `onSelectedChange?`: `(indexes: number[]) => void`
- `onOpen?`: `(index: number) => void`. What opening does. Left out, it opens the built-in viewer.
- `label?`: `string`, default `'Pictures'`

```tsx
const some = (n: number, turn = 0): GalleryItem[] => Array.from({ length: n }, (_, i) => { const [p, alt, r] = A[(i * 5 + turn) % A.length]!; return { id: i, src: `./photos/${p}.jpg`, alt, ratio: i % 3 === 2 ? +(1 / r + 0.35).toFixed(2) : r, mark: p === 'cat' ? <Heart size={17} fill="currentColor" /> : undefined }; });
export function Album() {
  const [items, set] = React.useState(() => some(16)), [on, turn] = React.useState(false), [sel, pick] = React.useState<number[]>([]), [rows, setRows] = React.useState('columns');
  return (
    <div style={{ display: 'grid', gap: 16, maxWidth: 860 }}>
      <div style={{ display: 'flex', alignItems: 'center', gap: 10, minHeight: 48 }}>{on ? <><Text weight="medium" num style={{ flex: 1 }}>{sel.length} chosen</Text><IconButton label="Share" disabled={!sel.length}><Share /></IconButton><IconButton label="Delete" disabled={!sel.length} onClick={() => { set(l => l.filter((_, i) => !sel.includes(i))); pick([]); turn(false); }}><Trash2 /></IconButton><Button variant="soft" onClick={() => { pick([]); turn(false); }}>Done</Button></> : <><Heading size="xl" style={{ flex: 1 }}>October to December</Heading><Segmented value={rows} onValueChange={v => setRows(v as string)} size="sm" aria-label="Layout"><SegmentedItem value="columns">Columns</SegmentedItem><SegmentedItem value="rows">Rows</SegmentedItem></Segmented></>}</div>
      <Gallery items={items} selectable selecting={on} onSelectingChange={turn} selected={sel} onSelectedChange={pick} layout={rows === 'rows' ? 'rows' : 'masonry'} label="October to December" />
    </div>
  );
}
```

## Image (`image`)

A picture that keeps its place while it loads and says so when it fails. A picture opens from a thin cut in the middle, instead of fading in. On a phone: Loads only when it is about to be seen. With `zoom`, a tap opens it full screen.

Do: Always set `ratio`, so the page does not jump. Say what the picture shows in `alt`.
Avoid: Text inside pictures.

**Image** A picture that never jumps, never flashes, and says so when it fails.
- `src`: `string`
- `alt`: `string`
- `ratio?`: `number`. Width divided by height, like 4 / 3. Holds the space before the picture arrives, so nothing jumps.
- `blur?`: `string`. A tiny version (png, jpeg, gif, webp or avif, also as a data URL) or one colour, shown blurred until the real one is ready. Anything else is left out.
- `zoom?`: `boolean`. Opens large when tapped.
- `full?`: `string`
- `caption?`: `React.ReactNode`
- `corners?`: `'card' \| 'control' \| 'none' \| 'inherit'`, default `'card'`. `inherit` takes the corners of the parent.
- `fallback?`: `React.ReactNode`. Shown if it cannot load. Replaces the built-in message.

```tsx
export function WithStory() {
  return <Card pad="none" style={{ maxWidth: 520 }}><Image zoom src="./photos/coffee.jpg" alt="Espresso in a red cup on a wooden bar" ratio={3 / 2} corners="none" blur="#7a3b20" /><div style={{ padding: 22, display: 'grid', gap: 6 }}><Heading level={3} size="lg">The eleven gram problem</Heading><Text ink={2}>Most home grinders lose more coffee between the burrs than you put in the cup. Wanjiru Kamau took nine of them apart.</Text></div></Card>;
}
```

## Image crop (`image-crop`)

Cuts a picture to a shape on the device, and gives you the numbers and a file. The frame stands still and the picture moves behind it. The gap of the cut runs all the way round.. On a phone: One finger moves, two fingers pinch. Past the edge it pulls back like rubber.

Do: Profile pictures, covers, product photos. Store the numbers and cut on your server, or send the file from `toBlob()`. Give `least` the size you need, so people learn early that a piece is too small.
Avoid: Pictures from another website without its permission: the browser will not give them back. Set `crossOrigin` when it does allow it. Filters and drawing. This part only cuts.

**ImageCrop** The frame stands still and the picture moves behind it: drag, pinch, or the arrow keys.
- `src`: `string \| Blob`. An address, or the file somebody chose.
- `alt`: `string`
- `crossOrigin?`: `'anonymous' \| 'use-credentials'`
- `value?`: `Crop \| null`. The part that is kept, as shares from 0 to 1.
- `defaultValue?`: `Crop \| null`, default `null`
- `onValueChange?`: `(crop: Crop, pixels: { x: number; y: number; width: number; height: number }) => void`
- `shapes?`: `readonly CropShape[]`, default `CROP_SHAPES`. Shapes to choose from. With one there is nothing to choose.
- `shape?`: `string`
- `defaultShape?`: `string`
- `onShapeChange?`: `(id: string) => void`
- `least?`: `{ width: number; height: number }`. The size you need, in pixels. Below it people read that the picture will look soft.
- `actionsRef?`: `React.Ref<ImageCropActions>`. `toBlob()` and `reset()`.
- `onError?`: `() => void`
- `stage?`: `number`, default `4 / 3`. Width divided by height of the whole stage.
- `words?`: `Partial<typeof WORDS>`

```tsx
export function CoverOfAHouse() {
  const cut = React.useRef<ImageCropActions>(null), [got, set] = React.useState<string | null>(null), [wrong, say] = React.useState(''), [busy, wait] = React.useState(false); React.useEffect(() => () => { if (got) URL.revokeObjectURL(got); }, [got]);
  const save = async () => { wait(true); say(''); try { set(URL.createObjectURL(await cut.current!.toBlob({ longest: 800 }))); } catch (e) { say((e as Error).message); } wait(false); };
  return (
    <Card style={{ maxWidth: 460 }}>
      <CardHeader><CardTitle>Cover for Casa Moreira</CardTitle><CardDescription>Guests see this first</CardDescription></CardHeader>
      <ImageCrop src="./photos/room.jpg" alt="Bedroom with morning light" actionsRef={cut} least={{ width: 640, height: 360 }} shapes={[...CROP_SHAPES.slice(0, 4), { id: 'arch', label: 'Arch', ratio: 0.8, shape: 'arch' }]} defaultShape="wide" />
      <CardFooter style={{ alignItems: 'center', gap: 12 }}><Button onClick={save} loading={busy}>Use this part</Button>{got && <img src={got} alt="The part you chose" style={{ height: 52, maxWidth: 120, objectFit: 'contain' }} />}{wrong && <span role="alert">{wrong}</span>}</CardFooter>
    </Card>
  );
}
```

## Image viewer (`image-viewer`)

Opens a picture out of its thumbnail, as large as the screen allows. A picture grows out of its own place on the page, and you can throw it back there. On a phone: Pinch or double tap to zoom, drag to look around, swipe for the next one, throw it down to close. It lands back on its thumbnail.

Do: Photos people want to look at closely: homes, products, receipts. Give `full` a large file and `src` a small one.
Avoid: Decoration. If there is nothing more to see, do not make it open.

**ImageViewer** Pictures that open out of their thumbnail. Pinch, double tap, drag, throw it down to close.
- `images`: `ViewerImage[]`
- `index?`: `number \| null`
- `defaultIndex?`: `number \| null`, default `null`
- `onIndexChange?`: `(index: number \| null) => void`
- `maxZoom?`: `number`, default `4`
- `tools?`: `(image: ViewerImage, index: number) => React.ReactNode`
- `children?`: `React.ReactNode`

**ImageViewerThumb** A thumbnail that opens the viewer. The picture grows out of it and returns to it.
- `index`: `number`

```tsx
const PHOTOS = [['lake', 'Mountains mirrored in a still lake', 'Lago di Sorapis, 06:12. Four minutes before the wind came up.'], ['room', 'Living room with a green sofa', 'Low winter sun, no lamps.'], ['cat', 'Close portrait of a tabby cat', 'Pelle, unimpressed.'], ['coffee', 'Espresso in a red cup', 'Second one of the morning.'], ['dunes', 'Sand dunes in haze', 'Erg Chebbi, just after the storm.'], ['citrus', 'Bowl of oranges and lemons', 'From the tree behind the house.']] as const;
export function Album() {
  return (
    <ImageViewer images={PHOTOS.map(([p, alt, caption]) => ({ src: `./photos/${p}.jpg`, alt, caption }))} tools={() => <IconButton label="Share" variant="plate" shape="circle"><Share /></IconButton>}>
      <div className="sz-cut" data-axis="y" data-size="card" style={{ maxWidth: 560 }}>
        <ImageViewerThumb index={0} style={{ aspectRatio: '16 / 10', cursor: 'zoom-in' }} />
        <div style={{ display: 'grid', gridTemplateColumns: 'repeat(5, 1fr)', gap: 'max(3px, var(--sz-gap))', overflow: 'clip' }}>{[1, 2, 3, 4, 5].map(i => <ImageViewerThumb key={i} index={i} style={{ aspectRatio: '1', borderRadius: 'var(--sz-r-cut)' }} />)}</div>
      </div>
    </ImageViewer>
  );
}
```

## Map card (`map-card`)

A drawn map with pins and a route. No key, no network, no licence. The land is one block and the streets are the cuts in it, so a route always follows them. On a phone: One finger moves it, two fingers zoom, and it glides when you let go.

Do: Showing that something is near, or on its way. Designs, demos and empty states.
Avoid: Finding a real address. It is not a real town.

**MapCard** A drawn map: streets, water and parks that belong to no real place, so it needs no key, no network and no licence.
- `seed?`: `number`, default `4`. Every number is another town, and always the same one.
- `pins?`: `MapPin[]`, default `[]`
- `value?`: `string \| number \| null`
- `defaultValue?`: `string \| number \| null`, default `null`
- `onValueChange?`: `(id: string \| number \| null) => void`
- `route?`: `{ from: string \| number \| [number, number]; to: string \| number \| [number, number]; /** How far along, 0 to 1. */ progress?: number }`. Two pins, or points from 0 to 1. The line follows the streets.
- `rider?`: `React.ReactNode`
- `zoom?`: `number`. 1 shows the whole town.
- `center?`: `[number, number]`
- `interactive?`: `boolean`, default `true`
- `children?`: `React.ReactNode`
- `label?`: `string`, default `'Map'`
- `height?`: `number \| string`, default `300`

```tsx
export function OnItsWay() {
  const [p, set] = React.useState(58);
  return <div style={{ maxWidth: 560, display: 'grid', gap: 14 }}><MapCard seed={4} height={380} label="Where your dinner is" pins={[{ id: 'shop', at: [0.2, 0.24], label: 'Trattoria Mirela', icon: <Store />, tone: 'warn' }, { id: 'home', at: [0.78, 0.7], label: 'Home', icon: <House /> }]} route={{ from: 'shop', to: 'home', progress: p / 100 }} rider={<Bike />}><div className="sz-float" style={{ display: 'flex', alignItems: 'center', gap: 12, padding: '12px 16px', borderRadius: 'var(--sz-r-float)' }}><Avatar name="Oskar Lind" /><div style={{ flex: 1 }}><Heading level={3} size="md">Oskar is {Math.max(1, Math.round((100 - p) / 4.4))} minutes away</Heading><Text size="sm" ink={2}>Two pizzas, one salad</Text></div></div></MapCard><Slider aria-label="How far along" value={p} onValueChange={(v: number | readonly number[]) => set(v as number)} /></div>;
}
```

## Photo card (`photo-card`)

A picture and its words as one thing, joined in eight ways. The ground under the words is taken from the picture, and always dark or light enough to read.. On a phone: Flick through the pictures with a thumb. The arrows are for a mouse and the keyboard.

Do: One way for a whole page. Eight ways are eight different products. Give `tone` when the pictures come from another server. Set `focus` when the subject is near an edge.
Avoid: Words that are already in the picture. More than a title, one line and one number.

**PhotoCard** A picture and its words as one thing. Eight ways to join them.
- `images`: `CardPhoto[]`. One picture, or several to flick through.
- `title`: `React.ReactNode`
- `detail?`: `React.ReactNode`
- `price?`: `React.ReactNode`
- `way?`: `'slip' \| 'melt' \| 'veil' \| 'bite' \| 'arch' \| 'sweep' \| 'slats' \| 'prints'`, default `'melt'`. How the picture and the words are joined.
- `href?`: `string`
- `onOpen?`: `() => void`
- `action?`: `React.ReactNode`. One small control, such as Save.
- `badge?`: `React.ReactNode`
- `tone?`: `string`. Colour for the words' ground, as #rrggbb. Left out, it is taken from the picture.
- `ratio?`: `number`, default `4 / 5`
- `level?`: `2 \| 3 \| 4`, default `3`

```tsx
function Save({ what }: { what: string }) { const [on, set] = React.useState(false); return <IconButton size="sm" label={on ? `Remove ${what}` : `Save ${what}`} aria-pressed={on} onClick={() => set(!on)}><Heart fill={on ? 'currentColor' : 'none'} /></IconButton>; }
const ALL: { way: PhotoCardWay; images: CardPhoto[]; title: string; detail: string; price?: string; badge?: string }[] = [
  { way: 'melt', images: [ROOM, CHAIR, CACTUS], title: 'Garden room', detail: 'Sleeps 2, morning sun', price: '€156 a night' }, { way: 'veil', images: [STAGE, GLASS], title: 'Late set', detail: 'Friday, doors at 22:00', price: '€18' },
  { way: 'bite', images: [CHAIR, ROOM], title: 'Chair no. 4', detail: 'Ash and wool', price: '€240' }, { way: 'arch', images: [CACTUS], title: 'Repotting for beginners', detail: 'Saturday, 11:00 to 12:30', badge: '3 places' },
  { way: 'sweep', images: [CITRUS, COFFEE], title: 'Bitter orange', detail: 'A slow marmalade' }, { way: 'slip', images: [DUNES, ROOM], title: 'Three days of sand', detail: 'Two nights in a tent, one under a roof. A guide and all meals.', price: '€420' },
  { way: 'slats', images: [GLASS, CITRUS, STAGE], title: 'Glass studio', detail: 'Open until 18:00' }, { way: 'prints', images: [COFFEE, CITRUS, CACTUS, ROOM], title: 'Sunday at home', detail: '4 pictures' },
];
export function EightWays() { return <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fill, minmax(250px, 1fr))', gap: '44px 28px' }}>{ALL.map(x => <PhotoCard key={x.way} {...x} href="#card" onClick={e => e.preventDefault()} action={x.way === 'sweep' || x.way === 'prints' ? undefined : <Save what={x.title} />} />)}</div>; }
```

## Photo head (`photo-head`)

A picture from edge to edge that gives way as you read. The page meets it in an arc, a melt, steps or a round sheet, and the line goes flat as it reaches the top.. On a phone: Runs under the clock. The buttons stay where the thumb expects them.

Do: The one page where the picture decides: a room, a dish, a person, a trip. `melt` for moods, `arc` for calm, `steps` for something sharper.
Avoid: Settings, lists and other working pages.

**PhotoHead** The top of a page: a picture from edge to edge that gives way as you read, and leaves a bar behind.
- `images`: `{ src: string; alt: string; focus?: string }[]`
- `title`: `string`
- `edge?`: `'arc' \| 'melt' \| 'steps' \| 'round'`, default `'arc'`. The line where the page meets the picture.
- `height?`: `number \| string`, default `'58svh'`
- `onBack?`: `() => void`
- `backLabel?`: `string`, default `'Back'`
- `actions?`: `React.ReactNode`
- `tone?`: `string`
- `over?`: `React.ReactNode`

```tsx
const One = ({ edge, images = IMAGES, title }: { edge: PhotoHeadProps['edge']; images?: typeof IMAGES; title: string }) => <Device form="phone" height={640} bleed statusBar={edge === 'melt' ? 'light' : 'dark'} label={`${title}, on a phone`}><PhotoHead edge={edge} images={images} title={title} height={400} onBack={() => {}} actions={<><IconButton label="Share"><Share /></IconButton><IconButton label="Save"><Heart /></IconButton></>}><Heading level={2} size="3xl">{title}</Heading><Text size="lg" style={{ marginTop: 10, opacity: .84 }}>Morning sun, a door to the garden, and nobody above you. Ten minutes on foot from the station.</Text>{['The room is on the ground floor, behind the kitchen.', 'Breakfast is in the garden from May to September.', 'The bed is 160 wide. There is a cot if you ask.', 'You can bring one dog.'].map(x => <Text key={x} size="lg" style={{ marginTop: 18, opacity: .84 }}>{x}</Text>)}</PhotoHead></Device>;
export function FourEdges() { return <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(300px, 1fr))', gap: 28 }}><One edge="arc" title="Garden room" /><One edge="melt" title="Bitter orange" images={[{ src: '/photos/citrus.jpg', alt: 'Bowl of citrus fruit' }]} /><One edge="steps" title="Glass studio" images={[{ src: '/photos/glass.jpg', alt: 'Glass balls' }]} /><One edge="round" title="Blue chair" images={[{ src: '/photos/chair.jpg', alt: 'Blue chair' }]} /></div>; }
```

## Photo mosaic (`photo-mosaic`)

Several pictures as one object, meeting in six different ways. Seams that flow like a wave, bricks, stairs, dropped prints, opening strips, or our own cut piece.. On a phone: Shows fewer pictures and stands taller. The rest are one tap away.

Do: Put the picture that decides first. Give `total` when only the first few are loaded.
Avoid: Pictures with words near their edges. The seams cut them.

**PhotoMosaic** Several pictures as one object. They open in the viewer, out of their own place.
- `images`: `ViewerImage[]`
- `way?`: `'cut' \| 'tide' \| 'lead' \| 'stairs' \| 'fan' \| 'bands'`, default `'tide'`
- `show?`: `number`
- `total?`: `number`
- `ratio?`: `number`, default `2.15`. Width divided by height, wide and on a phone.
- `phoneRatio?`: `number`, default `1.1`
- `allLabel?`: `(n: number) => string`, default `n => `All ${n} pictures``
- `onOpenAll?`: `() => void`

```tsx
const show = (way: MosaicWay) => <PhotoMosaic way={way} images={PICS} total={24} />;
export function Tide() { return show('tide'); }
```

## Photo shape (`photo-shape`)

A picture cut to a shape, whose curves stay right at every size. Ten outlines, from an arch to a corner with a bite taken out for a button.. On a phone: The curve is drawn again for the smaller size, so it never looks squashed.

Do: One shape for a whole page. The shape becomes something people remember. Set `focus` so a face stays in view.
Avoid: A new shape for every picture on a page.

**PhotoShape** A picture cut to a shape.
- `src`: `string`
- `alt`: `string`
- `shape?`: `'leaf' \| 'steps' \| 'ticket' \| 'drop' \| 'half' \| 'bite' \| 'arch' \| 'sweep' \| 'wave' \| 'scallop'`, default `'arch'`
- `ratio?`: `number`, default `4 / 5`. Width divided by height.
- `focus?`: `string`, default `'50% 50%'`
- `corner?`: `number`, default `24`

```tsx
const PICS = ['room', 'citrus', 'coffee', 'cactus', 'chair', 'dunes', 'cat', 'stage', 'bottle', 'glass'];
export function AllTen() { return <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fill, minmax(150px, 1fr))', gap: 22 }}>{PHOTO_SHAPES.map((s, i) => <figure key={s.id} style={{ margin: 0, display: 'grid', gap: 10 }}><PhotoShape shape={s.id} src={`/photos/${PICS[i]}.jpg`} alt="" /><figcaption style={{ fontSize: 14 }}><b>{s.name}</b><br />{s.line}</figcaption></figure>)}</div>; }
```

## Stories (`stories`)

A row of faces that open into short, full-screen moments. The ring around a face is cut once for every moment, and the viewer opens out of the face itself. On a phone: Tap the right or left side to move, hold to pause, swipe to the next person, pull down to leave. It returns to the face it came from.

Do: Updates that lose their value in a day or two. Give pictures an `alt`, so screen readers can follow.
Avoid: Anything people must find again later.

**Stories** A row of faces, each opening a short full-screen story. Tap the sides, hold to pause, swipe to the next person, pull down to leave.
- `people`: `StoryPerson[]`
- `seen?`: `(string \| number)[]`. Ids already watched. Leave out to let it remember by itself.
- `onSeen?`: `(story: Story, person: StoryPerson) => void`
- `duration?`: `number`, default `5`. Seconds for stories that do not set their own.
- `footer?`: `(story: Story, person: StoryPerson) => React.ReactNode`. Sits under the story, like a reply field. Typing in it pauses.
- `before?`: `React.ReactNode`. First in the row, for "Add yours".

## Video player (`video-player`)

Plays film, with captions, chapters, speed, a floating window and a line that opens into a strip of film. The timeline is the film seen from its edge. Point at it and it opens into a strip of frames, cut at each chapter. On a phone: Tap for controls, double tap a side to skip, hold to watch at double speed. Drag the line to see where you will land.

Do: Give it `captions`. Most people on phones watch without sound. A `poster` that says what the film is about.
Avoid: Starting by itself with sound.

**VideoPlayer** Film with controls that work the way people expect on each device.
- `src?`: `string`
- `poster?`: `string`
- `title?`: `string`
- `draw?`: `(g: CanvasRenderingContext2D, seconds: number, width: number, height: number) => void`. Instead of `src`: paint each frame yourself. Good for animations made in code. Needs `duration`.
- `duration?`: `number`, default `0`
- `captions?`: `VideoCaptions[]`, default `[]`
- `chapters?`: `{ at: number; title: string }[]`
- `ratio?`: `number`, default `16 / 9`
- `speeds?`: `number[]`, default `[0.5, 1, 1.25, 1.5, 2]`
- `skip?`: `number`, default `10`
- `loop?`: `boolean`
- `defaultMuted?`: `boolean`, default `false`
- `start?`: `number`, default `0`
- `onPlayingChange?`: `(playing: boolean) => void`
- `onTimeChange?`: `(seconds: number) => void`
- `onEnded?`: `() => void`

```tsx
const film1 = { draw: film, duration: LEN, chapters: [{ at: 0, title: 'The lake' }, { at: 9, title: 'Lisbon' }, { at: 17, title: 'Merzouga' }, { at: 26, title: 'Home' }, { at: 35, title: 'Looking up' }], captions: [{ label: 'English', lang: 'en', cues: EN }, { label: 'Norsk', lang: 'nb', cues: NO }] };
export function Film() { return <div style={{ maxWidth: 860 }}><VideoPlayer {...film1} title="Five places, few words" poster="./photos/lake.jpg" /></div>; }
```
