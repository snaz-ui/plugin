# For farms and gardens

## Field map (`field-map`)

Your land from above, told by crop, by water or by work. It draws itself from the corners of your fields. Every crop has rows of its own. Stroke across them, and the field fills up to where you have got.. On a phone: One finger moves the land, two bring it closer. Touch a field and it fills the screen, large enough to stroke with a glove on.

Do: Farms, vineyards, orchards, parks, golf courses, solar fields, forests. `geo` when your corners come from a GPS or a land register. `onDoneChange` so people can say how far they are by hand.
Avoid: Streets and houses. That is `PriceMap` or `MapCard`.

**FieldMap** Your land from above, every crop in its own rows. Touch a field and it comes to you; stroke across its rows to say how far you have got.
- `fields`: `MapField[]`
- `crops?`: `Record<string, FieldCrop>`, default `{}`
- `geo?`: `boolean`
- `look?`: `'crop' \| 'water' \| 'work'`. What the colours tell.
- `defaultLook?`: `'crop' \| 'water' \| 'work'`, default `'crop'`
- `onLookChange?`: `(look: FieldLook) => void`
- `value?`: `string \| null`. The field that is open.
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `onDoneChange?`: `(id: string, done: number) => void`. Somebody stroked over the open field to say how far the work has come. Left out, fields can only be looked at.
- `dry?`: `number`, default `0.3`. Below this the ground counts as dry.
- `creek?`: `LandPoint[]`
- `marks?`: `FieldMark[]`
- `you?`: `LandPoint`
- `unit?`: `'ha' \| 'ac'`, default `'ha'`
- `locale?`: `string`
- `covered?`: `Insets`
- `bare?`: `boolean`
- `words?`: `Partial<typeof WORDS>`

```tsx
const box = (h: number): React.CSSProperties => ({ height: h, width: '100%', borderRadius: 'min(var(--sz-rc-1), 24px)', overflow: 'clip' });
export function TuiCreek() {
  const [fields, set] = React.useState(TUI_FIELDS); return <div style={box(640)}><FieldMap aria-label="Tui Creek farm" fields={fields} crops={TUI_CROPS} creek={TUI_CREEK} you={[356, 726]} marks={[{ id: 'h', at: [140, 716], label: 'House', icon: <House /> }, { id: 'p', at: [582, 754], label: 'Pump', icon: <Droplets /> }]} locale="en-NZ" onDoneChange={(id, done) => set(l => l.map(f => (f.id === id ? { ...f, work: { ...f.work!, done } } : f)))} /></div>;
}
```

## Harvest box (`harvest-box`)

What is in the box this week, seen from above. Swap what you do not like for something as large, or for two smaller things. Take something out, and it leaves a hole of its size. Only what fits the hole is offered.. On a phone: Tap a thing, or pull it sideways out of the box. Offers come as large as the room they take, so you see that they fit.

Do: Vegetable boxes, meal boxes, flower subscriptions, gift hampers, school lunches. `worth` for what may be swapped for what. `until` for the evening the box is packed.
Avoid: Letting people guess what they get. Everything in the box is always shown. A free choice of anything. That is a shop.

**HarvestBox** The box of this week, seen from above. Take something out and it leaves a hole of its size; only what fits the hole is offered.
- `things`: `BoxThing[]`. Everything there is this week, in the box or to swap for.
- `box`: `string[]`
- `value?`: `string[][]`. For every place in the box, what lies there now. One large thing can become two small ones.
- `defaultValue?`: `string[][]`
- `onValueChange?`: `(value: string[][]) => void`
- `until?`: `Date \| string`. The moment the box is closed.
- `locked?`: `boolean`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const wide = { width: '100%', maxWidth: 440 };
export function ThisWeek() { return <div style={wide}><HarvestBox things={TUI_THINGS} box={TUI_BOX} until="Tuesday 6 pm" locale="en-NZ" /></div>; }
```

## Season wheel (`season-wheel`)

Sow, grow and harvest round one year. Turn it with your thumb and it says what that day asks of you. Every crop is a ring that gets as thick as the crop does. Today is always at the top.. On a phone: Turn it like a real wheel, a flick runs on for weeks. `part="top"` lets a much larger wheel rise from the lower edge of the screen.

Do: Farms, gardens, vineyards, flower shops, fishing and hunting seasons, school years. `hemisphere="south"` moves everything half a year, names of the seasons too. `wakes` instead of `sow` for trees and shrubs.
Avoid: Exact dates that people must meet. Put those in a `Calendar`. More than eight rings.

**SeasonWheel** The farm year as a wheel with today at the top. Every crop is a ring that grows as thick as the crop does. Turn it, and it says what there is to do on that day.
- `crops`: `SeasonCrop[]`. From the outside in. Two to eight read well.
- `hemisphere?`: `'north' \| 'south'`, default `'north'`
- `local?`: `boolean`
- `today?`: `Date \| string`. Today. Left out, it asks the clock.
- `value?`: `number`
- `defaultValue?`: `number`
- `onValueChange?`: `(day: number) => void`
- `part?`: `'whole' \| 'top'`, default `'whole'`. `top` shows only the upper part of a much larger wheel, for the lower edge of a phone.
- `size?`: `number`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const CROPS: SeasonCrop[] = [{ id: 'potato', name: 'Potatoes', sow: ['03-20', '05-01'], harvest: ['07-15', '09-25'], color: '#9a6a3c' }, { id: 'bean', name: 'Beans', sow: ['05-05', '06-20'], harvest: ['07-10', '09-20'], color: '#4f9a4a' }, { id: 'plum', name: 'Plums', wakes: '03-25', harvest: ['08-01', '09-10'], color: '#8a4a9e' }, { id: 'garlic', name: 'Garlic', sow: ['10-05', '11-20'], harvest: ['06-25', '07-20'], color: '#c98a1e' }, { id: 'berry', name: 'Raspberries', wakes: '04-01', harvest: ['06-20', '08-05'], color: '#c4365a' }];
export function SouthernSummer() { return <SeasonWheel crops={CROPS} hemisphere="south" today="2026-12-26" locale="en-NZ" />; }
```
