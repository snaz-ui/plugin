# Scenes

## App scene (`app-scene`)

What every scene stands in. For making a scene of your own, or for dressing one part of a page. The page is a place, and every part inside is dressed for it.. On a phone: The same. It fills the phone and leaves room for its own edges.

Do: Your own place: take `SceneShell` and draw it. Dress one panel in a scene without its layout.
Avoid: A finished scene is there already: take `SignpostScene`, `FoldersScene` and the others.

**SceneShell** What every scene stands in: its colour, how lists, chosen things and openings behave in it, and a name on the outside that dresses the parts. Menus and sheets opened from here are dressed too.
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `scene`: `string`

**ScenePlaces** The main places. A scene gives them their shape, this gives them their meaning.
- `words?`: `Partial<AppSceneWords>`
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `className?`: `string`
- `children?`: `(p: AppScenePlace, on: boolean) => React.ReactNode`

**SceneThing** One of the things: a button when it leads somewhere, plain when it does not. Its state is written for people who cannot see how the scene shows it.
- `item`: `AppSceneItem`
- `onItem?`: `(id: string) => void`
- `words?`: `Partial<AppSceneWords>`
- `className?`: `string`
- `children`: `React.ReactNode`

**SceneMark** The state of a thing as a small drawing, for scenes that show it on the picture or beside the word.
- `state?`: `AppSceneItem['state']`
- `className?`: `string`

**SceneDo** The one thing to do, as a button. The scene gives it its shape. It waits while it is busy.
- `action`: `NonNullable<AppSceneProps['action']>`
- `className?`: `string`
- `children?`: `React.ReactNode`

**SceneArrow** An arrow that points on. It turns round where people read from right to left.
- `up?`: `boolean`

```tsx
export function OwnScene() {
  const s = SCENE_SAMPLES[0]!, [place, go] = React.useState('line');
  return <Device form="phone" bleed><SceneShell scene="bands" brand={s.brand}><div style={{ padding: '64px 18px 24px' }}><h1 className="sz-display-type" style={{ fontSize: 34 }}>A place of your own</h1><p style={{ marginBlock: '6px 18px' }}>You draw the page. The parts are dressed already.</p><Parts /></div><ScenePlaces places={s.places} place={place} onPlace={go} /></SceneShell></Device>;
}
```

## Ask scene (`ask-scene`)

A page that reads like an answer: the question, one clear reply, what belongs to it, and what to do next. The question stands where a person said it, the page is the answer, and the next step waits where you would type.. On a phone: What to do next stays at the thumb while the answer scrolls. On a wide page the places stand at the side, as earlier talks do.

Do: Assistants, agents, search and advice. An app that answers one question at a time.
Avoid: A page of figures. Take Tiles. A real talk with many turns. Put Chat into this scene.

**AskScene** The question stands where a person said it, and the page is the answer. What you can do next is where you would type.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={AskScene} />; }
```

## Bands scene (`bands-scene`)

A whole app in bands of colour. The tall band has the answer and the button, what is done is only a thin line. Every matter is a band of colour, and the one that counts is the tall one.. On a phone: Bands lie across the whole phone and touch each other. On a wide page they stand upright, side by side.

Do: A few things running at the same time, each with its own state.
Avoid: One single thing to look at. Take Tablecloth or Workbench.

**BandsScene** Every matter is a band of colour across the whole page. The one that counts now is tall and holds the answer and what to do. On a wide page the bands stand upright.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={BandsScene} />; }
```

## Cover scene (`cover-scene`)

A large picture in soft light, one big line over it and a row of glass cards to push along. The picture is the page: its light fills everything, and the words stand in front of it.. On a phone: The cards run past the edge of the phone, so people see that there are more. On a wide page the picture stands on the right and the cards along the bottom.

Do: Things people want to look at: places, food, clothes, music, film. An app with a strong picture for every matter.
Avoid: Many figures to compare. Take Tiles.

**CoverScene** The picture is the page. Its light fills everything, and the words and things stand in front of it on glass.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={CoverScene} />; }
```

## Curtain scene (`curtain-scene`)

A whole app behind a curtain in your colour. It parts around the one thing that matters now. What is yours to see stands open, the rest hangs behind its own piece of cloth.. On a phone: The curtain hangs from one rail across the phone and the things are bays under it. On a computer the bays stand side by side, each with a rail and cloth of its own.

Do: Things that are private, or shown one after the other: patients, fittings, steps that open one by one, a result people wait for.
Avoid: A page that is only text to read. The cloth takes room at both sides.

**CurtainScene** Folds of cloth on a rail. They stand open around the one thing that matters, and every thing hangs behind a piece of its own.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={CurtainScene} />; }
```

## Float scene (`float-scene`)

A calm page with one large answer, one soft card of things and a bar that floats. The one to begin with. Nothing has an outline: the answer stands free, and the places float over the page on glass.. On a phone: The bar floats above the edge of the phone and the page runs on behind it. On a wide page it moves to the middle of the top.

Do: Almost anything: it is the calmest scene and the one we begin with. An app people open many times a day for one figure.
Avoid: A product that should feel like a place. Take one of the drawn scenes.

