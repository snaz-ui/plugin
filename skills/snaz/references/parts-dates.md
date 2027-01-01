# Dates

## Booking slots (`booking-slots`)

Pick a service, then a time that is long enough for it. The part works out which times fit. What you book is a piece of the right length. It drops into the free places of a day drawn to scale.. On a phone: Large time buttons under each day, with the shape of the day above them. Closed days are one quiet line.

Do: Barbers, salons, clinics, garages and lessons: pass `hours`, `taken` and `services`, and nothing else. Calls, viewings and classes: pass ready-made `slots`. Every time is shown on the reader's own clock. `view="month"` when free days lie weeks apart. Throw an error in `onConfirm` when a time is gone. The message is shown and the time is let go.
Avoid: Free choice of any minute. Use a date picker and a time picker. A plan of your own week. Use a schedule.

**BookingSlots** Pick what you want, then a time that is long enough for it. The days are drawn to scale, and what you picked is a piece of the right length.
- `hours?`: `OpeningHours`. The easy way: when the place is open. The part works out which times fit.
- `taken?`: `TakenTime[]`
- `step?`: `number`, default `30`
- `notice?`: `number`, default `0`
- `slots?`: `BookingSlot[]`. Or ready-made times, if your own system works them out.
- `services?`: `BookingService[]`. What people can book. The one they choose decides which times fit.
- `service?`: `string \| null`
- `defaultService?`: `string \| null`
- `onServiceChange?`: `(id: string \| null) => void`
- `duration?`: `number`, default `30`. Minutes each visit takes, when you do not pass `services`. May change at any time.
- `value?`: `BookingSlot \| null`
- `onChange?`: `(slot: BookingSlot \| null) => void`
- `onConfirm?`: `(slot: BookingSlot) => unknown`. Runs when someone confirms. Give back a promise and the button waits. Throw an error and its message is shown, with the time released.
- `confirmLabel?`: `string`
- `soldOutLabel?`: `string`
- `view?`: `'days' \| 'month'`, default `'days'`. Days drawn to scale, or a month next to the times of one day.
- `days?`: `number`, default `7`
- `ahead?`: `number`, default `28`
- `timeZone?`: `string`. With `hours`: the clock of the place. With `slots`: the clock the times are shown on.
- `defaultTimeZone?`: `string`
- `onTimeZoneChange?`: `(zone: string) => void`
- `fixedTimeZone?`: `boolean`
- `onDayChange?`: `(day: Date) => void`. Called when another day is opened, so you can load it.
- `loading?`: `boolean`
- `today?`: `DateLike`
- `now?`: `Date`
- `hour12?`: `boolean`
- `locale?`: `string`
- `weekStartsOn?`: `number`
- `words?`: `Partial<BookingWords>`. Your own words, for another language or another tone.

```tsx
const TODAY = new Date(2026, 11, 26);
const HOURS: OpeningHours = { 'tue-fri': DAY, sat: { ...DAY, close: '17:00' }, '2026-12-26': null, '2026-12-31': 'New Year', '2027-01-01': 'New Year' };
const TAKEN: TakenTime[] = [['29T10:45', 60], ['29T14:00', 90], ['29T16:15', 45], ['29T18:00', 60], ['30T10:00', 120], ['30T14:45', 30], ['30T16:30', 60]].map(([t, minutes]) => ({ start: `2026-12-${t}`, minutes: minutes as number })).concat([{ start: '2027-01-02T10:45', minutes: 45 }, { start: '2027-01-02T14:00', minutes: 75 }]);
const CUTS: BookingService[] = [
  { id: 'cut', name: 'Haircut', said: 'a haircut', minutes: 45, price: '€24' }, { id: 'fade', name: 'Skin fade', said: 'a skin fade', minutes: 60, price: '€28' }, { id: 'beard', name: 'Beard', said: 'a beard with hot towel', note: 'with hot towel', minutes: 30, price: '€16' }, { id: 'both', name: 'Haircut and beard', said: 'a haircut and beard', minutes: 75, price: '€36' },
];
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function Barber() { return <div style={{ maxWidth: 940 }}><BookingSlots aria-label="Book with Tomás" hours={HOURS} taken={TAKEN} services={CUTS} defaultService="fade" today={TODAY} timeZone="Europe/Lisbon" locale="en-GB" confirmLabel="Book the chair" onConfirm={() => wait(700)} /></div>; }
```

## Calendar (`calendar`)

Pick a day, several days, or a stretch of days. A range is one piece cut from the month, and it stretches with your finger.. On a phone: One month at full width with 46px days. Swipe to change month, drag either end of a stretch to adjust it.

Do: Put a price or a count under each day with `footnote`, so people compare without opening anything. Show two months for stays and trips. Turn off days that cannot be picked, so nobody finds out later.
Avoid: Birthdays. Nobody wants to go back 400 months; use a date wheel or let them type. Typing-heavy forms. Use the date picker, which reads "next Friday".

**CalendarDots** Small dots for a day that has something on it. Return it from `footnote`.
- `tones`: `string[]`
- `label?`: `string`

**Calendar**
- `month?`: `Date`. The month in view. Leave it out and the calendar looks after itself.
- `defaultMonth?`: `Date`
- `onMonthChange?`: `(month: Date) => void`
- `numberOfMonths?`: `number`. Months side by side on wide screens. Phones and narrow boxes always get one, and swipe.
- `disabled?`: `CalendarMatcher`. Days that cannot be picked.
- `reason?`: `(date: Date) => string \| undefined`
- `words?`: `Partial<CalendarWords>`
- `minDate?`: `DateLike`
- `maxDate?`: `DateLike`
- `footnote?`: `(date: Date) => CalendarNote`. A price, a count or `<CalendarDots>` under each day.
- `compare?`: `DateRange`. A second, quieter range, for "compared with".
- `weekStartsOn?`: `0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6`. 0 is Sunday. Left out, the language decides.
- `showWeekNumber?`: `boolean`
- `showOutsideDays?`: `boolean`. Days of the months before and after, in grey. On for one month, off for two.
- `fixedWeeks?`: `boolean`. Always six rows, so nothing below moves.
- `locale?`: `string`. Language tag such as 'fr' or 'ar-EG'.
- `today?`: `DateLike`
- `block?`: `boolean`. Fill the width of the box. Phones always do.
- `footer?`: `React.ReactNode`
- `autoFocus?`: `boolean`. Put the cursor on a day as soon as it appears.
- `captionLayout?`: `string`
- `mode?`: `'single'`
- `selected?`: `Date \| undefined`
- `defaultSelected?`: `Date`
- `onSelect?`: `(date: Date \| undefined, picked: Date) => void`
- `required?`: `boolean`
- `max?`: `number`
- `min?`: `number`
- `excludeDisabled?`: `boolean`

