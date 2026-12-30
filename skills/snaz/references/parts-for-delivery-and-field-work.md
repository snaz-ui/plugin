# For delivery and field work

## Code Scan (`code-scan`)

Reads bar codes with the camera and ticks them off a list, one after the other, without a button. The frame closes around the code it found, and the parcel falls onto the list.. On a phone: Holds the camera on the back of the phone, with a light where the phone has one. Buzzes once for good and twice for wrong.

Do: Loading, stock, tickets at a door, parts for a repair. Give `expect`, so it can say what is missing instead of only what is there. The typed number is always there, for torn labels and phones that cannot read codes.
Avoid: Asking for the camera on the first screen somebody sees.

**Bars**
- `code`: `string`

**CodeScan** Reads bar codes and square codes with the camera, and ticks them off a list. The frame lets go of the corners and closes around the code it found.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `expect?`: `ScanItem[]`. What should be there. Leave it out to take any code.
- `seen?`: `ScanSeen[]`
- `defaultSeen?`: `ScanSeen[]`, default `[]`
- `onSeenChange?`: `(seen: ScanSeen[]) => void`
- `onScan?`: `(code: string, item?: ScanItem) => void`. After every good scan.
- `onComplete?`: `() => void`
- `onUnknown?`: `(code: string) => void`
- `formats?`: `string[]`. Which kinds of code to look for, as in `BarcodeDetector`.
- `autoStart?`: `boolean`
- `samples?`: `string[]`. Codes for a made-up parcel instead of the camera, for demos and tests.
- `label?`: `string`, default `'Scan'`
- `words?`: `Partial<ScanWords>`

```tsx
const LOAD: ScanItem[] = [{ code: 'KH-40718', name: 'Oak chair', count: 2, detail: 'Orchard Lane 27' }, { code: 'KH-40722', name: 'Lamp, brass', detail: 'Orchard Lane 41' }, { code: 'KH-40731', name: 'Coffee, 4 crates', count: 4, detail: 'Tin Square 6' }, { code: 'KH-40745', name: 'One small parcel', detail: 'Harbour Way 230' }];
export function Loading() { return <CodeScan expect={LOAD} samples={['KH-40718', 'KH-40722', 'KH-40718', 'KH-99002', 'KH-40731', 'KH-40731', 'KH-40731', 'KH-40731', 'KH-40745']} defaultSeen={[{ code: 'KH-40731', count: 1 }]} />; }
```

## Load Plan (`load-plan`)

What goes where in the van, so the first stop stands by the door and the weight is even. The floor from above, darkest where you unload first.. On a phone: Hold a box to drag it, or tap it and use the arrows. Then it goes through the boxes one by one with a single big button.

Do: Vans, lorries, trailers, storage rooms and stalls. Sizes in squares of a pallet or half a pallet.
Avoid: Boxes stacked in several layers. This knows one floor.

