# Data

## Activity feed (`activity-feed`)

Who did what, newest first. One piece for each person, as long as what they did.. On a phone: Same shape, full width. New things wait behind a button, so the page never moves under a thumb.

Do: Write whole sentences: "Yuki approved the stair". Fold runs of small changes with `ActivityFold`. Pass `waiting` when new things come in while someone is reading.
Avoid: Steps with a fixed order. Use a timeline.

**ActivityFeed** Who did what, newest first.
- `label?`: `string`, default `'Activity'`
- `waiting?`: `number`, default `0`. How many new things are waiting above. Shows a button instead of pushing the page while someone is reading.
- `onShowWaiting?`: `() => void`
- `onMore?`: `() => void`. Loads older things when the end comes into view.
- `loadingMore?`: `boolean`

**ActivityItem**
- `who`: `string`. Who did it. Gives the face and the bold name.
- `src?`: `string`
- `did`: `React.ReactNode`. What they did, in plain words: "moved", "approved".
- `what?`: `React.ReactNode`. What they did it to.
- `time`: `React.ReactNode`
- `icon?`: `React.ReactNode`. A small sign on the corner of the face.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'neutral'`
- `said?`: `boolean`. Puts what is inside in a speech bubble.
- `unread?`: `boolean`

**ActivityFold** Folds a run of small changes into one line.
- `count`: `number`
- `label?`: `string`, default `'smaller changes'`
- `children`: `React.ReactNode`

## Avatar (`avatar`)

A person or a team, as a face or their initials. Every look has its own kind of face: cut between the letters, stamped, arched, or slapped on like a sticker.. On a phone: Same shape. Use `lg` when the avatar itself is what people tap.

Do: Always pass `name`. It gives the initials, a colour that stays the same everywhere, and the words screen readers say. `shape="square"` for companies and teams. Leave `shape` out for people and the look decides. `circle` is round everywhere. Status has a shape as well as a colour: full, half, with a bar, or hollow. Faces follow the small labels. Set `tags` on the provider to give yours another style.
Avoid: A face with no name next to it, unless there is no room.

**Avatar**
- `src?`: `string`
- `name`: `string`
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| '2xl'`, default `'md'`
- `status?`: `'online' \| 'away' \| 'busy' \| 'offline'`
- `shape?`: `'circle' \| 'square'`. Left out: a person, shaped the way the look shapes them. `square` is for companies and teams, `circle` is round in every look.
- `ring?`: `'unseen' \| 'seen' \| 'live'`. Ring for unseen stories or a live stream.

**AvatarGroup** Overlapping faces, each with a clean gap cut out of the one behind.
- `max?`: `number`, default `4`
- `size?`: `AvatarProps['size']`, default `'md'`

```tsx
const TEAM = [['Ines Duarte', 'Design', 'online'], ['Kwame Mensah', 'Site manager', 'busy'], ['Yuki Tanaka', 'Structures', 'away'], ['Salma Haddad', 'Accounts', 'offline']] as const;
const WORDS = { online: ['good', 'Online'], busy: ['bad', 'In a meeting'], away: ['warn', 'Away'], offline: ['neutral', 'Back on Monday'] } as const;
export function Team() {
  return <div style={{ maxWidth: 440 }}><CardStack>{TEAM.map(([n, r, s]) => <Card key={n} pad="sm"><div style={{ display: 'flex', alignItems: 'center', gap: 13 }}><Avatar name={n} status={s} /><div style={{ flex: 1, minWidth: 0 }}><Text weight="medium">{n}</Text><Text size="sm" ink={2}>{r}</Text></div><Badge tone={WORDS[s][0]}>{WORDS[s][1]}</Badge></div></Card>)}</CardStack></div>;
}
```

## Badge (`badge`)

One short fact about the thing next to it. When the fact changes, it answers: good news and bad news never move alike.. On a phone: Same shape. It is not a button, so it never needs to be bigger.

Do: One or two words. Say it in words as well as in colour. Use `dot="live"` only for things that are happening now.
Avoid: Something to press. Use a chip or a small button. A badge on every row. If they all say the same, none of them do.

