# For fashion

## Drop queue (`drop-queue`)

A fair place in line for a new release, and what happens when it is your turn. The line is a tape measure. One mark is one person, and the colour on it ends with the last piece.. On a phone: Pull the tape to look along the line. Let go and it runs back to your place.

Do: A release with fewer pieces than people, a ticket sale, a table at a full restaurant. Draw the places by lot when it opens. Then nobody needs to be early or to reload. Say what you know from your server: the place, the pieces, how fast it goes.
Avoid: Made-up numbers. There is no prop for "others are looking at this", and there will not be one. A countdown for something that does not end.

**DropQueue** A fair place in line. The line is a tape measure: it runs into its case as people are served, one mark for one person, and its colour ends where the pieces end. Pull it to look along the line.
- `name`: `string`. What is being released.
- `pieces`: `number`
- `place?`: `number`. How many people are ahead of you. 0 means it is your turn. Left out: no places are given yet. Your server says this, the part only shows it.
- `opensAt?`: `Date \| string \| number`. When it opens.
- `joined?`: `boolean`
- `onJoin?`: `() => void`
- `onLeave?`: `() => void`
- `perMinute?`: `number`. How many people a minute were served lately. Without it the part says that it does not know how long it takes.
- `heldUntil?`: `Date \| string \| number`. Until when your piece is held, once it is your turn.
- `onTimeUp?`: `() => void`
- `over?`: `'missed' \| 'gone' \| null`, default `null`. How it ended: your time ran out, or nothing is left.
- `onAgain?`: `() => void`
- `offline?`: `boolean`
- `children?`: `React.ReactNode`. What you do when it is your turn: choose a size, pay.
- `note?`: `React.ReactNode`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`
- `clock?`: `() => number`, default `Date.now`

## Fabric swatch (`fabric-swatch`)

Ten centimetres of cloth you can pull, turn over, look into and wash. The cloth is pinned to a ruler. It gives as much as the real one, and not a millimetre more.. On a phone: Pull the cloth sideways with a finger, or tap it for one pull. The thread counter and the corner have room for a thumb.

Do: Clothes, curtains, sofas, sails, anything people want to feel first. Nine ways of weaving and knitting are drawn from numbers. No photo is needed, and it is sharp at every size. With `washes` people see before they buy that it will be two centimetres shorter.
Avoid: Leather and fur. Better numbers than the cloth has. The whole point is that they are true.

**FabricSwatch** Ten centimetres of cloth, pinned to a ruler. Pull it and it gives as much as the real one, never more. Look through the thread counter, turn the corner over, wash it.
- `fabric`: `Fabric`
- `wash?`: `number`
- `defaultWash?`: `number`, default `0`
- `onWashChange?`: `(index: number) => void`
- `turned?`: `boolean`
- `defaultTurned?`: `boolean`, default `false`
- `onTurnedChange?`: `(turned: boolean) => void`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`
- `children?`: `React.ReactNode`

```tsx
const DENIM: Fabric = { name: 'Raw denim, 13 oz', weave: 'denim', colour: '#2b3f68', second: '#dcd9d0', threads: [26, 18], weight: 440, stretch: 2, made: '100% cotton', washes: [{ times: 1, shrink: [2, 6], fade: .12 }, { times: 30, shrink: [3, 8], fade: .85 }], care: ['30°, inside out, once in a while', 'Dry it on the line'] };
export function PullIt() { return <FabricSwatch style={{ maxWidth: 940 }} fabric={DENIM} locale="en-IE"><Button variant="plate" style={{ justifySelf: 'start' }}>Send me a real piece</Button></FabricSwatch>; }
```

## Look spots (`look-spots`)

A picture of an outfit you can take the clothes out of, one by one. You pull the coat out of the photo, and a hole in the shape of the coat stays behind.. On a phone: Push a piece sideways out of the picture, or tap its pin. Up and down still scrolls the page.

Do: Lookbooks, shop pages, a stylist who sends a photo, a room with furniture. `cut` is a line of 10 to 60 points around the piece. A photo needs nothing else. Add `image` when you have the piece alone: then the whole coat comes out, also the part that lay under the jeans.
Avoid: Dots with a price and nothing behind them. More than six pieces in one picture.