**FloatScene** Nothing has an outline. The answer stands free on a soft page, the things share one card, and the places float over everything.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={FloatScene} />; }
```

## Folders scene (`folders-scene`)

A whole app in one drawer. The page lies in the open folder, and its pocket is the button. The folder you need is pulled up and open, the others wait in the drawer.. On a phone: The open folder fills the phone and the tabs of the others stand in front of it, one behind the other. On a wide page the tabs stand three in a row and the places are the drawers of a cabinet beside them.

Do: Several clients, patients, cases, subjects or projects that people go in and out of all day. Anything with one page to read and a few others close by.
Avoid: One thing to look at and take. Take Tablecloth. Things that are there or not, like rooms and cars. Take Key rack.

**FoldersScene** A drawer of folders. The one that counts now is pulled up and lies open: question and answer on the page, the picture clipped to it, and the pocket in front is the button. The others stand before it in the drawer.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={FoldersScene} />; }
```

## Key rack scene (`key-rack-scene`)

A whole app as a wall of pigeonholes with a counter in front. A lit hole is the one that counts, a boarded one cannot be had. Every thing has its own hole in the wall, and you see at once what is in it.. On a phone: The counter with the answer and the main button stays under the thumb, and the wall moves behind it. On a wide page the places are a chest of drawers beside the wall.

Do: Many equal things that are there or not: beds, rooms, cars, lockers, seats, days, machines. Up to 40 things at one look. From nine on the holes get small and the pressed one is described on the counter.
Avoid: Steps that follow each other. Take Signpost. Long texts that people read. Take Folders or Paper strip.

**KeyRackScene** A wall of pigeonholes with a counter in front of it. What hangs in a hole is there, and what is gone is boarded up.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={KeyRackScene} />; }
```

## Paper strip scene (`paper-strip-scene`)

A whole app on a roll of paper that comes out of a till. Lines are printed, and states are added by hand: circled, marked, stamped, crossed out. Everything is a line on one strip, and you tear off the end.. On a phone: The strip runs up out of the till at the bottom, whose keys are the places. On a wide page the till hangs at the top and several strips hang from it.

Do: Something that is added up or agreed, line by line: an order, a plan, a list, a bill. Many lines. A strip has no end.
Avoid: One picture that should fill the page. Take Tablecloth.

**PaperStripScene** One long strip of paper that comes out of a till. Everything is a line on it, and the end that is torn off is the thing to do.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={PaperStripScene} />; }
```

## Quiet scene (`quiet-scene`)

A page like a good magazine: one very large line, thin rules, and nothing in the way. Only lettering, thin lines and room. Nothing has a ground of its own but the one thing to do.. On a phone: Large lettering that fits the phone, and places that are words. On a wide page the large line stands beside the list.

Do: Fashion, galleries, reading, law, and anything expensive. Brands whose pictures and words are strong on their own.
Avoid: Small children, or people who need big coloured buttons.

**QuietScene** Only lettering, thin lines and room. Nothing has a ground of its own but the one thing to do.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={QuietScene} />; }
```

## Road scene (`road-scene`)

A whole app along one road. The answer stands on the coloured side, the stops lie on the line, and the way on is under your thumb. One road through the page, and every item is a stop on it.. On a phone: The road runs down the page, words stand on both sides of it, and the button lies on the road at the thumb. On a wide page the road runs from one side to the other.

Do: On the move, one hand, quick decisions: driving, delivering, visiting, travelling. Anything with an order: a round, a day, the steps of a job.
Avoid: Things without an order that people compare. Take Key rack or Shop floor.

**RoadScene** A road runs through the page. What you are told stands on the coloured side, every item is a stop, and the way on lies under your thumb.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={RoadScene} />; }
```

## Room scene (`room-scene`)

A whole app in one quiet room. It is day or night outside the window, as your app is light or dark. What matters stands on the table, the rest hangs on the wall with space around it.. On a phone: The window, the table and the wall stand under each other, and the places are furniture on the floor. On a computer the places are books on a shelf under the window.

Do: Calm and personal things: talking, sleeping, reading, writing, remembering, a short day with a few appointments.
Avoid: Many things that people compare quickly. Take Key rack or Bands.

**RoomScene** A quiet room with a window. What matters stands on the table, and the rest hangs on the wall with space around it.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={RoomScene} />; }
```

## Sheet scene (`sheet-scene`)

One large figure on your colour, and a white sheet with the things that belong to it. Your colour holds the answer, and everything else lies on a sheet pushed up over it.. On a phone: The sheet starts at the thumb and scrolls up over the colour. On a wide page the colour stands on the left and the sheet on the right.

Do: Money, rides, orders: one figure people open the app for, and a history under it. A brand with a colour that people should know you by.
Avoid: Pages without one main figure. Take Tiles or Float.

**SheetScene** The top of the page is your colour and holds the answer. Everything else lies on a sheet that was pushed up over it.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={SheetScene} />; }
```

## Shop floor scene (`shop-floor-scene`)

