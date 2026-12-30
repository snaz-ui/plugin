# Pickers

## Autocomplete (`autocomplete`)

A text field that suggests, but lets people write whatever they want. The rest of the sentence waits in the field, cut into words you can take one at a time.. On a phone: Suggestions sit right under the field, above the keyboard. An arrow on each row fills the field so you can keep typing.

Do: Search boxes, addresses, email domains. `onSearch` for suggestions from a server. `complete` to finish the word inside the field.
Avoid: When only listed values are allowed. Use Combobox.

**Autocomplete** A text field that suggests. People may take a suggestion or keep what they wrote.
- `value?`: `string`
- `defaultValue?`: `string`, default `''`
- `onValueChange?`: `(text: string) => void`
- `options?`: `(AutocompleteOption \| string \| AutocompleteGroup)[]`. Suggestions: plain text, options with an icon and description, or groups of them.
- `onSearch?`: `(text: string, signal: AbortSignal) => Promise<(AutocompleteOption \| string)[]>`. Load suggestions while people type. `options` shows while the field is empty.
- `onPick?`: `(option: AutocompleteOption) => void`. A suggestion was chosen.
- `onSubmit?`: `(text: string) => void`. Enter was pressed on what people typed themselves.
- `complete?`: `boolean`. Writes the rest of the marked suggestion into the field as you move through the list.
- `fill?`: `boolean`. On phones, an arrow on each row puts the text in the field without choosing it, so people can keep typing.
- `ahead?`: `boolean`, default `true`. Shows how the text could go on, cut into words you can take one at a time. On by default.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `placeholder?`: `string`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `className?`: `string`
- `type?`: `React.HTMLInputTypeAttribute`
- `inputMode?`: `React.HTMLAttributes<HTMLInputElement>['inputMode']`
- `enterKeyHint?`: `React.HTMLAttributes<HTMLInputElement>['enterKeyHint']`
- `autoFocus?`: `boolean`
- `aria-label?`: `string`

```tsx
const recent: AutocompleteOption[] = [{ label: 'sourdough starter', icon: <Clock3 /> }, { label: 'cast iron pan 26 cm', icon: <Clock3 /> }], popular: AutocompleteOption[] = ['soup recipes for winter', 'espresso grinder', 'sourdough bread basket', 'soba noodles', 'cast iron grill plate', 'espresso cups set of 4', 'soy sauce, small batch'].map(label => ({ label, icon: <TrendingUp /> }));
export function SearchBox() {
  const [last, set] = React.useState(''), phone = useIsMobile();
  return <div style={{ maxWidth: 440 }}><Autocomplete size="lg" aria-label="Search the shop" placeholder="Search the shop" start={<Search />} end={phone ? null : <Kbd>/</Kbd>} fill options={[{ label: 'Recent', options: recent }, { label: 'Popular this week', options: popular }]} onPick={o => set(o.label)} onSubmit={set} enterKeyHint="search" />{last && <p style={{ fontSize: 13, margin: '10px 0 0', color: 'var(--sz-ink-2)' }}>Searching for {last}</p>}</div>;
}
```

## Color picker (`color-picker`)

Choose any colour, and know at once if people can read it. A line drawn on the colours shows where text stops being readable, and one press puts you on the right side.. On a phone: Strips are 44px tall, and the dot grows around your finger so you can see the colour under it. The field opens a sheet.

Do: `against` when the colour is for text or buttons. Paste any code: hex, RGB, HSL or OKLCH. Give 6 to 12 good `swatches`. Most people stop there.
Avoid: Choosing a product colour in a shop. Use the swatch picker.

**ColorPicker** Pick any colour, or type its code.
- `value?`: `string`. A hex code. With `alpha` it can have 8 digits.
- `defaultValue?`: `string`, default `'#1c6e54'`
- `onValueChange?`: `(hex: string) => void`
- `onValueCommit?`: `(hex: string) => void`
- `alpha?`: `boolean`. Adds a strip for see-through colours.
- `swatches?`: `string[]`
- `against?`: `string`. Hex code of the background the colour will sit on. Shows if text in this colour can be read, draws the limit on the area, and offers a fix.
- `format?`: `'hex' \| 'oklch' \| 'rgb'`, default `'hex'`. How the code is written at first. People can switch.
- `disabled?`: `boolean`

**ColorPickerField** A field that shows the colour and opens the picker. A small panel on computers, a sheet on phones.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `compact?`: `boolean`
- `className?`: `string`
- `name?`: `string`
- `id?`: `string`
- `title?`: `string`
- `defaultValue?`: `string`, default `'#1c6e54'`
- `value?`: `string`. A hex code. With `alpha` it can have 8 digits.
- `onValueChange?`: `(hex: string) => void`
- `disabled?`: `boolean`
- `format?`: `'hex' \| 'oklch' \| 'rgb'`, default `'hex'`. How the code is written at first. People can switch.
- `onValueCommit?`: `(hex: string) => void`
- `alpha?`: `boolean`. Adds a strip for see-through colours.
- `swatches?`: `string[]`
- `against?`: `string`. Hex code of the background the colour will sit on. Shows if text in this colour can be read, draws the limit on the area, and offers a fix.

