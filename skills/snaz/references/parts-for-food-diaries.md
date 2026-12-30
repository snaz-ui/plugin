# For food diaries

## Day window (`day-window`)

A day as a ring, with your hours cut loose from it. Pull either end, also across midnight. The hours of your window stand out of the ring. Opening early is simply a new time, and nothing scolds.. On a phone: Pull an end round with the thumb, or take the whole window in the middle and turn it. Below lies the one button for right now.

Do: Eating hours, sleep, a shift, cheap electricity, quiet hours, when a bar is open. Store what `onChange` gives you: the times on the wall for the person, and the two real moments for reminders and sums. They are right on every night of the year. Set `shortest` and `longest` to what is safe in your field. The ends stop there. A day off is `null` for that day. It is a proper day and not a gap.
Avoid: Counting down to the end, flames, longest ever, praise for going without. They push people who should not be pushed. Offering fasting to anybody under 18, or without asking about pregnancy, diabetes and eating disorders first. Windows longer than a day. Take Date range picker.

**DayWindow** A day as a ring, with your window cut loose from it. Pull either end, also across midnight. Opening early is simply a new time.
- `usual`: `DayWindowSpan`. The window on a normal day, on the clock of the wall: `{ from: '12:00', to: '20:00' }`.
- `days?`: `DayWindowDays`
- `defaultDays?`: `DayWindowDays`
- `onChange?`: `(days: DayWindowDays, change: DayWindowChange) => void`
- `onUsual?`: `(usual: DayWindowSpan) => void`. Shown when today differs, to make today the usual.
- `zone?`: `string`
- `now?`: `Date \| number`
- `shortest?`: `number`, default `1`. Shortest and longest it may be, in hours. The ends stop there.
- `longest?`: `number`, default `20`
- `step?`: `number`, default `5`
- `single?`: `boolean`
- `noOff?`: `boolean`
- `marks?`: `{ from: string; to: string; label: string }[]`, default `[]`. Other hours on the same day, drawn as a thin line around it: sunset, cheap electricity, medicine that needs food.
- `also?`: `{ zone: string; place: string }[]`, default `[]`
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<DayWindowWords>`

```tsx
const box = { maxWidth: 400, margin: '0 auto' };
export function EatingHours() { const [usual, setUsual] = React.useState<DayWindowSpan>({ from: '11:30', to: '19:30' }); return <div style={box}><DayWindow usual={usual} onUsual={setUsual} zone="Europe/Lisbon" now={Date.UTC(2026, 11, 26, 10, 5)} shortest={6} longest={16} locale="en-GB" /></div>; }
```

## Guess band (`guess-band`)

A guess that looks like one, and the single question that would narrow it most. Each answer lies where it would put the ends. Press it and the strands are pushed together.. On a phone: The same, with answers as wide as the thumb needs. Hold one to see what it would do, let go beside it to change your mind.

Do: Any number from an AI: calories, a repair price, the value of a house, the time of arrival. Give every answer the amount it adds. The part adds them up, asks the most useful question first and stops asking when nothing would change. `numbers={false}` shows only how wide the guess is. Offer that wherever calories are shown. Your own model may work out the next guess: change `low` and `high` and the band moves there.
Avoid: Numbers that are known. Write them down. More than four or five questions. People came for an answer. Ends that are closer than you can stand behind. A wide honest band is worth more than a narrow wrong one.

**GuessBand** A guess with soft ends, and the one question that closes it most. Press an answer and the strands are pushed together in front of you.
- `low`: `number`. The guess before any question: its two ends and the likely number. What the questions add comes on top.
- `high`: `number`
- `likely?`: `number`
- `label?`: `React.ReactNode`. What is being guessed, in a few words.
- `unit?`: `string`
- `format?`: `(n: number) => string`
- `step?`: `number`, default `1`. The smallest step worth saying. Wide guesses are rounded further by themselves.
- `questions?`: `GuessQuestion[]`, default `[]`. What could be asked. The one that closes the guess the most is asked first, and only one at a time.
- `said?`: `GuessSaid`
- `defaultSaid?`: `GuessSaid`
- `onSaid?`: `(said: GuessSaid, guess: GuessSpan) => void`
- `numbers?`: `boolean`, default `true`. `false` shows how wide the guess is and never a number, for people who are better off without.
- `scale?`: `[number, number]`. Ends of the scale. Left out, the guess fills it at first and closes from there.
- `size?`: `'md' \| 'sm'`, default `'md'`
- `locale?`: `string`
- `words?`: `Partial<GuessBandWords>`

```tsx
const box = { maxWidth: 560, margin: '0 auto' };
const BIRYANI: GuessQuestion[] = [
  { id: 'fat', ask: 'How was it cooked?', usual: 'home', answers: [{ id: 'light', label: 'With a little oil', low: 40, high: 90 }, { id: 'home', label: 'As at home', low: 110, high: 180 }, { id: 'ghee', label: 'Shining with ghee', low: 210, high: 330 }] },
  { id: 'cut', ask: 'Which piece of chicken?', usual: 'leg', answers: [{ id: 'breast', label: 'Breast', low: 110, high: 140 }, { id: 'leg', label: 'Leg, with skin', low: 170, high: 220 }, { id: 'two', label: 'Two pieces', low: 240, high: 300 }] },
];
export function ChickenBiryani() { return <div style={box}><GuessBand label="Chicken biryani, one plate" unit="kcal" low={330} high={390} questions={BIRYANI} locale="en-IN" /></div>; }
```

## Plate cut (`plate-cut`)

The photo of a meal, cut into its foods. Every piece can be pulled, renamed, cut or rubbed out. Pull the edge of a food and its portion follows. Pour the oil that no camera sees over it, and the guess closes.. On a phone: Press a food, then pull anywhere on the picture, so the thumb never covers what it changes. Carry a bottle over the food to pour. The page scrolls until a food is picked.

Do: A photo calorie counter, counting carbs for diabetes, food waste, what somebody in a care home has eaten. Your own model finds the foods and gives each an edge, a unit people really use (roti, ladles, handfuls) and how far it may be off. The part draws and adds up, nothing more. Put oil, butter, sauce and sugar in `hidden`. That is where photo apps are a third too low. A dish many people eat from is `form: "shared"`: the person pulls their own wedge of it. Remember what people corrected and start from there next time. `onChange` gives you the whole meal. Offer `numbers={false}` in the settings. It is the same part without a single number.
Avoid: Counting down what is "left" today, red and green, or praise for a small plate. They are known to harm people. Showing one exact number. The span is the truth. Cutting a stew into ten ingredients. A mixed dish is one piece.

**PlateCut** The photo of a meal, cut into its foods. Pull an edge to change a portion, pour in what no camera sees, and correct every piece that is wrong.
- `src?`: `string`. The photo. Or put your own picture inside as children.
- `alt?`: `string`
- `ratio?`: `number`, default `1`
- `value?`: `PlateMeal`. The foods with their edges and what may be hidden, from your own model. This part never guesses and never sends anything.
- `defaultValue?`: `PlateMeal`
- `onChange?`: `(meal: PlateMeal) => void`
- `known?`: `PlateOther[]`. Foods you have numbers for, for names people type themselves.
- `unit?`: `string`, default `'kcal'`
- `numbers?`: `boolean`, default `true`. `false` shows no number anywhere, only the foods. Offer it to everybody.
- `reading?`: `boolean`. Your model is still looking.
- `onKeep?`: `(meal: PlateMeal) => void`
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<PlateCutWords>`

