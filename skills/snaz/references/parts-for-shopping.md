# For shopping

## Bag line (`cart-line`)

One thing in the bag, with how many, what it costs, and what changed since it went in. Take something out and it tears off the strip. The stub stays, so you can put it back.. On a phone: Pull a line to either side to tear it off, or press the scissors. Both can be undone.

Do: `before` with the price from when it was added. The line says by itself if it went up or down. `stock` so nobody finds out at the end that it is gone.
Avoid: Asking "Are you sure?" The stub already makes it safe.

**CartLines** The bag as one long strip. Every line is a piece you can tear off.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `label?`: `string`, default `'Your bag'`

**CartLine** One thing in the bag. Pull it sideways, or press the scissors, and it tears off. A stub stays until you leave, so nothing is lost.
- `name`: `string`
- `about?`: `React.ReactNode`
- `image?`: `string \| React.ReactNode`
- `price`: `number`. For one.
- `before?`: `number`
- `quantity?`: `number`
- `defaultQuantity?`: `number`, default `1`
- `onQuantityChange?`: `(quantity: number) => void`
- `stock?`: `number`
- `gone?`: `boolean`. Torn off, with the stub still there to put it back.
- `defaultGone?`: `boolean`, default `false`
- `onGoneChange?`: `(gone: boolean) => void`
- `href?`: `string`. Opens the product again.
- `children?`: `React.ReactNode`
- `words?`: `Partial<typeof WORDS>`

**CartTotal** The end of the strip: what it adds up to.
- `rows?`: `{ label: React.ReactNode; value: number \| string }[]`, default `[]`
- `total`: `number`
- `label?`: `React.ReactNode`, default `'Total'`
- `note?`: `React.ReactNode`

```tsx
const goods = [{ id: 'r', name: 'Orrin One radio', about: 'Pine, tan leather', image: './photos/speaker.jpg', price: 249, before: 279 }, { id: 'c', name: 'Filter coffee', about: 'Ethiopia, whole beans, 500 g', image: './photos/coffee.jpg', price: 17.5, stock: 3 }, { id: 'l', name: 'String of lights', about: 'Warm, 10 m', image: './photos/lights.jpg', price: 38 }];
export function Bag() {
  const [n, setN] = React.useState<Record<string, number>>({ r: 1, c: 2, l: 1 }), [out, setOut] = React.useState<Record<string, boolean>>({}), sum = goods.reduce((a, g) => a + (out[g.id] ? 0 : g.price * n[g.id]!), 0), post = sum >= 150 || !sum ? 0 : 6.5;
  return (
    <CartLines locale="en-IE" style={{ maxWidth: 560 }}>
      {goods.map(({ id, ...g }) => <CartLine key={id} {...g} quantity={n[id]} onQuantityChange={v => setN(s => ({ ...s, [id]: v }))} gone={!!out[id]} onGoneChange={v => setOut(s => ({ ...s, [id]: v }))} />)}
      <CartTotal rows={[{ label: 'Things', value: sum }, { label: 'Delivery', value: post || 'Free' }]} total={sum + post} note="Prices include VAT."><Button size="lg" block disabled={!sum} style={{ marginTop: 8 }}>Pay</Button></CartTotal>
    </CartLines>
  );
}
```

## Filter sieve (`filter-sieve`)

Everything people asked for lies in one bar above the results, and each piece shows what it holds back. Pull a piece out of the bar, and the things it held fall into the results.. On a phone: Pull a piece down with a thumb. The results change before you let go, and pushing it back undoes it. Touch a piece to change it. There is no second page and no button to apply.

Do: Shops, homes, jobs, doctors, recipes: any list people narrow down. Every choice has a rule of your own: `test: item => item.price < 80`. Two colours mean either. A colour and a price mean both. Give `control` to a wish for a slider or a date, and `children` for your own table or map.
Avoid: Fewer than about fifteen things. Show them all. A list that only your server knows. Then the numbers have to come from there.

