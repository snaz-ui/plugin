# For sleep and calm

## Breathe (`breathe`)

A shape that breathes with you, as a guide or at your own pace. One solid block comes apart as you breathe in and closes again as you breathe out.. On a phone: In `follow` you hold your thumb on it while you breathe in. The phone taps you softly at every turn, so you can close your eyes.

Do: Calm, sleep and focus apps, waiting screens, before a hard form. `mode="follow"` for people who feel rushed by a guide.
Avoid: Promising that it cures anything.

**Breathe** A shape that breathes with you. It is one solid block that is cut into pieces, and the pieces drift apart as you fill up.
- `pattern?`: `BreathPattern \| keyof typeof BREATH_PATTERNS`, default `'calm'`. Seconds in, hold, out, rest. Or a name: calm, box, sleep, even.
- `mode?`: `'guide' \| 'follow'`, default `'guide'`. `guide` leads and you follow. `follow` opens while you press and closes when you let go, then lengthens your own breath bit by bit.
- `running?`: `boolean`
- `defaultRunning?`: `boolean`, default `false`
- `onRunningChange?`: `(running: boolean) => void`
- `rounds?`: `number`
- `onRound?`: `(round: number) => void`
- `onDone?`: `() => void`
- `size?`: `number`, default `280`
- `words?`: `Partial<Record<BreathPhase \| 'start' \| 'done' \| 'press' \| 'release', string>>`
- `pieces?`: `number`, default `9`
- `counting?`: `boolean`, default `true`

```tsx
export function BeforeSleep() { const [p, set] = React.useState<keyof typeof BREATH_PATTERNS>('calm'); return <div style={{ maxWidth: 360, margin: '0 auto', display: 'grid', gap: 28, justifyItems: 'center' }}><Breathe key={p} pattern={p} rounds={6} defaultRunning /><Segmented aria-label="Pattern" size="sm" value={p} onValueChange={v => set(v as 'calm')} options={[{ value: 'calm', label: 'Calm' }, { value: 'box', label: 'Box' }, { value: 'sleep', label: 'Sleep' }]} /></div>; }
```

## Mood check (`mood-check`)

How somebody feels, answered with one slide of the thumb. Your thumb bends the cut, down for a rough day and up for a good one.. On a phone: Slide up or down anywhere on the block. Each word gives a small tick.

Do: Journals, sleep, therapy homework, after a class. After a chat with support: change `words` and `question`. `MoodDays` to look back at a week.
Avoid: Turning an answer into advice. Five faces in a row. That is what this replaces.

**MoodCheck** How are you? One block with a cut in it, and your thumb bends the cut. No faces and no numbers.
- `value?`: `number \| null`. 0 to 4, or the place in your own `words`. `null` until somebody answers.
- `defaultValue?`: `number \| null`, default `null`
- `onValueChange?`: `(value: number) => void`
- `words?`: `readonly string[]`, default `MOODS`
- `question?`: `string`, default `'How was today?'`
- `hint?`: `string`, default `'Slide up or down'`
- `reasons?`: `string[]`. Asked after the answer.
- `reason?`: `string[]`
- `defaultReason?`: `string[]`, default `[]`
- `onReasonChange?`: `(reason: string[]) => void`
- `why?`: `string`, default `'What had to do with it?'`
- `height?`: `number`, default `260`

**MoodDays** A week of answers. Every day keeps the bend it was given.
- `days`: `MoodDay[]`
- `words?`: `readonly string[]`, default `MOODS`
- `onPick?`: `(day: MoodDay) => void`

```tsx
export function Tonight() { return <div style={{ maxWidth: 360, margin: '0 auto' }}><MoodCheck defaultValue={3} reasons={['Sleep', 'Work', 'Friends', 'Training', 'Weather', 'Food']} defaultReason={['Friends', 'Training']} /></div>; }
```

## Own normal (`own-normal`)

One day inside a soft band that is your own usual, worked out from your own days. Stroke along the band. It says "inside your usual" again and again, and tells you only when the band itself has moved.. On a phone: Stroke along the band with a thumb and the dot goes to that day. The page still scrolls up and down.

