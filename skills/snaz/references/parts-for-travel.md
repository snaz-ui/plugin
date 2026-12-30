# For travel

## Boarding pass (`boarding-pass`)

A ticket for a plane, a train or a boat, with a stub that tears off along the holes. Each half has the sky of its own hour: the evening you leave, the morning you land.. On a phone: Pull the stub down with a thumb. Every hole that gives is a tick you can feel. On a wide screen the stub is on the side.

Do: Travel apps and check-in Anything used once on a certain day: a lift pass, a guided tour, a transfer
Avoid: Entry to a show with no journey in it. Use Ticket

**BoardingPass** A ticket for a plane, a train or a boat. Its two halves have the sky of the hour you leave and the hour you land, and the stub tears off along the holes.
- `from`: `PassPlace`
- `to`: `PassPlace`
- `departs`: `string`. With the offset of the place, so it shows the clock on the wall there: "2026-12-28T19:40+05:45".
- `arrives`: `string`
- `passenger`: `string`
- `number?`: `string`
- `carrier?`: `React.ReactNode`
- `facts?`: `{ label: string; value: string; was?: string }[]`, default `[]`. Facts in the order you need them. `was` shows what it used to be, crossed out.
- `keep?`: `string`, default `'Seat'`
- `code`: `string`. Text inside the code.
- `codeText?`: `string`
- `was?`: `string`
- `torn?`: `boolean`
- `defaultTorn?`: `boolean`, default `false`
- `onTornChange?`: `(torn: boolean) => void`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const box = { maxWidth: 400, marginInline: 'auto' };
export function Flight() { return <div style={box}><BoardingPass locale="en-GB" from={{ code: 'KTM', name: 'Kathmandu' }} to={{ code: 'LIS', name: 'Lisbon' }} departs="2026-12-28T19:40+05:45" arrives="2026-12-29T07:55+00:00" passenger="Asha Rai" carrier="Himal Air" number="HA 218" code="RAI/ASHA KTMLIS HA0218 362 14C 0042" codeText="K7Q2MX" facts={[{ label: 'Boards', value: '18:55' }, { label: 'Gate', value: '4' }, { label: 'Group', value: '2' }, { label: 'Seat', value: '14C' }]} /></div>; }
```

## Fare calendar (`fare-calendar`)

A month of prices with the whole trip in it. Slide the trip until the total is right. Every week is a skyline of prices, and your trip is one piece you slide over it.. On a phone: Put a thumb on the trip and move it. Pull its last day to stay longer.

Do: Flights and trains with a price per day Hotels and cabins with a price per night
Avoid: When the price is the same every day. Use Date range picker

**FareCalendar** A month of prices drawn as a skyline: low days are cheap days. The whole trip is one piece you slide until the total is right.
- `prices`: `Prices`. A price for every day you can start: { "2026-12-27": 84 }. Days left out, or null, cannot be picked.
- `back?`: `Prices`
- `how?`: `'fare' \| 'night'`, default `'fare'`. `fare` adds the day out and the day back. `night` adds every night, for hotels.
- `value?`: `Day \| null`. First day of the trip.
- `defaultValue?`: `Day \| null`, default `null`
- `onValueChange?`: `(start: Day, trip: { end: Day; nights: number; total: number }) => void`
- `nights?`: `number`. 0 for one way.
- `defaultNights?`: `number`, default `7`
- `onNightsChange?`: `(n: number) => void`
- `minNights?`: `number`, default `0`
- `maxNights?`: `number`, default `30`
- `month?`: `string`. "2027-01"
- `defaultMonth?`: `string`
- `onMonthChange?`: `(m: string) => void`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `weekStartsOn?`: `0 \| 1 \| 6`, default `1`
- `words?`: `Partial<typeof WORDS>`

```tsx
const out = fares('2026-12-27', 92, 92), home = fares('2026-12-27', 106, 84), box = { maxWidth: 460, marginInline: 'auto' };
export function Flights() { return <div style={box}><FareCalendar locale="en-GB" prices={out} back={home} defaultValue="2027-01-10" defaultNights={6} /></div>; }
```

## Seat map (`seat-map`)

Choose seats on a plane, a train, a bus or in a cinema. You describe a row in a few letters and it draws the rest. Rows stand as far apart as your knees will. You see the knee room before you pay for it.. On a phone: Seats grow to fill the width, so even a wide cabin can be pressed. The people stay on top while the cabin scrolls.

Do: Flights, trains, coaches Cinemas, theatres, lecture halls
Avoid: Tables in a restaurant. Use Table map

**SeatMap** Seats on a plane, a train, a bus or in a cinema, from a few lines of data. Rows stand as far apart as the knee room is.
- `sections`: `SeatSection[]`
- `taken?`: `string[]`, default `[]`
- `kind?`: `'plane' \| 'train' \| 'bus' \| 'cinema'`, default `'plane'`
- `people`: `string[]`. One name for each seat you need. Their initials go on the seats.
- `value?`: `string[]`
- `defaultValue?`: `string[]`
- `onValueChange?`: `(seats: string[]) => void`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `backward?`: `string[]`, default `[]`
- `label?`: `string`, default `'Seats'`
- `words?`: `Partial<typeof WORDS>`

```tsx
const taken = '1A 1D 2D 2F 4B 4C 5A 5E 5F 6B 6C 6D 7A 7E 8C 8D 9A 9B 9F 10C 10D 10E 12A 12B 12F'.split(' ');
export function Plane() { return <div style={{ maxWidth: 400, marginInline: 'auto' }}><SeatMap kind="plane" people={['Asha Rai', 'Kofi Mensah', 'Yuki Tanaka']} defaultValue={['11D', '11E', '']} taken={taken} sections={[{ name: 'Front', rows: [1, 2], seats: 'A C D F', room: 96, price: 84 }, { name: 'Main cabin', rows: [4, 12], seats: 'ABC DEF', room: 76, wing: [6, 8], special: { 7: { room: 92, price: 29, note: 'exit row' }, 4: { room: 84, price: 18 } } }]} /></div>; }
```

## Split flap (`split-flap`)

A departures board. When a word changes, each letter flips through the alphabet until it gets there. Every letter is really cut in two, and the last leaf bounces once when it lands.. On a phone: Letters shrink to fit the row, and columns you mark as extra step aside.

Do: Departures, scores, daily specials, queue numbers One word on a landing page that changes
Avoid: Long texts, and numbers that change every second

**SplitFlap** Text on a departures board. When it changes, each letter flips through the alphabet until it is there.
- `value`: `string`. Any text. Letters outside the drum are set straight away.
- `length?`: `number`
- `align?`: `'start' \| 'end'`, default `'start'`
- `drum?`: `string`, default `DRUM`. The order of the letters on the drum. A flap turns through all of them on its way.
- `speed?`: `number`, default `62`
- `stagger?`: `number`, default `26`
- `intro?`: `boolean`
- `tone?`: `'accent' \| 'good' \| 'bad' \| 'warn' \| 'info'`

**FlapBoard** Rows of flaps under quiet labels: departures, scores, prices, who is up next.
- `rows`: `R[]`
- `columns`: `BoardColumn<R>[]`
- `rowKey?`: `(row: R, i: number) => React.Key`
- `label`: `string`
- `intro?`: `boolean`, default `true`

```tsx
const sets = [
  [['11:15', 'Lisbon', 'HA 218', '4', 'Boarding'], ['11:40', 'Zürich', 'EC 320', '9', 'On time'], ['12:05', 'Accra', 'KM 71', '22', 'On time'], ['12:20', 'Osaka', 'OS 9', '7', 'Delayed'], ['13:10', 'Kathmandu', 'HA 219', '4', 'On time']],
  [['11:40', 'Zürich', 'EC 320', '11', 'New gate'], ['12:05', 'Accra', 'KM 71', '22', 'Boarding'], ['12:55', 'Osaka', 'OS 9', '7', 'On time'], ['13:10', 'Kathmandu', 'HA 219', '4', 'On time'], ['13:25', 'Porto', 'TP 1931', '16', 'On time']],
];
export function Departures() {
  const [i, set] = React.useState(0);
  return <div style={{ display: 'grid', gap: 12, justifyItems: 'start' }}><FlapBoard label="Departures" rows={sets[i]!} columns={[{ key: 'time', label: 'Time', length: 5, value: r => r[0]! }, { key: 'to', label: 'To', length: 10, value: r => r[1]! }, { key: 'number', label: 'Number', length: 7, value: r => r[2]!, wide: true }, { key: 'gate', label: 'Gate', length: 2, align: 'end', value: r => r[3]! }, { key: 'state', label: 'Now', length: 8, value: r => r[4]!, tone: r => r[4] === 'Delayed' ? 'bad' : r[4] === 'Boarding' ? 'good' : r[4] === 'New gate' ? 'warn' : undefined }]} /><Button variant="plate" onClick={() => set(1 - i)}>Later</Button></div>;
}
```

## Trip line (`trip-line`)

A journey from door to door, with changes, walking, delays and the moment a connection stops working. The line is as long as the time it takes, and it breaks where you would miss your change.. On a phone: Runs from top to bottom with the times on the side. The one-bar look fits in a card.

Do: Trips with more than one leg Deliveries that change hands on the way
Avoid: One ride with no changes. Use a boarding pass or a plain line of text

**TripLine** A journey from door to door. The line is as long as the time it takes, and it breaks where a change will not work.
- `legs`: `TripLeg[]`
- `now?`: `Date \| number \| false`
- `changeNeeds?`: `number`, default `5`. Minutes a change needs. Less is tight, less than zero breaks the line.
- `look?`: `'steps' \| 'line'`, default `'steps'`
- `locale?`: `string`
- `onBroken?`: `React.ReactNode`. What to offer where the line is broken: a button to rebook.
- `words?`: `Partial<typeof WORDS>`

```tsx
const legs: TripLeg[] = [
  { mode: 'walk', from: 'Home', to: 'Milano Centrale', departs: '2026-12-27T12:44+01:00', arrives: '2026-12-27T12:56+01:00', note: 'through the park' },
  { mode: 'train', line: 'EC 320 to Basel', from: 'Milano Centrale', to: 'Stresa', departs: '2026-12-27T13:10+01:00', arrives: '2026-12-27T14:08+01:00', where: 'Platform 9', whereWas: '14', late: 6, stops: ['Rho Fiera', 'Gallarate', 'Arona'] },
  { mode: 'walk', from: 'Stresa station', to: 'Pier 2', departs: '2026-12-27T14:14+01:00', arrives: '2026-12-27T14:22+01:00', note: 'downhill to the lake' },
  { mode: 'boat', line: 'Hotel boat', from: 'Pier 2', to: 'The island', departs: '2026-12-27T14:30+01:00', arrives: '2026-12-27T14:47+01:00', note: 'It waits for you' },
];
const box = { maxWidth: 420, marginInline: 'auto' };
export function DoorToDoor() { return <div style={box}><TripLine locale="en-GB" legs={legs} now={Date.parse('2026-12-27T13:44+01:00')} /></div>; }
```