**Badge** A short fact about the thing next to it. When the fact changes, it answers: one way for good news, another for bad.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'neutral'`
- `variant?`: `'soft' \| 'solid' \| 'line' \| 'plain'`, default `'soft'`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `dot?`: `boolean \| 'live'`
- `icon?`: `React.ReactNode`

```tsx
const RIDES = [['Porto to Lisbon', '08:39, platform 4', 'good', 'On time', undefined], ['Coimbra to Aveiro', '09:12, platform 1', 'warn', '12 min late', <Clock key="c" />], ['Braga to Porto', '09:30', 'bad', 'Cancelled', undefined]] as const;
export function InContext() {
  return <div style={{ maxWidth: 440 }}><CardStack>{RIDES.map(([a, b, t, s, i]) => <Card key={a} pad="sm"><div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><div style={{ flex: 1 }}><Text weight="medium">{a}</Text><Text size="sm" ink={2} num>{b}</Text></div><Badge tone={t} icon={i}>{s}</Badge></div></Card>)}<Card pad="sm"><div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><Avatar name="Radio Douro" shape="square" /><div style={{ flex: 1 }}><Text weight="medium">Radio Douro</Text><Text size="sm" ink={2}>Morning show with Ines</Text></div><Badge tone="bad" variant="solid" dot="live">Live</Badge></div></Card></CardStack></div>;
}
```

## Compare table (`compare-table`)

Plans or products side by side, so people can see what they get. One strip runs from the name of the best plan to its last row.. On a phone: Shows two at a time. Tap a name to swap it for another one.

Do: Two to five things that share the same features. Say what each row means in words people use. Turn on `differences` when there are more than eight rows.
Avoid: More than five columns. Rows where every value is the same, unless people ask about them.

**CompareTable** Plans or products side by side. When there is only room for two, people pick which two.
- `plans`: `ComparePlan[]`
- `groups`: `CompareGroup[]`
- `label`: `string`
- `differences?`: `boolean`. Lets people hide rows where everything is the same.
- `pair?`: `[string, string]`. The two ids shown first when there is only room for two.
- `onPairChange?`: `(pair: [string, string]) => void`
- `stickyTop?`: `number \| string`, default `0`. Distance from the top of the page while the names stay in view, for a page with its own header.

```tsx
const G: CompareGroup[] = [
  { title: 'Mail', rows: [{ label: 'Addresses on your own domain', values: ['1', '5', '100', 'No limit'] }, { label: 'Storage for each person', values: ['5 GB', '50 GB', '250 GB', '1 TB'] }, { label: 'Undo sending', values: [true, true, true, true] }, { label: 'Send later', values: [false, true, true, true] }] },
  { title: 'Working together', rows: [{ label: 'Shared inboxes', hint: 'One address, answered by several people.', values: [false, '1', '20', 'No limit'] }, { label: 'Notes only your team can see', values: [false, true, true, true] }, { label: 'Who can see what', values: [false, false, true, true] }] },
  { title: 'Help', rows: [{ label: 'Answer time', values: ['2 days', '1 day', '4 hours', '30 minutes'] }, { label: 'Someone who moves your mail for you', values: [false, false, true, true] }] },
];
export function Plans() {
  return <div style={{ maxWidth: 940 }}><CompareTable label="Mail plans" differences groups={G} plans={[{ id: 'solo', name: 'Solo', price: '€0', note: 'For one person', action: <Button variant="plate">Start</Button> }, { id: 'pair', name: 'Studio', price: '€6', unit: 'a month', note: 'For small teams', action: <Button variant="plate">Choose Studio</Button> }, { id: 'team', name: 'Company', price: '€11', unit: 'a person', note: 'For 10 to 200 people', highlight: true, tag: 'Most chosen', action: <Button>Choose Company</Button> }, { id: 'org', name: 'Group', price: '€24', unit: 'a person', note: 'For several companies', action: <Button variant="plate">Talk to us</Button> }]} /></div>;
}
```

## Data grid (`data-grid`)

A table for real work: thousands of rows people can sort, filter, group, choose and edit. Chosen rows join into one piece, and what you can do with them rises under it.. On a phone: Rows become cards that open as a page. Or keep the grid, with its first column in place.

Do: Work where people compare, look for and fix many things. Give each column a `type`. Sorting, filters, alignment and the editor follow from it. Use `saveAs`, so people find their columns the way they left them.
Avoid: Under ten rows that never change. Use a table. Reading. Use a list.

**DataGrid** A table for real work: thousands of rows people can sort, filter, group, choose and edit.
- `rows`: `readonly R[]`
- `columns`: `GridColumn<R>[]`
- `rowKey`: `(keyof R & string) \| ((row: R) => string)`. The field that names a row, or a function that does. It must be different for every row.
- `label`: `string`. Read by screen readers.
- `height?`: `number \| string`, default `520`. Height of the grid. Rows outside it are not drawn, so ten thousand are as fast as ten.
- `sort?`: `GridSort[]`
- `defaultSort?`: `GridSort[]`
- `onSortChange?`: `(sort: GridSort[]) => void`
- `filters?`: `GridFilters`
- `defaultFilters?`: `GridFilters`
- `onFiltersChange?`: `(filters: GridFilters) => void`
- `groupBy?`: `string \| null`. A column key. Rows get a title for each value of it.
- `defaultGroupBy?`: `string \| null`
- `onGroupByChange?`: `(key: string \| null) => void`
- `selectable?`: `boolean`. Adds a checkbox to every row.
- `selected?`: `string[]`
- `defaultSelected?`: `string[]`
- `onSelectedChange?`: `(ids: string[]) => void`
- `actions?`: `(ids: string[], clear: () => void) => React.ReactNode`. Buttons for the bar that rises when rows are chosen.
- `onEdit?`: `(row: R, key: string, value: unknown) => void \| Promise<unknown>`. Runs when a cell was edited. Change your data here. Return a promise to show that it is being saved, and reject it to say it failed.
- `drafts?`: `Record<string, Record<string, PencilNote>>`. Values an AI filled in and nobody has kept yet: row, then column. They are drawn in pencil. Enter keeps the one you are on, Backspace clears it, and typing over it makes it yours.
- `onKeep?`: `(rowId: string, key: string, keep: boolean) => void`. Somebody kept a draft, or threw it away. Take it out of `drafts`, and put the old value back when `keep` is false.
- `onPick?`: `(rowId: string, key: string, value: unknown) => void`. Somebody chose one of the `options` of a draft that was not sure.
- `onOpen?`: `(row: R) => void`. Runs on Enter or a double click on a cell that cannot be edited, and on a tap on a phone.
- `toolbar?`: `boolean`, default `true`. Search, filters, grouping and columns above the grid.
- `tools?`: `React.ReactNode`
- `defaultDensity?`: `'compact' \| 'cozy' \| 'roomy'`, default `'cozy'`
- `phone?`: `'cards' \| 'pinned'`, default `'cards'`. On phones: `cards` turns rows into readable cards, `pinned` keeps the grid with its first column in place.
- `loading?`: `boolean`. With no rows it shows their outline. With rows it shows a thin bar, and the rows stay.
- `empty?`: `React.ReactNode`. Shown when there is nothing at all.
- `onEndReached?`: `() => void`
- `saveAs?`: `string`. Remembers widths, order, pins and hidden columns in this browser under this name.
- `locale?`: `string`, default `'en'`. For numbers and dates: `en`, `de`, `pt-PT`.

## Description list (`description-list`)

Names on one side, facts on the other: an order, a profile, a receipt. One block, cut into facts. The shorter a fact is, the louder it gets.. On a phone: Short facts stay on one line. Long ones move under their name when the space runs out.

Do: Use `layout="block"` for the five things people came to check, and `rows` for a receipt. Add `copy` to anything people paste somewhere else: order numbers, addresses, keys. Use `strong` for the total.
Avoid: A form with many fields. One or two facts that change can hold an `InlineEdit` as their value.

**DescriptionList** Names and facts.
- `layout?`: `'rows' \| 'stack' \| 'grid' \| 'block'`, default `'rows'`. `rows` puts names left and facts right. `stack` puts the fact under its name. `grid` is `stack` in columns. `block` cuts one block into facts, and the shorter a fact is, the louder it gets.
- `lines?`: `boolean`. Thin lines between rows.
- `spread?`: `boolean`, default `true`. Pushes facts to the far edge, the way a receipt does. On by default for `rows`.

**DescriptionItem**
- `label`: `React.ReactNode`
- `icon?`: `React.ReactNode`
- `copy?`: `string`. The text to copy. Adds a small button.
- `strong?`: `boolean`. Makes this row the total. In a `block` it is the coloured piece.
- `wide?`: `boolean`. In a `block`: takes the whole width. Long facts do this by themselves.
- `children?`: `React.ReactNode`

```tsx
export function Block() {
  return <div style={{ maxWidth: 620 }}><DescriptionList layout="block"><DescriptionItem label="a month, all in" strong>€940</DescriptionItem><DescriptionItem label="square metres">58</DescriptionItem><DescriptionItem label="floor, with a lift">3rd</DescriptionItem><DescriptionItem label="Free from">1 February</DescriptionItem><DescriptionItem label="Deposit">Two months</DescriptionItem><DescriptionItem label="Heating">Gas</DescriptionItem><DescriptionItem label="Address" copy="Rua das Flores 118, 4050-262 Porto">Rua das Flores 118, 4050-262 Porto</DescriptionItem></DescriptionList></div>;
}
```

## Door wall (`door-wall`)

Numbered things and who has each: lockers, kennels, rooms, storage, beds, desks. A free one stands open with the light on. A taken one is shut, with the whole name on it.. On a phone: Three in a row, and a name gets a second line before it is ever cut.

Do: Lockers, hotel rooms, kennels, storage units, chargers. With `shape="bay"` beds, desks and parking. Show what is behind the chosen one beside the wall, or in a sheet on a phone. More than fifty: `size="sm"`, so most are in sight at once. Search and filter with `fits`: the others step back and stay in their place.
Avoid: Seats somebody picks for themselves. Use a seat map. Only a number of free places. Use Places.

**DoorWall** A wall of numbered things: lockers, kennels, rooms, beds, desks. A free one stands open with the light on. A taken one is shut, with the whole name on it.
- `doors`: `DoorItem[]`
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string) => void`
- `fits?`: `(door: DoorItem) => boolean`. Which ones a search or a filter is about. The others step back and stay where they are, so nobody loses the place.
- `shape?`: `'door' \| 'bay'`, default `'door'`. A `door` opens. A `bay` is a place without one: a bed, a desk, a parking space.
- `size?`: `'sm' \| 'md'`, default `'md'`. `sm` for a wall of fifty and more: the doors are lower, so more of them are in sight. Names stay whole.
- `perRow?`: `number`. As many in a row as on the real wall. Left out, as many as fit.
- `noun?`: `string`, default `'Number'`. What one is called: "Locker", "Kennel". It is read out before the number.
- `label?`: `string`
- `words?`: `Partial<Record<DoorState, string>>`