Do: Weight, sleep, pulse, mood, energy at home, orders in a shop. Blood pressure: one row for each of the two numbers. Set `defaultCovered` for weight. People can look at the dot without reading the number. `look="row"` for several under each other.
Avoid: A verdict about health. It knows what is usual for somebody, not what is good for them. Alarms. A pulse that must not pass a limit needs that limit from a doctor. Fewer than eight days: it says that it is too early.

**OwnNormal** A soft band that is your own usual, as wide as you really vary, with one day as a dot in it. No score, and up is neither good nor bad.
- `days`: `OwnNormalDay[]`. One value for each day that has one. Missing days are left out.
- `name`: `string`
- `today?`: `Date \| string`. The day it is now. Left out: the last day with a value.
- `format?`: `(n: number) => string`
- `covered?`: `boolean`. Keeps the number out of sight, also for screen readers. The dot and the words stay.
- `defaultCovered?`: `boolean`, default `false`
- `onCoveredChange?`: `(covered: boolean) => void`
- `window?`: `number`, default `28`. How many of the last days make up the usual.
- `span?`: `number`, default `63`
- `look?`: `'full' \| 'row'`, default `'full'`. `row` is one line, to put several under each other.
- `height?`: `number`
- `onDay?`: `(day: { date: Date; value: number \| null; state: OwnNormalState }) => void`
- `locale?`: `string`
- `words?`: `Partial<OwnNormalWords>`

```tsx
const box = { maxWidth: 860, margin: '0 auto' }, END = Date.UTC(2026, 11, 26), rnd = (s: number) => () => (s = (s * 16807) % 2147483647) / 2147483647;
const WEIGHT = make(90, 41, i => 73.4 - 1.9 / (1 + Math.exp(-(i - 58) / 5)), 0.55, i => i % 9 === 4 || (i > 33 && i < 41)), SLEEP = make(70, 9, () => 7.1, 0.7, i => i === 12 || i === 50), PULSE = make(70, 77, i => 57 + (i > 62 ? 5 : 0), 1.8, i => i % 13 === 5, 1), MOOD = make(70, 23, () => 3.3, 0.8, i => i % 6 === 2, 1), HOUSE = make(70, 5, i => 9.4 + i * 0.075, 1.1, () => false);
export function MorningScale() { return <div style={box}><OwnNormal days={WEIGHT} name="Weight" today="2026-12-26" defaultCovered format={n => `${n.toFixed(1)} kg`} locale="en-GB" /></div>; }
```

## Streak (`streak`)

Days in a row, with the breaks left in and today still open. One long ribbon through all your days, cut only where you missed one.. On a phone: The ribbon turns after as many days as fit. Touch the open end to mark today.

Do: Training, learning, water, journals. Give `rest` for planned days off, so nobody loses a run by being sensible. `look="line"` for the top of a page.
Avoid: Scaring people into coming back. Say what is open and leave it there.

**Streak** Days in a row as one ribbon that runs back and forth without a break. A missed day is where it is cut.
- `done?`: `DateLike[]`. Days that were done, as dates or 'YYYY-MM-DD'.
- `defaultDone?`: `DateLike[]`, default `[]`
- `onDoneChange?`: `(done: string[]) => void`
- `rest?`: `DateLike[]`, default `[]`
- `today?`: `Date`
- `count?`: `number`, default `42`
- `perRow?`: `number`
- `marking?`: `boolean`, default `true`
- `words?`: `Partial<StreakWords>`
- `locale?`: `string`
- `look?`: `'ribbon' \| 'line'`, default `'ribbon'`

```tsx
const NOW = new Date(2026, 11, 26), back = (from: number, to: number, skip: number[] = []) => Array.from({ length: from - to + 1 }, (_, i) => from - i).filter(n => !skip.includes(n)).map(n => dayKey(plusDays(NOW, -n)));
export function TrainingDays() { return <div style={{ maxWidth: 420, margin: '0 auto' }}><Streak today={NOW} count={56} defaultDone={back(55, 1, [54, 53, 38, 31, 30, 24, 17, 10, 3])} rest={back(3, 3).concat(back(10, 10), back(17, 17), back(24, 24), back(38, 38))} /></div>; }
```
