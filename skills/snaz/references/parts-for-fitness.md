# For fitness

## Cancel window (`cancel-window`)

Until when leaving is free, what it costs after that, and who gets the place, before anybody decides. Pull yourself up off the strip. You see what it costs, and the next one steps in.. On a phone: Pull the figure up to leave, or slide it sideways to see what a later hour costs. A tap lifts it too.

Do: Classes, salons, tables, therapy, hotels, courses, car hire: any booking with a time. Charge the `fee` that `onLeave` gives you. It is the price people saw. Set `freeIfTaken`, and `left.taken` when the place is filled. The fee is then struck out in front of them. For somebody who still waits: `place` and `until`.
Avoid: A question that asks people to think again. This part has none, and nothing should be put in front of it. Full names of other people who wait. A first name, and only if they agreed, or a number.

**CancelWindow** From this minute to the start: level where leaving is free, in steps where it costs. You take your own figure off it, and see what that costs before you let go.
- `start`: `Date \| number`. When it begins.
- `steps`: `readonly CancelWindowStep[]`
- `price?`: `number`
- `currency?`: `string`, default `'EUR'`
- `timeZone?`: `string`
- `what?`: `string`
- `waiting?`: `readonly string[] \| number`, default `0`. Who waits for a place: first names, or how many.
- `freeIfTaken?`: `boolean`
- `onLeave?`: `(told: { at: Date; fee: number }) => void \| boolean \| CancelWindowLeft \| Promise<void \| boolean \| CancelWindowLeft>`. Return a promise. Throw, or give back false, and people still have their place. `fee` is what they saw: charge that.
- `left?`: `CancelWindowLeft \| null`
- `onBack?`: `() => void \| boolean \| Promise<void \| boolean>`
- `place?`: `number`. They are still waiting, with this number in the row.
- `until?`: `Date \| number \| null`
- `defaultUntil?`: `Date \| number \| null`, default `null`
- `onUntilChange?`: `(until: Date \| null) => void`
- `figure?`: `React.ReactNode`. Your own figure, 40 by 78, such as a photo.
- `now?`: `Date \| number`
- `children?`: `React.ReactNode`
- `locale?`: `string`
- `words?`: `Partial<CancelWindowWords>`

```tsx
const box = { maxWidth: 620, margin: '0 auto' }, at = (s: string) => new Date(s), wait = (ms = 500) => new Promise<void>(r => setTimeout(r, ms));
export function ReformerInLisbon() { return <div style={box}><CancelWindow what="Reformer with Inês" start={at('2026-05-13T19:00+01:00')} now={at('2026-05-12T09:40+01:00')} timeZone="Europe/Lisbon" locale="en-GB" price={18} steps={[{ before: 12, share: 0.5 }, { before: 2, share: 1 }]} waiting={['Mara', 'Tiago', 'Wen']} onLeave={() => wait()} onBack={() => wait(300)} /></div>; }
```

## Interval timer (`interval-timer`)

Work and rest, one after the other, readable from across the room. Work is a solid block that sinks. Rest is hollow. You see which from three metres away.. On a phone: The screen stays on, and the phone taps you in the last three seconds.

Do: Circuits, running, physiotherapy, focus work, cooking. `intervals()` writes the steps from work, rest and rounds.
Avoid: One single time. Use a countdown.

**IntervalTimer** A timer you can read from across the room. Work is a solid block that sinks as time runs out, rest is hollow.
- `steps`: `IntervalStep[]`. Every step in order. `intervals({ work: 40, rest: 20, rounds: 8 })` writes them for you.
- `running?`: `boolean`
- `defaultRunning?`: `boolean`, default `false`
- `onRunningChange?`: `(running: boolean) => void`
- `defaultAt?`: `number`, default `0`. Start somewhere else, in seconds.
- `onStep?`: `(step: IntervalStep, index: number) => void`
- `onDone?`: `() => void`
- `sound?`: `boolean`
- `height?`: `number \| string`, default `440`
- `words?`: `Partial<{ next: string; left: string; done: string; again: string; start: string; pause: string; back: string; skip: string; round: (n: number, of: number) => string }>`