A whole app as the plan of a place. Every item is a bay between walls, and the mat in the door is where you step in. You look at a place from above, and the open door is yours.. On a phone: You stand in the street under the sign, and the floor lies below it with two bays side by side. On a wide page the street is on one side and the whole floor on the other.

Do: A real place with places in it: chairs, tables, beds, courts, desks. Who is in, who is next. Any app where people ask what is free and what is taken.
Avoid: Long texts in every item. Take Paper strip or Folders.

**ShopFloorScene** A place seen from above. You stand in the street, the mat lies in the door, and every item is a bay between walls.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={ShopFloorScene} />; }
```

## Signpost scene (`signpost-scene`)

A whole app on one signpost. The painted arrow is where you go now. Everything is an arrow on one post, and what is behind you points back.. On a phone: The post runs down the page and the places are slabs of one path. On a wide page arrows hang on both sides.

Do: One next step out of a few, a plan with days, anything that leads somewhere.
Avoid: Long lists people compare. Take Key rack or Folders.

**SignpostScene** Everything is an arrow on one post. The painted one is the thing to do now, what is behind you points back.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={SignpostScene} />; }
```

## Tablecloth scene (`tablecloth-scene`)

A whole app on a laid table, seen from above. A full plate is the one now, a napkin laid over it means finished, a bare ring means gone. One big plate in the middle, and every state shows on a plate.. On a phone: The big plate and the first small one are in the first view, and what to do is the platter at the edge of the table, always under the thumb. On a wide page the small plates stand on both sides of the big one and the places run down a cloth at the side.

Do: One thing that people look at and take, with a few others round it. Anything warm: a shop, a clinic, a club, a day with a few things in it.
Avoid: Long tables of figures that people compare. Take Bands or Paper strip.

**TableclothScene** A table seen from above. What the page is about lies on one big plate, everything else is a smaller plate round it, and how far each is shows on its plate.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={TableclothScene} />; }
```

## Tiles scene (`tiles-scene`)

A board of tiles with the figures first. The one that counts now is the widest. Every matter has a tile, and the size of the tile says how much it matters.. On a phone: Two tiles side by side, with a small dark bar under them that names only the place you are at. On a wide page there are four in a row and the bar moves to the top.

Do: Several figures at once: health, a shop, a home, a team. Things people compare at a glance.
Avoid: Long texts, or one single matter. Take Quiet or Sheet.

**TilesScene** Every matter has a tile, and the size of the tile says how much it matters. The figure is what you read first.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={TilesScene} />; }
```

## Two halves scene (`two-halves-scene`)

A whole app on one strong colour with one exact cut. The picture stands on the cut, and the two best choices are its halves. The page is cut in two, and you touch the half you want.. On a phone: The cut runs down the phone, and every other matter is a small pair on the same cut. On a wide page the halves stand left and right of the picture.

Do: Deciding: this or that, him or her, now or later, buy or leave. One matter with one figure: its name on one side, its figure on the other.
Avoid: Long lists that people compare. Take Key rack or Folders.

**TwoHalvesScene** The page is one strong colour, cut in two. The first two things that can be had are the halves, and the picture stands on the cut.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={TwoHalvesScene} />; }
```

## Workbench scene (`workbench-scene`)

A whole app hung from a wooden beam. The big tag answers, the painted board is the button. Everything hangs from one beam, and what is gone leaves an empty string.. On a phone: The thing hangs beside its tag, the board under both, and the small tags hang two in a row. On a wide page there are as many in a row as fit, and the places are lettered on the beam.

Do: Made or collected things that people look at one by one: a shop, a workshop, a studio, a collection. A handful of things with one figure each: a time, a price, a count.
Avoid: Long text on every thing. Take Folders. Steps in a fixed order. Take Signpost.

**WorkbenchScene** A beam over a workbench. The thing itself hangs in front with a big tag beside it, the painted board on two cords is the button, and everything else is a tag on a string. An empty string is something that is gone.
- `name?`: `React.ReactNode`. The product, as it is lettered over the door.
- `aside?`: `React.ReactNode`
- `title?`: `React.ReactNode`. The question people come with, or the place they are on.
- `answer?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `picture?`: `React.ReactNode`. The thing itself, drawn. A plain `svg` or `img` that fills the space it gets.
- `items?`: `AppSceneItem[]`, default `[]`
- `onItem?`: `(id: string) => void`
- `itemsLabel?`: `string`
- `action?`: `{ label: React.ReactNode; onPress?: () => void; loading?: boolean; disabled?: boolean }`. The one thing to do here.
- `places?`: `AppScenePlace[]`. The main places of the app.
- `place?`: `string`
- `onPlace?`: `(id: string) => void`
- `children?`: `React.ReactNode`. Any page of yours. It stands in the scene in place of the answer and the things. Every part of Snaz inside is dressed for it.
- `brand?`: `string`. The colour of the main button. Left out, it is the one of the page around it.
- `ground?`: `string`. The colour of the page. Left out, the scene takes it from the brand.
- `mode?`: `'light' \| 'dark'`
- `words?`: `Partial<AppSceneWords>`

```tsx
export function AnyApp() { return <SceneAnyApp scene={WorkbenchScene} />; }
```