## Usual tray (`usual-tray`)

What you always have at this hour, already laid out. One press writes it down. Your usual lies there as the real things. Lift one off and the button says "Without the banana".. On a phone: Press a thing to take it off, or lift it with the thumb and let go beside the tray. The button lies on the edge of the tray, where the thumb is.

Do: Breakfast, water, coffee orders, the weekly shop, a regular at the till, medicine from a plan you pass in. Give `history` as it is. The same weekday counts most, a weekend is a different day, and what was long ago fades. Give `now` an earlier time in the evening and people catch up on lunch with one press. Put your search or camera in as children, for the days that are different.
Avoid: Deciding what medicine is due. Pass `usual` from a plan somebody responsible made. Reminders to keep a row of days going. An empty hour is only an hour. Filling an empty tray with your suggestions. Then it is a shop window.

**UsualTray** Your usual for this hour of this weekday, laid out as the real things. One press writes it down. Take something off first if today is different.
- `history`: `TrayEntry[]`. What was had before, newest or oldest first. The part learns from nothing else.
- `now?`: `Date \| number \| string`. The time it is laid out for. Left out, now. Give an earlier time to catch up on lunch in the evening.
- `zone?`: `string`
- `weekend?`: `number[]`
- `usual?`: `{ on: TrayThing[]; beside?: TrayThing[] }`. Your own usual, when you know it better: from a plan, a pharmacist, a standing order.
- `onLog?`: `(things: TrayThing[], at: Date) => void \| Promise<unknown>`. Return a promise and the tray says it is written down only after your app did.
- `onTakeBack?`: `() => void \| Promise<unknown>`
- `children?`: `React.ReactNode`. Stands under the tray: a search, a camera, whatever comes when today is different.
- `locale?`: `string`
- `words?`: `Partial<UsualTrayWords>`

```tsx
const box = { maxWidth: 640, margin: '0 auto' }, wait = () => new Promise<void>(r => setTimeout(r, 500));
const MORNINGS: TrayEntry[] = Array.from({ length: 28 }, (_, i) => { const d = new Date(2026, 11, 28 - 1 - i, 7, 5 + ((i * 7) % 25)), free = d.getDay() % 6 === 0; return { at: d, things: free ? [T.egg!, T.toast!, T.coffee!] : [T.oats!, ...(i % 6 === 2 ? [T.berries!] : [T.banana!]), T.coffee!, ...(i % 8 === 3 ? [T.honey!] : [])] }; });
export function MondayBreakfast() { return <div style={box}><UsualTray history={MORNINGS} now={new Date(2026, 11, 28, 7, 10)} locale="en-GB" onLog={wait} onTakeBack={wait} /></div>; }
```
