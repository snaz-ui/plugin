# For therapy

## Pair day (`pair-day`)

One day in two halves, yours and somebody else’s. When both are in, it closes. Every day is cut along its own line, so only the two halves of that day fit together.. On a phone: Press your half in with a thumb. Hold the open half of the other one to knock.

Do: Two people who do something every day and are far apart: the walk, the tablets, one page, no drink. Give `private` when only one of them may know what it is. The other one sees that it is done. Leave the task out of what your server sends, too. Give both time zones. A half can go in until the day is over for both, and a knock at night waits until eight in the morning there. Start with `PairInvite`: a code that can be read out on the phone.
Avoid: More than two. For a group there are other parts. Saying who missed how many days. The days before never show whose half it was, and nothing here counts. Knocking by itself. A knock is sent by a person.

**PairDay** One day as one piece with two halves, yours and somebody else's. Press yours in. When both are in, the day closes.
- `me`: `PairPerson`
- `them`: `PairPerson`
- `today`: `PairDate`
- `past?`: `PairDate[]`, default `[]`. Days before, the oldest first. They show closed, open or a day off, and never whose half was missing.
- `onMine?`: `(half: PairHalf, date: string) => void`. They pressed their own half in, or took it back.
- `onKnock?`: `(knock: { date: string; after?: Date }) => void`
- `knocked?`: `boolean`. The other one knocked.
- `now?`: `number \| Date`
- `locale?`: `string`
- `words?`: `Partial<PairDayWords>`

**PairInvite** How two people find each other. Your half has your code on it, theirs is open for the code they tell you.
- `me?`: `Pick<PairPerson, 'name' \| 'src'>`. You, for the moment in which the two halves close.
- `code`: `string`
- `until?`: `Date \| string \| number`
- `link?`: `string`
- `onJoin`: `(code: string) => Promise<Pick<PairPerson, 'name' \| 'src'> \| null \| undefined>`. Looks for the person behind a code. Answer with nothing when there is none. Limit the tries on your server.
- `onPair`: `(code: string, person: Pick<PairPerson, 'name' \| 'src'>) => Promise<unknown> \| void`. They said that this is the right person.
- `onShare?`: `(text: string) => void`
- `locale?`: `string`
- `words?`: `Partial<PairInviteWords>`

```tsx
const box = { maxWidth: 760, margin: '0 auto' }, NOW = Date.UTC(2026, 11, 26, 11, 40), IN = { at: NOW }, OFF = { off: true };
const past = (s: string): PairDate[] => [...s].map((c, i) => ({ date: new Date(Date.UTC(2026, 11, 26 - s.length + i)).toISOString().slice(0, 10), mine: c === 'x' || c === 'm' ? IN : c === 'r' ? OFF : {}, theirs: c === 'x' || c === 't' ? IN : c === 'r' ? OFF : {} }));
const useDay = (first: PairDate) => { const [d, set] = React.useState(first); return [d, (mine: PairHalf) => set({ ...d, mine })] as const; };
export function MeAndJun() { const [d, mine] = useDay({ date: '2026-12-26', theirs: { at: Date.UTC(2026, 11, 26, 0, 12) } }); return <div style={box}><PairDay locale="en-GB" now={NOW} me={{ name: 'Amara Okafor', task: 'Walk round the lake', timeZone: 'Africa/Lagos' }} them={{ name: 'Jun Tanaka', task: 'Twenty minutes of piano', timeZone: 'Asia/Tokyo' }} today={d} onMine={mine} onKnock={() => {}} past={past('xxtxxrrxxxomxx')} /></div>; }
```

## Put away (`put-away`)

Takes one whole subject out of the app with one quiet press. Nothing is deleted. Hold the box, and everything about it lifts off the page and goes in. Let go early, and it all comes back.. On a phone: Press and hold the box with a thumb. Tap a thing first to keep it out.

Do: After a loss, a separation, a pet that died, a wedding that will not happen, or anything else somebody does not want to meet by surprise. Do what the order says: `quiet` lists the kinds of things to stop, also new ones, and `until` is the last quiet day. Stop them everywhere: in the app, in mails and on the lock screen. Give `hard` the days that hurt. It never comes back within two weeks of one of them. Put it where people find it without searching: in the menu of a picture, a person or a pet.
Avoid: Asking why, or asking whether they are sure. Everything can come back, so there is nothing to be sure about. Offering it by yourself, because your data says that somebody has died. Deleting things. For that use Hold to confirm.