## Countdown (`countdown`)

Time left until something, as rolling digits, falling cards or plain text. Every digit falls or rolls by itself, and at zero the whole thing opens to what comes next.. On a phone: Keeps the right time after the phone was locked, and gives a tap when it ends.

Do: Launches, sales, tickets held for ten minutes, a code that runs out. Put what happens next inside. It takes the place of the numbers.
Avoid: False hurry. If the offer does not end, do not count down to it.

**Countdown** Time left until something. Ends with whatever you put inside.
- `to`: `Date \| string \| number`. The moment it ends.
- `look?`: `'roll' \| 'flip' \| 'plain'`, default `'roll'`. `flip` is a board of cut cards that fall over. `roll` rolls the digits. `plain` is text for a sentence, such as 04:12.
- `units?`: `Unit[]`. Which parts to show. Left out: days only when there are any.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `labels?`: `Partial<Record<Unit, string>> \| false`
- `onDone?`: `() => void`
- `children?`: `React.ReactNode`
- `clock?`: `() => number`. The clock it goes by. Useful when your server knows the time better, and for tests.

```tsx
const useSoon = (sec: number) => { const [run, again] = React.useReducer((n: number) => n + 1, 0), to = React.useMemo(() => Date.now() + sec * 1000 + 400, [sec, run]); return [to, again] as const; };
export function DoorsOpen() {
  const [to] = useSoon(2 * 86400 + 6 * 3600 + 41 * 60 + 12);
  return <Card style={{ maxWidth: 460 }}><CardHeader><CardTitle>Nils Frahm, Funkhaus Berlin</CardTitle><CardDescription>Doors open in</CardDescription></CardHeader><Countdown to={to} look="flip">The doors are open.</Countdown><Button block size="lg">Show my ticket</Button></Card>;
}
```

## Date picker (`date-picker`)

A field for one date. Write "next Friday" or "3 Mar", or pick it. Type "next friday" and it becomes a date while you watch.. On a phone: Opens a sheet with a full width calendar, quick choices and a place to type.

Do: Delivery, due dates, appointments: anything within a year or so. Set `min` and `max`. The message says which day is the limit. Use `prefer="past"` for things that already happened, such as a purchase.
Avoid: Birthdays. Use a date wheel. Choosing between a handful of free days. Show them with a date strip.

