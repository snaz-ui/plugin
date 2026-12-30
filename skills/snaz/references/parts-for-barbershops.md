# For barbershops

## Break even (`break-even`)

The week as a wall of finished work, with the chair rent as a line across it. Up to the line the stones pay for the chair, above it they are yours. Pull the line down and the rent becomes a share of every stone.. On a phone: Pull the handle beside the wall with a thumb. Touch a stone to read whose it is.

Do: Rented chairs in barbershops, salons and tattoo studios. Taxi and delivery leases, market stalls, freelancers with fixed costs. Give `rent` and `share` to compare two offers. With only one of them it shows how the week went. `tip` stands apart and never pays rent. For the owner: one small wall for each chair, with `readOnly`.
Avoid: Taxes and bookkeeping. It counts work and rent, nothing else. More than about 150 jobs in one wall.

**BreakEven** The week as a wall of finished work. Up to the line the stones pay for the chair, above it they are yours. Pull the line down and the rent turns into a share of every stone.
- `jobs`: `RentJob[]`. Every finished job of the week. Each one is a stone as wide as its price.
- `rent?`: `number`, default `0`. The fixed rent for this week.
- `share?`: `number`, default `0`
- `carried?`: `number`, default `0`
- `value?`: `number`. 0 is the fixed rent, 1 is the share, anything between is a bit of both.
- `defaultValue?`: `number`
- `onChange?`: `(mix: number, terms: { fixed: number; cut: number }) => void`
- `closed?`: `boolean`, default `false`. The week is over. What is still open goes to the next one.
- `readOnly?`: `boolean`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<RentWords>`

```tsx
const box = { maxWidth: 1000, margin: '0 auto' }, here = { timeZone: 'UTC' }, NAMES = 'Kwame,Luís,Tariq,Ben,Oisín,Mateo,Dawit,Jun,Piotr,Rafael,Amadou,Sven,Noel,Eli,Hugo,Malik,Ivo,Tunde,Nikos,Samir,Caleb,Yaw,Deniz,Marlon'.split(','), KINDS: [string, number][] = [['Skin fade', 28], ['Beard', 15], ['Cut and beard', 38], ['Buzz cut', 18], ['Scissor cut', 34], ['Kids cut', 16]];
const week = (counts: number[], seed = 0, up = 1): RentJob[] => counts.flatMap((n, d) => Array.from({ length: n }, (_, i) => { const k = (d * 5 + i * 7 + seed) % 11, [what, price] = KINDS[k % 6]!; return { id: `${d}-${i}`, name: NAMES[(d * 7 + i * 5 + seed) % NAMES.length], what, price: price * up, at: Date.UTC(2026, 11, 21 + d, 9, 20 + i * 50), ...(k % 3 === 1 && { tip: (2 + (k % 4)) * up }) }; }));
export function MyWeek() { return <div style={box}><BreakEven jobs={week([4, 6, 5, 7, 8])} rent={190} share={0.4} locale="en-IE" {...here} /></div>; }
```

## Clipper fade (`clipper-fade`)

Says a haircut in clipper guards, and shows it on a head before anything is cut. Pull the fade up the head. Every hair is drawn at its true length.. On a phone: Pull the line on the head with a thumb. Slide along the guards for shorter or longer. Below, look at the same cut two or four weeks later.

Do: Booking a cut, so the barber knows before the person sits down. The card of a regular: `readOnly` with last month’s numbers, on the barber’s own screen. Teaching apprentices what "a 0 to a 2" means. Set `hair` to the texture somebody really has. The same numbers look different on coils.
Avoid: A promise that it will look like this. It is a drawing, and hair has a will of its own. Colour, or cuts below the ears. Those are talked about, not set.

**ClipperFade** Say a haircut in clipper guards and see it on a head, at its true length. Pull the line up or down and the fade follows.
- `value?`: `HairCut`. Guards 0 to 8 from the neck to where the fade ends, how high it climbs (0 to 0.72), and the length on top in millimetres.
- `defaultValue?`: `Partial<HairCut>`
- `onChange?`: `(cut: HairCut) => void`
- `hair?`: `'straight' \| 'wavy' \| 'curly' \| 'coily'`, default `'straight'`. Curls stand up, straight hair lies down, so the same numbers look different.
- `hairColor?`: `string`, default `'#2b1a12'`
- `skin?`: `string`, default `'#d9a37c'`
- `last?`: `{ cut: HairCut; when?: string }`. What they had before, and when: "12 November". One press brings it back.
- `ahead?`: `number[]`, default `[2, 4]`. Weeks after the cut that people can look ahead. An empty list hides it.
- `note?`: `React.ReactNode \| ((cut: HairCut) => React.ReactNode)`
- `readOnly?`: `boolean`. Only shows it: for the barber's own screen, or a card of the last visit.
- `locale?`: `string`
- `words?`: `Partial<ClipperFadeWords>`

```tsx
const box = { maxWidth: 860, margin: '0 auto' }, PEOPLE: [HairKind, string, string][] = [['coily', '#17100d', '#6b412a'], ['straight', '#2b1a12', '#d9a37c'], ['wavy', '#6a3c1c', '#efc4a0'], ['curly', '#1d120d', '#b57a52']];
const minutes = (c: HairCut) => 25 + (c.from < 2 && c.to > c.from ? 15 : 0) + (c.top > 40 ? 5 : 0);
export function YourFade() {
  const [i, next] = React.useState(0), [hair, hairColor, skin] = PEOPLE[i % PEOPLE.length]!;
  return <div style={box}><ClipperFade hair={hair} hairColor={hairColor} skin={skin} defaultValue={{ from: 0, to: 3, height: 0.44, top: 45 }} last={{ cut: { from: 1, to: 4, height: 0.24, top: 60 }, when: '28 November' }} note={c => `${minutes(c)} minutes, €${c.from < 2 ? 28 : 22}`} locale="en-IE" /><Button variant="link" style={{ marginTop: 14 }} onClick={() => next(i + 1)}>Another head</Button></div>;
}
```

## Running late (`running-late`)

One delay goes through the day, and only the people who really have to move get a new time. Pull the job you are in. It pushes, the gaps give way first, and you see who it reaches.. On a phone: The day runs down. Pull the dark handle at the end of the block you are in. The names and the one button stay in sight at the bottom.

Do: Everybody who works by the clock with people waiting: barbers, salons, doctors, garages, tutors. Mark lunch with `rest`, and give `least` if it may get shorter. `latest` for people who said "not after four". They get a question, not a message. After a message went out, pull again: only who has to hear another time is on the list.
Avoid: A wedding or a show with many teams. Use Day run. Sending by yourself. The part never sends, `onTell` gives you the names and the words.

**RunningLate** One delay goes through the day. Pull the one you are working on, and the gaps give way first. Only who really has to move gets a new time, by name, before anything is sent.
- `items`: `LateItem[]`. Everything that is planned today, breaks too.
- `running?`: `string`
- `value?`: `number`. Minutes the running one takes longer.
- `defaultValue?`: `number`, default `0`
- `onChange?`: `(minutes: number) => void`
- `onTell?`: `(news: LateNews[]) => unknown`. Sends the messages. You get every name, the old time, the new one and the words. Return a promise: it says "knows" only when that is true. Left out, there is no button.
- `grace?`: `number`, default `5`. Up to this many minutes nobody gets a message.
- `step?`: `number`, default `5`
- `most?`: `number`, default `120`
- `now?`: `LateTime`. The time. Left out, it reads the clock itself.
- `readOnly?`: `boolean`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<LateWords>`