```tsx
const brand = ['#1c6e54', '#0b5fff', '#b3261e', '#d9480f', '#e3a008', '#5f3dc4', '#c2255c', '#0c8599', '#495057', '#212529'];
export function BrandColour() {
  const [c, set] = React.useState('#e07a2f');
  return (
    <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(min(100%, 280px), 1fr))', gap: 24, maxWidth: 680, alignItems: 'center' }}>
      <ColorPicker value={c} onValueChange={set} against="#ffffff" swatches={brand} aria-label="Brand colour" />
      <div style={{ background: '#fff', color: c, borderRadius: 'min(var(--sz-rc-1), 28px)', padding: '30px 28px', display: 'grid', gap: 10, border: '1px solid var(--sz-line)' }}><span className="sz-display-type" style={{ fontSize: 'clamp(30px, 5vw, 42px)', lineHeight: 1.04 }}>Padaria Aurora</span><span style={{ fontSize: 15, lineHeight: 1.5, color: '#1b1d1c' }}>Bread from 7 in the morning, every day but Monday. Rua dos Anjos 14, Lisbon.</span></div>
    </div>
  );
}
```

## Combobox (`combobox`)

Type a few letters to find one choice, or several, in a long list. Choices leave the list and are cut into the field itself, edge to edge.. On a phone: The field opens a tall sheet with its own search box on top, so the keyboard never covers the list.

Do: More than about 15 choices. `onSearch` when the choices live on a server. `onCreate` when people may add their own, like tags.
Avoid: A handful of choices. Use Select or a radio group. Free text where the list only helps. Use Autocomplete.

**Combobox** A list you can type into. Use it when there are too many choices to read through.
- `options?`: `(SelectOption<Value> \| SelectOptionGroup<Value>)[]`. The short way: pass the choices and skip the parts. Groups are `{ label, options }`.
- `onSearch?`: `(query: string, signal: AbortSignal) => Promise<SelectOption<Value>[]>`. Load choices while people type. `options` shows before they do. Stop when `signal` aborts.
- `onCreate?`: `(label: string) => SelectOption<Value> \| void \| Promise<SelectOption<Value> \| void>`. Adds a last row: Create "…". Return the new choice, or nothing to use the text as it is.
- `onPick?`: `(options: SelectOption<Value>[]) => void`. Like `onValueChange`, but gives the whole options you passed in.
- `placeholder?`: `string`
- `searchPlaceholder?`: `string`
- `empty?`: `React.ReactNode`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `clearable?`: `boolean`
- `className?`: `string`
- `aria-label?`: `string`

**ComboboxInput** The field. On a phone it is a button that opens the sheet, and the typing happens there, above the keyboard.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `showTrigger?`: `boolean`, default `true`
- `showClear?`: `boolean`
- `start?`: `React.ReactNode`

**ComboboxChips** The field when several can be chosen. Every choice is a chip you can remove.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `placeholder?`: `string`

**ComboboxChip**
- `label?`: `string`
- `showRemove?`: `boolean`, default `true`

**ComboboxContent**
- `side?`: `'top' \| 'bottom' \| 'left' \| 'right'`, default `'bottom'`
- `align?`: `'start' \| 'center' \| 'end'`, default `'start'`
- `sideOffset?`: `number`, default `6`
- `anchor?`: `React.ComponentProps<typeof Base.Positioner>['anchor']`
- `searchPlaceholder?`: `string`
- `onScrollEnd?`: `() => void`

**ComboboxItem**
- `icon?`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `end?`: `React.ReactNode`

**Match** The letters you typed stay dark while the rest of the word steps back.
- `text`: `string`
- `query`: `string`

```tsx
const people = [['Asha Rai', 'Product design, Kathmandu'], ['Tomas Berg', 'Engineering, Oslo'], ['Ines Duarte', 'Research, Porto'], ['Kofi Mensah', 'Engineering, Accra'], ['Yuki Tanaka', 'Brand, Osaka'], ['Leila Haddad', 'Legal, Beirut'], ['Mateo Quispe', 'Support, Cusco'], ['Hanna Kowalska', 'Finance, Gdansk'], ['Priya Nair', 'Data, Kochi'], ['Owen Clarke', 'Sales, Leeds']].map(([n, d]) => ({ value: n!.toLowerCase().replace(' ', '.'), label: n!, description: d, icon: <Avatar name={n!} size="xs" /> }));
const cities = zones.map(([label, list]) => ({ label, options: list.map(c => { const i = c.lastIndexOf(' '); return { value: c.slice(0, i), label: c.slice(0, i), end: `GMT${c.slice(i + 1)}` }; }) }));
export function FindOne() {
  return <div style={{ maxWidth: 380, display: 'grid', gap: 18 }}><Field label="Time zone" hint="We use this for reminders and due dates."><Combobox options={cities} defaultValue="Kathmandu" searchPlaceholder="Search cities" /></Field><Field label="Owner"><Combobox options={people} placeholder="Find a person" searchPlaceholder="Search by name or team" clearable /></Field></div>;
}
```