**DatePicker** Type "next friday", "3 mar" or "in 2 weeks", or pick from the calendar. The form gets `2026-12-26`.
- `value?`: `Date \| null`
- `defaultValue?`: `Date \| null`, default `null`
- `onChange?`: `(date: Date \| null) => void`
- `min?`: `DateLike`. First and last day that can be chosen.
- `max?`: `DateLike`
- `unavailable?`: `CalendarMatcher`
- `presets?`: `DatePickerPreset[] \| false`. Quick choices under the calendar. `false` hides them, a list replaces them.
- `footnote?`: `(date: Date) => CalendarNote`. A price or a count under each day.
- `reason?`: `(date: Date) => string \| undefined`
- `words?`: `Partial<CalendarWords>`
- `format?`: `Intl.DateTimeFormatOptions`, default `{ day: 'numeric', month: 'short', year: 'numeric' }`. How the chosen day is written.
- `locale?`: `string`
- `weekStartsOn?`: `0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6`
- `today?`: `DateLike`
- `prefer?`: `'future' \| 'past'`. When someone leaves out the year, which way to look. `past` suits dates that have happened.
- `open?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `clearable?`: `boolean`

```tsx
const TODAY = new Date(2026, 11, 26), D = (m: number, d: number, y = 2026) => new Date(y, m - 1, d), narrow: React.CSSProperties = { maxWidth: 340, display: 'grid', gap: 18 };
export function RepairVisit() {
  const [visit, setVisit] = React.useState<Date | null>(D(12, 30)), [bought, setBought] = React.useState<Date | null>(null);
  return (
    <Card style={{ maxWidth: 420 }}>
      <CardHeader><CardTitle>Book a repair</CardTitle><CardDescription>Bosch Serie 6 washing machine</CardDescription></CardHeader>
      <FieldGroup>
        <Field label="When should we come?" hint="Monday to Saturday, up to three months ahead"><DatePicker value={visit} onChange={setVisit} today={TODAY} min={TODAY} max={D(3, 26, 2027)} unavailable={{ dayOfWeek: [0] }} reason={() => 'Nobody drives on Sundays'} /></Field>
        <Field label="When did you buy it?" optional><DatePicker value={bought} onChange={setBought} today={TODAY} max={TODAY} prefer="past" presets={false} placeholder="14 Mar 2024" /></Field>
      </FieldGroup>
      <CardFooter><Button block size="lg" disabled={!visit}>{visit ? `Book ${visit.toLocaleDateString('en-US', { weekday: 'long', day: 'numeric', month: 'short' })}` : 'Pick a day first'}</Button></CardFooter>
    </Card>
  );
}
```

## Date range picker (`date-range-picker`)

A stretch of days for reports, trips and leave, with shortcuts and a period to compare with. Your period and the one you compare it with are two pieces cut from one button.. On a phone: A sheet with shortcuts you can swipe, one month at a time, and one big button that says how many days.

Do: Reports: offer the stretches people ask for every week. Turn on `compare` where a number means little on its own. Trips: pass `ends` so the field says Check in and Check out.
Avoid: One day. Use the date picker.

**DateRangePicker** A stretch of days, with named shortcuts, two months on wide screens, and an earlier period to compare with.
- `value?`: `DateRange \| null`
- `defaultValue?`: `DateRange \| null`, default `null`
- `onChange?`: `(range: DateRange \| null, compared?: { from: Date; to: Date }) => void`. The second argument is the period to compare with, when there is one.
- `presets?`: `DateRangePreset[] \| false`. Named stretches such as "Last 30 days". A list replaces the usual ones, `false` hides them.
- `compare?`: `boolean`. Lets people put an earlier period next to it.
- `compareTo?`: `'off' \| 'previous' \| 'year'`
- `defaultCompareTo?`: `'off' \| 'previous' \| 'year'`, default `'previous'`
- `onCompareToChange?`: `(to: DateRangeCompare) => void`
- `ends?`: `[string, string]`. Names for the two ends, such as `['Check in', 'Check out']`. The field then splits in two and looks ahead, not back.
- `min?`: `DateLike`
- `max?`: `DateLike`
- `unavailable?`: `CalendarMatcher`
- `minDays?`: `number`
- `maxDays?`: `number`
- `footnote?`: `(date: Date) => CalendarNote`
- `reason?`: `(date: Date) => string \| undefined`
- `words?`: `Partial<CalendarWords>`
- `placeholder?`: `string`, default `'Pick dates'`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `align?`: `'start' \| 'center' \| 'end'`, default `'start'`
- `disabled?`: `boolean`
- `name?`: `string`. The form gets `name-from` and `name-to`.
- `locale?`: `string`
- `weekStartsOn?`: `0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6`
- `today?`: `DateLike`

```tsx
const TODAY = new Date(2026, 11, 26), D = (m: number, d: number, y = 2026) => new Date(y, m - 1, d), DAY = 864e5;
const sold = (d: number) => 1180 + Math.sin(d / 3.1) * 240 + Math.sin(d / 47) * 410 + ((d * 7919) % 211), sum = (r?: { from?: Date; to?: Date }) => { let t = 0; if (r?.from && r.to) for (let d = Math.round(+r.from / DAY); d <= Math.round(+r.to / DAY); d++) t += sold(d); return Math.round(t); };
export function Sales() {
  const [range, set] = React.useState<DateRange | null>({ from: D(11, 27), to: D(12, 26) }), [other, setOther] = React.useState<{ from: Date; to: Date } | undefined>({ from: D(10, 28), to: D(11, 26) }), [how, setHow] = React.useState<DateRangeCompare>('previous');
  const now = sum(range ?? undefined), was = sum(other), by = was ? ((now - was) / was) * 100 : 0;
  return (
    <Card pad="lg" style={{ maxWidth: 560 }}>
      <DateRangePicker aria-label="Report dates" today={TODAY} compare compareTo={how} onCompareToChange={setHow} value={range} onChange={(r, c) => { set(r); setOther(c); }} />
      <div>
        <Text size="sm" ink={2}>Sales</Text>
        <NumberRoll value={now} locale="en-US" format={{ style: 'currency', currency: 'USD', maximumFractionDigits: 0 }} className="sz-display-type" style={{ fontSize: 'clamp(2.4rem, 12cqi, var(--sz-t-5xl))', lineHeight: 1.15 }} />
        <div style={{ display: 'flex', alignItems: 'center', gap: 8, minHeight: 28 }}>{was > 0 ? <><Badge tone={by >= 0 ? 'good' : 'bad'}>{`${by >= 0 ? '+' : ''}${by.toFixed(1)}%`}</Badge><Text size="sm" ink={2}>{how === 'year' ? 'against the same days last year' : 'against the period before'}</Text></> : <Text size="sm" ink={3}>Nothing to compare with</Text>}</div>
      </div>
    </Card>
  );
}
```

## Date strip (`date-strip`)

One week, cut into seven days. For apps people open every day. The mark goes to the day you touch the way your look moves: cut across, stamped, hopped or sewn. A closed day tells you why.. On a phone: Swipe for the next week. It follows the finger and always stops on a whole week.

Do: Fitness, food, habits, classes and bookings within a few weeks. Show how each day went with `progress`, `dots` or a `footnote`.
Avoid: Dates months away. Use a date picker.

**DateStrip** One week cut into seven days. Swipe for the next one, tap a day to choose it.
- `value?`: `Date \| null`
- `defaultValue?`: `Date \| null`, default `null`
- `onChange?`: `(date: Date) => void`
- `min?`: `DateLike`
- `max?`: `DateLike`
- `unavailable?`: `CalendarMatcher`
- `reason?`: `(date: Date) => string \| undefined`
- `words?`: `Partial<Pick<CalendarWords, 'off' \| 'early' \| 'late'>>`
- `footnote?`: `(date: Date) => CalendarNote \| undefined`. A word or price under the number. Gives a text, or `{ text, tone }`.
- `dots?`: `(date: Date) => string[] \| undefined`. Coloured dots under the number, up to four tones.
- `progress?`: `(date: Date) => number \| undefined`. 0 to 1. Fills the day from the bottom up, for habits and goals.
- `follow?`: `boolean`. When the week turns, choose the same weekday there.
- `onWeekChange?`: `(start: Date) => void`
- `header?`: `boolean`, default `true`. The month above the strip. `false` hides it and the buttons.
- `actions?`: `React.ReactNode`
- `weekStartsOn?`: `number`
- `today?`: `DateLike`
- `locale?`: `string`
- `disabled?`: `boolean`

```tsx
const TODAY = new Date(2026, 11, 26), DONE = [.55, 1, .8, 1, .35, 1, .62], done = (d: Date) => d > TODAY ? undefined : DONE[(d.getDate() * 3 + d.getMonth()) % 7];
export function Training() {
  const [day, set] = React.useState(TODAY), full = done(day), min = full === undefined ? null : Math.round(full * 45);
  return (
    <Card style={{ maxWidth: 440 }}>
      <DateStrip aria-label="Training days" today={TODAY} value={day} onChange={set} progress={done} follow />
      <div style={{ display: 'flex', alignItems: 'baseline', justifyContent: 'space-between', gap: 12 }}><Text weight="medium">{day.toLocaleDateString('en-US', { weekday: 'long', day: 'numeric', month: 'long' })}</Text><Text size="sm" ink={2} className="sz-num">{min === null ? 'Rest or run?' : min >= 45 ? 'All 45 minutes' : `${min} of 45 minutes`}</Text></div>
    </Card>
  );
}
```

## Date wheel (`date-wheel`)

Three drums for day, month and year. The quickest way to a birthday. Three drums cut from one bar. Spin past the end of a month and they correct themselves.. On a phone: Flick a drum and it keeps its speed, ticks as it passes each choice, and always stops on one.

Do: Birthdays, anniversaries and other dates years away. Set `start` near what most people will pick.
Avoid: Next week. Use a date picker, where people can see weekdays.

**DateWheel** Three drums for a day far away, such as a birthday. The order follows the language.
- `value?`: `Date \| null`
- `defaultValue?`: `Date \| null`, default `null`
- `onChange?`: `(date: Date) => void`
- `min?`: `DateLike`. First and last day that can be kept. Left out: the last 120 years, up to today.
- `max?`: `DateLike`
- `start?`: `DateLike`. Where the drums stand before anyone has chosen.
- `months?`: `'long' \| 'short'`, default `'long'`
- `disabled?`: `boolean`
- `words?`: `Partial<DateWheelWords>`
- `name?`: `string`
- `locale?`: `string`

```tsx
const TODAY = new Date(2026, 11, 26), age = (d: Date) => TODAY.getFullYear() - d.getFullYear() - (TODAY.getMonth() < d.getMonth() || (TODAY.getMonth() === d.getMonth() && TODAY.getDate() < d.getDate()) ? 1 : 0);
export function Birthday() {
  const [born, set] = React.useState(new Date(1994, 2, 14));
  return (
    <Card style={{ maxWidth: 400 }}>
      <CardHeader><CardTitle>When were you born?</CardTitle><CardDescription>We send one card a year. Nothing else.</CardDescription></CardHeader>
      <DateWheel aria-label="Date of birth" value={born} onChange={set} max={TODAY} />
      <Text size="sm" ink={2} style={{ textAlign: 'center' }}>A {born.toLocaleDateString('en-US', { weekday: 'long' })}. You are <NumberRoll value={age(born)} style={{ color: 'var(--sz-ink)', fontWeight: 600 }} />.</Text>
      <Button block size="lg">Save birthday</Button>
    </Card>
  );
}
```

## Day line (`day-line`)

Today on one line, from opening to closing, with each thing at its own hour. The line is worn thin up to this minute, and what is still ahead lies on the thick part.. On a phone: Swipe along the day. It opens at this minute, not at breakfast.

Do: The top of a page called today: classes, visits, shifts, deliveries. Three to ten things a day. It says how long until the next one.
Avoid: A week, or things that overlap a lot. Use a schedule.

**DayLine** Today on one line, from opening to closing. Each thing stands at its own hour, and the line is worn thin up to this minute.
- `items`: `DayLineItem[]`
- `from?`: `DayLineTime`
- `to?`: `DayLineTime`
- `now?`: `DayLineTime \| null`. Left out, it follows the clock. `null` for another day than today.
- `onOpen?`: `(id: string) => void`
- `label?`: `string`, default `'Today, hour by hour'`
- `width?`: `number`, default `132`
- `time?`: `(minutes: number) => string`, default `clockOf`. How a time is written.
- `wait?`: `(minutes: number) => string`, default `waitOf`
- `words?`: `{ now?: string; empty?: string }`

```tsx
const PETS: KindList = { dog: { label: 'Dog', icon: <Dog />, colour: '#f0a13a' }, cat: { label: 'Cat', icon: <Cat />, colour: '#b39af0' }, rabbit: { label: 'Rabbit', icon: <Rabbit />, colour: '#7fd09a' } };
const VISITS: DayLineItem[] = [{ id: 'a', at: '08:30', until: '09:00', title: 'Biscuit', line: 'Stitches out', kind: 'dog' }, { id: 'b', at: '09:15', until: '10:30', title: 'Mochi', line: 'Operation', kind: 'cat' }, { id: 'c', at: '11:00', until: '11:20', title: 'Clover', line: 'Claws', kind: 'rabbit' }, { id: 'd', at: '13:40', until: '14:10', title: 'Rolf', line: 'First visit', kind: 'dog' }, { id: 'e', at: '14:00', until: '14:30', title: 'Nougat', line: 'Vaccine', kind: 'cat', off: true }, { id: 'f', at: '16:45', until: '17:15', title: 'Miso', line: 'Blood test', kind: 'cat' }];
export function VetDay() { return <Kinds kinds={PETS}><Ground colour="#17322f" material="tiles" style={{ padding: '26px 26px 14px', borderRadius: 18 }}><DayLine items={VISITS} from="08:00" to="18:00" now="13:20" onOpen={() => {}} label="Visits today" /></Ground></Kinds>; }
```

## Duration picker (`duration-picker`)

For how long, not when. A field, a set of drums, and a dial you turn. An hour is a ring cut into twelve. Turn past the top and a second hour begins.. On a phone: The field opens common lengths and drums. The dial follows your finger round and ticks at each notch.

Do: Timers, meeting lengths, cooking times and time sheets. Pass `presets` your people really use.
Avoid: A time of day. Use the time picker.

**DurationWheel** Drums for a length of time.
- `value?`: `number`
- `defaultValue?`: `number`, default `1800`
- `onChange?`: `(seconds: number) => void`
- `units?`: `'hm' \| 'ms' \| 'hms'`, default `'hm'`
- `step?`: `number`, default `units === 'hm' ? 300 : 5`
- `min?`: `number`, default `0`
- `max?`: `number`, default `units === 'ms' ? 3599 : 86399`
- `disabled?`: `boolean`

**DurationDial** Turn it like a kitchen timer. One turn is an hour, and it keeps going round for longer.
- `value?`: `number`
- `defaultValue?`: `number`, default `1500`
- `onChange?`: `(seconds: number) => void`
- `step?`: `number`, default `60`
- `min?`: `number`, default `0`
- `max?`: `number`, default `4 * 3600`
- `note?`: `React.ReactNode`
- `disabled?`: `boolean`

**DurationPicker** Type "1h 30", "90" or "1:30", choose a common length, or turn the drums on a phone.
- `value?`: `number \| null`. Seconds.
- `defaultValue?`: `number \| null`, default `null`
- `onChange?`: `(seconds: number \| null) => void`
- `presets?`: `number[]`, default `COMMON`. Choices in the list, in seconds.
- `units?`: `'hm' \| 'ms' \| 'hms'`, default `'hm'`
- `step?`: `number`
- `min?`: `number`, default `units === 'hm' ? 60 : 1`
- `max?`: `number`, default `units === 'ms' ? 3599 : 86399`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `clearable?`: `boolean`

```tsx
export function FocusTimer() {
  const [sec, set] = React.useState(1500), now = 14 * 60 + 5;
  return (
    <Card style={{ maxWidth: 360 }}>
      <CardHeader><CardTitle>Focus on one thing</CardTitle><CardDescription>Messages wait until you are done.</CardDescription></CardHeader>
      <DurationDial aria-label="Focus time" value={sec} onChange={set} min={60} note={`until ${formatTime(now + Math.round(sec / 60), 'en-US', true)}`} />
      <Button block size="lg">Start</Button>
    </Card>
  );
}
```

## Heat calendar (`heat-calendar`)

A year of small days. The busier the day, the stronger the colour. The year is cut into months, so you see at once which one you are in.. On a phone: Days are large enough to hit, today is in view first, and holding a finger down reads day after day without scrolling.

Do: Habits, practice, contributions, sales per day, streaks. Say what a number means with `format`, so the line reads "3 runs".
Avoid: Exact comparison. Use a bar chart.

**HeatCalendar** A year in one look. Move over it, slide a finger along it, or walk it with the arrow keys, and the line above tells you the day.
- `data`: `Record<string, number> \| { date: DateLike; value: number }[]`. One entry per day that has something. `{ '2026-12-26': 4 }` or a list. Days left out count as nothing.
- `end?`: `DateLike`. The last day shown. Left out: today.
- `weeks?`: `number`, default `53`
- `max?`: `number`. The value that gets the strongest colour. Left out: worked out so one record day does not wash out the rest.
- `format?`: `(value: number) => string`, default `n => String(n)`. What a value means: `n => n + ' runs'`.
- `summary?`: `React.ReactNode`
- `onSelect?`: `(date: Date, value: number) => void`
- `legend?`: `boolean`, default `true`
- `weekStartsOn?`: `number`
- `locale?`: `string`

```tsx
const TODAY = new Date(2026, 11, 26), END = toDay(TODAY);
const year = (seed: number, peak: number) => { let s = seed; const r = () => (s = (s * 16807) % 2147483647) / 2147483647, out: Record<string, number> = {}; for (let d = END - 370; d <= END; d++) { const i = d - END + 370, day = (d + 4) % 7, season = .45 + .55 * Math.sin((i - 150) / 370 * Math.PI * 2 - 1) ** 2, away = i > 190 && i < 208; if (away || r() > (day === 0 || day === 6 ? .28 : .74) * (.5 + season * .6)) continue; out[isoOf(d)] = Math.max(1, Math.round(r() ** 1.7 * peak * season * 1.6)); } return out; };
const PAGES = year(77, 34), RUNS = year(4021, 12);
export function PagesRead() {
  return <Card style={{ maxWidth: 780 }}><CardHeader><CardTitle>Reading</CardTitle><CardDescription>Your year in pages. The gap in July is the week you forgot the book.</CardDescription></CardHeader><HeatCalendar aria-label="Pages read each day" data={PAGES} end={TODAY} format={n => n ? `${n.toLocaleString('en-US')} ${n === 1 ? 'page' : 'pages'}` : 'Nothing'} locale="en-US" /></Card>;
}
```

## Month picker (`month-picker`)

A field for a month, a quarter, a year or a week. Type "last quarter", or pick it. The year is one block of twelve pieces. A quarter is three of them with the gaps closed, a week is seven days in one piece.. On a phone: Opens a sheet. Swipe to the next year, and every piece is wide enough for a thumb.

Do: Reports, invoices, card statements, planning by week. Store the value as it is: `2026-12`, `2026-Q4`, `2026` or `2026-W52`. They sort well, and `periodOf` gives the first and last day. Turn on `steps` where people go through months one by one. Give `refuse` a reason in words. People read it when they press a closed month.
Avoid: A single day. Use a date picker. Weeks that start on Sunday. These start on Monday, as in ISO 8601. Use a date range picker for others. The month a card runs out. A masked input is faster.

**MonthPicker** A field for a month, a quarter, a year or a week. Type it the way you say it, or pick it from one block.
- `value?`: `string \| null`. `2026-12`, `2026-Q4`, `2026` or `2026-W52`. The form gets the same.
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(value: string \| null, period: PickedPeriod \| null) => void`
- `steps?`: `boolean`. Buttons on both sides that go one back and one on. For reports.
- `prefer?`: `'near' \| 'past' \| 'future'`, default `'near'`
- `open?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `clearable?`: `boolean`
- `words?`: `Partial<typeof WORDS>`
- `note?`: `(from: Date, to: Date) => React.ReactNode`. A short number on each piece, such as what was earned.
- `max?`: `DateLike`
- `min?`: `DateLike`. The first and the last day that count. A piece may be chosen when a part of it lies in between.
- `locale?`: `string`
- `today?`: `DateLike`
- `kinds?`: `PeriodKind \| readonly PeriodKind[]`, default `'month'`. `month`, `quarter`, `year` or `week`. Give a list and people can switch.
- `refuse?`: `(from: Date, to: Date) => string \| undefined`. Why a piece cannot be chosen, or nothing when it can.

**MonthBoard** Twelve months as one block. A quarter is three of them with the gaps closed.
- `kinds?`: `PeriodKind \| readonly PeriodKind[]`, default `'month'`. `month`, `quarter`, `year` or `week`. Give a list and people can switch.
- `value?`: `string \| null`. `2026-12`, `2026-Q4`, `2026` or `2026-W52`.
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(value: string, period: PickedPeriod) => void`
- `min?`: `DateLike`. The first and the last day that count. A piece may be chosen when a part of it lies in between.
- `max?`: `DateLike`
- `refuse?`: `(from: Date, to: Date) => string \| undefined`. Why a piece cannot be chosen, or nothing when it can.
- `note?`: `(from: Date, to: Date) => React.ReactNode`. A short number on each piece, such as what was earned.
- `locale?`: `string`
- `today?`: `DateLike`
- `words?`: `Partial<typeof WORDS>`

