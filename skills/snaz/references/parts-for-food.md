# For food

## Cook mode (`cook-mode`)

A recipe you can follow with wet hands: one big step at a time, timers that keep running, and amounts that follow the number of people. The time in the sentence is the timer. Touch the words and they start to drain.. On a phone: Swipe anywhere, or hit the big pads with a knuckle. The screen stays on while you cook.

Do: Recipes, meal kits and cooking classes Any set of steps done with busy hands: assembly, lab work, first aid, a workout
Avoid: Reading a recipe before you decide to cook it. Show it as a normal page

**CookMode** A recipe to follow with wet hands. One step fills the screen, times in the text are timers, and amounts follow the number of people.
- `title`: `string`
- `ingredients`: `CookIngredient[]`
- `steps`: `CookStep[]`
- `serves`: `number`. How many people the amounts are written for.
- `servings?`: `number`
- `defaultServings?`: `number`
- `onServingsChange?`: `(n: number) => void`
- `maxServings?`: `number`, default `24`
- `step?`: `number`. 0 is getting ready, 1 is the first step, one past the last is the end.
- `defaultStep?`: `number`, default `0`
- `onStepChange?`: `(step: number) => void`
- `end?`: `React.ReactNode`. Shown after the last step.
- `onTimerEnd?`: `(t: CookTimer) => void`
- `sound?`: `boolean`, default `true`
- `awake?`: `boolean`, default `true`
- `locale?`: `string`
- `labels?`: `Partial<typeof WORDS>`. Every word the part says by itself, for other languages.

```tsx
const dal: { ingredients: CookIngredient[]; steps: CookStep[] } = {
  ingredients: [{ id: 'lentils', name: 'red lentils', amount: 300, unit: 'g', note: 'rinsed until the water is clear' }, { id: 'water', name: 'water', amount: 1.1, unit: 'l' }, { id: 'turmeric', name: 'turmeric', amount: 1, unit: 'tsp' }, { id: 'ghee', name: 'ghee', amount: 3, unit: 'tbsp' }, { id: 'cumin', name: 'cumin seeds', amount: 1.5, unit: 'tsp' }, { id: 'garlic', name: 'cloves of garlic', amount: 6, note: 'sliced thin' }, { id: 'chilli', name: 'dried chillies', amount: 2 }, { id: 'lemon', name: 'lemon', amount: 1 }, { id: 'salt', name: 'salt' }],
  steps: [{ title: 'Start the lentils', text: 'Put {lentils} and {turmeric} in a deep pot with {water}. Bring it to a boil.', minutes: 6 }, { title: 'Simmer', text: 'Turn the heat low, lid half on, and leave it for [22 min | Lentils]. Skim off the foam once.' }, { title: 'Make the tadka', text: 'Melt {ghee} in a small pan. Fry {cumin} for [40 sec | Cumin], until they pop.', minutes: 2 }, { title: 'Garlic and chilli', text: 'Add {garlic} and {chilli}. Stop when the edges are gold, about [2 min | Garlic].' }, { title: 'Pour it over', text: 'Tip the hot ghee over the lentils. Stand back, it spits. Squeeze in {lemon*0.5} and salt.', minutes: 1 }],
};
const box = { height: 700, maxWidth: 440, marginInline: 'auto' };
export function Dal() { return <div style={box}><CookMode title="Dal tadka" serves={4} {...dal} /></div>; }
```

## Kitchen ticket (`kitchen-ticket`)

An order on the kitchen rail, with its age, its changes and its allergies impossible to miss. Cross out the last line and one pin lets go: the ticket swings loose, ready to pull.. On a phone: Tickets keep their width and the rail scrolls sideways. Pull a finished one down, or press Send.

Do: Kitchen and bar screens Any work that comes in as a short list and must leave in time: repairs, picking, prints
Avoid: Long jobs over days. Use a board

**KitchenTicket** One order hanging on the rail. Cross out what is ready. When nothing is left, it swings loose and you pull it off.
- `order`: `KitchenOrder`
- `due?`: `number`, default `15`
- `now?`: `Date \| number`
- `done?`: `string[]`
- `defaultDone?`: `string[]`
- `onDoneChange?`: `(ids: string[]) => void`
- `onFire?`: `(course: string) => void`
- `onSend?`: `(order: KitchenOrder) => void`. Pulled off the rail, or sent with the button.
- `words?`: `Partial<typeof WORDS>`