## Dial (`dial`)

A knob you turn, for sound, light, heat and other things people set by feel. The marks stand up where your finger is, and what points at the number is the mark of your look.. On a phone: Follows the finger around the knob. Move further away for finer control, flick it to spin, and feel a tick at each step.

Do: One big dial as the hero of a screen, or a row of small ones. Set `reset` so a double click brings it back. `centered` for left and right, warm and cool.
Avoid: Forms. People expect a number field there. Values with no upper limit.

**Dial** A knob you can turn. Good when the feel matters more than the number: sound, light, heat.
- `value?`: `number`
- `defaultValue?`: `number`
- `onValueChange?`: `(value: number) => void`
- `onValueCommit?`: `(value: number) => void`
- `min?`: `number`, default `0`
- `max?`: `number`, default `100`
- `step?`: `number`, default `1`
- `label?`: `React.ReactNode`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `format?`: `Intl.NumberFormatOptions \| ((value: number) => string)`. Number options or your own function for the text in the middle.
- `drag?`: `'turn' \| 'slide'`. `turn` follows the finger around the knob. `slide` moves with a drag up or right, which suits small knobs.
- `reset?`: `number`. Double click, or Backspace, goes back to this.
- `marks?`: `number`
- `centered?`: `boolean`
- `tone?`: `string`
- `disabled?`: `boolean`
- `name?`: `string`

```tsx
export function Thermostat() {
  const [t, set] = React.useState(20.5);
  return <div style={{ display: 'flex', flexWrap: 'wrap', gap: '28px 44px', alignItems: 'center' }}><Dial size="lg" label="Living room" min={5} max={30} step={0.5} value={t} onValueChange={set} reset={20} marks={51} format={v => `${v.toFixed(1)}°`} /><div style={{ display: 'flex', gap: 22 }}><Dial size="sm" label="Bass" defaultValue={62} /><Dial size="sm" label="Treble" defaultValue={48} /><Dial size="sm" label="Balance" min={-50} max={50} defaultValue={-12} centered reset={0} format={v => v === 0 ? 'C' : `${v < 0 ? 'L' : 'R'}${Math.abs(v)}`} /></div></div>;
}
```

## Emoji picker (`emoji-picker`)

Find the right emoji in a second, by word, by group or from the recent ones. A lens follows your finger: near ones swell, and the one you will get rises above your thumb.. On a phone: Seven big ones per row. Rest a finger, slide, and let go on the one you want. Put it in a Popover and it becomes a sheet on phones by itself.

Do: Reactions, comments, page icons. `favourites` for the ones a team uses most. It remembers recent ones and the skin tone on this device.
Avoid: Rating something. Use Rating. Icons for buttons. Emoji look different on every phone.

**EmojiPicker** About 400 emoji people really use, with search, recent ones and skin tones. No download, no pictures.
- `onPick`: `(emoji: string, entry: EmojiEntry) => void`. The chosen emoji, skin tone included, and what it is called.
- `skinTone?`: `number`. 0 is yellow, 1 to 5 go from light to dark. Remembered on this device when left out.
- `onSkinToneChange?`: `(tone: number) => void`
- `remember?`: `string \| false`, default `'snaz-emoji'`. Where recent ones are remembered on this device. `false` remembers nothing.
- `favourites?`: `string[]`
- `autoFocus?`: `boolean`. Puts the cursor in the search at once.
- `columns?`: `number`
- `searchPlaceholder?`: `string`, default `'Search emoji'`

