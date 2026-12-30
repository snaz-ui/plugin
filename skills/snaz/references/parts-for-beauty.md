# For beauty

## Chair booking (`chair-booking`)

Books a chair at a salon: what you want first, then only the gaps that are long enough. Your visit is a piece as long as it takes, and it only drops into the day where it fits.. On a phone: Drag the piece onto a gap, or tap the gap. Days without a gap are skipped, and it says so.

Do: Hair, nails, tattoos, dogs, bikes: everything where the length depends on the wish. Give the pause while colour develops as its own part with `alone`. A short visit can then lie inside a long one. `question` for what makes it longer, such as the length of the hair.
Avoid: One fixed length for everybody. Use Booking slots.

**ChairBooking** You say what you want, and it becomes a piece as long as it takes. Then you put the piece into the day, and it only goes where it fits.
- `services`: `ChairService[]`
- `people`: `ChairPerson[]`
- `hours`: `OpeningHours`
- `visits?`: `ChairVisit[]`, default `[]`
- `question?`: `ChairQuestion`
- `defaultServices?`: `string[]`, default `[]`
- `defaultAnswer?`: `string`
- `ahead?`: `number`, default `21`. How many days ahead people can book.
- `step?`: `number`, default `15`
- `now?`: `Date \| string`
- `notice?`: `number`, default `60`
- `onChoose?`: `(choice: ChairChoice \| null) => void`
- `onBook?`: `(choice: ChairChoice) => unknown`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `words?`: `Partial<ChairBookingWords>`

## Healing days (`healing-days`)

What is normal today after a tattoo, a treatment or an operation, and what has to wait. Your thumb stands on today. Swellings go down along the band, and the bans burn down one by one.. On a phone: Stroke along the band to look at another day. One press shows the warning signs, and the call is a real call.

Do: Tattoo and piercing, clinic, dentist, after an operation, a pet after surgery. Every text about the body comes from the person who did the work. There is no default for them. `after` on a sign says what to do when it is still there later than it should be. Give a real number in `call`, one that is answered.
Avoid: A diagnosis. It says what was agreed, not what somebody has. Emergencies. Show the emergency number of the country next to it.

**HealingDays** A band from the day it was done to healed, with your thumb on today: what is normal now, what no longer is, and which bans still stand.
- `done`: `Date`. The day it was done.
- `today?`: `Date`
- `signs`: `HealingSign[]`
- `bans?`: `HealingBan[]`, default `[]`
- `healed`: `[number, number]`. The days between which it is usually healed: `[21, 30]`.
- `warnings`: `React.ReactNode[]`
- `call?`: `{ name: string; phone: string; note?: string }`
- `onDay?`: `(day: number) => void`. Runs when somebody looks at another day. 0 is the day it was done.
- `height?`: `number`, default `132`
- `locale?`: `string`
- `words?`: `Partial<HealingDaysWords>`

```tsx
const box = { maxWidth: 860, margin: '0 auto' }, now = new Date(2026, 11, 26);
const TATTOO: HealingSign[] = [{ name: 'Redness', from: 0, to: 5, much: 0.9, after: 'Send Nadia a photo in daylight.' }, { name: 'Oozing', from: 0, to: 4, much: 0.55, after: 'Clear or a little ink is fine until day 4. After that, call.' }, { name: 'Itching', from: 5, to: 16, much: 0.6, after: 'Do not scratch. If it is still there, come by.' }, { name: 'Peeling', from: 6, to: 20, much: 0.8 }, { name: 'Dull colour', from: 12, to: 32, much: 0.45 }], WAIT: HealingBan[] = [{ name: 'Gym and sweat', until: 7 }, { name: 'Swimming and baths', until: 21 }, { name: 'Sun on it', until: 32 }];
export function FreshTattoo() { return <div style={box}><HealingDays done={new Date(2026, 11, 22)} today={now} signs={TATTOO} bans={WAIT} healed={[26, 34]} warnings={['Red lines that spread away from it', 'Yellow or green fluid, or a bad smell', 'Fever, or it hurts more than yesterday']} call={{ name: 'Nadia Haddad', phone: '+961 1 555 0142', note: 'Every day until 10 in the evening. At night, the hospital.' }} locale="en-GB" /></div>; }
```

## Ingredient list (`ingredient-list`)

What is in it, what each thing does, and a clear mark on what you would rather not have. The line from the back of the pack, where the more there is of a thing, the bigger it stands.. On a phone: Tap a word and it opens where it stands. The text goes on below it.

