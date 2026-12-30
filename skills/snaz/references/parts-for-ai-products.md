# For ai products

## Agent map (`agent-map`)

Who is doing what, live, when several agents work on one thing. Agents sit around one round table. Who needs you is pushed out of the ring.. On a phone: The table on top, the names under it. Tap a seat to read what that agent is doing.

Do: Three to twelve agents working at the same time. Give `share` in seconds or money, so the seats show who did the work.
Avoid: One agent doing steps in a row. Use Agent run for that.

**AgentMap** The agents sit around one round table. Who works leans in, who needs you is pushed out of the ring, and what they hand each other travels around the middle.
- `agents`: `AgentMapAgent[]`
- `pass?`: `AgentMapPass`
- `title`: `React.ReactNode`. In the middle of the table.
- `note?`: `React.ReactNode`
- `selected?`: `string \| null`
- `defaultSelected?`: `string \| null`, default `null`
- `onSelectedChange?`: `(id: string \| null) => void`
- `actions?`: `React.ReactNode`
- `empty?`: `React.ReactNode`, default `'Nobody is at the table yet.'`

## Coach knows (`coach-knows`)

What the machine believes about you, as sentences. Draw a line through one and it is really gone. You strike a sentence out by hand, and everything the machine built on it falls with it.. On a phone: Draw the line with a finger across the sentence. A press opens the rest: correct it, or leave it out this time.

Do: The memory of an assistant, a food or money coach, a shop that recommends, a tutor, a match maker. Give `on` for everything the machine worked out from other sentences. That is how a wrong fact cannot live on in a guess. Return the promise of your real delete in `onForget`. The page says it is gone only after that, and the text leaves the page. Give `without` to a sentence that keeps somebody safe, such as an allergy. It says what changes before it is forgotten.
Avoid: Saying "forgotten" while a copy stays in logs or in training data. Say honestly what stays, and where. Settings somebody chose on purpose. They belong in Toggle and Settings rows. Guesses about health, religion, love or politics. Do not make them, and then there is nothing to strike out.

**CoachKnows** What the machine believes about you, as sentences. Draw a line through one and it is really forgotten, together with everything that rested on it.
- `facts?`: `CoachFact[]`
- `defaultFacts?`: `CoachFact[]`
- `onChange?`: `(facts: CoachFact[]) => void`
- `onForget?`: `(ids: string[]) => void \| Promise<unknown>`. Exactly what to forget: every id they struck out and every one that rested on it. Return a promise, and the sentences leave only when your app has really forgotten them.
- `onCorrect?`: `(fact: CoachFact) => void`. They changed or confirmed a sentence. It is their own word now.
- `onTell?`: `(fact: CoachFact, blank?: string) => void`
- `skipped?`: `string[]`. Ids to leave out of this one conversation or plan, without forgetting them.
- `defaultSkipped?`: `string[]`
- `onSkip?`: `(ids: string[]) => void`
- `defaultStruck?`: `string[]`. Ids that already have a line through them when it opens.
- `blanks?`: `CoachBlank[]`, default `[]`. Things worth knowing, as sentences with a hole.
- `advice?`: `CoachAdvice[]`, default `[]`
- `old?`: `number`, default `180`. Days after which a sentence is asked about again.
- `now?`: `Date \| number`
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<CoachKnowsWords>`

```tsx
const box = { maxWidth: 780, margin: '0 auto' }, wait = () => new Promise<void>(r => setTimeout(r, 600)), NOW = new Date(2026, 11, 26, 18, 0);
const FOOD: CoachFact[] = [
  { id: 'nut', text: 'You do not eat peanuts.', kind: 'told', from: 'When you signed up', at: new Date(2026, 8, 2), without: 'Recipes with peanuts may turn up again.' },
  { id: 'late', text: 'On weekdays you have dinner after nine.', kind: 'measured', from: 'From 34 dinners', at: new Date(2026, 11, 24) },
  { id: 'shift', text: 'You work evening shifts.', kind: 'guessed', from: 'Because of your late dinners', at: new Date(2026, 11, 20), on: ['late'] },
  { id: 'cook', text: 'You have no time to cook during the week.', kind: 'guessed', from: 'Because of your shifts', at: new Date(2026, 11, 20), on: ['shift'] },
  { id: 'marathon', text: 'You are training for a half marathon in spring.', kind: 'told', from: 'In the chat about breakfast', at: new Date(2026, 1, 11) },
];
export function FoodCoach() { return <div style={box}><CoachKnows defaultFacts={FOOD} now={NOW} locale="en-GB" onForget={wait} defaultStruck={['late']} blanks={[{ id: 'oil', before: 'You usually cook with', hint: 'mustard oil, butter' }]} advice={[{ id: 'a', text: 'So I keep suggesting dinners that are ready in ten minutes.', on: ['cook'] }]} /></div>; }
```

## Compare answers (`compare-answers`)

Several answers to one question, side by side, part by part. Take every paragraph from whoever said it best, and get one text.. On a phone: You read the finished text. Push any paragraph sideways to see how the others said it.

Do: Texts people will send: letters, offers, summaries. Turn on `blind` when you test which model people like best.
Avoid: More than four answers. Yes or no questions.

**CompareAnswers** Several answers to one question. You do not pick a winner: you pick every paragraph from whoever said it best, and get one text.
- `answers`: `CompareAnswer[]`
- `parts`: `ComparePart[]`
- `picks?`: `Record<string, string>`
- `defaultPicks?`: `Record<string, string>`
- `onPicksChange?`: `(picks: Record<string, string>) => void`
- `onUse?`: `(result: { text: string; picks: Record<string, string> }) => void`. Called with the finished text.
- `useLabel?`: `string`, default `'Use this text'`
- `blind?`: `boolean`. Hides the names until the text is used, so nobody picks by brand.
- `label?`: `string`, default `'Answers'`

```tsx
export const LETTER_ANSWERS: CompareAnswer[] = [{ id: 'a', name: 'Atlas', detail: '2.1 s, €0.004' }, { id: 'b', name: 'Birch', detail: '6.8 s, €0.019' }, { id: 'c', name: 'Quill', detail: '0.9 s, free' }];
export const LETTER_PARTS: ComparePart[] = [
  { id: 'open', label: 'Opening', text: { a: 'Dear Mr. Okafor, I am writing about the rent increase you announced on 14 December.', b: 'Dear Mr. Okafor, thank you for fixing the boiler so quickly last month. I also have a question about the new rent.', c: 'Hi, I got your letter about the rent and I do not agree with it.' } },
  { id: 'law', label: 'The rule', note: 'They do not agree on the maximum', text: { a: 'The law allows an increase of at most **4.1%** this year. You asked for 9%, which comes to €86 a month too much.', b: 'For 2027 the maximum is **5.0%** for homes like ours. Your letter says 9%.', c: 'I think 9% is more than you are allowed to ask.' } },
  { id: 'ask', label: 'What you want', text: { a: 'Please send me a corrected letter before 15 January.', b: 'Could we settle on 4%? I would like to stay for years, and I am happy to sign for two of them.', c: 'Please change it.' } },
  { id: 'end', label: 'Ending', text: { a: 'If we do not agree, I will ask the rent tribunal for a decision, which is free for tenants.', b: 'I am home most evenings if you prefer to talk. Kind regards, Lena' } }];