```tsx
const TODAY = new Date(2026, 11, 26), SOLD = [31, 28, 36, 41, 47, 58, 72, 69, 51, 44, 39, 52], sold = (from: Date, to: Date) => { let n = 0; for (let m = from.getMonth(); m <= to.getMonth(); m++) n += SOLD[m]!; return from > TODAY ? null : `€${Math.round(n * (from.getFullYear() === 2026 ? 1 : 0.86))}k`; };
export function SalesReport() {
  const [v, set] = React.useState('2026-Q4');
  return (
    <Card style={{ maxWidth: 372 }}>
      <CardHeader><CardTitle>Sales report</CardTitle><CardDescription>Café Nove, both shops</CardDescription></CardHeader>
      <MonthBoard kinds={['month', 'quarter', 'year']} value={v} onValueChange={set} max={TODAY} min="2019-04-01" today={TODAY} note={sold} />
    </Card>
  );
}
```

## Opening countdown (`opening-countdown`)

Counts down to the opening, then keeps showing if you are open. A shutter rises as the day comes closer, and light shines out under it.. On a phone: Full width. Sits well inside the opening soon page.

Do: Shops, clinics, restaurants, a launch day. With `hours` it goes on after the opening: open, closed, open again. Inside a `Moment` with `kind="soon"`.
Avoid: Sales that never end. A countdown must be true.