```tsx
const CIRCUIT = intervals({ work: 40, rest: 20, rounds: 6, ready: 10, cool: 60, names: ['Squats', 'Push-ups', 'Rows', 'Lunges', 'Plank', 'Burpees'] });
export function Circuit() { return <div style={{ maxWidth: 380, margin: '0 auto' }}><IntervalTimer steps={CIRCUIT} defaultAt={78} defaultRunning height={620} /></div>; }
```

## Plan to day (`plan-to-day`)

All weeks up to one fixed day, and what is left of the plan when one of them is lost. Pull a sick week out of the hill. The rest closes up and climbs again no steeper than is safe.. On a phone: Stroke along the hill to choose a week. Pull the grip up and the week comes out, and the others show what will be left before you let go.

Do: Training for a race, revision for an exam, weeks after an operation. Give `rule` from somebody who knows the field. The default is careful: a tenth more each week. Give `need` when there is a least a person must reach. It then says plainly when there is not enough time. `done` for weeks that are over, with what they really were.
Avoid: Medical advice. A plan after an operation comes from the person who treats. Plans without a day. There is nothing to grow towards.

**PlanToDay** All weeks up to one fixed day, as slices of one hill. Pull a week out and the rest closes up and grows again in safe steps.
- `weeks`: `PlanToDayWeek[]`. The weeks in order. The last one ends on the day.
- `day`: `Date`
- `name`: `string`
- `out?`: `number[]`. Which weeks are out, counted from 0.
- `defaultOut?`: `number[]`, default `[]`
- `onChange?`: `(out: number[], plan: PlanToDayResult) => void`
- `rule?`: `Partial<PlanToDayRule>`. How fast the load may grow and what a week off costs. Get it from somebody who knows the field. Left out: a tenth more each week, 15% lost for a week off.
- `need?`: `number`. The load one week has to reach before the day. When that is not possible, the part says so.
- `before?`: `number`
- `last?`: `number`, default `1`. Easy weeks at the end that never move.
- `format?`: `(n: number) => string`
- `readOnly?`: `boolean`
- `height?`: `number`, default `300`
- `locale?`: `string`
- `words?`: `Partial<PlanToDayWords>`

```tsx
const box = { maxWidth: 860, margin: '0 auto' }, km = (n: number) => `${new Intl.NumberFormat('en-GB', { maximumFractionDigits: 1 }).format(n)} km`;
const RACE: PlanToDayWeek[] = [
  { load: 30, hardest: 12, done: 31 }, { load: 33, hardest: 13, done: 32 }, { load: 36, hardest: 14, about: 'Three easy runs and a long one on Sunday.' }, { load: 27, hardest: 10, about: 'Lighter on purpose. This is when it settles.' },
  { load: 39, hardest: 16, about: 'First hills. Walk the steep part if you want.' }, { load: 42, hardest: 18, about: 'Four runs, the long one on Sunday.' }, { load: 46, hardest: 20, about: 'Try what you will eat on the day.' }, { load: 34, hardest: 13, about: 'Lighter on purpose. This is when it settles.' },
  { load: 49, hardest: 23, about: 'Four runs, the long one in the shoes you will race in.' }, { load: 53, hardest: 26, about: 'Four runs, one of them quick.' }, { load: 57, hardest: 30, about: 'The hardest week of all.' }, { load: 42, hardest: 20, about: 'Less far, the same pace.' }, { load: 24, hardest: 10 },
];
export function MarathonWeeks() { return <div style={box}><PlanToDay weeks={RACE} day={new Date(2027, 2, 14)} name="Ljubljana marathon" need={45} before={28} last={2} defaultOut={[6]} format={km} locale="en-GB" /></div>; }
```

## Pulse zones (`pulse-zones`)

Your heart now, and what to do about it, big enough to read while you run. The zone you are in opens up and fills the screen. The next one begins to open when you get close.. On a phone: Touch the zone you want to stay in. `readOnly` for a phone in a sleeve, so sweat and rain change nothing.

Do: Running, riding, rowing and cooling down. `spent` after the run: each zone is as tall as the time in it. `onZonesChange` lets people pull the lines to the numbers of their own test. Send `null` when the strap is lost.
Avoid: Watching over somebody who is ill. This is for training. Use `vitals` to show limits and alarms. Working out the highest pulse from an age.