**TicketRail** The steel rail tickets hang from. Scrolls sideways, oldest first.
- `label?`: `string`, default `'Orders'`

```tsx
const orders = (): KitchenOrder[] => [
  { id: 'a', title: 'Table 7', under: 'Marta, 5 people', placed: ago(17), lines: [{ id: '1', name: 'Broad bean bowl', quantity: 2, changes: ['no coriander'] }, { id: '2', name: 'Octopus rice', alert: 'Shellfish allergy at the table' }, { id: '3', name: 'Bread and oil', quantity: 2 }], done: ['1', '3'] },
  { id: 'b', title: 'Table 2', under: 'Tenzin, 2 people', placed: ago(11), held: ['Mains'], lines: [{ id: '1', name: 'Tomato, salt, nothing else', course: 'Starters' }, { id: '2', name: 'Sardines on toast', quantity: 2, course: 'Starters' }, { id: '3', name: 'Pork neck', course: 'Mains', changes: ['well done'] }, { id: '4', name: 'Leek rice', course: 'Mains' }] },
  { id: 'c', title: 'Bike 212', under: 'Leaves 19:40', placed: ago(4), lines: [{ id: '1', name: 'Broad bean bowl', changes: ['on barley', 'with feta'] }, { id: '2', name: 'Lemonade', quantity: 3 }], done: ['1', '2'] },
];
export function Rail() {
  const [list, set] = React.useState(orders);
  return <div style={{ marginInline: -16 }}><TicketRail>{list.map(o => <KitchenTicket key={o.id} order={o} onFire={c => set(l => l.map(x => x.id === o.id ? { ...x, held: x.held?.filter(h => h !== c) } : x))} onSend={() => set(l => l.filter(x => x.id !== o.id))} />)}</TicketRail>{!list.length && <div style={{ display: 'grid', justifyItems: 'center', gap: 12, padding: 32 }}><p style={{ margin: 0 }}>The rail is empty.</p><Button variant="plate" onClick={() => set(orders)}>Hang three orders</Button></div>}</div>;
}
```

## Menu item (`menu-item`)

A dish with its choices. The price follows what people pick, and the order is written the way they would say it. The order writes itself as a sentence, and you take a word back by touching it.. On a phone: Choices are full rows, tall enough for a thumb. The add button keeps the running price.

Do: Food ordering, coffee bars, room service Anything built to order: flowers, gift boxes, print jobs
Avoid: A dish with nothing to choose needs no groups. It becomes a plain row with one button

**MenuItem** One dish. Open it to choose, and the order writes itself under the name the way you would say it out loud.
- `name`: `string`
- `description?`: `React.ReactNode`
- `price`: `number`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `image?`: `string`
- `imageAlt?`: `string`, default `''`
- `groups?`: `MenuGroup[]`, default `[]`. Choices, in the order a waiter would ask.
- `picks?`: `MenuPicks`
- `defaultPicks?`: `MenuPicks`
- `onPicksChange?`: `(p: MenuPicks) => void`
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `onAdd?`: `(order: { picks: MenuPicks; price: number; quantity: number; words: string[] }) => void`
- `count?`: `number`, default `0`
- `plants?`: `boolean`
- `hot?`: `0 \| 1 \| 2 \| 3`, default `0`
- `contains?`: `string[]`, default `[]`
- `avoid?`: `string[]`, default `[]`
- `soldOut?`: `boolean \| string`
- `labels?`: `Partial<typeof WORDS>`