```tsx
const start: [string, number, boolean][] = [['👏', 6, true], ['🔥', 3, false], ['🥹', 2, false]];
export function Reactions() {
  const [list, set] = React.useState(start), [open, setOpen] = React.useState(false), hit = (e: string) => set(l => l.some(x => x[0] === e) ? l.map(x => x[0] === e ? [e, x[1] + (x[2] ? -1 : 1), !x[2]] as typeof x : x).filter(x => x[1] > 0) : [...l, [e, 1, true]]);
  return (
    <div style={{ display: 'flex', gap: 12, maxWidth: 460 }}><Avatar name="Tomás Oliveira" /><div style={{ display: 'grid', gap: 8, minWidth: 0 }}>
      <div><div style={{ display: 'flex', gap: 8, alignItems: 'baseline' }}><Text as="span" weight="medium">Tomás Oliveira</Text><Text as="span" size="xs" ink={3}>14:32</Text></div><Text>We just passed 10,000 loaves this year. Thank you, all of you, and see you on Tuesday at 7.</Text></div>
      <div style={{ display: 'flex', flexWrap: 'wrap', gap: 6, alignItems: 'center' }}>{list.map(([e, n, me]) => <Button key={e} size="sm" variant={me ? 'soft' : 'plate'} aria-pressed={me} aria-label={`${e} ${n}`} onClick={() => hit(e)}><span style={{ fontSize: 16, lineHeight: 1 }}>{e}</span><span className="sz-num">{n}</span></Button>)}
        <Popover open={open} onOpenChange={setOpen}><PopoverTrigger render={<IconButton size="sm" label="Add a reaction"><SmilePlus /></IconButton>} /><PopoverContent size="auto" pad="none" align="start" aria-label="Add a reaction"><EmojiPicker onPick={e => { if (!list.some(x => x[0] === e && x[2])) hit(e); setOpen(false); }} /></PopoverContent></Popover></div>
    </div></div>
  );
}
```

## File upload (`file-upload`)

Drop, paste or choose files, and watch each one fill up as it is sent. Every file fills up from the bottom as it is sent.. On a phone: One big button for the photo library and one for the camera. Removing and trying again are 44px targets.

Do: `upload` gets one file and tells how far it is. Snaz does the queue, cancel and retry. `layout="tiles"` for photos of a home or a product. Say the limits before people choose, not after.
Avoid: Changing a profile photo. Use Avatar with a button.

**FileUpload** Drop, paste or choose files. Each one fills up as it is sent, and can be cancelled or tried again.
- `value?`: `UploadItem[]`
- `defaultValue?`: `UploadItem[]`
- `onValueChange?`: `(items: UploadItem[]) => void`
- `upload?`: `UploadFn`. Sends one file. Leave it out to only collect files and send them with the form.
- `title?`: `React.ReactNode`. First line in the box. Written from `accept` when left out.
- `hint?`: `React.ReactNode`
- `layout?`: `'list' \| 'tiles' \| 'row'`, default `'list'`. `tiles` shows photos in a grid, for listings and albums. `row` is one slim line, for tight forms.
- `camera?`: `boolean`. Phones get a second button that opens the camera. On when only pictures are accepted.
- `pasteAnywhere?`: `boolean`
- `disabled?`: `boolean`
- `name?`: `string`
- `accept?`: `string`
- `maxSize?`: `number`
- `maxFiles?`: `number`
- `multiple?`: `boolean`, default `true`

```tsx
const send: UploadFn = (file, { onProgress, signal }) => new Promise((ok, no) => {
  let p = 0; const bad = /invoice/i.test(file.name) && !tried.has(file.name), t = setInterval(() => { p += 0.03 + Math.random() * 0.06; onProgress(p); if (bad && p > 0.6) { clearInterval(t); tried.add(file.name); no(new Error('The connection dropped. Try again.')); } if (p >= 1) { clearInterval(t); ok(); } }, 110); signal.addEventListener('abort', () => clearInterval(t));
});
const some: UploadItem[] = [
  { id: 'a', name: 'Lease agreement, Rua das Flores 41, signed by both.pdf', size: 2_412_000, type: 'application/pdf', status: 'uploading', progress: 0.62 }, { id: 'b', name: 'living room.jpg', size: 4_870_000, type: 'image/jpeg', preview: './photos/room.jpg', status: 'uploading', progress: 0.38 },
  { id: 'c', name: 'Water bill November.pdf', size: 184_000, type: 'application/pdf', status: 'done' }, { id: 'd', name: 'Walkthrough.mov', size: 1_240_000_000, type: 'video/quicktime', status: 'error', error: 'Too large. The limit is 25 MB.', canRetry: false },
];
export function Documents() { return <div style={{ maxWidth: 520 }}><FileUpload accept="image/*,application/pdf" maxSize={25_000_000} upload={send} defaultValue={some} /></div>; }
```

## Icon picker (`icon-picker`)

People pick the icon your app wears on their home screen. You see it in its place, among other apps, before you choose. On a phone: The same.

Do: Settings, or a thank you for people who pay.
Avoid: Picking from many symbols. Use Emoji picker.

