# For learning

## Flash cards (`flash-card`)

A pile of cards to learn by heart, with real spaced repetition. You turn the card by hand, and a card you miss slides back under the pile. On a phone: Drag sideways to turn it, up when you knew it, down to see it again.

Do: Words, dates, faces, formulas, names of new colleagues. Save what `onGrade` gives you, and the pile knows what to ask tomorrow.
Avoid: Questions with choices. Use `Quiz`.

**FlashCards** Cards you turn over by hand. The ones you miss go back under the pile, so you see it grow and shrink.
- `cards`: `FlashCardItem[]`
- `onGrade?`: `(card: FlashCardItem, grade: ReviewGrade, next: ReviewState & { minutes: number }) => void`
- `onFinish?`: `(known: number, missed: number) => void`
- `grades?`: `ReviewGrade[]`, default `['again', 'hard', 'good', 'easy']`. Which answers to offer.
- `words?`: `Partial<Record<ReviewGrade, string>>`
- `height?`: `number`, default `300`
- `label?`: `string`, default `'Cards'`
- `children?`: `React.ReactNode`

```tsx
const WORDS: FlashCardItem[] = [{ id: 1, over: 'Norwegian, noun', front: 'en skygge', back: 'a shadow', note: 'Huset kaster en lang skygge.' }, { id: 2, over: 'Norwegian, verb', front: 'å savne', back: 'to miss someone', note: 'Jeg savner deg.', review: { days: 4, ease: 2.5, streak: 3 } }, { id: 3, over: 'Norwegian, noun', front: 'et vindu', back: 'a window', note: 'Kan du åpne vinduet?', review: { days: 21, ease: 2.7, streak: 6 } }, { id: 4, over: 'Norwegian, adjective', front: 'koselig', back: 'warm and pleasant, together', note: 'For så koselig!' }];
export function Words() { const [run, again] = React.useState(0), [sum, set] = React.useState<[number, number]>([0, 0]); const cards = React.useMemo(() => [...WORDS], [run]); return <div style={{ maxWidth: 440, marginInline: 'auto', width: '100%' }}><FlashCards cards={cards} onFinish={(a, b) => set([a, b])}><div style={{ display: 'grid', gap: 10, justifyItems: 'center' }}><Heading size="2xl">All four done</Heading><Text ink={2}>{sum[1] ? `${sum[1]} came back for another try.` : 'You knew every one.'}</Text><Button variant="plate" onClick={() => again(r => r + 1)}>Once more</Button></div></FlashCards></div>; }
```

## Lesson path (`lesson-path`)

A course as a road you travel, one lesson at a time. The road is a cut through the land, and everything you learn fills it in. On a phone: It opens where you are. When you finish a lesson, you walk to the next stop.

Do: Courses, training, onboarding, habits, anything done in order. Raise `done` when a lesson ends. The rest happens by itself.
Avoid: Lessons people take in any order. Use a list.

**LessonPath** A road through a course. The land is one block, the road is a cut in it, and what you have learned fills the cut.
- `units`: `PathUnit[]`
- `done`: `number`
- `part?`: `number`, default `0`
- `me?`: `{ name: string; src?: string }`
- `onStart?`: `(lesson: PathLesson, unit: PathUnit) => void`
- `startLabel?`: `string`, default `'Start'`
- `againLabel?`: `string`, default `'Do it again'`
- `onArrive?`: `(lesson: PathLesson) => void`
- `label?`: `string`, default `'Your course'`

