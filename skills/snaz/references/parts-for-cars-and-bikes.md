# For cars and bikes

## Car builder (`car-builder`)

Choose colour, wheels and extras on the car itself, and watch the price move with you. Pull the next colour across the car with your finger. Spin a wheel and it stops as another.. On a phone: Your finger is on the car, not on a list. The page still scrolls up and down, and every choice also stands on the kerb below as a button.

Do: New cars, bicycles, vans, boats: anything people put together. Give a choice `needs`, and what belongs to it comes along by itself, with a word and a way back. Range and weight are your own figures. Pass them as `figures`, and `adds` on a choice moves them. Your own picture: pass `drawing` with `draw` and where each part is.
Avoid: More than seven parts at once. Split them over two steps. A price that leaves something out. Put what always comes on top into `base`.

**CarBuilder** You choose on the car itself. Pull across the paint and the next colour follows your finger. Spin a wheel and it comes to rest as another. The price moves with you.
- `label`: `string`. Name of the vehicle, read aloud.
- `parts`: `BuilderPart[]`
- `value?`: `BuilderChoice`
- `defaultValue?`: `BuilderChoice`
- `onValueChange?`: `(choice: BuilderChoice, total: number) => void`
- `part?`: `string`. The part people are at.
- `defaultPart?`: `string`
- `onPartChange?`: `(id: string) => void`
- `base?`: `number`, default `0`. Price before anything is chosen.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `figures?`: `BuilderFigure[]`, default `[]`. Range, weight, waiting time: numbers of your own that the choices move. Anything not marked `exact` is called an estimate.
- `drawing?`: `BuilderDrawing`, default `carDrawing`
- `words?`: `Partial<typeof WORDS>`
- `children?`: `React.ReactNode`

**CarPicture** The whole picture, for a card or a list.
- `flat?`: `boolean`
- `open?`: `boolean`
- `paint?`: `string`. Any colour.
- `roof?`: `'body' \| 'black' \| 'glass' \| 'rails'`
- `wheels?`: `'spokes' \| 'turbine' \| 'disc' \| 'steel'`
- `seats?`: `string`
- `hook?`: `boolean`
- `turn?`: `number`. How far the wheels have turned, in degrees.
- `blur?`: `number`
- `lit?`: `boolean`. Lamps on.
- `blink?`: `boolean`
- `flip?`: `boolean`
- `label?`: `string`

**CarSide** A small electric car from its own left side, one groove all the way round. Drawn for Snaz, after no existing model. Put it in an `svg` with `viewBox="0 0 412 176"`.
- `paint?`: `string`, default `'#c65a2e'`. Any colour.
- `roof?`: `'body' \| 'black' \| 'glass' \| 'rails'`, default `'body'`
- `wheels?`: `'spokes' \| 'turbine' \| 'disc' \| 'steel'`, default `'spokes'`
- `seats?`: `string`, default `'#0b0e10'`
- `hook?`: `boolean`
- `turn?`: `number`. How far the wheels have turned, in degrees.
- `blur?`: `number`
- `lit?`: `boolean`, default `true`. Lamps on.
- `open?`: `boolean`
- `blink?`: `boolean`
- `flip?`: `boolean`
- `flat?`: `boolean`

**CarWheel** One wheel around 0, 0. Its tyre is 35 cm from the middle.
- `kind?`: `'spokes' \| 'turbine' \| 'disc' \| 'steel'`, default `'spokes'`
- `turn?`: `number`, default `0`
- `blur?`: `number`, default `0`

## Charge stop (`charge-stop`)

When to leave the charger, large enough to read from outside the car. The strip is made of time, not of percent. You see that the last part takes longest, and you cut it where you want to leave.. On a phone: Pull the cut anywhere on the strip, or press a place on the board. The time is as wide as the phone.

Do: A car, a van or a boat on a fast charger. Give `goals` from the trip: the next stop, home, and full. `view="window"` for a screen in the car that people read while they stand in a queue. Call it again with a new `percent` and `at` when the car reports. In between it counts by itself.
Avoid: Figures nobody gave you. Without a curve it shows the percent and says that it has no time yet. Anything the driver reads on the road. It belongs to a car that stands still.