**OpeningCountdown** Time until the doors open. A shutter rises bit by bit, and light comes out under it.
- `opens?`: `Date \| string`. The very first opening. Before it, everything counts down to this.
- `since?`: `Date \| string`
- `hours?`: `WeekHours`. The usual week. Sunday is 0. With hours it keeps working after the opening day: open, closed, open again.
- `closedOn?`: `(Date \| string)[]`
- `table?`: `boolean`, default `!!hours`
- `now?`: `() => Date`, default `() => new Date()`
- `onOpen?`: `() => void`
- `words?`: `Partial<OpeningWords>`
- `locale?`: `string`
- `hour12?`: `boolean`
- `weekStartsOn?`: `number`, default `1`

```tsx
const from = (iso: string) => { const start = Date.now(), base = +new Date(iso); return () => new Date(base + Date.now() - start); };
const WEEK = { 1: [['08:00', '18:00']], 2: [['08:00', '18:00']], 3: [['08:00', '12:30']], 4: [['08:00', '18:00']], 5: [['08:00', '18:00']], 6: [['09:00', '12:00']] } as const;
export function NewClinic() { const [now] = React.useState(() => from('2026-12-26T10:12:40')); return <div style={{ maxWidth: 380 }}><OpeningCountdown opens="2027-01-11T08:00" since="2026-12-01" hours={WEEK} now={now} locale="en-GB" /></div>; }
```