**PutAway** Takes one whole subject out of the app with one quiet press. Everything lifts off the page and goes into a box, and only the person can open it again.
- `subject`: `string`. What it is all about, in the person's own words: "Luna", "The wedding".
- `things`: `PutThing[]`
- `put?`: `PutOrder \| null`. The order that is in force. Give it back to show the closed box.
- `onPut`: `(order: PutOrder) => Promise<unknown> \| void`. Do what the order says. The box closes only after this is done, and everything comes back when it fails.
- `onOpen?`: `(order: PutOrder) => Promise<unknown> \| void`. Ask for the lock of the device here, if you like. If it fails, the box stays closed.
- `lengths?`: `(number \| null)[]`, default `[null, 90, 365]`. Choices for how long, in days. `null` is until they open it.
- `hard?`: `string[]`
- `kinds?`: `PutKind[]`, default `PUT_KINDS as PutKind[]`. Kinds of things your app has. The person is told about the ones that do not lie on the page.
- `now?`: `number \| Date`
- `locale?`: `string`
- `words?`: `Partial<PutAwayWords>`

```tsx
const box = { maxWidth: 820, margin: '0 auto' }, NOW = new Date(2026, 11, 26, 10, 0), wait = () => new Promise(r => setTimeout(r, 500));
const LUNA: PutThing[] = [
  { id: 'p1', kind: 'picture', text: 'Luna on the blanket', src: './photos/cat.jpg' }, { id: 'r1', kind: 'reminder', text: 'Luna, tablet with food', at: new Date(2026, 11, 26, 8, 0) },
  { id: 'm1', kind: 'mail', from: 'Tierpraxis Lindenhof', text: 'Luna is due for her vaccination' }, { id: 'd1', kind: 'day', text: 'Luna turns 12', at: new Date(2027, 1, 9) }, { id: 'o1', kind: 'offer', from: 'Cat food', text: '20% off for senior cats' }, { id: 's1', kind: 'suggestion', text: 'Toys Luna might like' },
];
export function Luna() { return <div style={box}><PutAway locale="en-GB" subject="Luna" now={NOW} hard={['2026-12-02', '2015-02-09']} things={LUNA} onPut={wait} onOpen={wait} /></div>; }
```

## Thought scale (`thought-scale`)

A thought on one side of a beam, what speaks for it and against it, and the thought written again. The paper you write on is the weight. Carry it over the scale and the beam already leans.. On a phone: Write on the paper, then pull it up by its corner onto a side, or press the side. Hold anything on the scale to move it over.

Do: The page between two sessions: the person fills it in, and brings it along. Looking at it together: `readOnly` shows the same scale without anything to press. What happened weighs twice as much as what feels so. The person says which it is, and can change it. Any question with two sides: whether to move, whether to take the job. Change the words.
Avoid: A result, a score, or a chart of scales over time. A level beam is not better than a leaning one. Judging what somebody wrote, or offering them a nicer thought. A bad moment. Open the crisis steps then, nobody writes with shaking hands.

**ThoughtScale** A thought lies on one side of a beam. Lay on it what speaks for it, and on the other side what speaks against it, then write it again. There is no result.
- `value?`: `ThoughtRecord`. The thought, what lies on both sides, and how it was written again.
- `defaultValue?`: `Partial<ThoughtRecord>`
- `onChange?`: `(record: ThoughtRecord) => void`
- `readOnly?`: `boolean`. Only shows it, for looking at it together.
- `words?`: `Partial<ThoughtScaleWords>`

```tsx
const box = { maxWidth: 1000, margin: '0 auto' };
const WORK: ThoughtRecord = { happened: 'Tuesday, after the review with Lena', thought: 'They only keep me because nobody has noticed yet.', reasons: [
  { id: 'a', text: 'My report was a week late in October.', side: 'for' }, { id: 'b', text: 'Next to Priya I am slow.', side: 'for', feeling: true },
  { id: 'c', text: 'Lena asked me to lead the Oslo project.', side: 'against' }, { id: 'd', text: 'Two people came to me for help this week.', side: 'against' }, { id: 'e', text: 'My contract was made permanent in June.' },
] };
export function OnTheScale() { return <div style={box}><ThoughtScale defaultValue={WORK} /></div>; }
```
