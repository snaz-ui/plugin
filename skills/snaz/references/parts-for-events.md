# For events

## Guest list (`guest-list`)

The list at the door: find the name, let them in, and see how full the room is. Every party stands at its own door. Press, and they step inside.. On a phone: One thumb: press the row for everyone, or one head when the others are still parking.

Do: Doors, weddings, openings, school evenings, tours. Finds names without accents, and suggests close ones when it was heard wrong. Pass `capacity`, and it stops when the room is full.
Avoid: Selling at the door. Use `box-office`.

**GuestList** The list at the door. Every name has its people in front of a door. Press the name and they walk in, or press one of them.
- `guests`: `Guest[]`
- `onInsideChange?`: `(guest: Guest, inside: number) => void`
- `capacity?`: `number`. How many people the room may hold. The last ones are counted out loud.
- `others?`: `number`, default `0`
- `onAdd?`: `(name: string) => void`. Lets the door add someone who is not on the list. Gets what was typed.
- `bare?`: `boolean`
- `locale?`: `string`
- `label?`: `string`, default `'Guest list'`
- `placeholder?`: `string`, default `'Type a name'`
- `autoFocus?`: `boolean`

```tsx
const at = (h: number, m: number) => new Date(2026, 11, 26, h, m);
const guests: Guest[] = [
  { id: '1', name: 'Björg Aune', size: 2, list: 'Salt Choir' }, { id: '2', name: 'Kwame Boateng', size: 4, inside: 3, list: 'Kelpie' }, { id: '3', name: 'Zofia Wójcik', size: 1, inside: 1, list: 'Press', at: at(18, 52) }, { id: '4', name: 'Tomás Oliveira', size: 6, list: 'Ropeworks friends', note: 'Step-free way in' },
  { id: '5', name: 'Leila Haddad', size: 3, list: 'Mira Voss' }, { id: '6', name: 'Laksevåg School Band', size: 26, inside: 11, list: 'Neighbours' }, { id: '7', name: 'Henrik Lie', size: 2, inside: 2, list: 'Kelpie', at: at(19, 5) }, { id: '8', name: 'Ada Nwosu', list: 'Press', note: 'Carries a camera case' },
];
export function AtTheDoor() { const [list, set] = React.useState(guests); return <div style={{ maxWidth: 620 }}><GuestList guests={list} onInsideChange={(g, n) => set(l => l.map(x => (x.id === g.id ? { ...x, inside: n, at: at(19, 24) } : x)))} capacity={420} others={371} onAdd={name => set(l => [...l, { id: String(l.length + 1), name, list: 'At the door', inside: 1, at: at(19, 24) }])} locale="en-GB" /></div>; }
```

## Line-up (`line-up`)

Every stage side by side, hour by hour. People pick what they want to see, and clashes sort themselves out. Two picks clash, a cut joins them, and where you put it is when you walk.. On a phone: Three stages fit a phone. With more, it moves sideways and the hours stay. Drag the time to choose when to leave.

Do: Festivals, conferences, film days, school open days. Give the minutes on foot between stages, and it counts them. Say changes on the set itself: "Moved to 21:30".
Avoid: One stage only. A `list` is quicker to read.

**LineUp** Every stage side by side, hour by hour. Pick what you want to see. Where two picks clash, a cut runs from one to the other, and where you put it is when you walk.
- `stages`: `LineUpStage[]`
- `sets`: `LineUpSet[]`
- `picks?`: `string[]`
- `defaultPicks?`: `string[]`, default `[]`
- `onPicksChange?`: `(picks: string[]) => void`
- `leaves?`: `Record<string, number>`. When people leave one set for another: `{ "kelpie>nattlys": 1798318800000 }`.
- `defaultLeaves?`: `Record<string, number>`, default `{}`
- `onLeavesChange?`: `(leaves: Record<string, number>) => void`
- `now?`: `Date`. Draws the line for now and fades what is over.
- `hour?`: `number`
- `mine?`: `boolean`
- `height?`: `number \| string`. Its own scroll area, with the stages staying on top.
- `step?`: `number`, default `5`
- `locale?`: `string`
- `timeZone?`: `string`
- `label?`: `string`, default `'Line-up'`
- `onOpen?`: `(set: LineUpSet) => void`. Opens more about a set. Without it, pressing a set picks it.