```tsx
const bowl: MenuGroup[] = [
  { id: 'base', name: 'Base', min: 1, max: 1, choices: [{ id: 'rice', name: 'Rice', usual: true }, { id: 'barley', name: 'Barley', say: 'on barley', contains: ['gluten'] }, { id: 'leaves', name: 'Just leaves', say: 'on just leaves' }] },
  { id: 'comes', name: 'Comes with', choices: [{ id: 'egg', name: 'Soft egg', usual: true, contains: ['egg'] }, { id: 'coriander', name: 'Coriander', usual: true }, { id: 'onion', name: 'Pickled onion', usual: true }] },
  { id: 'extra', name: 'Extras', max: 4, free: 1, choices: [{ id: 'feta', name: 'Feta', price: 1.8, contains: ['milk'], say: 'with feta' }, { id: 'harissa', name: 'Harissa', price: 0.9, note: 'Hot', say: 'harissa on the side' }, { id: 'chorizo', name: 'Chorizo', price: 2.4, soldOut: true }, { id: 'nuts', name: 'Toasted almonds', price: 1.2, contains: ['nuts'], say: 'with almonds' }] },
];
const wrap = { maxWidth: 560, marginInline: 'auto' };
export function Order() {
  const [n, setN] = React.useState(0);
  return <div style={wrap}><MenuItem name="Broad bean bowl" description="Broad beans, charred leek, lemon and good oil. Warm, on rice." price={11.5} image="./photos/citrus.jpg" plants={false} groups={bowl} avoid={['nuts']} count={n} defaultOpen defaultPicks={{ base: ['barley'], comes: ['egg', 'onion'], extra: ['feta', 'harissa'] }} onAdd={o => setN(n + o.quantity)} /></div>;
}
```

## Table map (`table-map`)

Pick a table on the floor plan. It knows how many are coming and which tables suit them. Pick a table and its chairs pull out, one for each of you.. On a phone: Tables keep a press area of 44px. A wide room scrolls sideways instead of shrinking.

Do: Booking a table, a desk or a booth A host stand that shows who sits where
Avoid: When people do not care where they sit. Ask for a time and a number instead

**TableMap** A floor plan where you pick your table. The chairs pull out for the number of people who are coming.
- `tables`: `PlanTable[]`
- `things?`: `PlanThing[]`, default `[]`
- `width`: `number`. Size of the floor. Metres work well: then a table for two is 0.8 across.
- `height`: `number`
- `party?`: `number`, default `2`. How many are coming. Tables that do not fit step back.
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `label?`: `string`, default `'Floor plan'`. What the floor is called: "Dining room".
- `minWidth?`: `number`, default `340`
- `words?`: `Partial<typeof WORDS>`
- `staff?`: `boolean`. For the people who run the place: every table can be pressed, taken or not.
- `renderTable?`: `(t: PlanTable, fit: Fit) => React.ReactNode`

```tsx
const tables: PlanTable[] = [
  { id: '1', x: 1.3, y: 1.5, seats: 2, shape: 'round' }, { id: '2', x: 3.1, y: 1.5, seats: 2, shape: 'round', state: 'taken', note: '21:15' }, { id: '3', x: 4.9, y: 1.5, seats: 2, shape: 'round' },
  { id: '4', x: 1.5, y: 3.8, seats: 4 }, { id: '5', x: 4.1, y: 3.8, seats: 4, state: 'held' }, { id: '6', x: 1.8, y: 6.3, seats: 6, shape: 'round', min: 4 }, { id: '7', x: 5, y: 6.35, seats: 8, min: 5, w: 2.7 }, { id: 'Bar', x: 7.55, y: 3.35, seats: 4, shape: 'counter', turn: 90, w: 3, h: 0.5 },
];
const things: PlanThing[] = [{ kind: 'window', x: 0.6, y: 0, w: 5, h: 0.16, label: '' }, { kind: 'bar', x: 8.15, y: 1.6, w: 0.75, h: 3.5, label: 'Kitchen' }, { kind: 'door', x: 6.7, y: 7.05, w: 0.95, h: 0.95 }, { kind: 'plant', x: 7.9, y: 6.3, w: 1, h: 1 }, { kind: 'plant', x: 6.1, y: 0.45, w: 0.8, h: 0.8 }];
const box = { maxWidth: 560, marginInline: 'auto', display: 'grid', gap: 16 };
export function Dinner() {
  const [party, setParty] = React.useState(3), [at, setAt] = React.useState<string | null>('4'), t = tables.find(x => x.id === at);
  return <div style={box}><div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', minHeight: 48 }}><b style={{ fontWeight: 600 }}>{t ? (t.id === 'Bar' ? 'At the bar' : `Table ${t.id}`) : 'Pick a table'}</b><div style={{ width: 168, flex: 'none' }}><Quantity value={party} onValueChange={n => { setParty(Math.max(1, n)); if (t && n > t.seats) setAt(null); }} max={8} label="People" item="people" keepOpen /></div></div><TableMap tables={tables} things={things} width={9.2} height={8} party={party} value={at} onValueChange={setAt} label="Dining room" /></div>;
}
```