```tsx
const box = { maxWidth: 1000, margin: '0 auto' }, t = (h: string) => `2026-12-29T${h}:00Z`, later = () => new Promise(r => setTimeout(r, 800)), here = { locale: 'en-GB', timeZone: 'UTC' };
const DAY: LateItem[] = [
  { id: 'a', name: 'Emre', what: 'Skin fade', start: t('11:30'), minutes: 40 }, { id: 'b', name: 'Dele', what: 'Skin fade', start: t('12:15'), minutes: 40 }, { id: 'c', name: 'Anton', what: 'Beard', start: t('13:00'), minutes: 20 }, { id: 'l', name: 'Lunch', rest: true, least: 20, start: t('13:20'), minutes: 40 },
  { id: 'd', name: 'Marek', what: 'Buzz cut', start: t('14:00'), minutes: 30 }, { id: 'e', name: 'Yusuf', what: 'Fade and beard', start: t('14:30'), minutes: 50, latest: t('14:40') }, { id: 'f', name: 'Oskar', what: 'Kids cut', start: t('15:35'), minutes: 25 }, { id: 'g', name: 'Delivery', fixed: true, start: t('16:15'), minutes: 15 }, { id: 'h', name: 'Pedro', what: 'Scissor cut', start: t('16:30'), minutes: 45 },
];
export function AfterLunch() { return <div style={box}><RunningLate items={DAY} running="b" defaultValue={40} now={t('12:50')} onTell={later} {...here} /></div>; }
```