```tsx
export const stages: LineUpStage[] = [{ id: 'slip', name: 'Slip', walk: { boiler: 4, rope: 9 } }, { id: 'boiler', name: 'Boiler', walk: { rope: 6 } }, { id: 'rope', name: 'Rope Hall' }];
const t = (h: number, m = 0) => new Date(2026, 11, 26, h, m), s = (id: string, act: string, stage: string, a: Date, b: Date, more: Partial<LineUpSet> = {}): LineUpSet => ({ id, act, stage, start: a, end: b, ...more });
export const saturday: LineUpSet[] = [
  s('salt', 'Salt Choir', 'slip', t(16), t(17), { note: 'Forty voices, no microphones' }), s('mira', 'Mira Voss', 'slip', t(17, 30), t(18, 45)), s('kelpie', 'Kelpie', 'slip', t(19, 30), t(21), { note: 'Fiddle and two drummers' }), s('dry', 'Dry Dock', 'slip', t(21, 40), t(23)),
  s('ama', 'Ferro & Ama', 'boiler', t(16, 30), t(17, 45)), s('otsuka', 'Ōtsuka Trio', 'boiler', t(18, 20), t(19, 50), { note: 'Koto, bass, tape' }), s('nattlys', 'Nattlys', 'boiler', t(20, 30), t(22), { note: 'First show in six years' }), s('slow', 'Slow Ferry', 'boiler', t(22, 30), t(23, 30)),
  s('tide', 'Tidemark', 'rope', t(17), t(18)), s('lower', 'The Lower Deck', 'rope', t(18, 45), t(20), { change: 'Late, 18:45' }), s('boreale', 'Boréale', 'rope', t(20, 45), t(22, 15), { note: 'Eleven people, one organ' }), s('last', 'Last Orders', 'rope', t(22, 45), t(23, 30)),
];
export function OneNight() { const [only, set] = React.useState('all'); return <div style={{ maxWidth: 720, display: 'grid', gap: 12 }}><Segmented value={only} onValueChange={(v: string) => set(v)} options={[{ value: 'all', label: 'Everything' }, { value: 'mine', label: 'My night' }]} aria-label="Show" /><LineUp stages={stages} sets={saturday} mine={only === 'mine'} defaultPicks={['mira', 'otsuka', 'kelpie', 'nattlys']} now={t(18, 30)} locale="en-GB" label="Mellom, Saturday" /></div>; }
```

## Ticket (`ticket`)

A ticket that pulls apart along its perforation, with a code inside that every scanner can read. Pull the stub: the perforation holds, gives, and the code is inside. On a phone: Drag the stub down with a thumb. The code has its own white paper, so it scans in dark mode too.

Do: Concerts, trains, museums, vouchers, a coat check. Write the code in letters too, for when the scanner gives up.
Avoid: Coupons with nothing to scan.

**TicketCode** A real QR code, drawn from your text. Works with every scanner, needs no network.
- `value`: `string`
- `level?`: `'L' \| 'M' \| 'Q' \| 'H'`, default `'M'`
- `round?`: `number`, default `1`
- `label?`: `string`, default `'Ticket code'`

**Ticket** A ticket you pull apart along its perforation. The code is inside.
- `title`: `React.ReactNode`. What it lets you into.
- `over?`: `React.ReactNode`
- `under?`: `React.ReactNode`
- `fields?`: `{ label: string; value: React.ReactNode }[]`, default `[]`. Facts, in the order people look for them: Doors, Gate, Seat.
- `image?`: `string`
- `imageAlt?`: `string`, default `''`
- `code?`: `string`. Text inside the QR code.
- `codeText?`: `string`
- `codeLevel?`: `'L' \| 'M' \| 'Q' \| 'H'`
- `stub?`: `React.ReactNode`. What stays on the stub: a name, a seat.
- `state?`: `'valid' \| 'used' \| 'expired'`, default `'valid'`
- `stateText?`: `string`
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `pullLabel?`: `string`, default `'Pull to show code'`
- `closeLabel?`: `string`, default `'Close'`
- `liveLabel?`: `string`, default `'Live'`

```tsx
export function Concert() {
  return <Ticket image="./photos/stage.jpg" over="Verftet, Bergen" title="Low Tide Choir" under="Friday 8 January 2027" fields={[{ label: 'Doors', value: '19:00' }, { label: 'Gate', value: 'B' }, { label: 'Standing', value: 'Floor' }]} code="SNAZ-BGO-0801-7Q4M2" codeText="7Q4M 2BGO" stub={<><Text size="sm" weight="medium">Wanjiru Kamau</Text><Text size="xs" ink={2}>1 of 2</Text></>} />;
}
```
