# For workflows and ai builders

## Change only (`change-only`)

Touch one thing and it comes loose. Everything else goes under glass while an AI changes only that. The hole in the glass moves to what you touch.. On a phone: Tap a piece to loosen it, tap another and the hole goes there. What moved without being asked wears a mark: tap it to put it back.

Do: App and website builders, documents, spreadsheets, pictures, slides: wherever an AI changes something that was already good. `along` for pieces that belong together, like the same button in two places. `promises` with your own tests. A change that breaks one goes back by itself. Give back all pieces from `onAsk`, also those that should not have moved. That is how it finds them.
Avoid: Showing differences in code. That is `diff-view`. Values an AI filled into a form. That is `pencil`.

**ChangePiece** Goes around one piece of the content. Outside a `ChangeOnly` it is only a box.
- `id`: `string`

**ChangeOnly** Touch one thing and it comes loose, while everything else goes under glass. What moved without being asked is marked, and can be put back by itself.
- `pieces`: `ChangeOnlyPiece[]`. What can be changed on its own. Each has a `ChangePiece` with the same id in the content.
- `value?`: `V`
- `defaultValue?`: `V`
- `onChange?`: `(value: V) => void`
- `onAsk`: `(wish: string, about: { loose: string; along: string[]; value: V }) => Promise<V>`. Asks your model. Give back all pieces as they should be now. Pieces that moved without being asked are found and shown.
- `promises?`: `ChangeOnlyPromise[]`, default `[]`. What must still hold after every change. When one breaks, the change goes back by itself.
- `defaultLoose?`: `string`
- `onLoose?`: `(id: string \| null) => void`
- `children`: `(value: V) => React.ReactNode`
- `locale?`: `string`
- `words?`: `Partial<ChangeOnlyWords>`

## Dry run (`dry-run`)

Before you press: how many, compared with other times, real ones before and after, and what cannot come back. The crowd is drawn at its true size. Pull its edge in, and the button gets lighter.. On a phone: Pull the edge of the crowd with a thumb to start with fewer. Swipe the letter to read the next person’s. A number far from normal has to be held down.

Do: Sending, deleting, paying and changing prices, for many at once. What an agent wants to do, before it may. Give all the real ones you have. It picks those that teach something, and finds names that were not filled in. `past` with the sizes of other times, so an ordinary day stays one press.
Avoid: One small thing that can be undone. Do it and offer undo. Permission for one single act in a chat. That is `approval`.

**DryRun** Shows what is going to happen before it does: how many, compared with other times, real ones before and after, and what cannot come back.
- `count`: `number`. Everybody and everything this would touch.
- `what`: `(n: string, count: number) => string`
- `go`: `(n: string, count: number) => string`
- `past?`: `number[]`. How many it was the other times. A number unlike these makes the button heavier.
- `ones?`: `DryRunOne[]`, default `[]`
- `most?`: `number`, default `5`
- `effects?`: `DryRunEffect[]`, default `[]`. What happens, and whether it can come back.
- `title?`: `React.ReactNode`
- `fewer?`: `boolean`, default `true`. Whether it may also be done for only some of them. Then the edge of the crowd can be pulled in.
- `amount?`: `number`
- `onAmountChange?`: `(count: number) => void`
- `onRun`: `(count: number) => Promise<unknown> \| void`. Does it. Return a promise, and it says done only when that has worked.
- `onCancel?`: `() => void`
- `format?`: `(n: number) => string`. How to write `before` and `after` when they are numbers.
- `locale?`: `string`
- `words?`: `Partial<DryRunWords>`