**FilterSieve** Everything people asked for lies as pieces in one bar above the results, with what each one holds back on top of it. Pull a piece out, and those things fall through.
- `items`: `readonly T[]`
- `wishes`: `readonly FilterSieveWish<T>[]`
- `value?`: `FilterSieveValue`
- `defaultValue?`: `FilterSieveValue`
- `onChange?`: `(value: FilterSieveValue, results: T[]) => void`
- `render?`: `(item: T) => React.ReactNode`. Draws one result.
- `itemKey`: `(item: T) => string \| number`
- `column?`: `number`, default `160`
- `page?`: `number`, default `24`
- `children?`: `(results: T[]) => React.ReactNode`. Your own list instead, for a table, a map or a list that scrolls by itself.
- `locale?`: `string`
- `words?`: `Partial<FilterSieveWords>`

## Option cross (`option-cross`)

Two choices that depend on each other, such as size and colour, in one block of cells. Touch your size, and the colours that are gone in it sink away.. On a phone: Touch a cell, or slide a finger across the block and the cross follows. The names stand above their row, so the cells keep their size. When ordering many, pull a number sideways with a thumb.

Do: Clothes and shoes. Put the size across: people change the colour far more readily than the size. Ordering for a shop or a team: `mode="many"`. Set `pack` and `least`, so nobody meets those rules at the end. Any two choices that hang together: evening and block, room and night, tin and shade. Give `stock` real numbers and it says "2 left" when that is so. Give `true` and it says nothing.
Avoid: A number of pieces left that is not real. Three choices at once. Ask the third before this one. More than about twelve across. Then ask for one of the two first.

**OptionCross** Two choices that depend on each other, in one block of cells. Touch your size: what is gone in it sinks away, before anybody falls in love with it.
- `across`: `OptionCrossAxis`. The choice people do not change, such as their size. It stands across the top and is held still.
- `down`: `OptionCrossAxis`
- `stock`: `OptionCrossStock`. What is left of every pair: a function, or `{ moss: { '40': 2 } }`. A number, `true` for enough, 0 for gone, nothing for never made.
- `mode?`: `'one' \| 'many'`, default `'one'`. `one` picks one pair. `many` turns the cells into numbers, for people who order for a shop.
- `value?`: `OptionCrossPick`
- `defaultValue?`: `OptionCrossPick`
- `onChange?`: `(pick: OptionCrossPick) => void`
- `amounts?`: `OptionCrossAmounts`. For `many`: `{ moss: { '40': 12 } }`.
- `defaultAmounts?`: `OptionCrossAmounts`
- `onAmountsChange?`: `(amounts: OptionCrossAmounts) => void`
- `low?`: `number`, default `3`. Say how many are left from this number down. Only when `stock` gives a real number.
- `cell?`: `(across: string, down: string) => string \| undefined`
- `onWait?`: `(pick: Required<OptionCrossPick>, on: boolean) => void`. People can ask to hear when a pair is back. You send that message. Left out: they are not asked.
- `waiting?`: `Required<OptionCrossPick>[]`
- `pack?`: `number`, default `1`. For `many`: how many come in one pack, the smallest order in pieces, and what a piece costs.
- `least?`: `number`
- `price?`: `number \| ((across: string, down: string) => number)`
- `currency?`: `string`, default `'EUR'`
- `last?`: `{ amounts: OptionCrossAmounts; when?: string }`
- `note?`: `React.ReactNode \| ((pick: OptionCrossPick) => React.ReactNode)`. Under the large line: a price, a delivery day.
- `children?`: `React.ReactNode \| ((now: { pick: OptionCrossPick; left: Left; amounts: OptionCrossAmounts; pieces: number }) => React.ReactNode)`
- `locale?`: `string`
- `words?`: `Partial<OptionCrossWords>`