## Recurrence (`recurrence`)

A repeat rule you build by tapping and read back as a sentence. You see the rhythm of the rule on a small map of the coming weeks.. On a phone: The field opens a sheet with the usual choices, and the whole editor one tap further.

Do: Bills, watering, meetings, medicine, back-ups. Store the rule, or its RRULE text for calendars. `nextDates` gives the days.
Avoid: Things that happen on loose dates. Use a calendar with several days.

**RecurrenceRhythm** The shape of a rule in time: weeks as columns, days as rows, the days it happens lit up.
- `rule`: `RecurrenceRule`
- `start`: `DateLike`
- `weeks?`: `number`
- `weekStartsOn?`: `number`, default `1`

**Recurrence** Build a repeat rule, read it back as a sentence, and see its rhythm over the coming weeks.
- `value?`: `RecurrenceRule`
- `defaultValue?`: `RecurrenceRule`
- `onChange?`: `(rule: RecurrenceRule) => void`
- `start`: `DateLike`. The first day. "The 26th" and "the last Saturday" are read from it.
- `preview?`: `boolean`, default `true`. The map of coming weeks and the next dates under the rule.
- `weekStartsOn?`: `number`
- `disabled?`: `boolean`
- `words?`: `Partial<RecurrenceWords>`. Any word the part says, to change or to translate.
- `locale?`: `string`

**RecurrencePicker** A field with the usual choices. "Something else" opens the whole editor in the same place.
- `value?`: `RecurrenceRule \| null`
- `defaultValue?`: `RecurrenceRule \| null`, default `null`
- `onChange?`: `(rule: RecurrenceRule \| null) => void`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `id?`: `string`
- `disabled?`: `boolean`
- `words?`: `Partial<RecurrenceWords>`. Any word the part says, to change or to translate.
- `start`: `DateLike`. The first day. "The 26th" and "the last Saturday" are read from it.
- `locale?`: `string`
- `weekStartsOn?`: `number`

```tsx
const START = new Date(2026, 11, 28), TODAY = new Date(2026, 11, 26);
export function WateringPlan() {
  const [rule, set] = React.useState<RecurrenceRule>({ every: 2, unit: 'week', weekdays: [1, 4] });
  return <Card style={{ maxWidth: 440 }}><Recurrence aria-label="How often to water the lemon tree" start={START} value={rule} onChange={set} /></Card>;
}
```

## Relative time (`relative-time`)

"3 minutes ago" that stays true while you look at it. It keeps itself true: "2 hours ago" becomes "yesterday" at midnight, and a tap gives the exact time.. On a phone: Tap it for the exact date and time. Tap anywhere else to put it away.

Do: Comments, messages, activity, last saved. Turn `exact` off in long lists, so Tab does not stop on every row.
Avoid: Things people must arrive on time for. Show the clock time.

**RelativeTime** "3 minutes ago" that stays true while you look at it. Hover or tap for the exact time.
- `date`: `Date \| string \| number`
- `now?`: `Date \| number`
- `exact?`: `boolean`, default `true`
- `prefix?`: `string`
- `look?`: `'long' \| 'short' \| 'tiny'`. `long` is "3 hours ago", `short` "3 hr. ago", `tiny` "3h".
- `dateAfter?`: `number`. After this many days it shows the date instead, such as "12 Dec".
- `justNow?`: `string`
- `locale?`: `string`

```tsx
const NOW = new Date(2026, 11, 26, 9, 20), ago = (min: number) => new Date(+NOW - min * 60000);
const NOTES = [['Wren Okafor', 'Moved the opening to the 9th. The oven arrives on the 6th.', 4], ['Tomás Aguirre', 'Menu photos are in the folder, take the ones without the shadow.', 130], ['Sunniva Dahl', 'Rent for January is paid.', 60 * 11 + 40], ['Wren Okafor', 'First draft of the sign.', 60 * 24 * 12]] as const;
export function Comments() {
  return <Card style={{ maxWidth: 440 }}><div style={{ display: 'grid', gap: 20 }}>{NOTES.map(([who, what, min]) => <div key={what} style={{ display: 'grid', gridTemplateColumns: 'auto minmax(0, 1fr)', gap: 12 }}><Avatar name={who} size="md" /><div><div style={{ display: 'flex', gap: 8, alignItems: 'baseline' }}><Text as="span" weight="medium">{who}</Text><Text as="span" size="sm" ink={2}><RelativeTime date={ago(min)} now={NOW} locale="en-US" /></Text></div><Text>{what}</Text></div></div>)}</div></Card>;
}
```

## Schedule (`schedule`)

A full calendar for events: day, week, month and list, all moved by hand. Now is a cut through the day, and it slices the meeting you are in to show what is left.. On a phone: One day at a time under a strip of days. Swipe for the next one, hold to lift an event or make a new one, pinch to stretch the hours.

Do: Team calendars, clinics, studios, rooms, shifts. Leave out `onEventChange` and it can only be read.
Avoid: Choosing a date. Use a date picker.

**Schedule** A calendar for events. Day, week, month or list, with everything moved by hand.
- `events`: `ScheduleEvent[]`
- `onEventChange?`: `(event: ScheduleEvent, before: ScheduleEvent) => void`. Someone moved an event or changed its length. Save it and pass the new list. Leave it out and nothing can be moved.
- `onCreate?`: `(range: ScheduleRange) => string \| void`. Someone drew a new event. Give back its id and its details open at once. Leave it out and nothing can be drawn.
- `onRemove?`: `(event: ScheduleEvent) => void`
- `onSelect?`: `(event: ScheduleEvent \| null) => void`
- `details?`: `(event: ScheduleEvent, close: () => void) => React.ReactNode`. What to show when an event is pressed: beside it on a desktop, as a sheet on a phone.
- `view?`: `'month' \| 'week' \| 'day' \| 'agenda'`
- `defaultView?`: `'month' \| 'week' \| 'day' \| 'agenda'`
- `onViewChange?`: `(view: ScheduleView) => void`
- `views?`: `ScheduleView[]`
- `date?`: `Date`
- `defaultDate?`: `Date`
- `onDateChange?`: `(date: Date) => void`
- `hours?`: `[from: number, to: number]`, default `[0, 24]`. First and last hour of the day.
- `scrollTo?`: `number`
- `step?`: `number`, default `15`. Minutes an event jumps while you drag it.
- `workWeek?`: `boolean`
- `now?`: `Date`
- `hour12?`: `boolean`
- `weekStartsOn?`: `number`
- `locale?`: `string`
- `toolbar?`: `boolean`, default `true`. Hides the title, the arrows and the view switch, if you have your own.
- `actions?`: `React.ReactNode`
- `lockedLabel?`: `string`, default `'Cannot be moved'`