**IconPicker** A corner of a home screen, and the icons to put on it.
- `app`: `string`
- `icons`: `readonly AppIcon[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `onLocked?`: `(value: string) => void`
- `label?`: `string`, default `'App icon'`
- `words?`: `{ locked?: string }`

```tsx
const wave = (ground: string, line: string) => <svg viewBox="0 0 60 60" style={{ background: ground }}><path d="M10 38c7 0 7-14 14-14s7 14 14 14 7-14 14-14" fill="none" stroke={line} strokeWidth="6" strokeLinecap="round" /></svg>;
export function Home() { const [say, set] = React.useState(''); return <div style={{ display: 'grid', gap: 12 }}><IconPicker app="Tide" onLocked={v => set(`${v} comes with Tide Plus.`)} icons={[{ value: 'Harbour', label: 'Harbour', picture: wave('#0f4c5c', '#e9f5f2') }, { value: 'Paper', label: 'Paper', picture: wave('#f4efe6', '#1c1b19') }, { value: 'Coral', label: 'Coral', picture: wave('#ff6b57', '#fff3ee') }, { value: 'Night', label: 'Night', picture: wave('#101225', '#8ea2ff') }, { value: 'Gold', label: 'Gold', picture: wave('#1d1a12', '#e8bf5a'), locked: true }, { value: 'Aurora', label: 'Aurora', picture: wave('linear-gradient(150deg, #17c3a2, #5b3df5)', '#ffffff'), locked: true }]} /><p role="status" style={{ margin: 0, minHeight: 22 }}>{say}</p></div>; }
```

## Native select (`native-select`)

The phone's or browser's own list, in a field that matches the rest. Its two arrows work: step to the next option without opening anything.. On a phone: Opens the wheel on iPhone and the system list on Android, which people already know.

Do: Plain text choices like month, year or country. Pages that must work before JavaScript loads. Autofill: set `autoComplete="country"` and the browser fills it in.
Avoid: Choices that need icons, descriptions or search. Use Select or Combobox.

**NativeSelect** The browser's own list with our looks on the closed field. Works before JavaScript loads and inside any form.
- `size?`: `'sm' \| 'md' \| 'lg' \| 'default'`, default `'md'`
- `variant?`: `'well' \| 'plate' \| 'ghost'`, default `'well'`
- `start?`: `React.ReactNode`

```tsx
const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
export function CardExpiry() {
  return <div style={{ display: 'grid', gridTemplateColumns: '1.4fr 1fr', gap: 12, maxWidth: 360 }}><Field label="Expires in"><NativeSelect defaultValue="4" autoComplete="cc-exp-month">{months.map((m, i) => <NativeSelectOption key={m} value={i + 1}>{m}</NativeSelectOption>)}</NativeSelect></Field><Field label="Year"><NativeSelect defaultValue="2029" autoComplete="cc-exp-year">{Array.from({ length: 10 }, (_, i) => <NativeSelectOption key={i}>{2026 + i}</NativeSelectOption>)}</NativeSelect></Field></div>;
}
```

## Quantity (`quantity`)

Add to cart, then change how many, without leaving the product. One button is cut into three, right where you pressed it.. On a phone: Every piece is at least 44px. Hold plus or minus to count quickly.

Do: Food, groceries and shops where people add many things. `label` when it is the main button of the page. `max` and `limitText` when stock is low.
Avoid: Amounts over about 100. Use a number field.

**Quantity** Add to cart and change the amount in the same place.
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(value: number) => void`
- `max?`: `number`, default `99`
- `step?`: `number`, default `1`
- `label?`: `React.ReactNode`. Starts as a full button with these words, then splits into minus, number and plus. Without it, only a plus shows.
- `item`: `string`. What is being counted, for screen readers: "Oat milk".
- `limitText?`: `string`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `variant?`: `'solid' \| 'plate'`, default `'solid'`
- `tone?`: `string`
- `align?`: `'start' \| 'end'`, default `'end'`
- `keepOpen?`: `boolean`
- `disabled?`: `boolean`
- `name?`: `string`

```tsx
const goods = [{ name: 'Sicilian lemons', about: 'Net of 5', price: 3.4, photo: 'citrus', n: 2 }, { name: 'Filter coffee', about: 'Ethiopia', price: 12.5, photo: 'coffee', n: 0 }];
export function OnProducts() {
  const [n, set] = React.useState(goods.map(g => g.n)), total = goods.reduce((a, g, i) => a + g.price * n[i]!, 0);
  return (
    <div style={{ maxWidth: 420, display: 'grid', gap: 14 }}>
      <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 12 }}>{goods.map((g, i) => <Card key={g.name} pad="none"><div style={{ position: 'relative' }}><img src={`./photos/${g.photo}.jpg`} alt="" style={{ display: 'block', width: '100%', aspectRatio: '1', objectFit: 'cover' }} /><Quantity size="sm" item={g.name} value={n[i]} onValueChange={v => set(a => a.map((x, k) => k === i ? v : x))} max={12} style={{ position: 'absolute', insetInlineEnd: 10, bottom: 10 }} /></div><div style={{ padding: '12px 14px 14px' }}><Text size="sm" weight="medium">{g.name}</Text><div style={{ display: 'flex', justifyContent: 'space-between' }}><Text size="xs" ink={2}>{g.about}</Text><Text size="xs" num weight="medium">€{g.price.toFixed(2)}</Text></div></div></Card>)}</div>
      <Text size="sm" ink={2} num>{n.reduce((a, b) => a + b, 0)} items, €{total.toFixed(2)}</Text>
    </div>
  );
}
```