**PulseZones** Your heart now, and what to do about it. The zone you are in opens up and fills the screen, and the next one begins to open when you come close.
- `zones`: `PulseZone[]`. The zones, lowest first. `zonesFrom({ max, rest })` makes five from a person's own numbers.
- `top`: `number`
- `bpm?`: `number \| null`. The heart now. `null` when the strap is lost: an old number is never shown as if it were new. Leave it out before or after a run.
- `target?`: `number \| null`. The zone to stay in, 1 for the first.
- `defaultTarget?`: `number \| null`, default `null`
- `onTargetChange?`: `(zone: number \| null) => void`
- `readOnly?`: `boolean`
- `spent?`: `number[]`. Seconds spent in each zone. Without `bpm`, every zone becomes as tall as the time in it.
- `onZonesChange?`: `(zones: PulseZone[]) => void`. Lets people pull the lines between the zones, for the numbers from their own test. Used without `bpm`.
- `patience?`: `number`, default `8`. Seconds out of the zone before it says something. A heart needs that long to follow the legs.
- `height?`: `number \| string`, default `480`
- `note?`: `string \| null`
- `words?`: `Partial<PulseZonesWords>`

```tsx
const MINE = zonesFrom({ max: 188, rest: 52 });
function useRun(path: number[], every = 900) { const [i, set] = React.useState(0); React.useEffect(() => { const t = setInterval(() => set(n => n + 1), every); return () => clearInterval(t); }, [every]); return path[i % path.length]!; }
export function UpAHill() { const bpm = useRun([148, 149, 151, 150, 152, 154, 157, 159, 162, 164, 166, 168, 169, 168, 167, 164, 161, 158, 155, 152, 150, 149]); return <div style={{ maxWidth: 420, margin: '0 auto' }}><PulseZones zones={MINE} top={188} bpm={bpm} defaultTarget={3} patience={2} spent={[95, 610, 1240, 130, 0]} height={620} /></div>; }
```

## Rep count (`rep-count`)

Counts push-ups, squats and sit-ups with the phone on the floor. Touch it anywhere, with anything. Every rep lays a slab, and a slow one lays a short slab, so the edge shows where it got hard.. On a phone: The whole screen is the button. Two touches at once are one, and a set ends by itself when you stop. Turn the number to face you.

Do: Push-ups with your nose, squats with a tap, anything you would lose count of. `kg` and `unit` for a weight in the hand. `sound` for eyes that look at the floor.
Avoid: Weight and reps on a bar. Use `set-log`. Work by the clock. Use `interval-timer`.

**RepCount** Put the phone on the floor and touch it with whatever comes down. Every rep lays a slab, and a slow rep lays a short one, so the edge shows where it got hard.
- `name?`: `string`
- `goal?`: `number`, default `20`
- `last?`: `number`
- `onCountChange?`: `(reps: number) => void`
- `onSet?`: `(set: RepSet) => void`. The set is over: a button was pressed, or nothing touched the phone for `idle` seconds.
- `idle?`: `number`, default `8`
- `settle?`: `number`, default `350`. Two touches closer together than this are one, in milliseconds. A chest never lands only once.
- `kg?`: `number`. Weight in the hand, in kilos, and in pounds when the unit says so.
- `unit?`: `'kg' \| 'lb'`, default `'kg'`
- `sound?`: `boolean`
- `height?`: `number \| string`, default `560`
- `words?`: `Partial<RepCountWords>`
- `locale?`: `string`

```tsx
const SETS = (s: RepSet[]) => <p className="sz-num" style={{ margin: '12px 0 0', minHeight: '1.5em' }}>{s.map(x => `${x.reps} in ${x.seconds} s`).join(', ')}</p>;
export function PushUps() { const [s, set] = React.useState<RepSet[]>([]); return <div style={{ maxWidth: 400, margin: '0 auto' }}><RepCount name="Push-ups" goal={20} last={18} height={600} onSet={x => set(l => [...l, x])} />{SETS(s)}</div>; }
```

## Run trace (`run-trace`)

A run drawn as a ribbon that gets thicker where you were fast. Slide along it to be there again. Take the ribbon by both ends and pull: the route uncurls into a line with its hills and splits.. On a phone: Slide a finger along the way. It stays on your road where the route crosses itself. Pull with two fingers, or press the button, to make it straight.