```tsx
const wide = { maxWidth: 940, margin: '0 auto' };
const sizes = (l: (string | number)[]): OptionCrossAxis => ({ name: 'Size', options: l.map(s => ({ id: String(s), label: String(s) })) });
const SHOE: OptionCrossAxis = { name: 'Colour', options: [{ id: 'rust', label: 'Rust', color: '#b4532a' }, { id: 'moss', label: 'Moss', color: '#59673a' }, { id: 'ink', label: 'Ink', color: '#23304a' }, { id: 'sand', label: 'Sand', color: '#d9c4a0' }, { id: 'plum', label: 'Plum', color: '#6d3350' }, { id: 'chalk', label: 'Chalk', color: '#f0ece2' }] };
const PAIRS: Record<string, Record<string, number>> = { rust: { 38: 4, 39: 9, 40: 6, 41: 11, 42: 0, 43: 3 }, moss: { 38: 5, 39: 1, 40: 0, 41: 7, 42: 8, 43: 0 }, ink: { 38: 0, 39: 12, 40: 2, 41: 6, 42: 9, 43: 14 }, sand: { 38: 8, 39: 4, 40: 7, 41: 0, 42: 0, 43: 5 }, plum: { 38: 6, 39: 0, 40: 0, 41: 5, 42: 4, 43: 0 }, chalk: { 39: 6, 40: 9, 41: 8, 42: 5 } };
const left = (s: string, c: string) => (c === 'sky' && s === 'XXL' ? 0 : c === 'tomato' && s === 'XS' ? 0 : c === 'pine' && s === 'L' ? 14 : c === 'natural' && s === 'XXL' ? 6 : true);
export function SuedeBoot() {
  return <div style={wide}><OptionCross across={sizes([38, 39, 40, 41, 42, 43])} down={SHOE} stock={PAIRS} defaultValue={{ across: '40', down: 'ink' }} onWait={() => {}} note="Ankle boot in suede, €168" locale="en-IE">{({ left }) => <Button size="lg" block disabled={!left}>Add to bag</Button>}</OptionCross></div>;
}
```

## Order track (`order-track`)

Where a parcel is, and how sure you can be about when it comes. The shape is the time it could arrive. It gets narrower with every step, until it points at your door.. On a phone: Reads top to bottom with one thumb, and the big line at the top is all most people need.

Do: Give each step the `window` you could promise at that moment. The shape draws itself. `late` with the real reason. The new window is already there. Put what people can still do underneath, like another day or a neighbour.
Avoid: A window you only hope for. Wide and true is better.

**OrderTrack** Where the parcel is, and how sure we are. The bar is the time it could arrive: wide at first, and narrower with every step.
- `steps`: `OrderStep[]`
- `arrival?`: `[When, When]`
- `arrived?`: `When`
- `stops?`: `number`. The van is out: how many doors come first.
- `late?`: `React.ReactNode`
- `now?`: `When`, default `Date.now()`
- `locale?`: `string`
- `timeZone?`: `string`
- `children?`: `React.ReactNode`
- `words?`: `Partial<typeof WORDS>`

```tsx
const steps: OrderStep[] = [
  { title: 'Ordered', at: '2026-12-21T18:04', window: ['2026-12-23T08:00', '2026-12-29T20:00'] }, { title: 'Packed by Ines in Porto', at: '2026-12-22T11:32', window: ['2026-12-24T08:00', '2026-12-28T20:00'] },
  { title: 'In Dublin', at: '2026-12-25T07:15', window: ['2026-12-26T08:00', '2026-12-26T18:00'] }, { title: 'In the van with Conor', at: '2026-12-26T09:20', window: ['2026-12-26T14:10', '2026-12-26T14:50'] },
];
const moments: Record<string, { now: string; stops?: number; arrived?: string; late?: string; arrival?: [string, string] }> = { Mon: { now: '2026-12-21T19:00' }, Fri: { now: '2026-12-25T10:00' }, Now: { now: '2026-12-26T13:20', stops: 6 }, Late: { now: '2026-12-26T14:55', stops: 4, late: 'The M50 is closed after an accident. Conor is on another road.', arrival: ['2026-12-26T15:30', '2026-12-26T17:00'] }, There: { now: '2026-12-26T15:00', arrived: '2026-12-26T14:36' } };
export function OnItsWay() {
  const [m, set] = React.useState('Now'), { now, ...rest } = moments[m]!;
  return <div style={{ maxWidth: 520, display: 'grid', gap: 28 }}><Segmented value={m} onValueChange={set} options={Object.keys(moments)} aria-label="See it at another moment" block /><OrderTrack steps={steps} now={now} locale="en-IE" {...rest}>{!rest.arrived && <><Button variant="plate">Leave it with a neighbour</Button><Button variant="ghost">Another day</Button></>}</OrderTrack></div>;
}
```

## Price tag (`price-tag`)

A price that says what it was, what it is, and what one litre costs, in any currency. The new price cuts the old one in two, and you can still read both.. On a phone: Wraps under itself in a narrow column. The number never breaks in two.