## Rating (`rating`)

Give a score in stars, or show the average others gave. Each star is bigger than the last, and half a star is really cut in half.. On a phone: Stars grow to thumb size. Slide across them and feel a tick for each one before you let go.

Do: `words` so people know what each star means. Show the number of ratings next to an average. `step={0.5}` for films and food.
Avoid: Yes or no questions. Use thumbs up and down. More than 5 stars on a phone.

**Rating** Score something from 0 to 5. Slide a finger over the stars, or press one.
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(value: number) => void`
- `onPreview?`: `(value: number \| null) => void`
- `max?`: `number`, default `5`
- `step?`: `1 \| 0.5`, default `1`
- `readOnly?`: `boolean`
- `disabled?`: `boolean`
- `icon?`: `React.ReactElement`. Any lucide icon element.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`, default `'warn'`
- `name?`: `string`
- `words?`: `string[]`. What each score means, like "Poor" to "Superb". Shown beside the stars and read aloud.
- `clearable?`: `boolean`, default `true`

```tsx
export function Review() {
  const [v, set] = React.useState(4);
  return (
    <div style={{ maxWidth: 400 }}><Card>
      <div style={{ display: 'flex', gap: 14, alignItems: 'center' }}><img src="./photos/coffee.jpg" alt="" style={{ width: 64, height: 64, objectFit: 'cover', borderRadius: 'min(var(--sz-r-1), 16px)' }} /><div style={{ display: 'grid', gap: 3 }}><Heading level={3} size="md">Fábrica Coffee, Chiado</Heading><div style={{ display: 'flex', gap: 7, alignItems: 'center' }}><Rating readOnly size="xs" value={4.6} aria-label="Average" /><Text as="span" size="xs" ink={2} num>4.6 from 1,284 visits</Text></div></div></div>
      <Rating value={v} onValueChange={set} aria-label="Your visit" words={['Not again', 'So so', 'Good', 'Very good', 'Superb']} />
    </Card></div>
  );
}
```

## Select (`select`)

Choose from a short list you can read in one go. The list is the rest of the field, pulled open, and it is cut again around what you picked.. On a phone: The list rises from the bottom as a sheet with tall rows. Swipe it down to close.

Do: 5 to 15 choices. Pass `options` for the short way, or build it from parts. Add a description when the names alone do not explain the difference.
Avoid: 2 to 4 choices. Show them all with a radio group. Long lists. Use a combobox so people can type.

**Select** Pick one (or `multiple`) from a list that people can read through. More than about 15 choices: use Combobox, so they can type.
- `options?`: `(SelectOption<Value> \| SelectOptionGroup<Value>)[]`. The short way: pass the choices and skip the parts. Groups are `{ label, options }`.
- `placeholder?`: `string`. Used with `options`.
- `size?`: `SelectTriggerProps['size']`
- `variant?`: `SelectTriggerProps['variant']`
- `className?`: `string`
- `title?`: `React.ReactNode`. Heading of the sheet on phones, where the field itself is covered.
- `aria-label?`: `string`

**SelectTrigger**
- `size?`: `'sm' \| 'md' \| 'lg' \| 'default'`, default `'md'`
- `variant?`: `'well' \| 'plate' \| 'ghost'`, default `'well'`

**SelectValue** Shows the chosen label with its icon. Several choices become "Oat milk, Honey +2".
- `plain?`: `boolean`

**SelectContent** The list. Floats on a computer, rises as a sheet on a phone.
- `position?`: `'popper' \| 'item-aligned'`, default `'popper'`. `item-aligned` opens with the chosen item right on top of the trigger, like menus on a Mac.
- `side?`: `'top' \| 'bottom' \| 'left' \| 'right'`, default `'bottom'`
- `align?`: `'start' \| 'center' \| 'end'`, default `'start'`
- `sideOffset?`: `number`, default `6`

**SelectItem**
- `icon?`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `end?`: `React.ReactNode`

