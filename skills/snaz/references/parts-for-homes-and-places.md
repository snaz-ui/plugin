# For homes and places

## Floor plan (`floor-plan`)

A plan drawn from plain numbers: rooms, doors, windows and a little furniture. No pictures and no 3D files. Tap a room and its walls rise around it. Drag, and you walk around inside.. On a phone: Tap a room to go in. Drag sideways to look around, scroll the page as usual.

Do: Homes, offices, venues, hotel rooms
Avoid: Building drawings that must be exact

**FloorPlan** A plan you can step into. Tap a room and its walls rise around it; drag to walk around.
- `rooms`: `PlanRoom[]`
- `openings?`: `PlanOpening[]`, default `[]`
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `walls?`: `number`, default `2.6`
- `label`: `string`
- `unit?`: `'m' \| 'ft'`, default `'m'`
- `bare?`: `boolean`
- `north?`: `number`

```tsx
export function AFlat() { return <div style={{ width: '100%', maxWidth: 760 }}><FloorPlan label="Flat on Ropewalk 41" north={-24} {...FLAT} /></div>; }
```

## Loan slider (`loan-slider`)

Shows what a loan costs each month and in the end. More years make the bar longer, and you see it happen. The whole price is one bar. Drag the cut to bring your own money, drag the end to take more time.. On a phone: Both handles are as wide as a thumb.

Do: Homes, cars, studies CashLoan: a small loan in months, with no price behind it
Avoid: An offer that binds. Say who gives the final number.

**LoanSlider** The whole price as one bar. Drag the cut to bring more of your own money; drag the end to take more time.
- `price`: `number`
- `rate`: `number \| ((share: number, years: number) => number)`
- `value?`: `LoanValue`
- `defaultValue?`: `LoanValue`
- `onValueChange?`: `(v: LoanValue) => void`
- `minDown?`: `number`, default `0.1`
- `minYears?`: `number`, default `5`
- `maxYears?`: `number`, default `35`
- `step?`: `number`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `words?`: `Partial<Record<'yours' \| 'bank' \| 'interest' \| 'month' \| 'years', string>>`

**CashLoan** A small loan without a price behind it. Every month is one block, and the darker tip of it is what the loan costs that month.
- `apr`: `number`. The yearly rate as it stands on the loan papers, in percent.
- `aprIs?`: `'effective' \| 'nominal'`, default `'effective'`. Papers in Europe and the UK give the rate with interest on interest: "effective". Papers in the United States give twelve times the monthly rate: "nominal".
- `value?`: `CashLoanValue`
- `defaultValue?`: `CashLoanValue`
- `onValueChange?`: `(v: CashLoanValue) => void`
- `min?`: `number`, default `200`. The least and the most one can borrow.
- `max?`: `number`, default `5000`
- `step?`: `number`, default `50`
- `minMonths?`: `number`, default `6`
- `maxMonths?`: `number`, default `36`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `words?`: `Partial<CashLoanWords>`

```tsx
export function AHome() { return <div style={{ width: '100%', maxWidth: 640 }}><LoanSlider price={365000} rate={share => (share > 0.8 ? 4.15 : share > 0.6 ? 3.7 : 3.45)} defaultValue={{ down: 85000, years: 25 }} /></div>; }
```

## Place card (`place-card`)

A home, a hotel room or a studio in a list, with its price first and its rooms behind the picture. Move across the picture and you walk through the rooms, each one named.. On a phone: Swipe across the picture to change rooms. The rest of the card opens it.

Do: Homes, rooms, studios, venues Lists beside a map, with `look="row"`

**HouseDrawing** A house drawn from a number, in the colours of the finish. For when there is no photo yet.
- `seed`: `number`
- `label?`: `string`
- `kind?`: `'block' \| 'canal' \| 'cottage' \| 'modern' \| 'tower'`

**RoomDrawing** A room drawn from a number.
- `seed`: `number`
- `label?`: `string`
- `kind?`: `'living' \| 'kitchen' \| 'bedroom' \| 'bath'`, default `'living'`

**PlaceCard** A home or a place in a list. Move across the picture and you walk through its rooms.
- `name`: `string`. The street, or whatever people call it.
- `place?`: `React.ReactNode`
- `price`: `number`
- `was?`: `number`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `per?`: `string`
- `facts?`: `React.ReactNode[]`, default `[]`. Short facts, the most important first: "3 rooms", "84 m²".
- `rooms`: `PlaceRoom[]`
- `tag?`: `React.ReactNode`
- `saved?`: `boolean`
- `defaultSaved?`: `boolean`, default `false`
- `onSavedChange?`: `(saved: boolean) => void`
- `onOpen?`: `() => void`
- `href?`: `string`
- `look?`: `'tall' \| 'row'`, default `'tall'`. `row` is for lists beside a map.
- `lit?`: `boolean`