## Insight (`insight`)

One finding in a sentence, the figure it rests on, and what to do about it. The band behind the line is what is usual for you, so high and low explain themselves. On a phone: The same. The line can be read with a finger.

Do: Sleep, heart, spending, sales: anything measured every day.
Avoid: A figure without a finding. Use Stat.

**Insight** The finding first, then the figure it comes from.
- `label`: `string`. What it is about: "Resting heart rate".
- `icon?`: `React.ReactNode`
- `value`: `React.ReactNode`
- `unit?`: `string`
- `data`: `readonly number[]`
- `usual?`: `readonly [from: number, to: number]`
- `children`: `React.ReactNode`. The finding, in a sentence.
- `action?`: `React.ReactNode`
- `tone?`: `'good' \| 'warn' \| 'bad' \| 'info'`
- `words?`: `{ above?: string; below?: string; within?: string }`

```tsx
export function Heart() { return <Insight label="Resting heart rate" icon={<HeartPulse />} value={58} unit="bpm" usual={[49, 54]} data={[52, 51, 53, 50, 52, 54, 55, 58]} tone="warn" action={<Button size="sm" variant="soft">Plan a light day</Button>}>Your heart worked harder than usual last night. Two short nights will do that.</Insight>; }
```

## Kanban (`kanban`)

Columns of cards that move from left to right as work gets done. A card hangs from your finger and swings as you carry it.. On a phone: One column at a time, swipe for the next. Hold a card to pick it up and carry it to the edge, or tap its arrows and choose a column.

Do: Work that passes through three to six steps. Set a `limit` on the column where work gets stuck. Give a column a rule with `refuses`. People read the reason while they hold the card.
Avoid: More than about 50 cards in a column. Work with dates that matter most. Use a calendar.

**Kanban** Columns of cards that people move from left to right as work gets done.
- `columns?`: `KanbanColumnData<C>[]`
- `defaultColumns?`: `KanbanColumnData<C>[]`
- `onColumnsChange?`: `(columns: KanbanColumnData<C>[], moved: { id: string; from: KanbanPlace; to: KanbanPlace }) => void`
- `children`: `(card: C, column: KanbanColumnData<C>) => React.ReactNode`. What a card shows. The card itself, its dragging and its keys are done for you.
- `cardLabel`: `(card: C) => string`. The name of a card, for screen readers and for the "Move to" sheet.
- `label`: `string`. Read by screen readers.
- `onOpen?`: `(card: C) => void`. Opens a card when it is pressed.
- `onAdd?`: `(columnId: string) => void`. Shows a plus in every column.
- `emptyText?`: `React.ReactNode`, default `'Nothing here'`. Shown in a column without cards.
- `columnEnd?`: `(column: KanbanColumnData<C>) => React.ReactNode`. Something at the end of a column title, such as a sum.
- `disabled?`: `boolean`

## Kind mark (`kind-mark`)

One sign and one colour for each kind of thing, the same on every screen. You say once what a yoga class or an invoice looks like, and every screen shows it the same way.. On a phone: The same marks, as large as the row allows.

Do: Lists that mix kinds: classes, animals, jobs, documents. Give every row a sign in front, so people find theirs before they read.
Avoid: States such as paid or late. Those are a badge. More than eight kinds. Nobody learns them.

**Kinds** Stands around the app, so the same thing has the same sign and the same colour on every screen.
- `kinds`: `KindList`
- `children?`: `React.ReactNode`