```tsx
function Studio(p: Partial<React.ComponentProps<typeof Schedule>>) {
  const [events, set] = React.useState(EVENTS), put = (e: ScheduleEvent) => set(all => all.map(x => x.id === e.id ? e : x)), drop = (e: ScheduleEvent) => set(all => all.filter(x => x.id !== e.id));
  return <Schedule aria-label="Studio calendar" events={events} now={NOW} defaultDate={NOW} weekStartsOn={1} locale="en-GB" onEventChange={put} onRemove={drop} onCreate={r => { const id = `new${++made}`; set(all => [...all, { id, title: 'New event', colour: 1, ...r }]); return id; }}
    details={(e, close) => <div style={{ display: 'grid', gap: 12 }}>{e.locked ? <Text weight="medium">{e.title}</Text> : <Input aria-label="Name" value={e.title} onChange={x => put({ ...e, title: (x.target as HTMLInputElement).value })} onFocus={x => x.currentTarget.select()} onKeyDown={x => { if (x.key === 'Enter') close(); }} />}<Text size="sm" ink={2} className="sz-num">{new Intl.DateTimeFormat('en-GB', e.allDay ? { weekday: 'short', day: 'numeric', month: 'long' } : { weekday: 'short', day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit' }).formatRange(e.start, e.end)}</Text>{e.place && <Text size="sm" ink={2} style={{ display: 'flex', gap: 6, alignItems: 'center' }}><MapPin />{e.place}</Text>}{!e.locked && <Button size="sm" variant="ghost" tone="bad" iconStart={<Trash2 />} style={{ justifySelf: 'start' }} onClick={() => { close(); drop(e); }}>Remove</Button>}</div>} {...p} />;
}
export function StudioWeek() { return <div style={{ height: 660 }}><Studio hours={[7, 23]} /></div>; }
```

## Stay (`stay`)

Nights you can take hold of. Pull an end, or move the whole stay. Changing a booking is one pull, with the price following, where it used to be a form, two calendars and a button.. On a phone: The ends are 44 px wide for a thumb, and each day gives a light tick.

Do: Changing a booking that exists, or a short stay in the coming weeks. Give `closed`, so a taken night stops the pull.
Avoid: Dates more than a month away. Use the date range picker.

**Stay** A stay you can take hold of. Pull an end to make it longer or shorter, or move the whole of it.
- `value?`: `StayValue`
- `defaultValue?`: `StayValue`
- `onValueChange?`: `(v: StayValue) => void`
- `start`: `Date`. First day in the row, and how many are shown.
- `days?`: `number`, default `12`
- `closed?`: `(night: Date) => boolean`
- `min?`: `number`, default `1`
- `max?`: `number`, default `28`
- `price?`: `(night: Date) => number`. Price of one night. With it, the total follows the finger.
- `money?`: `(n: number) => string`, default `n => String(n)`
- `arrive?`: `string`
- `leave?`: `string`
- `locale?`: `string`
- `words?`: `Partial<{ label: string; arrive: string; leave: string; nights: (n: number) => string }>`

```tsx
const START = new Date(2027, 0, 7), night = (d: Date) => (d.getDay() === 5 || d.getDay() === 6 ? 168 : 144), taken = (d: Date) => d.getDate() === 14 || d.getDate() === 15, euro = (n: number) => `€${n}`;
export function WithPrices() { return <div style={{ maxWidth: 760 }}><Stay start={START} defaultValue={{ from: new Date(2027, 0, 8), nights: 2 }} price={night} money={euro} closed={taken} arrive="15:00" leave="11:00" /></div>; }
```

## Time picker (`time-picker`)

A field for a time of day. Type "930", "2 pm" or "noon", or choose. The little clock on the field shows the time you picked.. On a phone: Opens a sheet with drums for hours and minutes that tick as they turn.

Do: Set `step` to how your day really works: 15 for a clinic, 30 for meetings. For an end time pass `from`, and every choice shows how long it is.
Avoid: Lengths such as "45 minutes". Use the duration picker.

**TimePickerClock** A clock whose hands show the time. Turns the short way round.
- `minutes`: `number \| null`
- `className?`: `string`

**TimeWheel** Drums for hours and minutes, and AM or PM where people use them. Good on its own for alarms.
- `value?`: `string`
- `defaultValue?`: `string`, default `'09:00'`
- `onChange?`: `(time: string) => void`
- `step?`: `number`, default `5`
- `hour12?`: `boolean`
- `locale?`: `string`
- `min?`: `string`
- `max?`: `string`
- `disabled?`: `boolean`

**TimePicker** Type "930", "9.30 pm" or "noon", choose from a list, or turn the drums on a phone.
- `value?`: `string \| null`. '14:30', always on the 24 hour clock, whatever people see.
- `defaultValue?`: `string \| null`, default `null`
- `onChange?`: `(time: string \| null) => void`
- `step?`: `number`. Minutes between the choices, in the list and on the wheel of a phone. 30 in the list and 5 on the wheel when you leave it out. With a keyboard people can still type any minute.
- `min?`: `string`
- `max?`: `string`
- `unavailable?`: `(time: string) => boolean \| string \| undefined`
- `words?`: `Partial<typeof TIME_WORDS>`
- `from?`: `string \| null`. Shows how long after this time each choice is. For end times.
- `hour12?`: `boolean`
- `locale?`: `string`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `clearable?`: `boolean`

```tsx
const WEEK = [['Monday to Friday', '08:30', '18:00'], ['Saturday', '10:00', '16:00'], ['Sunday', '10:00', '14:00']] as const;
export function OpeningHours() {
  const [hours, set] = React.useState(WEEK.map(([day, a, b], i) => ({ day, open: a as string, shut: b as string, on: i < 2 })));
  const put = (i: number, p: Partial<(typeof hours)[number]>) => set(h => h.map((x, n) => n === i ? { ...x, ...p } : x));
  return (
    <Card style={{ maxWidth: 440 }}>
      <CardHeader><CardTitle>Opening hours</CardTitle><CardDescription>Panadería Lucero, Oaxaca</CardDescription></CardHeader>
      <div style={{ display: 'grid', gap: 18 }}>
        {hours.map((h, i) => (
          <div key={h.day} style={{ display: 'grid', gap: 9 }}>
            <label style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}><Text as="span" weight="medium">{h.day}</Text><Switch checked={h.on} onCheckedChange={on => put(i, { on })} aria-label={`Open on ${h.day}`} /></label>
            {h.on ? <div style={{ display: 'grid', gridTemplateColumns: '1fr auto 1fr', alignItems: 'center', gap: 10 }}>
              <TimePicker aria-label={`${h.day}, opens`} value={h.open} onChange={t => t && put(i, { open: t })} /><Text as="span" size="sm" ink={2}>to</Text><TimePicker aria-label={`${h.day}, closes`} from={h.open} value={h.shut} onChange={t => t && put(i, { shut: t })} />
            </div> : <Text size="sm" ink={3}>Closed</Text>}
          </div>
        ))}
      </div>
    </Card>
  );
}
```

