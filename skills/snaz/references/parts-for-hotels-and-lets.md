# For hotels and lets

## Count back (`count-back`)

Everything that is out leaves an empty hook with a name on it: keys, tools, bikes, people on a tour. You see what is missing by the hole it leaves. One press hangs it back, and it swings.. On a phone: The same rail, line under line. Empty hooks take the room of three, so a thumb finds them at once.

Do: Keys at a front desk, tools on a site, radios after a shift, cards, boxes out of a van. People: a class, a tour, everybody in the building when the alarm rings. Take `shape="badge"` and give `call`. One `rail` for each kind or each order. Every rail counts for itself. 200 things are fine. What is here hangs in bunches, so the few that are missing stand out.
Avoid: Stock that is sold and does not come back. Take a table or Stat. Letting it say "back" before your server knows. Return the promise from `onBack`.

**CountBack** A rail with a hook for everything. What is out leaves its hook empty, with a name and a time on it. One press hangs it back.
- `items?`: `CountThing[]`
- `defaultItems?`: `CountThing[]`, default `[]`
- `onChange?`: `(items: CountThing[]) => void`
- `onBack?`: `(thing: CountThing) => unknown`. Something came back. Give back a promise and the hook stays empty until your server knows it.
- `people?`: `string[]`. Who may take things. With this list, a press on something that hangs here gives it out.
- `onTake?`: `(thing: CountThing, who: string) => unknown`
- `onClose?`: `() => unknown`. Shows a button for the end of the day. It says no while a hook is empty.
- `roomy?`: `number`. From this many things on a rail, the ones that are here hang in bunches.
- `now?`: `Date \| string \| number`
- `locale?`: `string`
- `words?`: `Partial<CountBackWords>`

```tsx
const N = '2026-12-26T16:40', wait = () => new Promise<void>(r => setTimeout(r, 600));
const flats: CountThing[] = [
  { id: '11', name: 'Flat 11' }, { id: '12', name: 'Flat 12' }, { id: '14', name: 'Flat 14', out: { who: 'Demir Plumbing', since: '2026-12-22T09:15', due: '2026-12-23T18:00', call: '+31 20 555 0142' } }, { id: '15', name: 'Flat 15' }, { id: '21', name: 'Flat 21' }, { id: '22', name: 'Flat 22' }, { id: '23', name: 'Flat 23', out: { who: 'Oksana', since: '2026-12-26T14:05', note: 'Cleaning' } }, { id: '24', name: 'Flat 24' }, { id: 'c', name: 'Cellar' }, { id: 'r', name: 'Roof' },
].map(t => ({ ...t, rail: 'Keys', shape: 'key' as const }));
export function KeyRail() { return <CountBack defaultItems={[...flats, { id: 'v1', name: 'Fuel card 1', shape: 'card', rail: 'Cards and tools' }, { id: 'v2', name: 'Fuel card 2', shape: 'card', rail: 'Cards and tools' }, { id: 'd', name: 'Large drill', shape: 'drill', rail: 'Cards and tools', out: { who: 'Tomasz', since: '2026-12-26T08:10', due: '2026-12-26T18:00' } }, { id: 'w', name: 'Pipe wrench', shape: 'tool', rail: 'Cards and tools' }]} people={['Oksana', 'Tomasz', 'Femi']} onBack={wait} onTake={wait} now={N} locale="en-GB" />; }
```

## Fresh fact (`fresh-fact`)

A fact that goes paler until somebody confirms it: "gate 14", "2 chargers work", "still for sale". The fact itself loses its strength, not only a time beside it. Whoever is there presses it once, and the colour runs back in from under the finger.. On a phone: The same small piece, with a touch area of 44 pixels around it. It breaks into two lines before it pushes anything aside.

Do: Inside a sentence, a table row or on a map. It takes the size of the words around it. Say what kind of fact it is with `lasts`. A bus is old after two minutes, a home for sale after four days. `source="planned"` for everything that comes from a timetable. It is never solid. Send `onConfirm` to your server and give the new `at` to everybody.
Avoid: Facts that do not go stale, such as an address. Hiding the age of an old fact. The part does not let you.

**FreshFact** A fact that goes paler until somebody confirms it. Whoever is there presses it once, and it is solid again for everybody.
- `children`: `React.ReactNode`. The fact in a few words: "gate 14", "2 chargers work".
- `at?`: `Date \| string \| number`
- `by?`: `string`
- `lasts?`: `FreshKind \| number`. What kind of fact it is, or the minutes until nobody should count on it.
- `source?`: `'measured' \| 'said' \| 'planned'`, default `'said'`
- `onConfirm?`: `() => unknown`. Somebody who is there says that it is still so. Give back a promise and it turns solid when your server has it.
- `onWrong?`: `() => unknown`
- `onUndo?`: `() => void`
- `age?`: `'full' \| 'short' \| 'none'`, default `'full'`. `short` leaves the name out, `none` hides the age while the fact is fresh. An old fact always says so.
- `tone?`: `'accent' \| 'good' \| 'info' \| 'warn' \| 'neutral'`, default `'accent'`
- `now?`: `Date \| string \| number`
- `locale?`: `string`
- `words?`: `Partial<FreshFactWords>`