```tsx
const list = homes();
export function ThreeHomes() { return <div style={{ display: 'grid', gap: 28, width: '100%', gridTemplateColumns: 'repeat(auto-fill, minmax(min(100%, 260px), 1fr))' }}>{[4, 11, 22].map((i, k) => { const h = list[i]!; return <PlaceCard key={h.id} name={h.street} place={`${h.area}, Marholm`} price={h.price} was={h.was} facts={factsOf(h)} rooms={picturesOf(h)} defaultSaved={k === 1} tag={h.was ? <Badge tone="good">Price came down</Badge> : k === 2 ? <Badge>New today</Badge> : undefined} onOpen={() => {}} />; })}</div>; }
```

## Price map (`price-map`)

A map with prices on it that never cover each other, linked to the list beside it. It draws its own town, or takes your map. Zoom out and prices gather into one block. Zoom in and they come apart and go home.. On a phone: Pan with one finger, pinch with two. Tap a group to open it up.

Do: Homes, hotels, parking, charging points, tables, anything with a place and a price
Avoid: Places without a number. Use plain marks.

**PriceMap** Prices on a map. Far away they gather into one block; closer, they come apart along the cuts and go home.
- `places`: `PricePlace[]`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `format?`: `(price: number) => string`
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `lit?`: `string \| null`. The one people point at in the list. Its price lights up, even inside a group.
- `onLitChange?`: `(id: string \| null) => void`
- `onVisibleChange?`: `(ids: string[]) => void`. Called with the places that can be seen, after the map comes to rest. Show these in the list.
- `covered?`: `Insets`. How much of each side is hidden under a panel, in pixels. The map keeps what matters in the part people can see.
- `town?`: `number \| TownMap`, default `7`. The map itself. A number draws a town; or give your own drawing.
- `background?`: `React.ReactNode`
- `size?`: `{ w: number; h: number }`
- `area?`: `[number, number, number, number]`. West, south, east, north. With it, `x` and `y` are longitude and latitude.
- `frame?`: `{ x: number; y: number; w: number; h: number }`. The part of the map to show first, in map measures. Left out, it starts with every place in sight.
- `min?`: `number`, default `0.28`
- `max?`: `number`, default `5`
- `bare?`: `boolean`
- `over?`: `Layer`. Your own drawing on the map, in the map's own measures and under the prices: a route, a circle, a pin. As a function it is given a way to turn a point on screen into a point on the map. Scale by `1 / var(--sz-map-k)` to stay the same size, and put `data-hold` on anything people can drag.
- `front?`: `Layer`

```tsx
const list = homes();
export function HomesAndPrices() {
  const [seen, setSeen] = React.useState<string[]>([]), [lit, setLit] = React.useState<string | null>(null), [on, set] = React.useState<string | null>(null), near = list.filter(h => seen.includes(h.id)).slice(0, 30), open = list.find(h => h.id === on);
  return <div className="places-demo"><style>{`.places-demo { display: grid; grid-template-columns: minmax(0, 1.7fr) minmax(0, 1fr); height: 600px; width: 100%; border-radius: min(var(--sz-rc-1), 20px); overflow: clip; background: var(--sz-surface); } .places-demo > div:last-child { overflow: auto; padding: 18px; display: grid; gap: 24px; align-content: start; } @media (width < 720px) { .places-demo { grid-template: 1.3fr 1fr / minmax(0, 1fr); height: 640px; } }`}</style>
    <PriceMap aria-label="Homes for sale in Marholm" places={list.map(h => ({ id: h.id, x: h.x, y: h.y, price: h.price, label: h.street }))} value={on} onValueChange={set} lit={lit} onLitChange={setLit} onVisibleChange={setSeen} />
    <div tabIndex={0} role="region" aria-label="Homes you can see on the map">{open ? <PlaceCard key={open.id} name={open.street} place={open.area} price={open.price} was={open.was} facts={factsOf(open)} rooms={picturesOf(open)} /> : <><p style={{ fontSize: 'var(--sz-t-sm)', color: 'var(--sz-ink-2)' }}>{seen.length} homes on this part of the map</p>{near.map(h => <PlaceCard key={h.id} look="row" lit={lit === h.id} onPointerEnter={() => setLit(h.id)} onPointerLeave={() => setLit(null)} name={h.street} place={h.area} price={h.price} facts={factsOf(h).slice(0, 2)} rooms={picturesOf(h)} onOpen={() => set(h.id)} />)}</>}</div></div>;
}
```
