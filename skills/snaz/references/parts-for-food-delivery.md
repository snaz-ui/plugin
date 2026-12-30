# For food delivery

## Drive offer (`drive-offer`)

One job offer on the whole phone, for somebody on a bike in the rain. One half is no, the other half is yes. The road cuts the offer in two. It bends where the shop is, opens where you wait, and burns down while you think.. On a phone: It fills the phone. Any touch on a half answers it, also with a glove. A slip can be taken back for three seconds.

Do: Riders, drivers, movers, locksmiths, nurses on call: anybody who has to answer without reading. Give `wait` what people really waited there today. It is counted into the pay per hour. `noCost` is a promise. Write it only when a no changes nothing for the rider. `data-tone="good"` makes the yes half green when your own colour is red. Return a promise from `onAnswer`, so that "Go" appears only when the job is really theirs.
Avoid: Several offers next to each other. This is one question. Counting a no, or a silence, against somebody. Hiding part of the pay until after the yes.

**DriveOffer** One job offer on the whole phone. The road cuts it in two: one half is no, the other half is yes.
- `offer`: `JobOffer`
- `currency?`: `string`
- `locale?`: `string`
- `usual?`: `number`. What you make in an hour on other days, to compare with.
- `speed?`: `number`
- `onAnswer?`: `(answer: OfferAnswer, by: 'touch' \| 'time') => void \| Promise<unknown>`. Called once with the answer. Return a promise and "Go" waits until your server has said so. If it fails, the offer went to somebody else. Letting the time run out is a no.
- `noCost?`: `string`. What a no costs, in your own words. Only write "Costs you nothing" when that is true.
- `undo?`: `number`. Seconds in which a slip of the glove can be taken back. 0 sends at once.
- `yesOn?`: `'right' \| 'left'`. The half that says yes. A phone fixed on the other side of the bar may want it on the left.
- `aloud?`: `boolean`. Reads itself out when it comes in. Otherwise only when somebody asks.
- `speak?`: `(words: string, locale?: string) => void`
- `children?`: `React.ReactNode`. What stands there after a yes: the way, a button for the map.
- `now?`: `Date \| number`
- `words?`: `Partial<DriveOfferWords>`

```tsx
const phone = { width: '100%', height: 'min(100svh, 760px)', maxWidth: 'min(100%, 760px)', margin: '0 auto' };
const later = (s: number) => Date.now() + s * 1000;
export function Rain() {
  const [n, next] = React.useState(0), jobs = React.useMemo<JobOffer[]>(() => [
    { id: `a${n}`, pay: 9.2, shop: 'Chez Farida', door: 'Croix-Rousse', way: { toShop: 1.2, toDoor: 2.7, homeNow: 2.6, homeAfter: 4.1, turn: 74 }, wait: [5, 9], ride: 17, until: later(45), note: 'One bag' },
    { id: `b${n}`, pay: 6.8, shop: 'Pho Bà Nội', door: 'Guillotière', way: { toShop: 0.4, toDoor: 1.6, homeNow: 4.1, homeAfter: 1.1, turn: -58 }, wait: 3, ride: 9, until: later(40), note: 'Two bags' },
  ], [n]);
  return <div style={phone}><DriveOffer offer={jobs[n % 2]!} usual={18} currency="EUR" locale="en-IE" noCost="Costs you nothing" onAnswer={() => new Promise(done => setTimeout(done, 700))}><Button variant="plate" size="xl" block onClick={() => next(n + 1)}>Next offer</Button></DriveOffer></div>;
}
```

## Land together (`land-together`)

Several things that take different times, all ready in the same minute. Each says when to start it. They hang on one line, each as long as it takes. The clock rises like water, and what it touches has to start.. On a phone: Pull the line with a thumb: up is later, down is sooner. Touch a name to start it.

