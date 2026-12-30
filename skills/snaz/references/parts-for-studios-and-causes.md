# For studios and causes

## Before and after (`before-after`)

One picture, cut into its own history. Not only two pictures: every stage gets a strip, and its own cut to pull.. On a phone: Pull a cut with your thumb. The page still scrolls up and down.

Do: Renovation, hair, retouching, a redesign, a harbour over a hundred years. Pictures taken from the same spot.
Avoid: More than five stages. Use `Steps`. Two pictures that do not line up.

**BeforeAfter** One picture, cut into its own history. Every stage has a strip. Pull a cut to give it more room, and tap a strip to see it whole.
- `stages`: `BeforeAfterStage[]`. Two to five pictures of the same thing, oldest first.
- `value?`: `number[]`
- `defaultValue?`: `number[]`
- `onValueChange?`: `(v: number[]) => void`
- `label?`: `string`, default `'Before and after'`
- `ratio?`: `number`, default `3 / 2`
- `lean?`: `number`, default `22`

```tsx
const room = (filter: string) => <img src="./photos/room.jpg" alt="" style={{ filter }} />;
export function ThreeStages() { return <BeforeAfter style={{ maxWidth: 860 }} label="The flat in Nygata" stages={[{ id: 'a', label: '1974', media: room('grayscale(1) contrast(.86) brightness(1.06)') }, { id: 'b', label: 'June', media: room('sepia(.75) saturate(.7) brightness(.9)') }, { id: 'c', label: 'Today', media: room('none') }]} />; }
```

## Give amount (`give-amount`)

Shows what every amount does, before anyone gives it. The amount is a block, cut into exactly what it pays for. Pull its edge to give more.. On a phone: The block stands upright, and you pull its lower edge down.

Do: Donations, gift cards, tips with a purpose, saving plans. Real costs. If a meal is €6.40, write 6.4.
Avoid: Pictures of suffering next to it. Choosing every month for people. Once is the default.

**GiveAmount** Shows what an amount does by cutting it into the things it pays for. Pull its edge to give more.
- `things`: `GiveThing[]`. What the money becomes. The dearest is filled first, like giving change.
- `value?`: `number`
- `defaultValue?`: `number`, default `35`
- `onValueChange?`: `(v: number) => void`
- `amounts?`: `number[]`, default `[10, 35, 80, 150]`
- `min?`: `number`, default `5`
- `max?`: `number`, default `400`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `often?`: `'once' \| 'month'`
- `defaultOften?`: `'once' \| 'month'`, default `'once'`
- `onOftenChange?`: `(o: GiveOften) => void`
- `single?`: `boolean`, default `false`
- `onGive?`: `(v: number, often: GiveOften) => void`
- `footnote?`: `React.ReactNode`
- `words?`: `Partial<{ amount: string; once: string; month: string; give: (sum: string, often: GiveOften) => string; toward: (thing: string) => string; low: (sum: string) => string; becomes:...`

```tsx
const THINGS = [{ id: 'meal', cost: 6, one: 'hot meal', many: 'hot meals', icon: <Soup /> }, { id: 'blanket', cost: 22, one: 'dry blanket', many: 'dry blankets', icon: <Blanket /> }, { id: 'night', cost: 58, one: 'night indoors', many: 'nights indoors', icon: <BedDouble /> }];
export function ToTheShelter() { return <GiveAmount things={THINGS} defaultValue={95} style={{ maxWidth: 860 }} footnote="91 cents of every euro reach the shelter. The rest pays Mari, who answers the phone." />; }
```

## Inquiry (`inquiry`)

A brief as a conversation. At the end there is a real letter to read once and send. You answer short questions, and your answers write the letter.. On a phone: The letter grows at the top, the question stays near the thumb.

Do: Studios, builders, caterers, photographers: anyone who gets the same vague e-mail every day. Five to seven questions. `skip` for anything about money.
Avoid: Log in and payment. Questions whose answer does not end up in the letter.