**LoadPlan** The floor of a van from above. First stop nearest the door. It says what stands in the way, and whether the weight is even, before anybody lifts a box.
- `boxes?`: `LoadBox[]`
- `defaultBoxes?`: `LoadBox[]`, default `[]`
- `onBoxesChange?`: `(boxes: LoadBox[]) => void`
- `floor`: `LoadFloor`
- `label?`: `string`, default `'Load'`
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<LoadWords>`

```tsx
const F = { cols: 4, rows: 7, maxKg: 900 };
const B: LoadBox[] = [{ id: 'a', stop: 1, name: 'Two chairs', w: 1, d: 2, kg: 18, x: 0, y: 0 }, { id: 'b', stop: 2, name: 'Pallet of glass', w: 2, d: 2, kg: 214, x: 0, y: 2 }, { id: 'c', stop: 3, name: 'Coffee', w: 1, d: 1, kg: 46, x: 3, y: 5 }, { id: 'd', stop: 4, name: 'Parcel', w: 1, d: 1, kg: 4, x: 3, y: 6 }, { id: 'e', stop: 5, name: 'Workbench', w: 2, d: 1, kg: 88, x: 1, y: 4 }, { id: 'f', stop: 6, name: 'Oak boards', w: 1, d: 3, kg: 120 }, { id: 'g', stop: 6, name: 'Tool chest', w: 1, d: 1, kg: 62 }];
export function Van() { return <LoadPlan defaultBoxes={B} floor={F} locale="en-GB" />; }
```

## Photo Check (`photo-check`)

A checklist that asks for a picture of each thing, and shows what to aim at. Empty frames to fill. The one you need now is the biggest.. On a phone: Opens the camera of the phone. Pictures show at once and are sent in the background, so a weak signal does not stop anybody.

Do: Proof at a delivery, before and after a repair, handing over a flat or a car. Three to eight pictures. Name what must be in them. Give reasons for a missing picture, so nobody makes one up.
Avoid: Collecting any number of pictures. Use `file-upload`.

**PhotoCheck** A list of pictures that prove the work was done. The next empty frame is the biggest, with a drawing of what to aim at. Filled, it shrinks to its place.
- `tasks`: `PhotoTask[]`
- `value?`: `Record<string, PhotoProof>`
- `defaultValue?`: `Record<string, PhotoProof>`, default `{}`
- `onValueChange?`: `(value: Record<string, PhotoProof>) => void`
- `upload?`: `(file: File, task: PhotoTask) => Promise<string>`. Sends the picture and gives back its address. It is shown at once and sent in the background.
- `take?`: `(task: PhotoTask) => Promise<string \| null>`. Your own camera. Leave it out to use the camera of the phone.
- `reasons?`: `string[]`, default `['Too dark', 'Not allowed to', 'It is not here']`
- `onFinish?`: `(value: Record<string, PhotoProof>) => void`
- `label`: `string`
- `locale?`: `string`
- `words?`: `Partial<PhotoWords>`

```tsx
const TASKS: PhotoTask[] = [{ id: 'door', name: 'The door, with the number', guide: 'door' }, { id: 'label', name: 'The label, close up', hint: 'The bars have to be sharp', guide: 'label' }, { id: 'box', name: 'The parcel where you left it', guide: 'box' }, { id: 'room', name: 'The hallway', guide: 'room', optional: true }];
const PICS = ['room', 'coffee', 'chair', 'lights', 'glass'], fake = (() => { let i = 0; return async () => { await new Promise(r => setTimeout(r, 200)); return `./photos/${PICS[i++ % PICS.length]}.jpg`; }; })();
export function Delivery() { return <PhotoCheck label="Proof of delivery" tasks={TASKS} take={fake} locale="en-GB" onFinish={() => {}} defaultValue={{ door: { src: './photos/room.jpg', at: '2026-12-26T09:06' } }} />; }
```

## Route Run (`route-run`)

The stops of a day. The door you are looking for fills the screen, and the next one grows into its place. The number on the door is the biggest thing there is.. On a phone: Swipe right for done and left for could not. Both are also buttons, 76 pixels tall, for gloves.

Do: Anybody who goes from door to door: parcels, care at home, repairs, meters. Give `drive` and `by`, so it can say who will be late before it happens. Use `proof` to ask for a photo or a signature first.
Avoid: Planning the day at a desk. Use `gantt` or `schedule`.

**RouteRun** The stops of a day in order. The number on the door you are looking for fills the screen, and when it is done the next stop grows into its place. Made for gloves, sun and one hand.
- `stops?`: `RouteStop[]`
- `defaultStops?`: `RouteStop[]`, default `[]`
- `onStopsChange?`: `(stops: RouteStop[]) => void`
- `onDone?`: `(stop: RouteStop) => void`
- `onFailed?`: `(stop: RouteStop, reason: string) => void`
- `now?`: `RouteTime`. The time it is now. Moves on by itself when you leave it out.
- `reasons?`: `string[]`, default `['Nobody there', 'Wrong address', 'No way in', 'They said no']`. Reasons to choose from when it did not work.
- `proof?`: `(stop: RouteStop, finish: () => void, back: () => void) => React.ReactNode`. Asks for something first, such as a photo or a signature. Call `finish` when it is there.
- `sun?`: `boolean`. The strongest contrast there is.
- `defaultSun?`: `boolean`, default `false`
- `onSunChange?`: `(on: boolean) => void`
- `awake?`: `boolean`
- `end?`: `React.ReactNode`. Shown after the last stop.
- `label?`: `string`, default `'Route'`
- `locale?`: `string`
- `words?`: `Partial<RouteWords>`

```tsx
const STOPS: RouteStop[] = [
  { id: '1', door: '3', street: 'Quay Street', drive: 6, state: 'done', at: '08:12' }, { id: '2', door: '118', street: 'Mill Road', drive: 5, state: 'done', at: '08:31' }, { id: '3', door: '9b', street: 'Mill Road', drive: 2, state: 'failed', reason: 'Nobody there', at: '08:40' },
  { id: '4', door: '27', street: 'Orchard Lane', name: 'Ines Duarte', area: 'side gate', drive: 7, stay: 4, by: '09:15', what: '2 parcels, 1 to sign for', note: 'The bell is broken. Knock hard.', phone: '+44 7700 900123', href: 'https://maps.apple.com/?q=27+Orchard+Lane' },
  { id: '5', door: '41', street: 'Orchard Lane', name: 'Hall 3', drive: 2, stay: 10, by: '09:30', what: '1 pallet, 214 kg', note: 'Drive round the back. The ramp opens at nine.', phone: '+44 7700 900456' }, { id: '6', door: '6', street: 'Tin Square', name: 'Ember Coffee', drive: 9, stay: 3, by: '09:15', what: '4 crates' }, { id: '7', door: '230', street: 'Harbour Way', drive: 6, stay: 3, what: '1 parcel' }, { id: '8', door: '12', street: 'Harbour Way', drive: 2, stay: 3, what: '3 parcels' }, { id: '9', door: '77', street: 'Station Approach', drive: 11, stay: 5, by: '11:00', what: '1 letter' },
];
export function Morning() { return <RouteRun defaultStops={STOPS} now="08:52" locale="en-GB" />; }
```