```tsx
const speeds = [
  { value: 'bike', label: 'Bike courier', description: 'Today, 17:30 to 18:15', icon: <Bike />, end: '€6.90' }, { value: 'express', label: 'Express', description: 'Tomorrow before noon', icon: <Zap />, end: '€4.50' },
  { value: 'standard', label: 'Standard', description: 'Tue 29 or Wed 30 December', icon: <Clock3 />, end: 'Free' }, { value: 'pickup', label: 'Pick up in Alfama', description: 'Closed until 2 January', icon: <Store />, disabled: true },
];
export function Delivery() {
  return <div style={{ maxWidth: 360, display: 'grid', gap: 18 }}><Field label="Delivery" hint="Order before 15:00 for the bike courier."><Select options={speeds} defaultValue="express" title="Delivery" /></Field><Field label="Country"><Select placeholder="Choose a country" options={['Austria', 'Belgium', 'Denmark', 'Estonia', 'Finland', 'Greece', 'Ireland', 'Italy', 'Latvia', 'Malta', 'Norway', 'Portugal', 'Slovenia', 'Spain', 'Sweden'].map(c => ({ value: c, label: c }))} /></Field></div>;
}
```

## Signature pad (`signature-pad`)

Sign with a finger, a pen or a mouse, in ink that looks like ink. The ink thins when you are quick, and lifts off the paper when you take it back.. On a phone: The page stays still while you sign, a resting palm is ignored, and the drawing survives turning the phone.

Do: Say above it what people agree to. Give `signer` so the typed version is filled in. Save the SVG. It is small and sharp at any size.
Avoid: Drawing pictures. This has one pen. Asking for a signature when a tick box is enough.

**SignaturePad** Sign with a finger, a pen or a mouse. The ink gets thinner when you are fast, and follows the pressure of a real pen.
- `ref?`: `React.Ref<SignaturePadHandle>`
- `onValueChange?`: `(svg: string \| null) => void`
- `signer?`: `string`. Who signs, printed under the line. Also fills in the typed version.
- `prompt?`: `string`, default `'Sign here'`
- `penSize?`: `number`, default `4.2`
- `typing?`: `boolean`, default `true`. A way to sign without drawing, for keyboards, screen readers and shaky hands. On by default.
- `height?`: `number`, default `190`
- `disabled?`: `boolean`
- `name?`: `string`

```tsx
export function Lease() {
  const pad = React.useRef<SignaturePadHandle>(null), [svg, set] = React.useState<string | null>(null), [done, setDone] = React.useState(false);
  return (
    <div style={{ maxWidth: 480 }}><Card>
      <div style={{ display: 'grid', gap: 4 }}><Heading level={3} size="lg">Sign the lease</Heading><Text size="sm" ink={2}>Rua das Flores 41, from 1 February 2027 for 12 months at €1,150 a month.</Text></div>
      <SignaturePad ref={pad} signer="Inês Carvalho" onValueChange={v => { set(v); setDone(false); }} />
      <Button block size="lg" disabled={!svg} onClick={() => setDone(true)}>{done ? 'Signed on 26 December 2026' : 'Sign and send'}</Button>
    </Card></div>
  );
}
```

## Slider (`slider`)

Pick a value by feel, or a range with two thumbs. The track is really cut in two, the cut opens under your finger, and the value leans back as you move.. On a phone: The thumb grows under your finger, the number floats above it, and each step gives a tiny tick you can feel.

Do: Show the value. People want to know where they landed. `variant="block"` when it is the main control on a phone screen. Marks when only some values make sense.
Avoid: Exact amounts like a bank transfer. Use a number field. Very long ranges, where one pixel jumps many steps.

**Slider** For values people feel their way to: volume, price, size. If the exact number matters, use a number field.
- `value?`: `number \| number[]`. One number, or two for a range.
- `defaultValue?`: `number \| number[]`
- `onValueChange?`: `(value: any, details: Parameters<NonNullable<Root['onValueChange']>>[1]) => void`
- `label?`: `React.ReactNode`. Shown above the track with the value beside it.
- `showValue?`: `boolean`
- `ticks?`: `number \| SliderTick[]`. Marks on the track. A number spreads that many evenly; a list places them, with labels if you like.
- `bubble?`: `'hold' \| 'always' \| 'never'`, default `'hold'`. The value that floats above the thumb while it is held.
- `format?`: `Intl.NumberFormatOptions \| ((value: number) => string)`. Number options like `{ style: 'currency', currency: 'EUR' }`, or your own function.
- `variant?`: `'fader' \| 'block'`, default `'fader'`. `fader` is a thin track with a cap. `block` is one solid bar cut in two, tall enough for a thumb, with room for an icon and text.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `aria-label?`: `string`. Defines a string value that labels the current element.
- `thumbLabels?`: `string[]`

```tsx
const eur = (v: number) => `€${v}`;
export function Showcase() {
  return (
    <div style={{ display: 'grid', gap: 28, maxWidth: 400 }}>
      <Slider label="Price per night" min={20} max={400} step={5} defaultValue={[85, 240]} format={eur} thumbLabels={['Lowest price', 'Highest price']} />
      <div style={{ display: 'grid', gap: 10 }}><Slider variant="block" label="Brightness" start={<Sun />} defaultValue={64} format={v => `${v}%`} bubble="never" /><Slider variant="block" tone="neutral" label="Volume" start={<Volume2 />} defaultValue={38} format={v => `${v}%`} bubble="never" /></div>
      <Slider label="Roast" min={1} max={5} defaultValue={3} ticks={[{ value: 1, label: 'Light' }, { value: 2 }, { value: 3, label: 'Medium' }, { value: 4 }, { value: 5, label: 'Dark' }]} format={v => ['Light', 'Light medium', 'Medium', 'Medium dark', 'Dark'][v - 1]!} />
    </div>
  );
}
```

