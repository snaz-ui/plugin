# For public service and law

## Case status (`case-status`)

Whose turn it is, since when, and how long it usually takes. Two sides, like a court. You can see who had it, and for how many days.. On a phone: The answer to "is it with me?" is the first line. The rest is there when you scroll.

Do: Permits, claims, refunds, visas, court cases, support: anything that goes back and forth. `usual` for each turn, so people know if they should worry. Put the one thing that is needed inside, as a button.
Avoid: "In progress". Say who has it. Hiding that you are late. It says so by itself.

**CaseStatus** Who is holding it, and for how long. The piece on your side is time you used; the pieces on the other side are time they used.
- `turns`: `CaseTurn[]`
- `them`: `string`
- `now?`: `Date \| string`, default `new Date()`
- `ended?`: `{ on: Date \| string; title: React.ReactNode; tone?: 'good' \| 'bad' \| 'neutral' }`
- `children?`: `React.ReactNode`. What is needed from you, or what you can do while you wait.
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const turns: CaseTurn[] = [
  { side: 'you', title: 'You sent the form', from: '2026-12-02' }, { side: 'them', title: 'First look', from: '2026-12-02', usual: 5 }, { side: 'you', title: 'Asked you for a drawing', from: '2026-12-09', note: 'With the width of the pavement.' },
  { side: 'them', title: 'Check by streets and by fire safety', from: '2026-12-15', usual: 20 }, { side: 'them', title: 'Decision', usual: 3 },
];
export function WithTheCity() { return <CaseStatus style={{ maxWidth: 560 }} them="the City of Averin" turns={turns} now="2026-12-26" locale="en-GB" />; }
```

## Clause reader (`clause-reader`)

A contract with plain words in the margin, and the costs and dates marked before you sign. Touch the plain words, and the line in the contract that says so lights up.. On a phone: Plain words come first and big, with the text you sign under them. Tap marked words to light up both.

Do: Rental, work and loan contracts, terms of use, permits. Mark the same words in both texts with [[ and ]]. `kind` for every clause that costs money, has a date, or gives up a right.
Avoid: Plain words that promise more than the contract. Marking everything. Then nothing stands out.

**ClauseReader** A contract with its plain words beside it. Touch either side, and the words that say the same light up in both.
- `clauses`: `Clause[]`
- `view?`: `'plain' \| 'both' \| 'signed'`
- `defaultView?`: `'plain' \| 'both' \| 'signed'`, default `'both'`
- `onViewChange?`: `(view: ClauseView) => void`
- `onRead?`: `(ids: string[]) => void`. Called with the ids that have been on screen long enough to be read.
- `words?`: `Partial<typeof WORDS>`

## Document scan (`document-scan`)

A camera that finds the page, takes it when you hold still, and lays it flat. The page lifts off the table and lies down straight, with the shadows gone.. On a phone: It takes the picture by itself, so nobody has to press while holding still. A round glass shows what your finger covers.

Do: Proof of address, drawings, receipts, sick notes, contracts. Say what to scan in `what`. Works without a camera too: people can pick a photo. The `url` you get in `onScan` is yours. Call `URL.revokeObjectURL(url)` when you no longer show it. Keep the `blob` if you want to send it.
Avoid: White paper on a white table. The page needs something darker behind it. Asking for a scan when a number is enough.

**DocumentScan** A camera that finds the page, takes it when you hold still, and lays it flat. Nothing leaves the phone until people keep it.
- `what?`: `string`, default `'the page'`. What to scan: "your drawing", "the front of your card".
- `image?`: `string`
- `onScan?`: `(page: ScanResult) => void`
- `camera?`: `boolean`, default `true`. Hides the camera and only takes pictures from the phone.
- `words?`: `Partial<typeof WORDS>`

```tsx
export function ADrawing() {
  const [img, set] = React.useState<string>(), [kept, keep] = React.useState<ScanResult | null>(null); React.useEffect(() => { set(sampleTable()); }, []); React.useEffect(() => () => { if (kept) URL.revokeObjectURL(kept.url); }, [kept]);
  return <div style={{ maxWidth: 420, display: 'grid', gap: 12 }}>{kept ? <><img src={kept.url} alt="The scanned drawing" style={{ width: '60%', border: '1px solid var(--sz-line-2)' }} /><Text>Kept. {kept.width} by {kept.height}, {Math.round(kept.blob.size / 1024)} KB.</Text><Button variant="plate" onClick={() => keep(null)}>Scan it again</Button></> : <DocumentScan what="your drawing" image={img} onScan={keep} />}</div>;
}
```

## One question (`one-question`)

A long form asked one question at a time, with a map of where you are. Each answer folds onto a pile you can open again, and the map at the side grows and shrinks with your answers.. On a phone: Slide a thumb along the map to read back what you said. Let go to go there. One tap on an answer goes to the next question.

Do: Anything longer than six fields: permits, claims, insurance, joining a clinic. `when` to skip what does not matter. Fewer questions is the best design. `why` for anything personal. The last page shows every answer with a way to change it.
Avoid: A sign-in or an address. Those are quicker as one form. Asking two things in one question.

**OneQuestion** A long form, one question at a time. Each answer folds onto the pile above, and the map at the side shows what is behind you and what is still to come.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `questions`: `QuestionStep[]`
- `value?`: `Answers`
- `defaultValue?`: `Answers`, default `{}`
- `onValueChange?`: `(answers: Answers) => void`
- `onDone?`: `(answers: Answers) => void \| Promise<unknown>`
- `start?`: `string`. Start at this question, or at `check` to look everything over. Left out, it starts at the first one without an answer.
- `onStepChange?`: `(id: string) => void`
- `locale?`: `string`
- `saved?`: `React.ReactNode`
- `words?`: `Partial<typeof WORDS>`