Do: `was` for a real reduction, with `lowest` beside it. Shops in the EU must show both. `per` for food, drink and anything sold by weight or length. Change `value` when someone picks another size. The digits turn.
Avoid: A `was` price nobody ever paid. A percentage on cheap things. "€2 less" is clearer than "12%".

**PriceTag** A price that says everything a shop has to say about it, in any currency.
- `value`: `number`. What it costs now.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `was?`: `number`. What it cost before. The new price cuts it in two.
- `saving?`: `'money' \| 'percent'`
- `per?`: `{ amount: number; unit: string }`. What one litre, kilo or metre costs. `amount` is how much is in the pack: 0.75 with `unit: 'litre'`.
- `lowest?`: `number`. The lowest price of the last 30 days. Shops in the EU must show it beside a reduction.
- `upTo?`: `number`. The dearest version. Shows a range.
- `from?`: `boolean`
- `size?`: `'sm' \| 'md' \| 'lg' \| 'xl'`, default `'md'`
- `gone?`: `boolean`
- `words?`: `Partial<typeof WORDS>`. Replace the words, for other languages. `{x}` is the number.

```tsx
const packs = [{ value: '250 g', price: 9.8, amount: .25 }, { value: '500 g', price: 17.5, amount: .5 }, { value: '1 kg', price: 29, amount: 1 }];
export function Reduced() {
  const [pack, set] = React.useState('500 g'), p = packs.find(x => x.value === pack)!;
  return (
    <div style={{ display: 'grid', gap: 40, maxWidth: 560 }}>
      <PriceTag size="xl" value={129} was={167} saving="money" lowest={139} currency="EUR" locale="en-IE" />
      <div style={{ display: 'grid', gap: 14, justifyItems: 'start' }}><Text weight="medium">Yirgacheffe, whole beans</Text><PriceTag size="lg" value={p.price} per={{ amount: p.amount, unit: 'kilo' }} currency="EUR" locale="en-IE" /><Segmented value={pack} onValueChange={set} options={packs.map(x => x.value)} aria-label="Pack" /></div>
    </div>
  );
}
```

## Product stage (`product-stage`)

One product people can pick up on screen: turn it, tilt it, come closer, change its colours. Change an option and it turns by itself to show you what changed.. On a phone: One finger turns it, two fingers come closer, and the page still scrolls. The buttons are big enough for a thumb.

Do: Photos taken in a circle: pass 24 to 36 as `frames`. A drawing of your own: pass `draw`, and you get the side, the tilt and the distance. Give each option a `look`, so the product turns to the part it changes. Put two to four details on the ring with `spots`.
Avoid: More than one on a page. It is the main thing, or it is nothing. Hiding a sold-out colour. Mark it `gone`, so people can still see it.

**StudioModel**
- `shape`: `string`. GLSL for one object. See `radio.tsx` for an example.
- `view`: `Partial<ProductView>`
- `moving?`: `boolean`
- `colors`: `[string, string, string, string]`. Four hex colours: `C0` to `C3` in the shape.
- `gloss?`: `number`, default `1`
- `on?`: `boolean`, default `true`
- `aim?`: `number`, default `.82`. How high above the ground the camera looks.
- `shift?`: `[x: number, y: number]`
- `extra?`: `[number, number, number, number]`
- `label`: `string`
- `fallback?`: `React.ReactNode`

**ProductStage** One product you can hold: turn it, tilt it, come closer. Change an option and it turns to show you what changed.
- `label`: `string`. Name of the product, read aloud with the side people are looking at.
- `frames?`: `string[] \| ((choice: ProductChoice) => string[])`. Photos taken in a circle, the front first. 24 to 36 turn smoothly. A function can give another set for each choice.
- `draw?`: `(view: ProductView, choice: ProductChoice, moving: boolean) => React.ReactNode`. Or draw it yourself, from any side.
- `options?`: `ProductOption[]`
- `value?`: `ProductChoice`
- `defaultValue?`: `ProductChoice`
- `onValueChange?`: `(choice: ProductChoice) => void`
- `spots?`: `ProductSpot[]`, default `[]`. Details worth walking to. They sit as marks on the ring under the product.
- `spot?`: `string \| null`
- `onSpotChange?`: `(id: string \| null) => void`
- `view?`: `Partial<ProductView>`. Hold the view yourself, for a page that turns the product while it scrolls.
- `startView?`: `Partial<ProductView>`
- `maxZoom?`: `number`, default `3`
- `bare?`: `boolean`