**KindMark** One sign and one colour for one kind of thing, the same on every screen.
- `kind`: `string`. The id from `Kinds`.
- `look?`: `'tile' \| 'label' \| 'dot'`, default `'tile'`. `tile` is the sign on its colour, for the front of a row. `label` is the sign with its name. `dot` is a small sign without a name, for tight places.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `quiet?`: `boolean`. A pale tile, for a long list where a full colour would shout.
- `silent?`: `boolean`. Already said beside it, so screen readers skip it.

```tsx
const PETS: KindList = { dog: { label: 'Dog', icon: <Dog />, colour: '#c2571a' }, cat: { label: 'Cat', icon: <Cat />, colour: '#6a4bb0' }, rabbit: { label: 'Rabbit', icon: <Rabbit />, colour: '#2f7d4f' }, bird: { label: 'Bird', icon: <Bird />, colour: '#1d74a8' } };
const DAY = [['09:10', 'Biscuit', 'Stitches out, Dr. Adeyemi', 'dog', 'Call in'], ['09:30', 'Mochi', 'Will not eat since Thursday', 'cat', 'Call in'], ['09:45', 'Clover', 'Claws and teeth', 'rabbit', 'Call in'], ['10:05', 'Pepper', 'Left wing, second visit', 'bird', 'Call in']] as const;
export function Morning() {
  return <Kinds kinds={PETS}><div style={{ maxWidth: 560 }}><List header="Waiting room">{DAY.map(([at, name, why, kind, act]) => <ListRow key={name} icon={<KindMark kind={kind} />} title={name} subtitle={`${at}, ${why}`} trailing={<Button tone="neutral" size="sm">{act}</Button>} />)}</List></div></Kinds>;
}
```

## List (`list`)

Seven ways to build a row, from the same rows: settings, money, time, news, places and ranks. Change one word and the same rows become a ledger, a day or a strip of pictures.. On a phone: The whole row is the target and rows are at least 44 px tall. Press and hold to lift a row when the list can be put in order.

Do: Right under the headline of a page, write `level={2}`. `dense` for work people get through on a computer: half as many again are in sight, and no word is cut. `ledger` when the figure matters most, `rail` when the time does, `crop` when the picture does. `weight` for news and mail: give new things 3 and old things 1, and people see at once what to read. Use `detail` for a little more. The row opens where it is, so nobody loses their place. Put destructive rows last, in their own group.
Avoid: More than two buttons in a row. Put the rest behind one menu. Two different builds right under each other. Weight 3 on more than one or two rows. If all are news, none is.

**List** Rows that belong together. Pick the build that suits what is in them with `look`.
- `header?`: `React.ReactNode`. Short name above the rows.
- `level?`: `2 \| 3 \| 4`, default `3`. Which step of the page's headings it is.
- `headerAction?`: `React.ReactNode`. Something small on the right of the header, like "See all".
- `footer?`: `React.ReactNode`. A sentence below the rows that explains them.
- `look?`: `'cut' \| 'plain' \| 'index' \| 'weight' \| 'crop' \| 'ledger' \| 'rail'`, default `'cut'`
- `dense?`: `boolean`. More rows in sight, for lists people work through: the words stand on one line where they fit, and nothing is cut off.
- `stickyHeader?`: `boolean`. Keeps the header in view while its rows scroll. For `plain` lists.
- `label?`: `string`. Read by screen readers when there is no visible header.
- `loading?`: `boolean \| number`. Shows the block before it is cut, for this many rows.
- `empty?`: `React.ReactNode`. What to say when there are no rows. Shown in the gap where the first one goes.
- `emptyAction?`: `React.ReactNode`. A button for the empty list.
- `error?`: `unknown`. Whatever was thrown. Turned into plain words, with a way out.
- `onRetry?`: `() => void`
- `onReorder?`: `(move: MoveRows, from: number, to: number) => void`. Lets people put the rows in order: press and hold, drag the handle, or arrow keys on it.
- `openOne?`: `boolean`. Opening one row closes the others.
- `format?`: `Intl.NumberFormatOptions`. How number values are written, as in `Intl.NumberFormat`.
- `locale?`: `string`. A language tag for figures and times. Left out, it follows the reader.
- `total?`: `React.ReactNode`. For `ledger`: adds the figures up under this name. Counts only the selected rows as soon as there are some.
- `chosenText?`: `(n: number) => React.ReactNode`, default `n => `${n} chosen``. What to call the selected rows in the total.
- `now?`: `When`. For `rail`: the time now. Follows the clock if left out.
- `gapText?`: `boolean`, default `true`. For `rail`: writes how long the space between two rows is.

