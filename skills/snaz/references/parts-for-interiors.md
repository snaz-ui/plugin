# For interiors

## Paint wall (`paint-wall`)

Paint you pull over a wall with a roller, in the light of every hour, with the tins you need to buy. You roll the colour on the wall, and then look at it again at six in the evening.. On a phone: Take the roller by its handle. The page still scrolls when you touch the wall next to it.

Do: Paint shops, landlords, hotels, anyone who chooses a colour for something large Put two colours beside each other on the same wall. With your own photo: give `src`, the corners of the wall and the colour it has now.
Avoid: Choosing any colour at all. Use a color picker.

**PaintWall** You do not choose a colour from a card. You roll it on the wall, and look at it again at six in the evening.
- `colours`: `PaintColour[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(id: string) => void`
- `label`: `string`. What wall it is.
- `size?`: `{ w: number; h: number }`, default `{ w: 420, h: 250 }`
- `holes?`: `number`, default `0`
- `hour?`: `number`. Hour of the day, from 6 to 23. The light follows.
- `defaultHour?`: `number`, default `11`
- `onHourChange?`: `(hour: number) => void`
- `src?`: `string`. Your own photo of the room. The paint goes over it, and the shadows in the photo stay.
- `alt?`: `string`
- `wall?`: `[x: number, y: number][]`
- `wallColour?`: `string`, default `'#ece6da'`
- `lampSpot?`: `[x: number, y: number]`
- `defaultPainted?`: `number`, default `0`. How much is painted at the start, from 0 to 1.
- `onPaintedChange?`: `(share: number) => void`
- `covers?`: `number`, default `10`. Square metres one litre covers.
- `coats?`: `number`, default `2`
- `tins?`: `number[]`, default `[0.75, 2.5, 5]`
- `children?`: `React.ReactNode`. Your own things in front of the wall. Left out, a sideboard with a lamp stands there. `--sz-lamp` is 1 when the lamp is on.
- `bare?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<PaintWallWords>`

```tsx
const COLOURS: PaintColour[] = [{ id: 'clay', name: 'Old brick', colour: '#b9694b', code: 'N 14' }, { id: 'sage', name: 'Sage after rain', colour: '#8a9a7e', code: 'N 31' }, { id: 'ink', name: 'Harbour at night', colour: '#2e4654', code: 'N 52' }, { id: 'butter', name: 'Butter paper', colour: '#e6cf98', code: 'N 08' }, { id: 'plum', name: 'Fig skin', colour: '#6d4450', code: 'N 27' }, { id: 'milk', name: 'Warm milk', colour: '#efe6d6', code: 'N 02' }];
export function LivingRoomWall() { return <PaintWall label="Wall behind the sideboard" colours={COLOURS} defaultPainted={0.58} locale="en-GB" />; }
```

## Renovation run (`renovation-run`)

What comes after what, what dries, who comes tomorrow, what you still have to choose, and what it has cost until now. The work is a cut through your own wall. Pull a late layer taller, and the day you are finished rides up with everything above it.. On a phone: The grip on top of a layer is the only thing you pull, so the page still scrolls everywhere else.

Do: Kitchens, bathrooms, whole flats, gardens: work that a family lives next to Give every step the material it is made of. `choose.lead` says how many days ahead you must decide, and that day moves with the work.
Avoid: Forty tasks and a team of ten. Use a gantt.

**RenovationRun** The work as a cut through your own wall. Pull a layer taller because it takes longer, and everything above it rides up, with the day you are finished.
- `label`: `string`
- `steps?`: `RunStep[]`
- `defaultSteps?`: `RunStep[]`, default `[]`
- `onStepsChange?`: `(steps: RunStep[]) => void`
- `start`: `Date \| string`
- `today?`: `Date \| string`
- `off?`: `number[]`, default `[0, 6]`
- `onChoose?`: `(step: RunStep) => void`. Pressed on a choice that is still open.
- `currency?`: `string`, default `'EUR'`
- `readOnly?`: `boolean`
- `bare?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<RenovationRunWords>`

## Room planner (`room-planner`)

Furniture true to size on your own floor, with the room to walk between it. Somebody walks through your room. Where it is tight they turn sideways, and where it is too tight they stop.. On a phone: Drag a thing with one finger, or tap it and use the arrows under the plan. The page still scrolls when you touch the floor.

Do: Furniture shops, kitchens, offices, exhibitions, small flats Give real measures. A sofa that does not fit then says by how much. Set `need` for wheelchairs: 90 to turn, 80 to pass.
Avoid: Looking at a whole home. Use a floor plan for that. Building drawings