```tsx
const UNITS: PathUnit[] = [
  { id: 1, over: 'Part 1', title: 'Saying hello', color: 'var(--sz-c1)', lessons: [{ id: 'a', title: 'Names', line: '4 minutes, 8 new words' }, { id: 'b', title: 'Where are you from?', line: '5 minutes, 11 new words' }, { id: 'c', title: 'A story: the wrong house', kind: 'story', line: '6 minutes, read and listen' }, { id: 'd', title: 'Part 1 test', kind: 'test', line: '12 questions' }] },
  { id: 2, over: 'Part 2', title: 'Out for coffee', color: 'var(--sz-c2)', lessons: [{ id: 'e', title: 'Ordering coffee', icon: <Coffee />, line: '5 minutes, 9 new words' }, { id: 'f', title: 'Paying', line: '4 minutes, numbers to 100' }, { id: 'g', title: 'Say it out loud', kind: 'practice', line: '3 minutes, with your voice' }, { id: 'h', title: 'A story: two spoons', kind: 'story', line: '6 minutes' }, { id: 'i', title: 'Part 2 test', kind: 'test', line: '14 questions' }] },
  { id: 3, over: 'Part 3', title: 'Getting there', color: 'var(--sz-c3)', lessons: [{ id: 'j', title: 'The train', icon: <TrainFront />, line: '5 minutes' }, { id: 'k', title: 'Left and right', line: '5 minutes' }, { id: 'l', title: 'Part 3 test', kind: 'test', line: '14 questions' }] },
];
export function OnAPhone() { const [done, set] = React.useState(4); return <Device height={760}><div style={{ height: '100%', display: 'grid', gridTemplateRows: '1fr auto', padding: '0 12px 30px', gap: 10 }}><LessonPath units={UNITS} done={done} part={done === 4 ? 0.4 : 0} me={{ name: 'Lea Winter' }} onStart={() => set(d => Math.min(12, d + 1))} style={{ minHeight: 0 }} /><Button size="lg" variant="plate" onClick={() => set(d => (d >= 11 ? 0 : d + 1))}>Finish this lesson</Button></div></Device>; }
```

## Level up (`level-up`)

The moment someone gets further: a badge, what they earned, and the way on. The badge is cut from the number itself, so every level has one of its own. On a phone: The pieces lock with a buzz. Pull the badge and it comes apart in your hand, then snaps back.

Do: Lessons, fitness, loyalty, first sale, one year together. Use `LevelBadge` alone in lists and profiles.
Avoid: Small wins, many times a day. A tick is enough.

**LevelBadge** A medal cut from the level itself. No two levels look the same.
- `level`: `number`
- `size?`: `number`, default `160`
- `assemble?`: `boolean`
- `earned?`: `boolean`, default `true`
- `icon?`: `React.ReactNode`
- `playful?`: `boolean`

**LevelUp** The moment someone gets further. Pieces fly in and become a badge that only this level has.
- `level`: `number`
- `title?`: `React.ReactNode`, default ``Level ${level}``
- `line?`: `React.ReactNode`
- `points?`: `{ from: number; to: number; goal: number }`
- `unit?`: `string`, default `'points'`
- `facts?`: `{ label: string; value: React.ReactNode }[]`
- `doneLabel?`: `string`, default `'Go on'`
- `onDone?`: `() => void`
- `more?`: `React.ReactNode`

```tsx
export function Celebration() { const [l, set] = React.useState(12); return <Card style={{ maxWidth: 440 }}><LevelUp key={l} level={l} line="You can now order, pay and complain about the weather." points={{ from: 320, to: 465, goal: 600 }} facts={[{ label: 'Right', value: '94%' }, { label: 'Minutes', value: '6' }, { label: 'Days in a row', value: '18' }]} onDone={() => set(l + 1)} /></Card>; }
```

## Match pairs (`match-pairs`)

Two columns that belong together, joined by hand. Every tile is half of a piece. The right two halves click together and become one. On a phone: Drag a tile to its other half, or touch one and then the other.

Do: Words and meanings, dates and events, faces and names. Four to six pairs. More is hard work on a phone.
Avoid: Putting things in order. Use `ReorderList`.