```tsx
const box = { maxWidth: 940, margin: '0 auto' }, wait = () => new Promise<void>(r => setTimeout(r, 1100));
const letter = (name: string, place: string, day: string) => `Dear ${name},\n\nthe water in ${place} will be off on ${day} from 9:00 until about 13:00, because we are laying a new pipe.\n\nPlease fill a few bottles the evening before.\n\nEllen Achterberg\nWater office`;
const HOMES: DryRunOne[] = [['Femke de Wit', 'Lindelaan', 'Tuesday 5 January'], ['Mehmet Aydın', 'Kade', 'Wednesday 6 January'], ['', 'Molenstraat', 'Tuesday 5 January'], ['Grace Osei', 'Lindelaan', 'Tuesday 5 January'], ['Willem and Truus van den Heuvel-Oosterbeek', 'Oude Haven', 'Thursday 7 January'], ['Ana Lucía Paredes', 'Kade', 'Wednesday 6 January']].map(([n, p, d], i) => ({ id: `h${i}`, name: n || `the family at ${p} 14`, message: letter(n!, p!, d!) }));
export function WaterLetter() { return <div style={box}><DryRun title="Water office, letter by email" count={18204} past={[212, 180, 340, 96, 212]} ones={HOMES} what={(n, c) => c === 1 ? '1 home gets this letter' : `${n} homes get this letter`} go={(n, c) => `Send to ${n} ${c === 1 ? 'home' : 'homes'}`} effects={[{ back: 'no', text: 'The letters. Once sent, they are read.' }, { back: 'no', text: '3,120 people also get a text message at once.' }, { back: 'yes', text: 'The notice on the website', until: 'at any time' }]} onRun={wait} onCancel={() => {}} locale="en-GB" /></div>; }
```

## Run through (`run-through`)

One run of an automation, or a whole day, drawn with one line for each thing that went through. Where lines end, something was lost, even when nothing broke.. On a phone: Slide a finger across the lines to follow one order through every step. Pull the clip on the edge to the step where it should start again.

Do: Every automation that runs while nobody is looking. Give `past` runs, and it knows what normally comes through on a Monday. Mark a step with `once` when it sends, charges or books, so nobody gets it twice. `start` for the step where the wrong value began, which is often earlier than the step that stopped.
Avoid: Building the automation. That is `flow-builder`. Where the time went. That is `trace-view`. Visitors in a shop who buy or leave. That is `funnel-chart`.

**RunThrough** One run or a whole day, drawn with one line for each thing that went through. Where lines end, something was lost, also when nothing broke.
- `steps`: `RunThroughStep[]`
- `items?`: `RunThroughItem[]`
- `came?`: `number`
- `title?`: `React.ReactNode`. "Run 4,812, Saturday 06:00".
- `date?`: `string \| Date`
- `past?`: `RunThroughPast[]`
- `onAgain?`: `(what: RunThroughRestart) => Promise<unknown> \| void`. Runs again from a step. Without it there is only looking. Return a promise and it says so when that has worked.
- `start?`: `string`. The step to begin at. Give the one where it really went wrong: often that is earlier than where things stopped.
- `onFollow?`: `(item: RunThroughItem \| null) => void`
- `locale?`: `string`
- `words?`: `Partial<RunThroughWords>`

## Source check (`source-check`)

What an AI wrote stands beside the paper, page or call it came from, tied to the exact words. What was used goes quiet. What nobody wrote about stays lit.. On a phone: The original stays at the top and slides to the spot. The button under your thumb goes from one doubtful spot to the next.

Do: Doctors’ notes, contracts, invoices, recruiting, translation: wherever somebody signs what a machine wrote. Give every value the exact words it was read from. It compares the figures by itself. `rule` for a check of your own, like a sum that does not add up. `matters` on a line that must not be missed, like an allergy.
Avoid: A list of links under a chat answer. That is `sources`. Form fields filled in by an AI. That is `pencil`. Reading a contract with nothing written about it. That is `clause-reader`.

**SourceCheck** What an AI wrote beside where it came from. Everything it used goes quiet, so what was left out stays lit.
- `source`: `SourceCheckBlock[]`. The paper, page or call, cut into paragraphs, lines or sentences spoken.
- `claims`: `SourceCheckClaim[]`
- `sourceTitle?`: `React.ReactNode`. Names the two sides: "Lease, 14 pages" and "In short".
- `title?`: `React.ReactNode`
- `answers?`: `Record<string, SourceCheckAnswer>`. What was decided so far, by claim or by the spot nobody used.
- `defaultAnswers?`: `Record<string, SourceCheckAnswer>`, default `{}`
- `onAnswersChange?`: `(answers: Record<string, SourceCheckAnswer>) => void`
- `onSign?`: `(result: SourceCheckResult) => Promise<unknown> \| void`. Without it there is no button to sign. It can be pressed when every doubtful spot was looked at, and only those.
- `locale?`: `string`
- `words?`: `Partial<SourceCheckWords>`