export function RentLetter() { return <CompareAnswers answers={LETTER_ANSWERS} parts={LETTER_PARTS} defaultPicks={{ open: 'b', law: 'a', ask: 'b', end: 'b' }} onUse={() => {}} label="Letter to the landlord" />; }
```

## Prompt canvas (`prompt-canvas`)

Ask questions on a table instead of in a column. Every answer is a card, joined to the words it came from. The words you ask about stretch out into their answer, so you always see where a thought came from.. On a phone: One card at a time: up to where it came from, sideways to the others, down to what was asked from it. A tiny drawing at the top shows the whole canvas.

Do: Research, planning and decisions, where one answer leads to three questions. Keep each answer short. The next question is one selection away.
Avoid: Quick back and forth. Use Chat for that.

**PromptCanvas** Thinking on a table instead of in a column. Select words in any answer and ask: the words stretch out into the next card, so you always see where a thought came from.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `cards`: `PromptCanvasCard[]`
- `onAsk?`: `(ask: PromptCanvasAsk) => void`
- `onRemove?`: `(id: string) => void`
- `selected?`: `string[]`
- `defaultSelected?`: `string[]`
- `onSelectedChange?`: `(ids: string[]) => void`
- `moved?`: `Record<string, CanvasPoint>`. How far cards were moved by hand, by id.
- `onMovedChange?`: `(moved: Record<string, CanvasPoint>) => void`
- `cardWidth?`: `number`, default `320`
- `label?`: `string`, default `'Canvas'`
- `askLabel?`: `string`, default `'What do you want to know?'`
- `phoneView?`: `'path' \| 'map'`, default `'path'`
- `room?`: `number`, default `0`. Space at the bottom that something of yours covers, like a question box. Cards are kept clear of it.
- `pageScroll?`: `boolean`. It stands on a page that scrolls. The wheel, and a finger moving up or down, belong to the page. Pinch still zooms.
- `suggest?`: `(card: PromptCanvasCard) => string[]`. On phones, one card at a time: questions to press under a card, so nobody has to type.

**PromptCanvasTree** The whole canvas as a tiny drawing. With `onPick`, every card is a piece you can press. Without it, it is a picture for a list.
- `cards`: `Pick<PromptCanvasCard, 'id' \| 'from' \| 'title'>[]`
- `now?`: `string`
- `onPick?`: `(id: string) => void`
- `label?`: `string`, default `'All cards'`

```tsx
const NEXT: Record<string, string> = { default: 'A short answer: **yes, but wait for the second quote.** Installers here differ by up to €2,000 for the same pump, mostly in the pipework.\n\nAsk each of them for the price of the pipes on its own line.' };
function Live({ text, onDone }: { text: string; onDone: () => void }) { const s = useSimulatedStream(text, { delay: 0, onDone }); return <Markdown size="sm" streaming={s.streaming}>{s.text}</Markdown>; }
export function usePromptCanvasDemo(first: PromptCanvasCard[]) {
  const [cards, set] = React.useState(first), n = React.useRef(0);
  const ask = ({ text, from, quote }: PromptCanvasAsk) => { const id = `n${++n.current}`, done = () => set(c => c.map(x => x.id === id ? { ...x, writing: false } : x)); set(c => [...c, { id, title: text, from, quote, writing: true, content: undefined }]); setTimeout(() => set(c => c.map(x => x.id === id ? { ...x, content: <Live text={NEXT.default!} onDone={done} /> } : x)), 1600); };
  const remove = (id: string) => set(c => { const gone = new Set([id]); for (let more = true; more;) { more = false; for (const x of c) if (!gone.has(x.id) && [x.from].flat().filter(Boolean).every(f => gone.has(f!)) && x.from) { gone.add(x.id); more = true; } } return c.filter(x => !gone.has(x.id)); });
  return { cards, ask, remove };
}
```

## Voice room (`voice-room`)

Several people and an assistant in one call, with the words on screen. Whoever speaks gets the room: their piece of the block grows, and moves with their voice.. On a phone: Made for one hand: strips over the full width, buttons at the bottom. Tap the assistant while it talks to cut in.

Do: Meetings, lessons and family calls with an assistant in the room. Always show the words. Many calls happen next to noise.
Avoid: Talking to an assistant alone. Voice orb is calmer.

**VoiceRoom** Everyone in the call is one piece of the same block. Whoever speaks gets the room, and the block moves with the voice.
- `people`: `VoiceRoomPerson[]`
- `speaking`: `string \| null`
- `caption?`: `React.ReactNode`
- `level?`: `number \| (() => number)`, default `0`. How loud it is, 0 to 1. A function is asked on every frame.
- `muted?`: `boolean`
- `defaultMuted?`: `boolean`, default `false`
- `onMutedChange?`: `(muted: boolean) => void`
- `onLeave?`: `() => void`
- `onInterrupt?`: `(id: string) => void`. Someone pressed an assistant's strip while it was talking. Stop it, they want to say something.
- `hand?`: `boolean`
- `onHandChange?`: `(up: boolean) => void`
- `label?`: `string`, default `'Call'`
- `children?`: `React.ReactNode`

```tsx
const PEOPLE: VoiceRoomPerson[] = [{ id: 'oma', name: 'Grandma Els' }, { id: 'juno', name: 'Juno', assistant: true, note: 'Listening' }, { id: 'sam', name: 'Sam Visser', muted: true }, { id: 'me', name: 'Noor Visser', you: true }];
const LINES: [string, string][] = [['oma', 'The recipe says two spoons, but your grandfather always used three.'], ['me', 'Juno, does a third spoon of cinnamon ruin the dough?'], ['juno', 'It will rise a little slower. Give it twenty minutes more and nobody will notice.'], ['oma', 'You see? I was right.']];
export function SundayBaking() {
  const still = useMedia('(prefers-reduced-motion: reduce)'), [i, set] = React.useState(still ? 2 : 0), [cut, setCut] = React.useState(false), [hand, raise] = React.useState(false), [left, leave] = React.useState(false), line = cut ? undefined : LINES[i % LINES.length]!;
  React.useEffect(() => { if (still || left) return; const id = setTimeout(() => { setCut(false); set(n => n + 1); }, cut ? 2200 : 4200); return () => clearTimeout(id); }, [i, cut, still, left]);
  return <div style={{ height: 'min(620px, 82dvh)', maxWidth: 560, margin: '0 auto' }}><VoiceRoom label="Sunday baking" people={left ? PEOPLE.slice(0, 3) : PEOPLE.map(p => p.id === 'juno' && i % 4 === 1 && !cut ? { ...p, thinking: true } : p)} speaking={left ? null : line?.[0] ?? null} caption={line?.[1]} level={() => fakeVoice(performance.now() / 1000)} hand={hand} onHandChange={raise} onInterrupt={() => setCut(true)} onLeave={() => leave(l => !l)} /></div>;
}
```