Do: Paste the line from the pack. About a hundred of the most common names are known already. Keep `avoid` with the person, so that the answer stands on top of every product. `know` for your own names. A name we do not know is shown as unknown.
Avoid: The word safe. It says what is in the pot, and what the person does not want. No more. Food. Allergens in food have their own rules.

**IngredientList** What is in it, written as on the back of the pack. The more there is of a thing, the bigger it stands, and what you would rather not have is ringed.
- `ingredients`: `string \| (string \| Ingredient)[]`. The line from the back of the pack, or a list, in the order of the pack.
- `avoid?`: `string[]`. Families, or single names such as "Linalool".
- `defaultAvoid?`: `string[]`, default `[]`
- `onAvoidChange?`: `(avoid: string[]) => void`
- `choices?`: `AvoidFamily[]`, default `FAMILIES`
- `know?`: `Record<string, IngredientEntry>`. Everyday words for names we do not know, or better words for those we do.
- `under?`: `string`
- `locale?`: `string`
- `words?`: `Partial<IngredientWords>`

```tsx
const box = { maxWidth: 620, margin: '0 auto' };
const CREAM = 'Aqua (Water), Glycerin, Butyrospermum Parkii Butter, Caprylic/Capric Triglyceride, Cetearyl Alcohol, Niacinamide, Glyceryl Stearate, Squalane, Panthenol, Avena Sativa Kernel Flour, 1,2-Hexanediol, Phenoxyethanol, Xanthan Gum, Sodium Hyaluronate, Tocopherol, Parfum, Linalool, Citral, Citric Acid.';
export function ADayCream() { return <IngredientList style={box} ingredients={CREAM} defaultAvoid={['perfume']} locale="en-GB" />; }
```

## Routine steps (`routine-steps`)

What you put on, in order, morning and evening, with the time each thing needs. The room between two bottles is the time you wait, and it closes as the time runs.. On a phone: Pull the bottle up and off the shelf when you have used it. Its wet ring stays behind. One button does the same.

Do: Skin, hair, shaving, make-up: anything with an order and a pause in it. `days` for things that are not for every day. The shelf says when they come back. `left` when you know how full it is. People see what runs out.
Avoid: Medicine. Use Dose day, which records late and missed doses. Promises about what a product will do.

**RoutineSteps** Your products on a shelf, in order. You take the first one off when you have used it, and the next one comes to the front when the skin is ready for it.
- `items`: `RoutineItem[]`. In the order they are used.
- `time?`: `'morning' \| 'evening'`
- `defaultTime?`: `'morning' \| 'evening'`, default `'morning'`
- `onTimeChange?`: `(time: RoutineTime) => void`
- `today?`: `Date`
- `used?`: `RoutineUse[]`
- `defaultUsed?`: `RoutineUse[]`, default `[]`
- `onUsedChange?`: `(used: RoutineUse[]) => void`
- `onDone?`: `(time: RoutineTime) => void`
- `onAdd?`: `() => void`
- `view?`: `Partial<Record<RoutineTime, string>>`. Pictures of outside. When everything is used, the light opens until you see them.
- `finished?`: `React.ReactNode`
- `locale?`: `string`
- `words?`: `Partial<RoutineWords>`

**RoutineBottle** One product as it stands on a shelf. You can see how much is left in it.
- `form`: `'jar' \| 'bottle' \| 'pump' \| 'dropper' \| 'tube' \| 'spray' \| 'stick'`
- `color?`: `string`
- `left?`: `number`, default `1`
- `mark?`: `string`, default `''`