**ListRow** One row. Give it `onClick`, `href`, `detail` or `onCheckedChange` and the whole row becomes the target.
- `title`: `React.ReactNode`
- `subtitle?`: `React.ReactNode`
- `icon?`: `React.ReactNode`. An icon in front. Add `iconTone` to sit it on a coloured tile.
- `iconTone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `leading?`: `React.ReactNode`. Anything else in front: an avatar, a checkbox.
- `image?`: `string`. The address of a picture. It becomes the row in `crop`, and sits in front in the others.
- `value?`: `React.ReactNode`. The current setting, price or score. A number is written with `format`, and is the loudest thing in `ledger`.
- `meta?`: `React.ReactNode`. Small text beside the title, usually a time.
- `at?`: `When`. When it is, or when it starts. Places the row in `rail`.
- `until?`: `When`. When it ends. Makes the piece in `rail` as long as the thing takes.
- `weight?`: `1 \| 2 \| 3`, default `2`. 3 is the news, 2 is normal, 1 is a line. Sets the height in `weight`.
- `mark?`: `string`. The large letter in `index`. Rows after each other with the same letter share it. Left out, rows are numbered.
- `trailing?`: `React.ReactNode`. Buttons, a badge or anything else at the end. Stays pressable on its own.
- `detail?`: `React.ReactNode`. More about it. The row opens where it is and pushes the others aside.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `chevron?`: `boolean`. Shows that the row opens another screen. On by default for links.
- `href?`: `string`
- `onClick?`: `(e: React.MouseEvent<HTMLElement>) => void`
- `render?`: `React.ReactElement`. Your router's link: `render={<Link to="/orders" />}`.
- `checked?`: `boolean`. Makes the whole row a switch.
- `defaultChecked?`: `boolean`
- `onCheckedChange?`: `(checked: boolean) => void`
- `current?`: `boolean`. The row that is open beside the list, as in mail.
- `selected?`: `boolean`. Chosen. Pass `false` on the others so they line up.
- `destructive?`: `boolean`. Something that deletes, removes or signs out.
- `unread?`: `boolean`. A stronger title and a mark in front.
- `disabled?`: `boolean`
- `loading?`: `boolean`. Shows a spinner at the end and blocks a second press.
- `clamp?`: `number`. Cut the title off after this many lines.

**Item**
- `variant?`: `'default' \| 'outline' \| 'muted'`, default `'default'`
- `size?`: `'default' \| 'sm' \| 'xs'`, default `'default'`

**ItemMedia**
- `variant?`: `'default' \| 'icon' \| 'image'`, default `'default'`

## Meter (`meter`)

How full something is: storage, battery, a limit, a strength. Small marks show where trouble begins, and getting worse never moves like getting better.. On a phone: Same shape. Tap a name in the key to see that part alone.

Do: Write the real amounts: "184 of 200 GB". Use `levels` so the colour changes before the problem arrives.
Avoid: Work in progress. Use progress.

**Meter** A measurement inside a known range: storage, battery, password strength. For work in progress use Progress.
- `label?`: `React.ReactNode`
- `valueText?`: `React.ReactNode`. The value in words, like "184 of 200 GB". The percentage is shown when left out.
- `hint?`: `React.ReactNode`
- `segments?`: `number`. Cut into this many equal cells.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `levels?`: `[from: number, tone: Tone][]`. Changes the colour, the sign and the way it answers: `[[0, 'good'], [70, 'warn'], [90, 'bad']]` means warn from 70 and bad from 90. Small marks show where each begins.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

**MeterParts** One bar cut into what fills it. Point at a part, or tap its name, to see it alone.
- `parts`: `MeterPart[]`
- `max?`: `number`
- `label`: `string`
- `valueText?`: `React.ReactNode`
- `legend?`: `boolean`, default `true`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'lg'`

```tsx
export function Storage() {
  return (
    <Card style={{ maxWidth: 520 }}><div><Heading level={3} size="xl" className="sz-num">184 GB used</Heading><Text ink={2} size="sm">16 GB left of 200 GB. At this pace it lasts until March.</Text></div>
      <MeterParts label="What is using it" legend max={200} parts={[{ label: 'Photos', value: 96, text: '96 GB' }, { label: 'Video', value: 52, text: '52 GB' }, { label: 'Backups', value: 24, text: '24 GB' }, { label: 'Mail', value: 12, text: '12 GB' }]} />
      <CardFooter><Button>Free up space</Button><Button variant="plate">Get more</Button></CardFooter></Card>
  );
}
```

## Places (`places`)

How full something is, seen in one look: a class, a boat, a ward, a table. You see the places themselves: a free one is a hole, a taken one fills it.. On a phone: Small enough for the end of a row.

Do: Anything with a fixed number of places, up to about fifty. Mark who has come with `here`. Put one `PlacesKey` under the list, not on every row.
Avoid: Progress without places. Use a progress bar.