Do: Runs, rides, walks and rows: anything that was recorded with places and times. `hide={200}` before somebody shares it, so the picture does not show their front door. `look="line"` for a list of runs that can be compared.
Avoid: Showing the way to go. Use `trip-line` or `route-run`.

**RunTrace** A run as a ribbon: thick where you were fast, thin where you were slow, cut at every kilometre. Slide along it to be there again, or take it by both ends and pull it straight.
- `points`: `RunPoint[]`. What the watch wrote down, in order.
- `unit?`: `'km' \| 'mi'`, default `'km'`
- `measure?`: `'pace' \| 'speed'`, default `'pace'`
- `at?`: `number \| null`. Where you are on the run, in metres from the start. `null` shows the whole run.
- `defaultAt?`: `number \| null`, default `null`
- `onAtChange?`: `(metres: number \| null) => void`
- `straight?`: `boolean`. The ribbon pulled into a line: hills, speed and every kilometre beside each other.
- `defaultStraight?`: `boolean`, default `false`
- `onStraightChange?`: `(straight: boolean) => void`
- `hide?`: `number`, default `0`. Metres at both ends that are never drawn, so a picture you share does not show where you live. Cut them off on your server too before others get the data.
- `land?`: `RunLand[]`. Water, parks and streets to draw underneath.
- `height?`: `number`, default `340`
- `look?`: `'full' \| 'line'`, default `'full'`. `line` is the ribbon alone, for a row in a list.
- `outOf?`: `number`
- `top?`: `number`, default `measure === 'speed' ? 32 : 12`. The highest speed to believe, in metres a second. Jumps above it are thrown away.
- `words?`: `Partial<RunTraceWords>`
- `locale?`: `string`

```tsx
const HARBOUR = record([[300, 1500, 2.7, 6], [520, 1180, 2.9, 6], [420, 820, 3.05, 8], [640, 520, 3.1, 14], [1050, 420, 2.7, 31], [1420, 560, 2.45, 46], [1690, 390, 3.5, 34], [2080, 470, 3.6, 12], [2260, 820, 3.15, 8], [2010, 1130, 3.1, 7], [1620, 1060, 3.05, 7], [1390, 1290, 3.2, 6], [1500, 1620, 3.6, 5], [1180, 1810, 3.75, 5], [760, 1760, 3.2, 5], [470, 1690, 2.5, 6]]);
const LAND: RunLand[] = [
  { kind: 'water', name: 'Old harbour', points: [[640, 800], [900, 700], [1240, 800], [1540, 860], [1740, 900], [1500, 980], [1230, 1180], [1290, 1420], [1240, 1600], [960, 1640], [690, 1560], [660, 1240], [580, 1000]].map(([x, y]) => ({ x: x!, y: y! })) },
  { kind: 'park', name: 'Fort hill', points: [[1130, 100], [1500, 60], [1640, 230], [1400, 380], [1180, 330]].map(([x, y]) => ({ x: x!, y: y! })) },
  { kind: 'road', points: [[-300, 650], [420, 620], [1000, 300], [1080, -200]].map(([x, y]) => ({ x: x!, y: y! })) }, { kind: 'road', points: [[1700, 2300], [1790, 1500], [2280, 1240], [2900, 1200]].map(([x, y]) => ({ x: x!, y: y! })) }, { kind: 'road', points: [[2080, 470], [2500, 200], [2560, -200]].map(([x, y]) => ({ x: x!, y: y! })) }, { kind: 'road', points: [[-300, 1900], [470, 1690], [560, 2300]].map(([x, y]) => ({ x: x!, y: y! })) },
];
export function RoundTheHarbour() { return <div style={{ maxWidth: 560, margin: '0 auto' }}><RunTrace points={HARBOUR} land={LAND} locale="en-GB" height={360} /></div>; }
```

## Set log (`set-log`)

Weight, reps and rest for a lift, logged with one thumb. Pull sideways and real plates slide onto the bar.. On a phone: Pull anywhere on the bar, slide along the reps, press once. The button turns into the rest timer.