```tsx
const SAT = new Date(2026, 11, 26), box = { maxWidth: 560, margin: '0 auto' };
const INES: RoutineItem[] = [
  { id: 'wash', name: 'Oat cleanser', form: 'bottle', color: '#d9b98a', mark: 'Oat', amount: { count: 2, of: 'pumps' }, how: 'Lukewarm water, half a minute.', left: .7 },
  { id: 'c', name: 'Vitamin C', form: 'dropper', color: '#e08a2c', mark: 'C', when: 'morning', amount: { count: 4, of: 'drops' }, how: 'Press it in, do not rub.', wait: 60, left: .45 },
  { id: 'acid', name: 'Fruit acid', form: 'spray', color: '#b9cf86', mark: 'pH4', when: 'evening', days: [2, 5], amount: { count: 3, of: 'sprays' }, wait: 600, left: .8 },
  { id: 'rose', name: 'Rose water', form: 'spray', color: '#d98a94', mark: 'Rose', when: 'evening', amount: { count: 3, of: 'sprays' }, how: 'From an arm away.', wait: 30, left: .55 },
  { id: 'cream', name: 'Grey cream', form: 'jar', color: '#9aa9a0', mark: 'Day', when: 'morning', amount: { count: 1, of: 'pea' }, how: 'Neck too.', wait: 120, left: .3 },
  { id: 'night', name: 'Night balm', form: 'jar', color: '#6d5a86', mark: 'Night', when: 'evening', amount: { count: 1, of: 'coin' }, how: 'Warm it between your hands.', left: .62 },
  { id: 'sun', name: 'Sunscreen', form: 'tube', color: '#f0c33c', mark: '50', when: 'morning', amount: { count: 2, of: 'fingers' }, how: 'Face, ears and neck.', left: .85 },
];
export function InesOnSaturday() { return <RoutineSteps style={box} items={INES} today={SAT} locale="en-GB" />; }
```

## Shade match (`shade-match`)

Finds the skin tone that is yours, by eye, and then what goes with it. One smear holds every tone. Where it vanishes into your skin, that is your shade.. On a phone: Wipe along the smear with a finger. The ring you hold shows one tone alone, and it looks empty when it is right. One press takes a photo of your own skin.

Do: Skin tints, concealers, powder, tights, plasters, wigs: anything sold in skin tones. Give `photo` or let people take one. The picture never leaves the device. Set `skin` only when you know the colour. The part can then say by itself when a tone has vanished. Name shades with numbers. One end of the range should not get prettier names than the other.
Avoid: A promise that a screen is exact. Offer a sample. Picking for people by camera alone. The words "normal", "nude" or "natural" for one tone.

**ShadeMatch** Every skin tone in one smear, on your own skin. The place where you cannot see the smear is your shade.
- `skin?`: `string`. The skin it all lies on, as a hex colour, when you know it. The part can then say when a tone has vanished.
- `photo?`: `string`
- `ownPhoto?`: `boolean`, default `true`
- `value?`: `SkinTone`
- `defaultValue?`: `SkinTone`
- `onValueChange?`: `(tone: SkinTone) => void`
- `steps?`: `number`, default `40`
- `onMatch?`: `(tone: SkinTone & { color: string }) => void`. The person says that the rings are empty.
- `products?`: `ShadeProduct[]`, default `[]`. What you make. For each one the part finds the shade that goes with this skin, and says so when there is none.
- `onPick?`: `(product: ShadeProduct, shade: ShadeColor, on: boolean) => void`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `words?`: `Partial<ShadeMatchWords>`

```tsx
const box = { maxWidth: 560, margin: '0 auto' }, all = (list: [number, number][], steps = 40) => list.map(([d, u]) => ({ name: `${d} ${['rosy', 'balanced', 'golden', 'olive'][u]}`, color: toneColor(d, u, steps) }));
const MADE: ShadeProduct[] = [
  { id: 'tint', name: 'Skin tint', job: 'vanish', price: 29, note: '30 ml', shades: FULL },
  { id: 'cheek', name: 'Cheek balm', job: 'show', price: 19, note: '8 g', shades: [{ name: 'Fig', color: '#7d2a40' }, { name: 'Quince', color: '#d9695a' }, { name: 'Peony', color: '#e88a94' }, { name: 'Brick', color: '#a03a2a' }] },
  { id: 'lip', name: 'Lip colour', job: 'show', price: 17, note: '3 g', shades: [{ name: 'Plum', color: '#571a33' }, { name: 'Poppy', color: '#c02a26' }, { name: 'Rosehip', color: '#b5463f' }] },
];
const PEOPLE = [toneColor(12, 2), toneColor(30, 3), toneColor(5, 1), toneColor(22, 0.5), toneColor(38, 0), toneColor(17, 3)];
export function YourShade() {
  const [i, next] = React.useState(0);
  return <div style={box}><ShadeMatch key={i} skin={PEOPLE[i % PEOPLE.length]} products={MADE} onPick={() => {}} locale="en-IE" defaultValue={{ depth: 21, under: 1 }} /><Button variant="link" style={{ marginTop: 14 }} onClick={() => next(i + 1)}>Try it on someone else</Button></div>;
}
```