**Places** How full something is, as the places themselves: a free one is a hole, a taken one is filled.
- `all`: `number`. How many there are.
- `taken`: `number`
- `here?`: `number`, default `0`. How many of the taken ones have come. They get a mark of their own.
- `waiting?`: `number`, default `0`. How many wait for a place. Said in the words.
- `kind?`: `string`. An id from `Kinds`. The places take its colour.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'accent'`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `perRow?`: `number`
- `words?`: `React.ReactNode \| false`. What stands beside it: "3 left". `false` leaves it out, your own text replaces it.
- `noun?`: `string`, default `'places'`. What a place is called, for screen readers: "beds", "seats".

**PlacesKey** Says what the three marks mean, once, under a list or a week.
- `free?`: `string`, default `'free'`
- `taken?`: `string`, default `'booked'`
- `here?`: `string`

```tsx
const KINDS: KindList = { kayak: { label: 'Kayak', icon: <Waves />, colour: '#0f7f9c' }, sail: { label: 'Sailing', icon: <Sailboat />, colour: '#c2571a' }, ward: { label: 'Ward', icon: <BedDouble />, colour: '#3f6d3a' } };
export function BoatHouse() {
  const [n, set] = React.useState(9);
  return <Kinds kinds={KINDS}><div style={{ maxWidth: 580, display: 'grid', gap: 14 }}>
    <List header="Out on the water today"><ListRow icon={<KindMark kind="kayak" />} title="Kayak, beginners" subtitle="09:00 with Ines" trailing={<Places all={12} taken={n} kind="kayak" />} /><ListRow icon={<KindMark kind="sail" />} title="Two-man dinghy" subtitle="10:30 with Mats" trailing={<Places all={6} taken={6} waiting={2} kind="sail" />} /><ListRow icon={<KindMark kind="kayak" />} title="Kayak, the long way" subtitle="13:00 with Ines" trailing={<Places all={16} taken={11} here={7} kind="kayak" words="7 here" />} /></List>
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: 14, alignItems: 'center', justifyContent: 'space-between' }}><PlacesKey here="here" /><ButtonGroup aria-label="Kayak, beginners"><Button variant="plate" disabled={n === 0} onClick={() => set(n - 1)}>One cancels</Button><Button variant="plate" disabled={n === 12} onClick={() => set(n + 1)}>One more books</Button></ButtonGroup></div>
  </div></Kinds>;
}
```

## Receipt (`receipt`)

What you bought and what it cost, on screen and on paper. A strip of paper for every line, as tall as its price. Pull one out to send it back.. On a phone: The strips are wide enough for a thumb. The buttons stand under the total.

Do: After paying, in an order history, in an email link. Give `from` an address and a tax number. They are only on the printed page. Put it inside a `Moment` of the kind `done` for a whole thank you page.
Avoid: A bill that is still changing. Use Usage Bill.

**Receipt** A strip of paper for everything you bought, as tall as what it cost. Pull a strip out to send it back, and the total follows. Prints as a clean page with everything a bookkeeper asks for.
- `from`: `{ name: React.ReactNode; address?: string[]; taxId?: string }`. Who sold it. The address and the tax number are only on paper, where they are needed.
- `to?`: `{ name: string; address?: string[]; taxId?: string }`. Who bought it, for the printed page.
- `number`: `string`
- `date`: `string \| Date`
- `lines`: `ReceiptLine[]`
- `extras?`: `ReceiptExtra[]`, default `[]`
- `tax?`: `ReceiptExtra[]`, default `[]`
- `paid?`: `string`. How it was paid: "Visa ending 4417". Leave it out when it is still to pay.
- `due?`: `string \| Date`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `onSendBack?`: `(ids: string[]) => void \| Promise<unknown>`. Lets people send things back. Return a promise and the button waits for it.
- `onPrint?`: `() => void`. Your own way to print, such as opening a PDF.
- `printable?`: `boolean`, default `true`
- `actions?`: `React.ReactNode`
- `words?`: `Partial<ReceiptWords>`

```tsx
const HOME: ReceiptLine[] = [{ id: 'lamp', name: 'Reading lamp', detail: 'Oxide red', amount: 189 }, { id: 'rug', name: 'Wool rug, 170 by 240', detail: 'Undyed', amount: 640 }, { id: 'bulb', name: 'Two bulbs', detail: 'Warm, 4 W', amount: 17.8 }, { id: 'cut', name: 'Curtains', detail: 'Cut to 228 cm', amount: 236.4, keep: 'Made to measure, so it stays' }];
const SHOP = { from: { name: 'Casa Aurora', address: ['Rua das Flores 82', '4050-265 Porto', 'Portugal'], taxId: 'NIF 514 208 337' }, to: { name: 'Ingrid Solheim', address: ['Storgata 14', '0184 Oslo', 'Norway'] } };
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function Order() {
  const [lines, set] = React.useState(HOME);
  return <Receipt {...SHOP} number="CA-20418" date="2026-12-26" lines={lines} extras={[{ name: 'Delivery on 4 January', amount: 24 }]} tax={[{ name: '23% IVA', amount: 207.05 }]} paid="Visa ending 4417" onSendBack={async ids => { await wait(700); set(l => l.map(x => ids.includes(x.id) ? { ...x, back: true } : x)); }} />;
}
```

## Stat (`stat`)

One number that matters, and which way it is going. The number rolls to its new value, digit by digit.. On a phone: A group folds from one row into two columns. The tiny line moves under the number when space is short.

Do: Always say what it is compared with. Set `goodWhen="down"` for things you want less of, like refunds. Three or four numbers. If everything matters, nothing does.
Avoid: A percentage with nothing to compare it to.

**Stat** One number that matters, which way it is going, and what it is compared with.
- `label`: `React.ReactNode`
- `value`: `React.ReactNode`. A number rolls its digits when it changes. Anything else is shown as it is.
- `format?`: `Intl.NumberFormatOptions`. The same options as `Intl.NumberFormat`: currency, percent, compact, units.
- `locale?`: `string`
- `change?`: `number`. Difference in percent. The sign decides the arrow.
- `changeText?`: `React.ReactNode`. Your own words for the change: "3 more", "+0.4 pts".
- `compare?`: `React.ReactNode`. What it is compared with: "than last week".
- `goodWhen?`: `'up' \| 'down' \| 'neither'`, default `'up'`. For things like refunds or waiting time, down is good.
- `trend?`: `number[] \| React.ReactNode`. Numbers to draw as a tiny line, or anything you want in that place.
- `icon?`: `React.ReactNode`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `look?`: `'card' \| 'plain'`, default `'card'`. `card` sits on its own surface. `plain` has none. Inside a StatGroup it is always a card.
- `loading?`: `boolean`

**StatTrend** A line small enough to sit beside a number. It draws itself once.
- `data`: `number[]`

**StatGroup** Numbers cut from one block. It wraps by itself, and the outer corners always land on the outer pieces.
- `min?`: `number`, default `158`

```tsx
const EUR: Intl.NumberFormatOptions = { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 };
const WEEKS = [
  { name: 'This week', v: [48210, 1204, 12, 40.04], c: [12.4, 8.1, -25, 3.9], t: [[31, 34, 33, 38, 36, 42, 48], [980, 1010, 1100, 1040, 1120, 1150, 1204], [19, 17, 18, 16, 15, 13, 12], [37, 38, 38.5, 38.2, 39, 39.4, 40]] },
  { name: 'Last week', v: [42890, 1114, 16, 38.5], c: [-4.2, 1.3, 14.3, -5.4], t: [[45, 46, 44, 41, 43, 42, 42.9], [1100, 1080, 1090, 1120, 1100, 1105, 1114], [11, 13, 12, 14, 14, 15, 16], [41, 40.6, 40.2, 39.8, 39, 38.8, 38.5]] },
] as const;
export function Shop() {
  const [w, set] = React.useState(0), d = WEEKS[w]!;
  return (
    <div style={{ display: 'grid', gap: 14, maxWidth: 1000 }}><StatGroup>
      <Stat label="Revenue" value={d.v[0]} format={EUR} locale="en-IE" change={d.c[0]} compare="than the week before" trend={[...d.t[0]]} />
      <Stat label="Orders" value={d.v[1]} change={d.c[1]} compare="than the week before" trend={[...d.t[1]]} />
      <Stat label="Refunds" value={d.v[2]} change={d.c[2]} goodWhen="down" compare="than the week before" trend={[...d.t[2]]} />
      <Stat label="Average order" value={d.v[3]} format={{ ...EUR, maximumFractionDigits: 2, minimumFractionDigits: 2 }} locale="en-IE" change={d.c[3]} compare="than the week before" trend={[...d.t[3]]} />
    </StatGroup><div><Button variant="plate" size="sm" onClick={() => set(1 - w)}>{w ? 'Show this week' : 'Show the week before'}</Button></div></div>
  );
}
```

## Status Board (`status-board`)

Is it working, and is it them or me? What stopped working has come out of the board, and you see the hole it left.. On a phone: Two pieces side by side, and the trouble always on top.

Do: A status page, or the page people see during an outage. Name what people do, "pay by card", not what your servers are called. Say when the next news comes, and keep to it. Give `check`, so people learn whether it is their own connection.
Avoid: Ninety days of history. Put Uptime Bars under it.

**StatusBoard** Is it working, and is it them or me? Everything people can do is one piece of a board. What does not work has come out of it, and stands on top with the news.
- `services`: `Service[]`. Everything people can do with your product. Leave `state` out for what works.
- `check?`: `(service: Service) => Promise<boolean \| number>`. Tries one thing from the person's own device. Give back true or false, or how many milliseconds it took. Adds the button "Is it only me?".
- `slowAt?`: `number`, default `2500`
- `at?`: `string \| Date`. When this was last looked at.
- `now?`: `string \| Date`
- `actions?`: `React.ReactNode`
- `level?`: `1 \| 2 \| 3`, default `2`
- `locale?`: `string`
- `words?`: `Partial<StatusWords>`

```tsx
const S: Service[] = [{ id: 'in', can: 'sign in' }, { id: 'card', can: 'pay by card', state: 'down', since: '2026-12-26T13:52', next: '2026-12-26T14:45', instead: 'Paying from a bank account works. So does paying on delivery.', news: [{ at: '2026-12-26T14:20', text: 'The card company found the fault and is putting it right.' }, { at: '2026-12-26T13:58', text: 'Cards are refused in every country. We are on the phone with the card company.' }] }, { id: 'order', can: 'follow an order' }, { id: 'photo', can: 'upload photos', state: 'slow', since: '2026-12-26T14:10', news: [{ at: '2026-12-26T14:12', text: 'Three times the usual number of photos today. We are adding room.' }] }, { id: 'msg', can: 'write to a seller' }, { id: 'find', can: 'search the shop' }, { id: 'sell', can: 'list something for sale' }, { id: 'mail', can: 'get our emails' }];
const wait = (ms: number) => new Promise(r => setTimeout(r, ms)), NOW = '2026-12-26T14:31';
export function Trouble() { return <StatusBoard services={S} now={NOW} at="2026-12-26T14:30" locale="en-GB" check={async s => { await wait(400 + s.can.length * 60); return s.id === 'photo' ? 3200 : s.id !== 'card'; }} actions={<Button variant="ghost" tone="neutral">Tell me when it works</Button>} />; }
```

## Table (`table`)

Things to compare, in rows and columns. The two ends always stay. When there is no room, the middle slides under them.. On a phone: In a narrow place every row gets two lines: the name and the amount on top, the rest under them.

Do: Put `numeric` on every number, so units line up under units. Put what people look for in the last column. It stays in view. Use `pinFirst` when people compare rows, so a narrow table stays a table.
Avoid: Layout. A table is for data. More than about 100 rows. Use a data grid.

**Table** Things to compare, in rows and columns. When there is no room the two ends stay and the middle slides under them. For sorting, filtering and editing use DataGrid.
- `look?`: `'auto' \| 'lines' \| 'zebra' \| 'plain'`, default `'auto'`. How rows are told apart. `auto` builds the whole table the way the product builds its lists: cut strips, printed rules, frames, slabs and so on. The others are plain ones.
- `sticky?`: `boolean`. Keeps the header in view. Give the box a height with `maxHeight`, or let the page scroll.
- `maxHeight?`: `number \| string`
- `pinFirst?`: `boolean`. The first column stays in view when the table is wider than its place. False lets it slide away. True also keeps the table a table in a narrow place.
- `pinLast?`: `boolean`. The last column stays in view too, because it is often the one people look for. False lets it slide away.
- `mobile?`: `'auto' \| 'scroll' \| 'stack'`, default `pinFirst ? 'scroll' : 'auto'`. What happens when there is no room. `auto` slides the middle columns under the two ends, and below about 420 px gives every row two lines: the first and the last cell on top, the rest under them. `stack` always does that on phones. `scroll` never does.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `boxClassName?`: `string`. Class for the box around the table.

**TableHead**
- `numeric?`: `boolean`
- `sort?`: `'asc' \| 'desc' \| false`
- `onSort?`: `() => void`

**TableRow**
- `selected?`: `boolean`
- `interactive?`: `boolean`

**TableCell**
- `numeric?`: `boolean`
- `wrap?`: `boolean`
- `label?`: `string`

```tsx
function Bills({ chosen }: { chosen?: string }) {
  return (
    <Table aria-label="Invoices"><TableHeader><TableRow><TableHead>Client</TableHead><TableHead>Invoice</TableHead><TableHead>Sent</TableHead><TableHead>Status</TableHead><TableHead numeric>Amount</TableHead></TableRow></TableHeader>
      <TableBody>{BILLS.map(([id, who, tone, st, d, sum]) => <TableRow key={id} interactive selected={id === chosen}><TableCell><span style={{ display: 'inline-flex', alignItems: 'center', gap: 10, fontWeight: 560 }}><Avatar size="sm" name={who} />{who}</span></TableCell><TableCell>{id}</TableCell><TableCell>{d}</TableCell><TableCell><Badge tone={tone}>{st}</Badge></TableCell><TableCell numeric>{eur(sum)}</TableCell></TableRow>)}</TableBody>
      <TableFooter><TableRow><TableCell colSpan={4} label="">Total</TableCell><TableCell numeric label="">{eur(BILLS.reduce((a, b) => a + b[5], 0))}</TableCell></TableRow></TableFooter></Table>
  );
}
export function Invoices() {
  return <Card pad="none" style={{ maxWidth: 780 }}><Bills chosen="2039" /></Card>;
}
```

## Timeline (`timeline`)

What happened, in order, and what comes next. The line runs up to this minute, not only to the last step.. On a phone: A row of steps turns into a column, so nothing is squeezed.

Do: Put the newest at the top for a history, and the next step at the bottom for a delivery. Mark one step as `current`.
Avoid: Steps people have to click through. Use steps.

**Timeline** What happened, in order, and what comes next.
- `orientation?`: `'vertical' \| 'horizontal'`, default `'vertical'`. `horizontal` turns vertical by itself where the steps have no room side by side.
- `marker?`: `'dot' \| 'icon'`, default `'dot'`. `dot` for stories, `icon` when every step has its own picture.
- `size?`: `'sm' \| 'md'`, default `'md'`

**TimelineItem**
- `title`: `React.ReactNode`
- `time?`: `React.ReactNode`. Shown quietly beside the title.
- `timeSide?`: `'end' \| 'start'`, default `'end'`. Where the time goes: beside the title, or in its own column on the left.
- `status?`: `'done' \| 'next' \| 'bad' \| 'current'`, default `'done'`. `current` breathes. `next` has not happened yet.
- `icon?`: `React.ReactNode`
- `progress?`: `number`, default `0`. How far the way to the next step is, from 0 to 1. For the `current` one.

```tsx
const STEPS = [[PackageCheck, 'Ordered', '24 Dec, 19:12'], [Box, 'Packed', '26 Dec, 08:40'], [Truck, 'On its way', 'Now near Coimbra'], [House, 'At your door', 'Today, 16:00 to 17:00']] as const;
export function Delivery() {
  const [at, set] = React.useState(2), st = (i: number): TimelineStatus => i < at || at === 3 ? 'done' : i === at ? 'current' : 'next';
  return (
    <Card style={{ maxWidth: 880 }}><CardHeader><CardTitle>{at === 3 ? 'Delivered' : 'Arriving today'}</CardTitle><CardDescription>Order 20418, two folding ash chairs</CardDescription><CardAction><Badge tone={at === 3 ? 'good' : 'info'} dot={at === 3 ? true : 'live'}>{at === 3 ? 'At your door' : '41 km away'}</Badge></CardAction></CardHeader>
      <Timeline orientation="horizontal" marker="icon" style={{ paddingBlock: 6 }}>{STEPS.map(([I, t, w], i) => <TimelineItem key={t} icon={<I />} title={t} time={w} status={st(i)} progress={0.55} />)}</Timeline>
      <div><Button variant="plate" size="sm" onClick={() => set(at === 3 ? 0 : at + 1)}>{at === 3 ? 'Start again' : 'Next step'}</Button></div></Card>
  );
}
```

## Tree (`tree`)

Things inside things: files, pages, places and parts. The way from the root to where you are is drawn in one line.. On a phone: Taller rows. Hold a row for a moment to pick it up, then drag.

Do: Structures people build themselves, two or more levels deep. Load big folders when they open, with `lazy` and `onLoadChildren`.
Avoid: Two fixed levels. Use a list with section titles. Menus.

**Tree** Things inside things: files, pages, places, parts.
- `items?`: `TreeItem[]`
- `defaultItems?`: `TreeItem[]`
- `onItemsChange?`: `(items: TreeItem[], moved?: { id: string } & TreePlace) => void`
- `label`: `string`. Read by screen readers.
- `expanded?`: `string[]`. Ids that are open.
- `defaultExpanded?`: `string[]`
- `onExpandedChange?`: `(ids: string[]) => void`
- `selected?`: `string \| null`
- `defaultSelected?`: `string \| null`
- `onSelect?`: `(id: string, item: TreeItem) => void`
- `onLoadChildren?`: `(item: TreeItem) => Promise<TreeItem[]>`. Called the first time a `lazy` item opens.
- `movable?`: `boolean`. People can drag items, or move them with Alt and the arrows.
- `canMove?`: `(id: string, to: TreePlace) => boolean`. Return false to refuse a place.
- `guides?`: `boolean`, default `true`. Thin lines that show what belongs to what.
- `size?`: `'sm' \| 'md'`, default `'md'`

```tsx
const ALBUM: TreeItem[] = [f('mix', 'Mixes', <Folder />, [f('m1', 'Night ferry, take 4', <AudioLines />, undefined, '4:12'), f('m2', 'Salt', <AudioLines />, undefined, '3:38'), f('stems', 'Stems', <Folder />, [f('s1', 'Cello', <Music />), f('s2', 'Voice, dry', <Music />)])]), f('art', 'Cover art', <Folder />, [f('a1', 'Front, square', <Image />), f('a2', 'Back with track list', <Image />)]), f('old', 'Old versions', <Folder />, []), f('notes', 'Notes for the engineer', <FileText />), f('dates', 'Release dates', <FileText />)];
export function Album() { return <Card pad="sm" style={{ maxWidth: 380 }}><Tree label="Album files" defaultItems={ALBUM} defaultExpanded={['mix', 'stems', 'art']} defaultSelected="m2" movable /></Card>; }
```

## Virtual list (`virtual-list`)

A list of ten thousand things that scrolls like a list of ten. The letters bulge toward your thumb as you slide.. On a phone: Drag along the letters to jump, with a small tick for each one.

Do: Lists over about 200 rows. Give it a height, or a parent that has one. Use `section` and `jump` for anything in alphabetical order.
Avoid: Short lists. A plain list is simpler and people can search it with the browser.

**VirtualList** A list of any length that stays smooth. Give it a height, or put it where it can fill one.
- `items`: `readonly T[]`
- `children`: `(item: T, index: number) => React.ReactNode`
- `itemKey?`: `(item: T, index: number) => React.Key`. A stable name for each item. Falls back to its position.
- `estimate?`: `number`, default `56`. Rough height of a row. Real heights are measured, so rows can be any size.
- `gap?`: `number`, default `0`
- `label`: `string`. Read by screen readers.
- `section?`: `(item: T, index: number) => string`. The section an item belongs to. Its title stays at the top until the next one pushes it away.
- `jump?`: `boolean`. Letters down the side. Drag along them to jump, the way phone contacts work. Needs `section`.
- `onEndReached?`: `() => void`
- `loadingMore?`: `boolean`
- `stickToEnd?`: `boolean`. Starts at the bottom and stays there while new items arrive, for chats and logs.
- `ref?`: `React.Ref<VirtualListHandle>`

```tsx
const PEOPLE = FIRST.flatMap((f, a) => LAST.flatMap((l, b) => Array.from({ length: 15 }, (_, c) => ({ id: a * 1e4 + b * 100 + c, name: c ? `${f} ${LAST[(b + c * 3) % 26]![0]}. ${l}` : `${f} ${l}`, city: ['Lisbon', 'Osaka', 'Accra', 'Oslo', 'Beirut', 'Lima'][(a + b + c) % 6]! }))));
export function Contacts() {
  return <Card pad="none" style={{ maxWidth: 400, height: 480 }}><VirtualList items={PEOPLE} label="Contacts" itemKey={p => p.id} section={p => p.name[0]!} jump estimate={62}>{p => <List look="plain" label={p.name}><ListRow leading={<Avatar name={p.name} />} title={p.name} subtitle={p.city} onClick={() => {}} /></List>}</VirtualList></Card>;
}
```