## Shop card (`shop-card`)

A product with its picture, price and a way to put it in the bag on the spot. The plus opens into a counter, and what is sold out leads to things like it. On a phone: Two beside each other.

Do: Shops, groceries, menus.
Avoid: One product on its own page. Use Product stage.

**ShopCard** The picture is the shop window, and the bag is one press away.
- `title`: `string`
- `note?`: `string`
- `price`: `string`
- `was?`: `string`
- `picture`: `React.ReactNode`
- `tag?`: `string`
- `href?`: `string`
- `count?`: `number`
- `defaultCount?`: `number`, default `0`
- `onCountChange?`: `(count: number) => void`
- `max?`: `number`, default `20`
- `saved?`: `boolean`
- `defaultSaved?`: `boolean`, default `false`
- `onSavedChange?`: `(saved: boolean) => void`
- `soldOut?`: `boolean`
- `onSimilar?`: `() => void`
- `words?`: `{ add?: string; less?: string; more?: string; save?: string; soldOut?: string; similar?: string; was?: string; inBag?: string }`

```tsx
const pic = (id: string, alt: string) => <img src={`/photos/${id}.jpg`} alt={alt} />;
export function Shelf() { return <div style={{ display: 'grid', gap: '26px 14px', gridTemplateColumns: 'repeat(auto-fit, minmax(150px, 1fr))' }}><ShopCard title="Low chair" note="Oak and wool" price="€420" picture={pic('chair', 'A low chair of oak')} tag="New" /><ShopCard title="Speaker No. 2" note="Walnut" price="€189" was="€230" picture={pic('speaker', 'A small round speaker')} defaultCount={1} /><ShopCard title="Blown glass" note="One of a kind" price="€64" picture={pic('glass', 'A glass on a table')} soldOut onSimilar={() => {}} defaultSaved /></div>; }
```

## Size guide (`size-guide`)

Asks for two numbers, names one size, and shows how it would sit on you. All sizes are drawn inside each other, with your own body in the middle.. On a phone: Slide the two tapes with a thumb. Tap another size to see how much more room it gives.

Do: Clothes, shoes, rings, bikes: anything where the wrong size comes back. `garment` is the piece itself. The room is worked out from it. If nothing fits, it says so. That is cheaper than a return.
Avoid: A table with 40 numbers.

**SizeGuide** Ask for two numbers, name one size, and show how it would sit. Every size is drawn inside the next, so people see what one step means.
- `measures`: `SizeMeasure[]`
- `sizes`: `SizeRow[]`
- `kind?`: `'top' \| 'trousers' \| 'shoe'`, default `'top'`
- `value?`: `string`
- `onValueChange?`: `(label: string) => void`
- `body?`: `Record<string, number>`
- `onBodyChange?`: `(body: Record<string, number>) => void`
- `unit?`: `'cm' \| 'in'`, default `'cm'`
- `locale?`: `string`
- `children?`: `React.ReactNode \| ((size: SizeRow) => React.ReactNode)`
- `words?`: `Partial<typeof WORDS>`

```tsx
const tee: SizeRow[] = [['XS', 80, 87, 64, 71, 96], ['S', 88, 95, 72, 79, 104], ['M', 96, 103, 80, 87, 112], ['L', 104, 111, 88, 95, 120], ['XL', 112, 119, 96, 105, 128], ['XXL', 120, 129, 106, 115, 138]].map(([label, a, b, c, d, garment]) => ({ label: label as string, fits: { chest: [a as number, b as number], waist: [c as number, d as number] }, garment: garment as number, gone: label === 'XS' }));
const ask: SizeMeasure[] = [{ id: 'chest', label: 'Around your chest', how: 'Under the arms, at the widest part. Keep the tape flat.', min: 76, max: 132, start: 103 }, { id: 'waist', label: 'Around your waist', min: 60, max: 120, start: 84 }];
export function HeavyTee() { return <SizeGuide style={{ maxWidth: 860 }} measures={ask} sizes={tee} locale="en-IE">{s => <Button size="lg" block disabled={s.gone}>{s.gone ? `${s.label} is sold out` : `Add size ${s.label}`}</Button>}</SizeGuide>; }
```