**LookSpots** A picture you take clothes out of. Each piece is held by a tailor's pin. Pull it, or press it, and it leaves a hole in its own shape.
- `picture`: `string \| React.ReactNode`. The address of the photo, or a picture of your own.
- `alt`: `string`
- `ratio?`: `number`, default `.8`
- `spots`: `LookSpot[]`. The pieces, the lowest first. What lies on top of another piece comes later in the list.
- `value?`: `string[]`
- `defaultValue?`: `string[]`
- `onValueChange?`: `(out: string[]) => void`
- `action?`: `(spot: LookSpot) => React.ReactNode`. Goes with every piece that is out: a size, a button.
- `children?`: `(out: LookSpot[]) => React.ReactNode`
- `words?`: `Partial<typeof WORDS>`

```tsx
const picture = <FlatLay pieces={LAID} />, PRICES: Record<string, number> = { coat: 390, jeans: 140, breton: 75, boots: 260 };
const SPOTS: LookSpot[] = [{ id: 'coat', name: 'Long coat, camel', price: '€390', note: 'Recycled wool from Prato', at: [22, 50], cut: CUT.coat!, turn: -7, image: <Coat /> }, { id: 'jeans', name: 'Straight jeans', price: '€140', note: '13 oz, not washed before', at: [85, 56], cut: CUT.jeans!, turn: 11, image: <Jeans /> }, { id: 'breton', name: 'Breton', price: '€75', note: 'Heavy cotton jersey', at: [59, 33], cut: CUT.breton!, turn: 8, image: <Breton /> }, { id: 'boots', name: 'Chelsea boots', price: '€260', gone: 'Sold out in your size', at: [18, 86], cut: CUT.boots!, turn: -14, image: <Boots /> }];
const euro = (n: number, l = 'en-IE') => new Intl.NumberFormat(l, { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(n);
export function TakeItApart() {
  const [added, add] = React.useState<string[]>([]);
  return <LookSpots style={{ maxWidth: 960 }} alt="A camel coat, jeans, a striped shirt and black boots, laid out on linen" picture={picture} spots={SPOTS} defaultValue={['breton']} action={s => <Button size="sm" variant={added.includes(s.id) ? 'ghost' : 'plate'} onClick={() => add(a => (a.includes(s.id) ? a.filter(x => x !== s.id) : [...a, s.id]))}>{added.includes(s.id) ? 'In your bag' : 'Add'}</Button>}>{out => out.length > 1 && <p style={{ margin: 0 }}>{euro(out.filter(s => !s.gone).reduce((n, s) => n + PRICES[s.id]!, 0))} for what is out and still here.</p>}</LookSpots>;
}
```

## Outfit layers (`outfit-layers`)

A whole outfit you can take apart: top, bottom and shoes each slide on their own. A zip runs down the side. Pull it, and the outfit comes apart at the seams.. On a phone: Pull the zip with a thumb, or press it. Push each piece to the side for the next one, open or closed.

Do: A wardrobe, a shop with whole looks, a stylist, a game with costumes. Pictures with a clear background. Say with `at` where each one lies, and a short jacket stays short. `stuck` when something speaks against it: rain and suede. The zip stops, says why and offers a way out.
Avoid: Fewer than two layers. Use a carousel. Photos with a background.

**OutfitLayers** An outfit you can take apart. Pull the zip and top, bottom and shoes slide away from each other, each with its neighbours beside it. Close it again and they are worn together.
- `layers`: `OutfitLayer[]`. Two to five layers, from the top down.
- `value?`: `OutfitValue`
- `defaultValue?`: `OutfitValue`
- `onValueChange?`: `(value: OutfitValue, layer: string) => void`
- `open?`: `boolean`. Taken apart, with the other pieces on both sides. Closed, it is one outfit.
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `stuck?`: `{ /** The layer it sticks at. */ layer?: string; text: React.ReactNode; action?: React.ReactNode } \| null`. The zip does not close while this is set. Say why, and give the one button that helps.
- `onPieceClick?`: `(piece: OutfitPiece, layer: string) => void`. Someone pressed the piece that is chosen.
- `words?`: `Partial<typeof WORDS>`

```tsx
const LAYERS: OutfitLayer[] = [{ id: 'top', label: 'Top', at: [0, 43.8], pieces: TOPS }, { id: 'bottom', label: 'Bottom', at: [27, 85.4], pieces: BOTTOMS }, { id: 'shoes', label: 'Shoes', at: [81.2, 100], pieces: SHOES }];
export function WhatToWear() { return <OutfitLayers layers={LAYERS} defaultValue={{ top: 'shirt', bottom: 'jeans', shoes: 'white' }} style={{ maxWidth: 560, height: 600 }} />; }
```