**RoomPlanner** Your own floor from above, true to size. Push the furniture around, and somebody walks through it: sideways where it is tight, and not at all where it is too tight.
- `label`: `string`. What room it is.
- `room`: `RoomShape`
- `onRoomChange?`: `(room: RoomShape) => void`
- `things?`: `RoomThing[]`
- `defaultThings?`: `RoomThing[]`, default `[]`
- `onThingsChange?`: `(things: RoomThing[]) => void`
- `unit?`: `'cm' \| 'in'`, default `'cm'`. `cm`, or feet and inches.
- `floor?`: `AnyMaterial`, default `{ kind: 'wood', colour: '#d9ba8d', second: '#b78d58', third: '#7d5a35', count: 5 }`
- `floorSrc?`: `string`
- `need?`: `{ side: number; stuck: number }`, default `{ side: 60, stuck: 42 }`. Where you turn sideways, and where you get stuck, in centimetres between two things.
- `bare?`: `boolean`. Only the plan: no words and no strip of things.
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<RoomPlannerWords>`
- `onWalked?`: `(arrived: boolean) => void`. The walk is over, or somebody got stuck.

```tsx
const LIVING: RoomShape = { w: 512, d: 380, openings: [{ kind: 'door', from: [40, 380], to: [122, 380] }, { kind: 'window', from: [150, 0], to: [330, 0] }, { kind: 'door', from: [512, 60], to: [512, 150], out: true, name: 'Balcony' }] };
const THINGS: RoomThing[] = [
  { id: 'rug', name: 'Wool rug', kind: 'rug', w: 240, d: 170, x: 146, y: 98 },
  { id: 'sofa', name: 'Sofa', kind: 'sofa', w: 212, d: 92, h: 78, x: 150, y: 20, look: 'velvet' },
  { id: 'table', name: 'Low table', kind: 'table', w: 90, d: 90, h: 36, round: true, x: 226, y: 146, look: 'walnut' },
  { id: 'chair', name: 'Armchair', kind: 'sofa', w: 82, d: 84, h: 80, x: 366, y: 212, turn: 90, look: { kind: 'boucle', colour: '#e8dcc6', second: '#c2b294', third: '#7f7059' }, goal: false },
  { id: 'shelf', name: 'Bookshelf', kind: 'shelf', w: 160, d: 34, h: 190, x: 250, y: 346, turn: 180, look: 'oak' },
  { id: 'plant', name: 'Fig tree', kind: 'plant', w: 60, d: 60, x: 8, y: 8 },
  { id: 'lamp', name: 'Floor lamp', kind: 'lamp', w: 42, d: 42, x: 84, y: 16 },
  { id: 'desk', name: 'Desk', kind: 'desk', w: 130, d: 65, h: 74 }, { id: 'big', name: 'Long bench', kind: 'sofa', w: 540, d: 98, h: 80, look: 'leather' },
];
export function LivingRoom() { return <RoomPlanner label="Living room" room={LIVING} defaultThings={THINGS} locale="en-GB" />; }
```

## Sample tray (`sample-tray`)

Stone, wood, cloth and paint you lay beside each other, stroke, turn over, and send for. You stroke it: the light follows your finger, and velvet keeps the stroke.. On a phone: Pull a piece off the rail with one finger, or tap it. The rail scrolls to the side.

Do: Kitchens, floors, curtains, sofas, tiles: anything people want to touch first Send for real pieces with `onSend`. Tell it which have run out, and the others still go. Every material is drawn. Give `src` for a photo of your own.
Avoid: Choosing the colour of a T-shirt. Use option swatches.

**SampleTray** Samples you lay beside each other, stroke, and turn over. Then you send for the real ones.
- `samples`: `Sample[]`
- `label`: `string`
- `value?`: `SampleSpot[]`. What lies in the tray and where, the lowest first.
- `defaultValue?`: `(SampleSpot \| string)[]`, default `[]`
- `onValueChange?`: `(v: SampleSpot[]) => void`
- `onSend?`: `(ids: string[]) => Promise<void \| { out?: string[] }> \| void \| { out?: string[] }`. Sends for the real ones. Tell which have run out since, if any. Without it there is no button.
- `limit?`: `number`, default `5`
- `tray?`: `AnyMaterial`, default `'ash'`. The wood of the tray.
- `show?`: `'tray' \| 'rail' \| 'all'`, default `'all'`
- `locale?`: `string`
- `words?`: `Partial<SampleTrayWords>`

**Cut** One piece of material, cut the way the shop cuts it.
- `s`: `Sample`
- `cm`: `[number, number]`
- `scale`: `number`
- `live?`: `boolean`

**Material** A surface that fills its parent.
- `look`: `AnyMaterial`
- `src?`: `string`
- `scale?`: `number`, default `4`
- `live?`: `boolean`
- `children?`: `React.ReactNode`
