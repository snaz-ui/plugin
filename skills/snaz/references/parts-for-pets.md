# For pets

## Bowl fill (`bowl-fill`)

How much food, for this animal and this meal, poured until the line. Hold the bag and it leans over, the food falls into a real heap, and somebody behind the bowl watches every piece.. On a phone: Hold the bag with a thumb. Pull down and more falls. It gets slower by itself near the line.

Do: Feeding plans, food shops, kennels and families where two people feed the same dog. Copy the table from the bag into `bag`, or put in `serving` and `by` when a vet decided. The part always says whose number it is. Put treats into `fed` as well. They come off the next meal.
Avoid: Working out how much an animal should eat. If the bag has no line for it, this says so and asks for the vet.

**BowlFill** A bowl with a line in it. Hold the bag, and the food falls until the line, while somebody watches very closely.
- `name`: `string`
- `look`: `PetLook`
- `weight?`: `number`
- `age?`: `number`
- `bag?`: `{ name: string; rows: readonly BagRow[]; /** "kg" or "lb". */ weightUnit?: string }`. The table from the bag, copied as it stands. The part finds the line for this weight and age, and never works one out.
- `serving?`: `number`. One meal, when a vet or a person decided it. Goes before the bag.
- `by?`: `string`
- `day?`: `number`
- `meals?`: `number`, default `2`
- `fed?`: `readonly PetMeal[]`, default `[]`. What was given since this morning, treats as well. It comes off what is left.
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(amount: number) => void`
- `onGive?`: `(amount: number) => void \| Promise<unknown>`
- `food?`: `'dry' \| 'wet' \| 'hay' \| 'flakes'`, default `look.kind === 'fish' ? 'flakes' : look.kind === 'horse' ? 'hay' : 'dry'`
- `unit?`: `string`, default `'g'`
- `unitWords?`: `[one: string, more: string]`
- `step?`: `number`
- `locale?`: `string`
- `words?`: `Partial<BowlWords>`

```tsx
const FJORD: BagRow[] = [{ from: 2, to: 4, amount: 60 }, { from: 4, to: 8, amount: 100 }, { from: 8, to: 12, amount: 150 }, { from: 12, to: 18, amount: 205 }];
function useDay(start: PetMeal[]) { const [fed, set] = React.useState(start); return { fed, onGive: async (amount: number) => { await pause(600); set(f => [...f, { id: String(f.length), amount, at: '18:04', who: 'you' }]); } }; }
export function Dinner() { const day = useDay([{ id: 'a', at: '07:10', amount: 75, who: 'Jonas' }, { id: 'b', at: '15:30', amount: 12, who: 'Asha', what: 'Treats' }]); return <BowlFill style={{ marginInline: 'auto' }} locale="en-GB" name="Momo" look={{ kind: 'dog', coat: '#8c4a26', second: '#d99a5b', ears: 'hang', legs: 0, long: 0.9, nose: 0.8 }} weight={10.4} bag={{ name: 'Fjord Adult', rows: FJORD }} {...day} />; }
```

## Pet figure (`pet-figure`)

An animal drawn from what makes it itself: its kind, coat, ears and legs. Nobody has to look at a grey circle until the photo is there. You say how long, how high and which ears, and it is your dog.. On a phone: Drawn, not a picture, so it is sharp at any size and weighs next to nothing.

Do: Where a photo of the animal is still missing. Several animals on one floor. With `perCm` they keep their true size beside each other. Dogs, cats, rabbits, horses and fish, standing, sitting, asleep or looking over an edge.
Avoid: Telling breeds apart. It is a likeness, not a drawing from a breed book.

**PetFigure** An animal cut from a few flat pieces: long or short, high or low, with its own ears and coat. For everybody who has not added a photo yet.
- `look`: `PetLook`. What makes this animal look like itself: its kind, coat, ears, legs.
- `pose?`: `'sleep' \| 'peek' \| 'stand' \| 'sit'`, default `'stand'`
- `perCm?`: `number`. Pixels for one centimetre of the real animal, so several on one floor keep their true size. Left out, it fills the width it gets.
- `flip?`: `boolean`. Looks to the left.
- `wag?`: `boolean`
- `alert?`: `boolean`
- `label?`: `string`

**PetPrint** The print this kind of animal leaves. A fish leaves rings.
- `kind`: `'dog' \| 'cat' \| 'rabbit' \| 'horse' \| 'fish'`

## Pet pass (`pet-pass`)

A passport for an animal: who it is, its chip, its jabs, and which of them are still good on the day you travel. Pull the ribbon to the day of your trip, and what has run out by then peels off the page.. On a phone: Lies open like a passport at a border, one page above the other. The ribbon hangs at the bottom, where your thumb is.

Do: Vets, kennels, ferries and anybody who looks after animals. Dogs, cats, rabbits, horses and fish. The print and the drawing change with the kind. Set `remembered` when an animal has died. Everything that asks for something goes, and the pages stay.
Avoid: Working out when a jab is due. The dates come from the vet, and the part only shows them.

**PetPass** A passport whose jabs are stickers. Pull the ribbon to the day of your trip, and what has run out by then comes off the page.
- `name`: `string`
- `look`: `PetLook`
- `photo?`: `string`
- `focus?`: `string`, default `'50% 40%'`
- `breed?`: `string`. "Dachshund, she".
- `born?`: `string`
- `chip?`: `string`
- `numbers?`: `{ label: string; value: string }[]`, default `[]`
- `jabs`: `readonly PetJab[]`. Every date comes from the vet. This part never works one out.
- `plans?`: `readonly { on: string; label: string }[]`, default `[]`. Days somebody has something planned: a ferry, a kennel, a show.
- `day?`: `string`. The chosen day.
- `defaultDay?`: `string`
- `onDayChange?`: `(day: string) => void`
- `today?`: `string`
- `ahead?`: `number`, default `14`
- `remembered?`: `string`. The day it died. Nothing is due any more, and nothing asks for anything.
- `action?`: `(out: PetJab[], day: string) => React.ReactNode`. What to offer on the chosen day, under the sentence. You get the jabs that have run out by then.
- `locale?`: `string`
- `words?`: `Partial<PetPassWords>`

```tsx
const MOMO: PetLook = { kind: 'dog', coat: '#8c4a26', second: '#d99a5b', ears: 'hang', legs: 0, long: 0.9, nose: 0.8 };
const JABS: PetJab[] = [
  { id: 'r', name: 'Rabies', given: '2026-03-03', until: '2027-03-02', by: 'Dr Noor Adeyemi', batch: 'R4471' }, { id: 'd', name: 'Distemper and parvo', given: '2024-09-12', until: '2027-09-11', by: 'Dr Noor Adeyemi', batch: 'DP108' },
  { id: 'l', name: 'Leptospirosis', given: '2026-01-20', until: '2027-01-19', by: 'Dr Emil Brandt', batch: 'L4-2207' }, { id: 'k', name: 'Kennel cough', given: '2026-05-30', until: '2027-05-29', by: 'Dr Emil Brandt' },
];
export function Momo() { return <PetPass style={{ maxWidth: 860, marginInline: 'auto' }} locale="en-GB" today="2026-12-26" name="Momo" look={MOMO} breed="Dachshund, she" born="2018-05-04" chip="528210004471902" jabs={JABS} plans={[{ on: '2027-04-09', label: 'Ferry to Santander' }]} action={out => out.length ? <Button size="sm">Ask for a time</Button> : null} />; }
```

## Sitter notes (`sitter-notes`)

What an animal does and what it means by it, for whoever looks after it. Every picture is cut across. Press it, the halves come apart, and what she means lies in between.. On a phone: One picture under the other, the whole picture is the button. What must never happen stands above, and nobody has to press for it.

Do: Sitters, kennels, neighbours and children. Write `means` in the voice of the animal. People remember it. Put everything dangerous into `never`. It stays in sight.
Avoid: Medicine. Use Dose day, which writes amounts so that they cannot be misread.

**SitterNotes** A phrase book for one animal. Every picture is cut across, and what she means lies between the halves.
- `name`: `string`
- `look`: `PetLook`
- `notes`: `readonly SitterNote[]`
- `never?`: `readonly string[]`, default `[]`
- `call?`: `readonly SitterCall[]`, default `[]`
- `read?`: `string[]`. Ids of the notes that were opened.
- `defaultRead?`: `string[]`
- `onReadChange?`: `(ids: string[]) => void`
- `open?`: `string \| null`
- `defaultOpen?`: `string \| null`, default `null`
- `onOpenChange?`: `(id: string \| null) => void`
- `children?`: `React.ReactNode`. Stands behind the last note: a button to add one.
- `words?`: `Partial<SitterWords>`

```tsx
const MOMO: SitterNote[] = [
  { id: 'door', does: 'Sits by the door and says nothing', means: '“I have to go out.”', then: 'You have about two minutes. The lead hangs left of the coats, the bags are in the blue one.', pose: 'sit', when: 'Around seven, and after dinner' },
  { id: 'stairs', does: 'Stands at the stairs and looks at you', means: '“Carry me.”', then: 'One hand under the chest, one under the back. Long dogs must not jump down stairs.', pose: 'stand', wag: true },
  { id: 'flat', does: 'Lies flat and sighs', means: '“Nothing. This is my face.”', then: 'She does this forty times a day.', pose: 'sleep' },
  { id: 'bark', does: 'Barks at the washing machine', means: '“It started it.”', then: 'Close the kitchen door while it spins.', pose: 'stand', when: 'Only at 1,400 turns' },
];
export function MomoSays() { return <div style={{ maxWidth: 760, marginInline: 'auto' }}><SitterNotes name="Momo" look={{ kind: 'dog', coat: '#8c4a26', second: '#d99a5b', ears: 'hang', legs: 0, long: 0.9, nose: 0.8 }} notes={MOMO} defaultOpen="door" defaultRead={['door']} never={['Grapes, raisins, onions, chocolate', 'Off the lead near Mill Lane']} call={[{ name: 'Dr Noor Adeyemi', phone: '020 7946 0142', note: 'Day and night' }]} /></div>; }
```

## Walk track (`walk-track`)

A walk as a trail of prints and smells, with everything that happened on the way. Put your finger on the trail, and a round nose shows close up where she went and what she smelled.. On a phone: The nose stands above your thumb, so you see what is under it. Tap a place, or pull the nose along.

Do: Dog walks, rides, and cats with a collar that tells where they were. Give `you` as well when the animal has its own tracker: your way is straight, hers is not. `walkFrom` turns latitude and longitude into metres. The ground is drawn from what you give in `land`, so nothing is fetched.
Avoid: Finding the way to an address. Use a map.

**WalkTrack** A walk the way the animal remembers it: as a trail of prints and smells. Slide along it, and a round nose shows close up what was there.
- `track`: `readonly WalkPoint[]`. The way the animal went, from its collar, or from your phone.
- `you?`: `readonly WalkPoint[]`
- `name`: `string`
- `kind?`: `'dog' \| 'cat' \| 'rabbit' \| 'horse' \| 'fish'`, default `'dog'`
- `stops?`: `readonly WalkStop[]`, default `[]`
- `land?`: `readonly WalkLand[]`, default `[]`
- `free?`: `readonly (readonly [number, number])[]`
- `at?`: `number`. The moment you look at, in seconds.
- `defaultAt?`: `number`
- `onAtChange?`: `(at: number) => void`
- `live?`: `boolean`
- `started?`: `string`. When it began, "2026-12-26T10:05". Shows the clock instead of minutes.
- `unit?`: `'km' \| 'mi'`, default `'km'`
- `ratio?`: `number`
- `locale?`: `string`
- `words?`: `Partial<WalkWords>`

```tsx
export function stroll(places: [number, number, rest?: number][], pace: number, sway: (t: number) => number): { you: WalkPoint[]; pet: WalkPoint[] } {
  const you: WalkPoint[] = []; let t = 0; const n = places.length, at = (i: number) => places[Math.min(n - 1, Math.max(0, i))]!;
  for (let i = 0; i < n - 1; i++) { const [a, b, c, d] = [at(i - 1), at(i), at(i + 1), at(i + 2)], steps = Math.max(4, Math.round(Math.hypot(c[0] - b[0], c[1] - b[1]) / 7)); if (b[2]) { you.push({ x: b[0], y: b[1], at: t }); t += b[2]; } for (let s = 0; s < steps; s++) { const f = s / steps, q = (j: 0 | 1) => 0.5 * (2 * b[j] + (c[j] - a[j]) * f + (2 * a[j] - 5 * b[j] + 4 * c[j] - d[j]) * f * f + (3 * b[j] - a[j] - 3 * c[j] + d[j]) * f ** 3), x = q(0), y = q(1), l = you.at(-1); if (l) t += Math.hypot(x - l.x, y - l.y) / pace; you.push({ x, y, at: t }); } }
  const pet = you.map((p, i) => { const b = you[i + 1] ?? p, a = you[i - 1] ?? p, l = Math.hypot(b.x - a.x, b.y - a.y) || 1, m = sway(p.at), s = Math.sin(p.at / 13) * m + Math.sin(p.at / 5.2 + 1) * m * 0.45, f = Math.cos(p.at / 8.3) * m * 0.7; return { x: p.x - ((b.y - a.y) / l) * s + ((b.x - a.x) / l) * f, y: p.y + ((b.x - a.x) / l) * s + ((b.y - a.y) / l) * f, at: p.at }; });
  return { you, pet };
}
```