**ChargeStop** A charge you can read from outside the car. The strip is made of time, not of percent, so you see that the last part takes longest, and you cut it where you want to leave.
- `label`: `string`. Where the car stands: "Kambo, stand 4".
- `percent`: `number`. What the car said last, and when.
- `at`: `string \| Date`
- `battery`: `number`. Size of the battery in kWh, and how fast this car charges here. Both come from you.
- `curve`: `ChargeCurve`
- `from?`: `number`. The percent it had when it was plugged in.
- `goals?`: `ChargeGoal[]`, default `[]`
- `value?`: `number`. The percent you leave with.
- `defaultValue?`: `number`
- `onValueChange?`: `(percent: number) => void`
- `state?`: `'stopped' \| 'over' \| 'charging' \| 'ready'`. Worked out by itself. Say `stopped` when the charger did.
- `price?`: `{ kwh: number; currency: string; idle?: number; free?: number }`. Per kWh. `idle` is the price of a minute after you are ready, `free` how many minutes cost nothing.
- `onStop?`: `(percent: number) => Promise<unknown> \| void`. Ends the charging, with the percent it has now. The button waits for the promise.
- `onAgain?`: `() => Promise<unknown> \| void`
- `view?`: `'card' \| 'window'`, default `'card'`. `window` is only the time, as large as it goes, for a screen that people read from outside.
- `now?`: `string \| Date`. For tests and pictures. Otherwise the clock.
- `timeZone?`: `string`
- `locale?`: `string`
- `source?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const CURVE: ChargeCurve = [[0, 90], [10, 142], [35, 138], [55, 96], [70, 66], [80, 44], [90, 21], [100, 8]], goals = [{ id: 'home', label: 'Home, the short way', percent: 48 }, { id: 'moss', label: 'Moss and back', percent: 72 }, { id: 'full', label: 'A full battery', percent: 100 }];
const wait = (ok = true) => new Promise<void>((r, x) => setTimeout(() => ok ? r() : x(new Error()), 900));
export function OnTheWay() { return <div style={{ maxWidth: 460 }}><ChargeStop label="Kambo, stand 4" percent={41} from={18} at="2026-12-26T14:14" now="2026-12-26T14:15" battery={62} curve={CURVE} goals={goals} defaultValue={72} price={{ kwh: 5.49, currency: 'NOK', idle: 2, free: 10 }} onStop={() => wait(false)} locale="en-GB" source="Figures from the charger and from Camber Two." /></div>; }
```

## Damage map (`damage-map`)

Walk round the car, draw a scratch where it is, add a picture, and let both sides agree. You draw the scratch, and the car measures it. When both agree, the cut between you closes.. On a phone: One side at a time, on the same road, and you walk on. A glass above your finger shows what it covers. Quick strokes up and down still scroll the page.

Do: Hiring a car, a bicycle or a van: before and after. A garage or an insurer that needs the place, the length and a picture. Mark old damage as `known`, so nobody pays for it twice. Set `here` on the person who holds the device. The other one agrees on theirs.
Avoid: A price for the repair. It says where and how long, and nothing about blame or money.