**Inquiry** One question at a time, and every answer writes a line of the letter you are about to send.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `steps`: `InquiryStep[]`
- `letter`: `string`
- `onSend?`: `(answers: Record<string, string>, letter: string) => void \| Promise<void>`
- `sent?`: `React.ReactNode`
- `defaultAnswers?`: `Record<string, string>`, default `{}`
- `locale?`: `string`
- `words?`: `Partial<Record<'next' \| 'back' \| 'skip' \| 'send' \| 'sending' \| 'done' \| 'ready' \| 'check' \| 'change' \| 'own' \| 'mail' \| 'failed', string>>`

```tsx
export const INQUIRY = { letter: 'Hello Vann, we are {who}. We need {what}. It should be ready {when}. We have {money} for it. Write to me at {mail} and I will send the rest.', steps: [{ id: 'who', ask: 'Who are you?', placeholder: 'a bakery in Bergen' }, { id: 'what', ask: 'What do you need?', hint: 'Take as many as you like.', kind: 'many' as const, options: ['a name', 'a website', 'signs', 'packaging', 'a film'], own: true }, { id: 'when', ask: 'When?', kind: 'one' as const, options: ['as soon as you can', 'before the summer', 'this year', 'when it is good'] }, { id: 'money', ask: 'How much have you put aside?', hint: 'A range helps us to say no early, if we have to.', kind: 'one' as const, options: ['less than €5,000', '€5,000 to €15,000', '€15,000 to €40,000', 'more than €40,000'], skip: 'no idea yet what to put aside' }, { id: 'mail', ask: 'Where can we write to you?', kind: 'email' as const, placeholder: 'name@bakery.no' }] };
export function ToAStudio() { return <Inquiry {...INQUIRY} onSend={() => new Promise(r => setTimeout(r, 900))} sent="Thank you. Liv reads every letter herself and answers by Tuesday." style={{ maxWidth: 1000 }} />; }
```

## Work wall (`work-wall`)

All your work on one endless wall that people throw around. Throw the wall and it steps back. It always stops with one piece right in front of you.. On a phone: One thumb throws it. The piece in front is two thirds of the screen wide.

Do: Portfolios, photo work, interiors, menus with pictures. `whole` when it is the entire page. `onOpen` gives you the element, so the piece can grow into the next page.
Avoid: Things people compare or search. Use `Gallery` or a `Table`. Fewer than five pieces.

**WorkWall** All your work on one endless wall. You throw it, it steps back to show more, and it always stops with one piece square in front of you.
- `items`: `WorkPiece[]`
- `label?`: `string`, default `'Work'`
- `whole?`: `boolean`, default `false`
- `onOpen?`: `(item: WorkPiece, el: HTMLElement \| null) => void`
- `start?`: `string`. The piece that is in front first.
- `column?`: `number`
- `openLabel?`: `string`, default `'Open'`
- `count?`: `(at: number, all: number) => string`, default `(a, n) => `${a} of ${n}``

```tsx
export const WORK: WorkPiece[] = [p('chair', 'Nilsen chairs', 'Catalogue and shop, 2026', .8, 'chair'), p('lake', 'Hestøy bridge', 'Signs for 4 kilometres of road, 2026', 1.5, 'lake'), p('citrus', 'Sitron', 'A bar with one fruit, 2025', 1, 'citrus'), p('stage', 'Night school', 'Posters for eleven concerts, 2025', .72, 'stage'), p('bottle', 'Fjord water', 'A bottle that stands on its head, 2025', .75, 'bottle'), p('dunes', 'Sand and co.', 'Film titles, 2024', 1.6, 'dunes'), p('cactus', 'Plant doctor', 'An app that listens to leaves, 2024', .9, 'cactus'), p('coffee', 'Kaffe 07', 'Cups, van, menu, 2023', 1.2, 'coffee'), p('speaker', 'Loud', 'A box for a speaker, 2023', 1, 'speaker')];
export function Wall() { return <WorkWall items={WORK} onOpen={() => {}} />; }
```