## Time zone picker (`timezone-picker`)

Search by city. Every row shows the time there and how far it is from you. A small window shows the sky there: the sun over the horizon, or gone under it.. On a phone: Opens a sheet with its own search, above the keyboard.

Do: Meetings, travel and any setting that says when something happens. Pass `at` to show the clocks at the time of a meeting, so summer time is right.
Avoid: Asking when you can read it from the device. Fill it in and let people change it.

**TimezoneSky** A small window on the sky there. The sun stands where it is at that hour, and at night it has gone under the cut.
- `minutes`: `number`
- `className?`: `string`

**TimezonePicker** Search by city, country zone or offset. Every row shows the time there and how far it is from you.
- `value?`: `string \| null`. A zone name such as 'Asia/Tokyo'.
- `defaultValue?`: `string \| null`, default `null`
- `onChange?`: `(zone: string) => void`
- `suggested?`: `string[]`. Zones offered first, before anyone types. Their own zone is always there.
- `from?`: `string`. The zone differences are counted from. Left out: the one on this device.
- `at?`: `Date`. The moment the clocks show, such as the start of a meeting. Left out: right now.
- `hour12?`: `boolean`
- `locale?`: `string`
- `placeholder?`: `string`, default `'Search a city'`
- `size?`: `'sm' \| 'md' \| 'lg'`
- `disabled?`: `boolean`
- `name?`: `string`
- `id?`: `string`
- `className?`: `string`
- `aria-label?`: `string`

```tsx
const CALL = new Date(Date.UTC(2026, 11, 28, 15, 0)), HOME = 'Europe/London';
const PEOPLE = [['Marta', 'America/Mexico_City'], ['Kenji', 'Asia/Tokyo'], ['Aoife', 'Europe/Dublin']] as const;
export function CallAcross() {
  const [zones, set] = React.useState<string[]>(PEOPLE.map(p => p[1]));
  return (
    <Card style={{ maxWidth: 460 }}>
      <CardHeader><CardTitle>Monday, 3:00 PM in London</CardTitle><CardDescription>What the clock says for everyone else.</CardDescription></CardHeader>
      <div style={{ display: 'grid', gap: 14 }}>
        {PEOPLE.map(([who], i) => { const t = timeInZone(CALL, zones[i]!, { from: HOME, locale: 'en-US' }), asleep = t.minutes < 420 || t.minutes >= 1350; return (
          <div key={who} style={{ display: 'grid', gridTemplateColumns: '3.6rem minmax(0, 1fr)', alignItems: 'center', gap: 12 }}>
            <Text as="span" weight="medium">{who}</Text>
            <div style={{ display: 'grid', gap: 4 }}><TimezonePicker aria-label={`Where ${who} is`} value={zones[i]} onChange={z => set(a => a.map((x, n) => n === i ? z : x))} from={HOME} at={CALL} locale="en-US" suggested={['America/Mexico_City', 'Asia/Tokyo', 'Europe/Dublin']} />{asleep && <Text as="span" size="sm" data-tone="bad" style={{ color: 'var(--sz-tone-text)' }}>{t.dayShift > 0 ? 'Already Tuesday there' : t.minutes < 420 ? 'Too early there' : 'Too late there'}. {who} is asleep.</Text>}</div>
          </div>); })}
      </div>
    </Card>
  );
}
```

## Week board (`week-board`)

A week side by side: every class, visit or shift at its hour, with its sign and its places. What is over is worn thin, today is the widest, and a free time is a hole you can press.. On a phone: One day at a time, under a small picture of how busy each day is.

Do: Classes, visits, rentals and shifts, up to ten a day. Free times as items with `free`, so people see where there is room.
Avoid: Moving things by hand, or things that overlap. Use a schedule.

**WeekBoard** A week side by side. Every day is one column, and what is over is worn thin. On a narrow screen it is one day at a time, under a small picture of the week.
- `items`: `WeekBoardItem[]`
- `start?`: `DateLike`
- `onStartChange?`: `(first: Date) => void`
- `days?`: `5 \| 6 \| 7`, default `7`. How many days stand side by side.
- `weekStartsOn?`: `number`
- `today?`: `DateLike`
- `now?`: `DayLineTime`
- `onOpen?`: `(id: string) => void`
- `closed?`: `(date: Date) => string \| undefined`
- `header?`: `boolean`, default `true`. The dates of the week and the way to the next one.
- `label?`: `string`, default `'The week'`
- `locale?`: `string`
- `time?`: `(minutes: number) => string`, default `clockOf`
- `words?`: `Partial<WeekBoardWords>`

```tsx
const POOL: KindList = { sail: { label: 'Sailing', icon: <Sailboat />, colour: '#1f6fc4' }, surf: { label: 'Surf', icon: <Waves />, colour: '#0f8f84' }, kite: { label: 'Kite', icon: <Wind />, colour: '#d1552b' }, bike: { label: 'Bike tour', icon: <Bike />, colour: '#8a5cc2' } };
const LESSONS: WeekBoardItem[] = [on(28, '09:00', '11:00', 'Surf, first time', 'Kai', 'surf', 8, 6, 6), on(28, '13:30', '15:30', 'Sailing', 'Marta', 'sail', 6, 5), on(28, '16:00', '17:30', 'Kite', 'Ruben', 'kite', 4, 4), on(29, '09:00', '11:00', 'Surf', 'Kai', 'surf', 8, 3), on(29, '14:00', '16:00', 'Bike tour', 'Marta', 'bike', 10, 7), on(30, '09:00', '11:00', 'Surf, first time', 'Kai', 'surf', 8, 8), on(30, '10:30', '12:00', 'Kite', 'Ruben', 'kite', 4, 1), on(30, '13:30', '15:30', 'Sailing', 'Marta', 'sail', 6, 2), on(31, '09:00', '11:00', 'Surf', 'Kai', 'surf', 8, 5), on(31, '17:00', '19:00', 'Sunset sail', 'Marta', 'sail', 6, 6), { ...on(29, '17:15', '18:30', 'Kite', 'Ruben', 'kite', 4, 0), off: true }, { ...on(31, '14:00', '16:00', 'Bike tour', 'Kai', 'bike', 10, 4) }];
export function SurfSchool() { return <Kinds kinds={POOL}><WeekBoard items={LESSONS} start="2026-12-28" weekStartsOn={1} today="2026-12-28" now="12:10" onOpen={() => {}} closed={d => d.getDate() === 1 ? 'New Year, closed' : undefined} locale="en-GB" label="Lessons this week" /></Kinds>; }
```