## Tier card (`tier-card`)

Where someone stands in a loyalty programme, what they have, and what comes next. Press any level and see its rewards before you have them. On a phone: The same.

Do: Cafés, shops, airlines, barbers.
Avoid: Learning and games. Use Level up.

**TierCard** A line of medals. Yours are filled, the next one fills up.
- `tiers`: `readonly Tier[]`
- `points`: `number`
- `unit?`: `string`, default `'points'`
- `by?`: `string`
- `locale?`: `string`, default `'en'`
- `words?`: `{ to?: (left: string, unit: string, name: string) => string; top?: string; yours?: string; locked?: string }`

```tsx
export function Cafe() { return <TierCard points={340} unit="beans" by="31 March" tiers={[{ id: 'a', name: 'Seed', at: 0, icon: <Sprout />, rewards: ['Free oat milk'] }, { id: 'b', name: 'Leaf', at: 200, icon: <Leaf />, rewards: ['Every tenth coffee is on us', 'Free oat milk'] }, { id: 'c', name: 'Roast', at: 500, icon: <Coffee />, rewards: ['A bag of beans on your birthday', 'Skip the line before nine'] }, { id: 'd', name: 'Crown', at: 1200, icon: <Crown />, rewards: ['One free coffee every week', 'A seat at the winter tasting'] }]} />; }
```

## Write on it (`write-on-it`)

People see their words on the thing itself while they type: a ring, a cake, a card, a dog tag. Your words go round the ring as you type. Too many, and the letters crowd.. On a phone: Touch the ring and the keyboard opens. The mark on the thing shows where the next letter goes.

Do: Engraving, icing, embroidery, gift cards, name plates, wedding stationery. Set `most` and `can` to what your maker really does. Nobody then finds out by email. Give the `names` on the order. "Anais" for "Anaïs" is then pointed out, never changed. `agreed` once both sides said yes. `readOnly` on the bench of the maker. Draw a thing of your own with `surface`.
Avoid: A wish for the maker. Give that a box of its own. A promise of the exact typeface, unless you set `fontFamily` to it.

**WriteOnIt** Your words go onto the thing itself while you write them. Too many, and the letters crowd until there are fewer.
- `value?`: `string`
- `defaultValue?`: `string`, default `''`
- `onChange?`: `(text: string, state: WriteOnItState) => void`
- `surface?`: `'ring' \| 'cake' \| 'card' \| 'tag' \| WriteOnItSurface`, default `'ring'`. What people write on, or a thing of your own.
- `color?`: `string`
- `ink?`: `string`
- `fontFamily?`: `string`
- `most?`: `number`. How many letters the maker can do.
- `can?`: `string \| ((letter: string) => boolean)`
- `names?`: `string[]`. Names on the order. Nearly the same name in the text is pointed out.
- `placeholder?`: `string`
- `name?`: `string`
- `disabled?`: `boolean`
- `agreed?`: `{ when: Date \| string \| number; by?: string }`. Both sides said yes. Nobody can change it after that.
- `readOnly?`: `boolean`
- `children?`: `React.ReactNode \| ((state: WriteOnItState) => React.ReactNode)`
- `locale?`: `string`
- `words?`: `Partial<WriteOnItWords>`

```tsx
const box = { maxWidth: 940, margin: '0 auto' };
export function InsideTheRing() {
  const [metal, setMetal] = React.useState('#d9b25f');
  return <div style={box}><WriteOnIt surface="ring" color={metal} defaultValue="Anaïs & Tomás 14.06.2025" most={26} names={['Anaïs', 'Tomás']} locale="en-GB">{s => <><Segmented block aria-label="Metal" value={metal} onValueChange={setMetal} options={[{ value: '#d9b25f', label: 'Yellow gold' }, { value: '#dc9f86', label: 'Rose gold' }, { value: '#c9ccd0', label: 'Platinum' }]} /><Button size="lg" block disabled={!s.ok}>Engrave it, €45</Button></>}</WriteOnIt></div>;
}
```