**MatchPairs** Two columns that belong together. Each tile is half of a piece: bring the right halves together and they become one.
- `pairs`: `MatchPair[]`
- `value?`: `(string \| number)[]`
- `onValueChange?`: `(joined: (string \| number)[]) => void`
- `onMistake?`: `(a: MatchPair, b: MatchPair) => void`
- `onFinish?`: `(result: { mistakes: number; seconds: number }) => void`
- `seed?`: `number`, default `3`. Another number, another order.
- `rowHeight?`: `number`, default `62`
- `label?`: `string`, default `'Find the pairs'`

```tsx
const P = [{ id: 1, a: 'et vindu', b: 'a window' }, { id: 2, a: 'en skygge', b: 'a shadow' }, { id: 3, a: 'å savne', b: 'to miss' }, { id: 4, a: 'en øy', b: 'an island' }, { id: 5, a: 'stille', b: 'quiet' }].map(p => ({ ...p, aText: p.a, bText: p.b }));
export function Words() { const [v, set] = React.useState<(string | number)[]>([2]), [r, end] = React.useState<{ mistakes: number; seconds: number } | null>(null); return <Card style={{ maxWidth: 460 }}><div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', minHeight: 44, marginBottom: 14 }}><Heading level={3} size="lg">{r ? 'All five fit' : 'Find the other half'}</Heading>{r ? <Button size="sm" variant="soft" onClick={() => { set([]); end(null); }}>Again</Button> : <Text ink={2} num>{v.length} of 5</Text>}</div><MatchPairs pairs={P} value={v} onValueChange={set} onFinish={end} /></Card>; }
```

## Quiz (`quiz`)

A question with answers, a check, and a reason. The answers are one block. A wrong one snaps in two, and the right one comes loose. On a phone: Large answers for thumbs. A tick, a buzz, and the reason right under it.

Do: Lessons, training, onboarding, trivia, surveys with a right answer. Give every wrong answer its own `why`. That is where people learn.
Avoid: Opinions. Use `ChoiceCard`.

**Quiz** A question with answers. They are one block: the wrong one snaps, and the right one comes loose.
- `question`: `React.ReactNode`
- `over?`: `React.ReactNode`
- `options`: `QuizOption[]`
- `many?`: `boolean`
- `hint?`: `React.ReactNode`
- `explain?`: `React.ReactNode`
- `onAnswer?`: `(right: boolean, picked: (string \| number)[]) => void`. After the check.
- `onNext?`: `() => void`
- `checkLabel?`: `string`, default `'Check'`
- `nextLabel?`: `string`, default `'Go on'`
- `rightLabel?`: `string`, default `'That is right'`
- `wrongLabel?`: `string`, default `'Not this time'`
- `grid?`: `boolean`
- `children?`: `React.ReactNode`

```tsx
const ALL = [
  { over: 'Coffee, question 3', question: 'Your espresso tastes sour and runs through in 14 seconds. What do you change first?', options: [{ id: 1, text: 'Grind finer', right: true, why: 'Finer coffee slows the water down, so it takes out more.' }, { id: 2, text: 'Use hotter water', why: 'It helps a little, but the water still runs through too fast.' }, { id: 3, text: 'Use less coffee', why: 'Then the water would run through even faster.' }, { id: 4, text: 'Press harder', why: 'After about 15 kilos, pressing harder changes almost nothing.' }], hint: 'Fourteen seconds is about half of what you want.', explain: 'Aim for 25 to 30 seconds.' },
  { over: 'Coffee, question 4', question: 'Which of these make coffee more bitter?', options: [{ id: 1, text: 'A darker roast', right: true }, { id: 2, text: 'Water at 85 °C', why: 'Cooler water makes it weaker, not more bitter.' }, { id: 3, text: 'A longer brew', right: true }, { id: 4, text: 'A paper filter', why: 'Paper takes out oil, not bitterness.' }], hint: undefined, explain: 'Both take more out of the bean.' },
];
export function Coffee() { const [i, set] = React.useState(0), q = ALL[i % 2]!; return <Card style={{ maxWidth: 520 }}><Quiz key={i} {...q} onNext={() => set(i + 1)} /></Card>; }
```