## Swatch picker (`swatch-picker`)

Choose a colour, a fabric or a size in a shop. Colours stand like paint chips cut from one strip, and the one you pick is pulled up.. On a phone: Dots grow and every option has a 44px place to tap.

Do: Name every colour. "Moss" sells better than a green dot, and screen readers need it. Keep sold out options visible. `allowSoldOut` with a "Tell me when it is back" button.
Avoid: More than about 12 options. Use Select. Free colour choice. Use the color picker.

**SwatchPicker** Colours, fabrics and sizes in a shop. Sold out options stay visible, because knowing they exist matters.
- `options`: `SwatchOption<V>[]`
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`
- `label?`: `string`. Name of the choice. The chosen option is written next to it.
- `action?`: `React.ReactNode`
- `look?`: `'strip' \| 'dot' \| 'tile' \| 'key'`. Chosen for you: colours stand in a strip, pictures become tiles, words become keys. `dot` takes the least room, for product cards.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `allowSoldOut?`: `boolean`
- `soldOutText?`: `string`, default `'sold out'`

```tsx
const colours = [{ value: 'moss', label: 'Moss', color: '#5d6b4a' }, { value: 'clay', label: 'Terracotta', color: '#b9603f' }, { value: 'milk', label: 'Milk', color: '#f3efe6' }, { value: 'ink', label: 'Ink', color: '#23262b' }, { value: 'sand', label: 'Sand and ink', color: ['#d8c3a2', '#23262b'], note: 'new' }, { value: 'sky', label: 'Winter sky', color: '#9db8c9', soldOut: true }];
export function Jacket() {
  const [c, setC] = React.useState('moss'), [s, setS] = React.useState('m'), sold = s === 'xs';
  return (
    <div style={{ maxWidth: 380, display: 'grid', gap: 22 }}>
      <div><Heading level={3} size="xl">Waxed field jacket</Heading><Text ink={2} num>€218.00, made in Guimarães</Text></div>
      <SwatchPicker label="Colour" options={colours} value={c} onValueChange={setC} />
      <SwatchPicker label="Size" allowSoldOut action={<Button variant="link">Size guide</Button>} value={s} onValueChange={setS} options={[{ value: 'xs', label: 'XS', soldOut: true }, { value: 's', label: 'S' }, { value: 'm', label: 'M' }, { value: 'l', label: 'L' }, { value: 'xl', label: 'XL' }]} />
      <Button size="lg" block variant={sold ? 'plate' : 'solid'}>{sold ? 'Tell me when XS is back' : 'Add to bag'}</Button>
    </div>
  );
}
```

## Wheel picker (`wheel-picker`)

Spin one or more drums to set a time, a date or a weight. Each drum is a block cut in three, and what you picked is the piece in the middle.. On a phone: It follows the finger, keeps its speed after a flick and always stops on a choice. You feel a tick for every row that passes.

Do: Inside a sheet, with a button under it. `loop` for hours, minutes and months. Up to 4 short columns.
Avoid: Far away dates like a birthday in 1962. Let people type. Long names that do not fit in a column.

**WheelPicker** Holds one or more columns that share the band in the middle.
- `rows?`: `3 \| 5 \| 7`

**WheelColumn**
- `options`: `readonly (V \| WheelOption<V>)[]`. Plain values, or `{ value, label }`.
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`
- `loop?`: `boolean`. After the last one comes the first one again.
- `aria-label`: `string`. Defines a string value that labels the current element.
- `align?`: `'start' \| 'center' \| 'end'`
- `disabled?`: `boolean`

```tsx
const hours = range(24), minutes = range(60);
export function Alarm() {
  const [h, setH] = React.useState(6), [m, setM] = React.useState(45), mins = (h * 60 + m - (22 * 60 + 30) + 1440) % 1440;
  return <div style={{ maxWidth: 340, display: 'grid', gap: 14 }}><WheelPicker aria-label="Alarm time"><WheelColumn aria-label="Hour" loop options={hours} value={h} onValueChange={setH} align="end" /><WheelText>:</WheelText><WheelColumn aria-label="Minute" loop options={minutes} value={m} onValueChange={setM} align="start" /></WheelPicker><Text size="sm" ink={2} style={{ textAlign: 'center' }}>{Math.floor(mins / 60)} h {mins % 60} min of sleep if you go to bed at 22:30</Text></div>;
}
```