```tsx
const N = +new Date('2026-12-26T16:40'), ago = (min: number) => N - min * 60_000, wait = () => new Promise<void>(r => setTimeout(r, 450));
export function InASentence() {
  const [later, set] = React.useState(0), now = N + later * 60_000;
  return <div style={{ maxWidth: 720, display: 'grid', gap: 26 }}>
    <p style={{ margin: 0, fontSize: 'clamp(1.35rem, 1rem + 1.8vw, 2rem)', lineHeight: 1.75, fontFamily: 'var(--sz-font-display)', textWrap: 'pretty' }}>The night train to Vienna leaves from <FreshFact at={ago(4)} by="Aylin" lasts="gate" now={now} locale="en-GB" onConfirm={wait} onUndo={() => {}}>platform 7</FreshFact> at 21:52. The kitchen is <FreshFact at={ago(9)} by="Mateo" lasts={60} now={now} locale="en-GB" onConfirm={wait}>open</FreshFact> and tonight the bikes go in <FreshFact source="planned" now={now} onConfirm={wait}>coach 12</FreshFact> at the end of the train.</p>
    <div style={{ display: 'flex', gap: 8, flexWrap: 'wrap' }}><Button variant="plate" onClick={() => set(l => l + 20)}>Let 20 minutes pass</Button>{later > 0 && <Button variant="ghost" onClick={() => set(0)}>Back to 16:40</Button>}</div>
  </div>;
}
```

## Grace clock (`grace-clock`)

Free time that turns into paid time, as one shape: parking, a full charger, a late return. Free is the ground and every price is a step on it. Slide along the shape and it says what it costs to be back then.. On a phone: Three steps in place of five. The whole shape is the touch area, and the page still scrolls under it.

Do: Parking, a car that is full but still plugged in, late checkout, a rented bike, a library book. Give `away` when people have to walk back. Every time already has the walk taken off. When the fault is yours, set `stopped` with the reason. The clock stands still and says so. Let `onMore` return a promise. The end moves only when your server has said yes.
Avoid: A countdown to make people buy. It shows no seconds and no red, on purpose. Leaving out `most` when there is one. Without it the part says that there is no upper limit.

**GraceClock** Free time that turns into paid time, as one shape. Slide along it and it says what it costs to be back then.
- `until`: `Date \| string \| number`. The moment when free time ends.
- `tariff`: `GraceTariff`
- `currency`: `string`
- `paid?`: `boolean`
- `away?`: `number`, default `0`. Minutes on foot back to the car or the desk. They are taken off every time that is shown.
- `more?`: `GraceMore`. One press adds this much time.
- `onMore?`: `(more: GraceMore) => unknown`
- `onRemind?`: `(at: Date) => unknown`. Somebody wants to be told in time.
- `onPlan?`: `(back: Date \| null, cost: number) => void`
- `stopped?`: `string`. Why the clock stands still: "The barrier is broken." Nothing is added while this is set. Give `now` as well, the moment it stopped.
- `note?`: `React.ReactNode`
- `now?`: `Date \| string \| number`. This moment, for tests and for pages that must not change.
- `locale?`: `string`
- `words?`: `Partial<GraceClockWords>`

```tsx
const N = '2026-12-26T15:42', wait = () => new Promise<void>(r => setTimeout(r, 700));
export function ParkingMeter() { return <GraceClock until="2026-12-26T16:30" tariff={{ price: 2, minutes: 30, most: 12 }} currency="EUR" away={8} more={{ minutes: 30, price: 1.5 }} onMore={wait} onRemind={() => {}} now={N} locale="en-IE" />; }
```

## Stay board (`stay-board`)

Rooms down, nights across, and every stay is a piece you can lift into another room. Days are cut at noon, so one guest can leave and another arrive on the same day. Lift a stay and only the rooms that take it open up.. On a phone: Press a stay and all rooms that cannot take it fold away. The best room is a button under your thumb. Or hold a stay and carry it.

Do: The front desk of a hotel, a hostel, a campsite or a few flats. Also cars for hire and boxes in a kennel. Give `kinds` from small to large. A larger room is offered with a word of warning, a smaller one never. Put bookings without a room in with no `room`. They wait above the rooms, on their own nights. Return a promise from `onMove`. The board says "done" after your server did.
Avoid: Meetings and shifts. They are hours, not nights: take Schedule. Letting guests choose. Take Booking slots or Date range picker.

**StayBoard** Rooms down, nights across. Every stay is a piece that begins after noon and ends before noon, so two of them share a day. Lift one and only the rooms that take it open up.
- `rooms`: `StayRoom[]`
- `kinds?`: `StayKind[]`, default `[]`
- `stays?`: `RoomStay[]`
- `defaultStays?`: `RoomStay[]`, default `[]`
- `onChange?`: `(stays: RoomStay[]) => void`
- `onMove?`: `(move: StayMove) => unknown`. Give back a promise and the board waits before it says that it is done. Refuse it and the stay goes back.
- `onCleaned?`: `(room: StayRoom) => void`
- `today?`: `DateLike`. This day, on the clock of the house.
- `start?`: `DateLike`
- `nights?`: `number`, default `30`
- `minNights?`: `number`, default `2`
- `dates?`: `boolean`. Stays can also be moved to other nights and pulled longer. Off, because nights are agreed with the guest.
- `night?`: `number`
- `maxHeight?`: `number \| string`, default `'min(74dvh, 660px)'`
- `locale?`: `string`
- `words?`: `Partial<StayBoardWords>`