Do: Kitchens where a table should eat together, a big meal at home, catering, a bench in a laboratory, three heads at a hairdresser. `waits` is how long a thing may stand. 0 is chips. What can wait makes room in the oven for what cannot. Give an oven as a place with `holds`, and it will never be planned fuller than it is. Set `step` to 1 for a restaurant.
Avoid: Work that takes days. Use a gantt. A list of steps for one dish. Use cook mode.

**LandTogether** Things that take different times hang on one line, each as long as it takes. The clock rises like water: what it touches has to start. Pull the line and every start moves.
- `label`: `string`. What it is all for: "Table 12", "Lunch for eight".
- `things`: `LandThing[]`
- `places?`: `LandPlace[]`, default `[]`
- `line?`: `Date \| number`. The moment everything has to be ready.
- `defaultLine?`: `Date \| number`
- `onLineChange?`: `(line: Date) => void`
- `started?`: `Record<string, number>`. What is already going, by id, and since when in milliseconds.
- `defaultStarted?`: `Record<string, number>`
- `onStartedChange?`: `(started: Record<string, number>) => void`
- `step?`: `number`, default `5`. Minutes one pull moves the line by. 1 suits a restaurant, 5 a home.
- `now?`: `Date \| number`
- `readOnly?`: `boolean \| 'things'`. Only shows it, for a screen on the wall. `'things'` leaves the line to be pulled, for somebody who waits and does not cook.
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<LandTogetherWords>`

```tsx
const at = (h: number, m = 0) => new Date(2026, 11, 27, h, m).getTime(), box = { maxWidth: 760, margin: '0 auto' };
const ROAST: LandThing[] = [
  { id: 'bird', name: 'Chicken', takes: 90, rest: 25, on: 'oven', color: '#b9743a' }, { id: 'roots', name: 'Potatoes', takes: 55, waits: 10, on: 'oven', color: '#d9a636' }, { id: 'cabbage', name: 'Red cabbage', takes: 70, waits: 60, on: 'hob', color: '#8b2f62' },
  { id: 'pud', name: 'Yorkshire puddings', takes: 22, waits: 0, suffers: 'fall flat', on: 'oven', color: '#c98d4b' }, { id: 'sprouts', name: 'Sprouts', takes: 9, waits: 3, on: 'hob', color: '#5d8a3a' }, { id: 'gravy', name: 'Gravy', takes: 14, waits: 25, on: 'hob', color: '#6b3b22' },
];
const HOME = [{ id: 'oven', name: 'Oven', holds: 2 }, { id: 'hob', name: 'Hob', holds: 4 }];
export function SundayLunch() { return <div style={box}><LandTogether label="Lunch for eight" things={ROAST} places={HOME} defaultLine={at(13, 30)} now={at(11, 18)} locale="en-GB" /></div>; }
```

## Sort wall (`sort-wall`)

For the place where many orders are put together at once. One thing in the hand, and one hole that says: here. Scan or touch a thing, and the one hole it belongs in opens wide. A hole that has everything closes by itself.. On a phone: A thumb already sees the hole open while it still rests on the thing. The wall never changes its size, so nothing jumps away.

Do: Kitchens packing bags, warehouses, pharmacies, flower shops, laundries, a table with school parcels. Any scanner that types works at once. For a camera, give each reading to `scanned`. Keep an order in its place. People learn where it is. Put a new one where the old one went. `leaves` decides who gets a thing first when two need it.
Avoid: More than about thirty holes on one screen. Make two walls. Moving the holes into a better order while somebody packs.

**SortWall** A wall of open holes, one for each order. Scan or touch a thing and the one hole it belongs in opens wide. A hole that has everything closes by itself.
- `orders`: `SortWallOrder[]`. One hole each. A hole keeps its place, so add new ones at the end.
- `items`: `SortWallItem[]`
- `value?`: `SortWallPacked`. How many of each thing lie in each order.
- `defaultValue?`: `SortWallPacked`
- `onChange?`: `(value: SortWallPacked) => void`
- `onFull?`: `(order: string) => void`. An order has just got its last thing.
- `onGiven?`: `(order: string) => void`
- `scanner?`: `boolean`, default `true`. Listens to a scanner that types.
- `scanned?`: `{ code: string } \| null`
- `onRefuse?`: `(code: string, why: 'unknown' \| 'nobody' \| 'full') => void`
- `soon?`: `number`, default `5`. Minutes before it leaves in which a missing thing is shouted.
- `limit?`: `number`, default `10`
- `now?`: `Date \| number`
- `locale?`: `string`
- `words?`: `Partial<SortWallWords>`

## Stand-in (`stand-in`)

What should come if the thing you want is sold out. Asked once, calmly, before it happens. Its stand-in waits behind it. Pull one forward, or shut the door: rather nothing.. On a phone: Pull one towards the thing with a thumb, or touch it. Pull the door across to say no to all of them.

Do: Ordering food or groceries, flowers, medicine with the same substance, a stand-in teacher, a spare supplier. Remember the answer for good and give it back as `defaultValue`. `never` holds the allergies of everybody who eats. What contains them is left out, and it says so. On the day, set `gone` on what is sold out. The same part then shows what comes instead.
Avoid: Choosing a dearer stand-in for people without telling them. Show the difference, or promise the old price with `keepPrice`. Trusting it alone with an allergy. It can only know what `contains` tells it.

**StandIn** Behind each thing stands the one that may take its place. Pull it forward, put a second one behind it, or shut the door.
- `things`: `StandThing[]`
- `value?`: `StandChoice`
- `defaultValue?`: `StandChoice`
- `onChange?`: `(value: StandChoice) => void`
- `never?`: `string[]`, default `[]`. What somebody here must not have: "peanuts", "milk". Nothing with it is offered, and it says what was left out.
- `keepPrice?`: `boolean`. The dearer one costs what the first one would have cost. Only when you really charge it that way.
- `deep?`: `1 \| 2`, default `2`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `readOnly?`: `boolean`
- `picture?`: `(item: StandOption) => React.ReactNode`. Your own picture for a thing or a stand-in. Return nothing to keep the drawing.
- `words?`: `Partial<StandInWords>`

```tsx
const box = { maxWidth: 780, margin: '0 auto' };
const ORDER: StandThing[] = [
  { id: 'biryani', name: 'Lamb biryani', price: 13.5, kind: 'bowl', color: '#d9962e', has: ['spicy', 'with rice'], contains: ['milk'], options: [{ id: 'chicken', name: 'Chicken biryani', price: 12.5, kind: 'bowl', color: '#e3b04b', has: ['spicy', 'with rice'], contains: ['milk'] }, { id: 'nihari', name: 'Nihari', price: 14.9, kind: 'tub', color: '#9b4524', has: ['spicy'], contains: ['wheat'] }, { id: 'korma', name: 'Korma', price: 13, kind: 'bowl', color: '#d8b98a', has: ['with rice'], contains: ['milk', 'cashews'] }] },
  { id: 'lassi', name: 'Mango lassi', price: 4.2, kind: 'cup', color: '#f0a92b', contains: ['milk'], options: [{ id: 'rose', name: 'Rose lassi', price: 4.2, kind: 'cup', color: '#e58aa0', contains: ['milk'] }, { id: 'lime', name: 'Fresh lime soda', price: 3.5, kind: 'can', color: '#7fae3f', contains: [] }] },
  { id: 'cake', name: 'Birthday cake', price: 32, kind: 'cake', color: '#c9557a', contains: ['milk', 'eggs'], only: 'It says Zoya on it. If it cannot be made, they call you.' },
];
export function FridayDinner() { return <div style={box}><StandIn things={ORDER} never={['cashews']} defaultValue={{ biryani: ['chicken'], lassi: null }} currency="GBP" locale="en-GB" /></div>; }
```