## Walk-in line (`walk-in-line`)

Answers "can I go now?" with the shop from above, and says when to leave home. Distance is time. Hold your own figure, pull it back, and somebody else goes first.. On a phone: Hold yourself with a thumb. Down lets others go first, sideways is another chair. The names on the wall do the same.

Do: Shops, clinics, garages and tables without a booking, or with some bookings between the walk-ins. Before somebody joins, so they can stay home until it is worth going. Give `travel` in minutes. On the wall of the shop, without `me`. `gone` when somebody did not come. The gap closes for everybody.
Avoid: Full names of other people. A first name is enough, and no name is fine. A day with appointments only. Use Booking slots or Chair booking.

**WalkInLine** The shop from above. Distance is time: who stands further from the chair waits longer. Hold your own figure to let others go first, or to wait for somebody else.
- `seats`: `WalkInSeat[]`. The chairs, and who is in them.
- `line`: `WalkInPerson[]`
- `me?`: `WalkInMe`. You. Left out, it is the screen on the wall of the shop.
- `value?`: `WalkInChoice`. Who you wait for, and how many you let go first.
- `defaultValue?`: `WalkInChoice`, default `ANY`
- `onChange?`: `(choice: WalkInChoice) => void`
- `onTake?`: `(choice: WalkInChoice) => unknown`. Keeps the place. Return a promise: it says "held" only when that is true.
- `place?`: `'table' \| 'chair' \| 'bay' \| 'room'`, default `'chair'`. What the shop looks like from above.
- `now?`: `WalkInTime`
- `closes?`: `WalkInTime`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<WalkInWords>`

```tsx
const box = { maxWidth: 1000, margin: '0 auto' }, T0 = Date.parse('2026-12-26T14:05:00Z'), t = (h: string) => `2026-12-26T${h}:00Z`, later = () => new Promise(r => setTimeout(r, 700)), here = { locale: 'en-GB', timeZone: 'UTC' };
const SEATS: WalkInSeat[] = [
  { id: 'dario', name: 'Dário', minutes: 25, inside: { since: t('13:48'), hair: '#2a1c14', skin: '#c98f68' } },
  { id: 'kofi', name: 'Kofi', minutes: 35, inside: { since: t('13:55'), hair: '#15110f', skin: '#6f452d' } },
  { id: 'luca', name: 'Luca', minutes: 30, away: { from: t('13:40'), until: t('14:30'), why: 'Lunch' } },
];
const LINE: WalkInPerson[] = [
  { id: 'femi', name: 'Femi', hair: '#15110f', skin: '#7a4b30', wear: '#d9a21b' }, { id: 'ibrahim', name: 'Ibrahim', for: 'kofi', booked: t('14:45'), hair: '#1d1512', skin: '#a8714d', wear: '#c8d0d6' },
  { id: 'jonas', name: 'Jonas', hair: '#c9a35d', skin: '#f0c9a8', wear: '#b5432e' }, { id: 'you', hair: '#54321d', skin: '#efc4a0', wear: '#ffffff' }, { id: 'rui', name: 'Rui', minutes: 15, hair: '#2a1c14', skin: '#d9a37c', wear: '#3d6f8f' }, { id: 'minh', name: 'Minh', for: 'dario', hair: '#14100e', skin: '#e3b58c', wear: '#e9e4da' },
];
export function CanIGo() {
  const [m, go] = React.useState(0), [gone, no] = React.useState(false), line = LINE.map(p => (p.id === 'femi' ? { ...p, gone } : p));
  return <div style={box}><WalkInLine seats={SEATS} line={line} me={{ id: 'you', travel: 10 }} now={T0 + m * 6e4} closes={t('19:00')} onTake={later} {...here} />
    <div style={{ display: 'flex', gap: 20, marginTop: 14 }}><Button variant="link" onClick={() => go(m >= 15 ? 0 : m + 5)}>{m >= 15 ? 'Back to 14:05' : '5 minutes later'}</Button><Button variant="link" onClick={() => no(!gone)}>{gone ? 'Femi is back' : 'Femi does not come'}</Button></div></div>;
}
```