**DamageMap** Walk round the car and draw the scratch where it is. It is measured while you draw. What was there before is on the list already, and at the end both sides agree.
- `label`: `string`. Which car: "Camber Two, EK 41 207".
- `value?`: `DamageMark[]`
- `defaultValue?`: `DamageMark[]`, default `[]`
- `onValueChange?`: `(marks: DamageMark[]) => void`
- `side?`: `'left' \| 'right' \| 'front' \| 'back' \| 'roof'`
- `defaultSide?`: `'left' \| 'right' \| 'front' \| 'back' \| 'roof'`, default `'left'`
- `onSideChange?`: `(side: DamageSide) => void`
- `paint?`: `string`. Colour of the car, so people see that it is this one.
- `roof?`: `'body' \| 'black' \| 'glass' \| 'rails'`
- `drawing?`: `DamageDrawing`
- `parties?`: `[DamageParty, DamageParty]`. The two who have to agree. Leave it out when one person only writes it down.
- `agreed?`: `Record<string, string \| Date>`
- `onAgreedChange?`: `(agreed: Record<string, string \| Date>) => void`
- `onAgree?`: `(party: string, marks: DamageMark[]) => Promise<unknown> \| void`
- `take?`: `(mark: DamageMark) => Promise<string \| null>`. Your own camera. Left out, the phone's camera or a file.
- `upload?`: `(file: File, mark: DamageMark) => Promise<string>`
- `readOnly?`: `boolean`
- `unit?`: `'cm' \| 'in'`, default `'cm'`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS> & Record<string, string>`

**CarTop** The car from above, the nose to the left. 412 long, 212 wide with its mirrors.
- `paint?`: `string`
- `roof?`: `'body' \| 'black' \| 'glass' \| 'rails'`

**CarView** One side of the car.
- `paint?`: `string`
- `roof?`: `'body' \| 'black' \| 'glass' \| 'rails'`
- `side`: `'left' \| 'right' \| 'front' \| 'back' \| 'roof'`

```tsx
const OLD: DamageMark[] = [{ id: 'k1', side: 'left', at: [[262, 112], [281, 109], [297, 110]], kind: 'scratch', known: true, note: 'Since 14 November' }, { id: 'k2', side: 'front', at: [[62, 78]], kind: 'chip', size: 'coin', known: true, note: 'A stone, on the motorway' }];
const PICS = ['glass', 'lights'], fake = (() => { let i = 0; return async () => { await new Promise(r => setTimeout(r, 200)); return `./photos/${PICS[i++ % PICS.length]}.jpg`; }; })();
export function BeforeYouDrive() {
  return <div style={{ maxWidth: 900 }}><DamageMap label="Camber Two, EK 41 207" paint="#55705e" locale="en-GB" take={fake} parties={[{ id: 'you', name: 'Amina' }, { id: 'camber', name: 'Camber' }]} defaultValue={[...OLD, { id: 'n1', side: 'left', at: [[148, 116], [172, 112], [196, 113], [214, 109]], kind: 'scratch' }]} /></div>;
}
```

## Range ring (`range-ring`)

How far you get, there and back, and what cold or a full car takes away. The car is on a lead. Pull it out from home: one strand leads there, one leads back, and each is only as long as the battery.. On a phone: Pull the car with a finger, or tap a place. The car stops at the edge, and only the car takes the finger, so the page still scrolls.

Do: Before a trip, in a car, a boat, a scooter or a bicycle with a motor. Give every place its road length. The ring learns from them that a road through mountains is longer than a line. Give `loads` with your own figures for cold, people and speed. Draw your own `land`, in kilometres from home.
Avoid: A map to drive by. It answers one question before you go. Figures from a brochure without saying so. Use `source`.

**RangeRing** How far you get, there and back. The car is on a lead: pull it out from home, and the strand that leads back is only as long as the battery. Cold and a full car make the ring smaller.
- `label`: `string`
- `home`: `string`
- `places`: `RangePlace[]`
- `range`: `number`. How far this car gets on a full battery, on an easy day. The figure comes from you.
- `percent`: `number`
- `reserve?`: `number`, default `10`
- `loads?`: `RangeLoad[]`, default `[]`
- `load?`: `Record<string, string>`
- `defaultLoad?`: `Record<string, string>`
- `onLoadChange?`: `(load: Record<string, string>) => void`
- `value?`: `string \| null`. The place the car was pulled to.
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(place: string \| null) => void`
- `land?`: `React.ReactNode`. Your own drawing of the land, in kilometres from home. `sz-range-water`, `sz-range-road` and `sz-range-wood` give it colours that fit.
- `unit?`: `'km' \| 'mi'`, default `'km'`
- `locale?`: `string`
- `source?`: `string`
- `words?`: `Partial<typeof WORDS>`