Do: Gym and coaching apps. `bar={0}` for machines and dumbbells. A ruler takes the place of the bar. Tap a finished set to change it.
Avoid: Exercises without weight. Use the interval timer.

**SetLog** Log a set with one thumb. You pull weight onto the bar, slide to the reps, and the button you press becomes the rest timer.
- `name`: `string`
- `sets?`: `LiftSet[]`
- `defaultSets?`: `LiftSet[]`, default `[]`
- `onSetsChange?`: `(sets: LiftSet[]) => void`
- `onLog?`: `(set: LiftSet, index: number) => void`
- `planned?`: `number`, default `3`. How many sets are planned.
- `last?`: `LiftSet`
- `start?`: `LiftSet`
- `unit?`: `'kg' \| 'lb'`, default `'kg'`
- `step?`: `number`, default `unit === 'kg' ? 2.5 : 5`. The smallest jump.
- `bar?`: `number`, default `unit === 'kg' ? 20 : 45`
- `plates?`: `readonly number[]`, default `PLATES[unit]`
- `maxWeight?`: `number`, default `400`
- `maxReps?`: `number`, default `12`
- `rest?`: `number`, default `90`. Seconds between sets. `0` turns the timer off.
- `onRestEnd?`: `() => void`
- `next?`: `React.ReactNode`
- `words?`: `Partial<SetLogWords>`
- `locale?`: `string`

```tsx
export function BenchPress() { return <div style={{ maxWidth: 400, margin: '0 auto' }}><SetLog name="Bench press" last={{ weight: 80, reps: 5 }} defaultSets={[{ weight: 80, reps: 5 }]} start={{ weight: 82.5, reps: 5 }} planned={4} rest={90} /></div>; }
```

## Week load (`week-load`)

A training week as weights on a beam. Move a hard day and see if the week still carries it. The beam bends under real weight, and it gives way between two hard days in a row.. On a phone: Drag a weight to another hook. The beam answers before you let go. Or touch a weight and move it with the two arrows.

Do: Running, riding, lifting and team training. `usual` is what the last four weeks weighed. Leave it out for somebody new. `look="row"` for a coach with many people.
Avoid: Saying that somebody will get hurt. It is a rule of thumb for planning. Appointments with a time. Use `schedule`.

**WeekLoad** Seven hooks on one beam. Take a hard day and hang it somewhere else, and see before you let go if the week still carries it.
- `sessions?`: `LoadSession[]`
- `defaultSessions?`: `LoadSession[]`, default `[]`
- `onSessionsChange?`: `(sessions: LoadSession[]) => void`
- `onMove?`: `(session: LoadSession, from: number) => void`
- `usual?`: `number`. What the last four weeks weighed on average, counted the same way. Left out for somebody new: then nothing is said about it.
- `limit?`: `number`, default `1.3`
- `start?`: `Date`. The first day of the week.
- `today?`: `number`
- `unit?`: `'km' \| 'mi'`, default `'km'`
- `readOnly?`: `boolean`
- `look?`: `'full' \| 'row'`, default `'full'`
- `height?`: `number`
- `onWeigh?`: `(week: WeekWeight) => void`
- `words?`: `Partial<WeekLoadWords>`
- `locale?`: `string`

```tsx
const MONDAY = new Date(2026, 11, 21), USUAL = 1500;
const WEEK: LoadSession[] = [
  { id: 'a', day: 0, name: 'Easy run', minutes: 40, effort: 3, km: 6.5, done: true }, { id: 'b', day: 1, name: 'Hills, 8 times 60 seconds', minutes: 50, effort: 8, km: 9, done: true }, { id: 'c', day: 2, name: 'Strength', minutes: 35, effort: 5, kg: 3420, text: 'Squat, calf raise, push-ups', done: true },
  { id: 'd', day: 4, name: 'Tempo, 20 minutes steady', minutes: 45, effort: 7, km: 8.5 }, { id: 'e', day: 5, name: 'Long run', minutes: 85, effort: 7, km: 14 },
];
export function MoveAHardDay() { return <div style={{ maxWidth: 560, margin: '0 auto' }}><WeekLoad defaultSessions={WEEK} usual={USUAL} start={MONDAY} today={3} locale="en-GB" /></div>; }
```
