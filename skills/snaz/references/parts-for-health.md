# For health

## Body map (`body-map`)

Touch where it hurts, front and back, and say how strong it is. The body is one block cut into pieces, and your finger always finds the nearest one.. On a phone: Slide with your finger down and the name floats above it, so a wrist is as easy to hit as a chest.

Do: Clinics, physiotherapy, massage, sports injuries, tattoo placement. Set `person` when staff fill it in, so nobody mixes up left and right.
Avoid: Telling people what they have. It records a place and a strength, and nothing else.

**BodyMap** Touch the place, front or back. The finger always finds the nearest piece, and its name floats above it.
- `value?`: `BodySpot[]`
- `defaultValue?`: `BodySpot[]`, default `[]`
- `onChange?`: `(spots: BodySpot[]) => void`
- `view?`: `'front' \| 'back'`
- `defaultView?`: `'front' \| 'back'`
- `onViewChange?`: `(view: BodyView) => void`
- `person?`: `string`. Whose body it is. Put a name here when staff fill it in for someone, so left and right cannot be mixed up.
- `levels?`: `boolean`, default `true`. Ask how strong it is, from 1 to 10. Turn it off when only the place matters.
- `question?`: `string`, default `'How strong is it?'`
- `levelWord?`: `(level: number) => string`, default `WORD`. Words for a level.
- `max?`: `number`, default `12`
- `words?`: `BodyWords`. Your own words for the parts and for left and right.
- `hint?`: `React.ReactNode`
- `frontLabel?`: `string`, default `'Front'`
- `backLabel?`: `string`, default `'Back'`
- `readOnly?`: `boolean`. Only shows what was marked.
- `bare?`: `boolean`

```tsx
export function BeforeTheVisit() {
  const [spots, set] = React.useState<BodySpot[]>([{ part: 'right-knee', level: 6 }, { part: 'lower-back', level: 3 }]), [sent, send] = React.useState(false);
  return <Card style={{ maxWidth: 680 }}><CardHeader><CardTitle>Where does it hurt?</CardTitle><CardDescription>Dr Sand reads this before you come in on Tuesday.</CardDescription></CardHeader><BodyMap value={spots} onChange={s => { set(s); send(false); }} />
    <Button block disabled={!spots.length || sent} onClick={() => send(true)}>{sent ? 'Dr Sand has it' : 'Send to Dr Sand'}</Button></Card>;
}
```

## Dose day (`dose-day`)

What to take today, what was taken, and what was not. You press the tablets out of the packet, and the empty socket stays to show it.. On a phone: The packet itself is the button, 72 pixels wide. Late and early doses ask first.

Do: Medicine reminders, care homes, pets, vitamins. Set `person` whenever more than one person shares the screen. It writes "micrograms" and "units" out in full and never writes 5.0 or .5, because those get misread.
Avoid: Working out how much someone should take. Show what the doctor or the pharmacy wrote.

**DoseShape** The packet: every tablet in its own socket. Taken ones leave the socket empty.
- `dose`: `Pick<Dose, 'form' \| 'count' \| 'colour'>`
- `taken?`: `boolean`
- `className?`: `string`

**DoseDay** The day's medicine as a packet. You press a dose out when you have taken it, and the empty socket stays to show it.
- `doses`: `Dose[]`
- `now?`: `string`
- `onTake?`: `(dose: Dose, at: string) => void`. Someone recorded a dose. `at` is when they took it.
- `onUndo?`: `(dose: Dose) => void`
- `onSkip?`: `(dose: Dose) => void`
- `person?`: `{ name: string; born?: string }`. Whose doses these are. Always set it when more than one person uses the screen.
- `room?`: `number`, default `60`. Minutes before and after its time in which a dose is on time.
- `help?`: `React.ReactNode`. Shown when a dose is late: who to call.
- `hour12?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<DoseWords>`. Any word the part says, to change or to translate.

```tsx
const MAUD: Dose[] = [
  { id: 'm1', time: '08:00', name: 'Metformin', form: 'tablet', count: 2, strength: { value: 500, unit: 'mg' }, note: 'with breakfast', colour: 4, takenAt: '08:12' },
  { id: 'l1', time: '08:00', name: 'Levothyroxine', form: 'tablet', count: 1.5, strength: { value: 50, unit: 'microgram' }, note: 'before food', colour: 5 },
  { id: 's1', time: '14:00', name: 'Salbutamol', form: 'puff', count: 2, strength: { value: 100, unit: 'microgram' }, colour: 3 },
  { id: 'm2', time: '20:00', name: 'Metformin', form: 'tablet', count: 2, strength: { value: 500, unit: 'mg' }, note: 'with dinner', colour: 4 },
  { id: 'o1', time: '20:00', name: 'Omeprazole', form: 'capsule', count: 1, strength: { value: 20, unit: 'mg' }, colour: 6 },
];
function useDoses(start: Dose[]) { const [d, set] = React.useState(start), put = (id: string, p: Partial<Dose>) => set(all => all.map(x => x.id === id ? { ...x, ...p } : x)); return { doses: d, onTake: (x: Dose, takenAt: string) => put(x.id, { takenAt, skipped: false }), onUndo: (x: Dose) => put(x.id, { takenAt: undefined, skipped: false }), onSkip: (x: Dose) => put(x.id, { skipped: true }) }; }
export function MaudsDay() { return <div style={{ maxWidth: 520 }}><DoseDay {...useDoses(MAUD)} now="14:10" locale="en-GB" person={{ name: 'Maud Okonkwo', born: '4 March 1951' }} help="Not sure? Call Alder Street Clinic on 555 0142." /></div>; }
```

## Lab range (`lab-range`)

A result against what is usual, alone or as a whole blood test. The usual range is the same column for every test, so what is outside sticks out.. On a phone: The bar goes under the name and takes the full width. Touch a row for the whole story.

Do: Blood tests, water and soil tests, machine readings, credit scores. Give `also` when two units are in use. It shows both, so nobody reads one as the other.
Avoid: Saying what a result means. Put the words of a doctor in `detail`.

**LabRange** One result against what is usual. It says where the number stands and nothing about what it means.
- `wording?`: `Partial<LabWords>`
- `locale?`: `string`
- `hideName?`: `boolean`
- `id?`: `string`
- `name`: `string`
- `value`: `number`
- `unit`: `string`
- `low?`: `number`
- `high?`: `number`
- `decimals?`: `number`. Decimals to show. Left out: as many as the lab gave.
- `before?`: `LabReading[]`
- `when?`: `string`
- `also?`: `{ unit: string; factor: number; decimals?: number }`. The same result in another unit, shown beside it: mg/dL and mmol/L get mixed up.

**LabList** A whole blood test. The usual range is the same column for every row, so what is outside sticks out.
- `results`: `LabResult[]`
- `open?`: `string \| null`
- `defaultOpen?`: `string \| null`, default `null`
- `onOpenChange?`: `(name: string \| null) => void`
- `wording?`: `Partial<LabWords>`
- `locale?`: `string`
- `detail?`: `(r: LabResult) => React.ReactNode`
- `outsideFirst?`: `boolean`

```tsx
const BLOOD: LabResult[] = [
  { name: 'Glucose, fasting', value: 107, unit: 'mg/dL', low: 70, high: 99, also: { unit: 'mmol/L', factor: .0555 }, before: [{ value: 118, when: 'March' }, { value: 112, when: 'June' }, { value: 109, when: 'September' }], when: '21 December 2026' },
  { name: 'Haemoglobin', value: 13.4, unit: 'g/dL', low: 12, high: 15.5, decimals: 1, before: [{ value: 13.1, when: 'June' }] },
  { name: 'Ferritin', value: 9, unit: 'ng/mL', low: 13, high: 150, before: [{ value: 21, when: 'June' }] },
  { name: 'LDL cholesterol', value: 3.1, unit: 'mmol/L', high: 3.4, decimals: 1 },
  { name: 'Vitamin D', value: 62, unit: 'nmol/L', low: 50 },
  { name: 'Potassium', value: 4.2, unit: 'mmol/L', low: 3.5, high: 5.1, decimals: 1 },
];
export function BloodTest() {
  return <Card style={{ maxWidth: 640 }}><CardHeader><CardTitle>Blood test</CardTitle><CardDescription>Maud Okonkwo, taken on 21 December 2026</CardDescription></CardHeader><LabList results={BLOOD} defaultOpen="Glucose, fasting" detail={r => r.name.startsWith('Glucose') ? <Text size="sm" ink={2} style={{ marginTop: 12 }}>Dr Sand wrote: “Coming down each time. We talk about it on Tuesday.”</Text> : null} /></Card>;
}
```

## Sleep stages (`sleep-stages`)

A night as it went: awake, dreaming, light and deep. Press a stage and only its hours stay lit, with what is usual beside them. On a phone: Slide along the night to read any minute.

Do: Sleep, naps, baby nights.
Avoid: Telling people they are ill. It shows, a doctor explains.

**SleepStages** Four lanes and one line through the night.
- `from`: `string`
- `spans`: `readonly SleepSpan[]`
- `usual?`: `Partial<Record<SleepStage, number>>`
- `words?`: `Partial<Record<SleepStage \| 'usually' \| 'night', string>>`

```tsx
const night: SleepSpan[] = ([['awake', 9], ['light', 24], ['deep', 48], ['light', 21], ['rem', 12], ['light', 38], ['deep', 36], ['light', 26], ['rem', 24], ['awake', 5], ['light', 42], ['deep', 14], ['light', 30], ['rem', 37], ['light', 25], ['rem', 28], ['awake', 7]] as const).map(([stage, minutes]) => ({ stage, minutes }));
export function LastNight() { return <SleepStages from="23:10" spans={night} usual={{ awake: 25, rem: 95, light: 215, deep: 82 }} />; }
```

## Vitals (`vitals`)

Live numbers and lines, with limits that turn a row red and say why. A cut travels along the line, and right behind it is this very moment.. On a phone: The line goes under the number. Touch the limits to move them.

Do: Training, sleep, animals, machines, hospital demos. Send `null` when the signal is lost. An old number must never look new.
Avoid: Watching over a patient on its own. This is a display part and not a medical device.

**Vitals** Live lines with limits. The line is drawn like on a bedside monitor: a cut travels along, and right behind it is this moment.
- `channels`: `VitalChannel[]`
- `person`: `string`
- `place?`: `string`
- `seconds?`: `number`, default `6`. Seconds across the screen.
- `onLimitsChange?`: `(id: string, limits: { low?: number; high?: number }) => void`
- `onAlarm?`: `(channel: VitalChannel, state: VitalState) => void`. Called once when a number crosses a limit. Play your sound here.
- `quietMinutes?`: `number`, default `2`
- `onQuiet?`: `(until: Date \| null) => void`
- `paused?`: `boolean`
- `words?`: `Partial<Record<VitalState, string>>`

```tsx
function useLive(start: VitalChannel[], drift: Record<string, number[]>) { const [c, set] = React.useState(start), n = React.useRef(0); React.useEffect(() => { const id = setInterval(() => { n.current++; set(all => all.map(x => drift[x.id] ? { ...x, value: drift[x.id]![n.current % drift[x.id]!.length]! } : x)); }, 1800); return () => clearInterval(id); }, []); return [c, (id: string, l: { low?: number; high?: number }) => set(all => all.map(x => x.id === id ? { ...x, ...l } : x))] as const; }
export function Bedside() {
  const [c, limits] = useLive([
    { id: 'hr', label: 'Heart rate', unit: 'a minute', value: 72, low: 50, high: 110, min: 30, max: 160, wave: 'heart', colour: 1 },
    { id: 'ox', label: 'Oxygen', unit: '%', value: 97, low: 92, min: 80, max: 100, wave: 'pulse', rate: 72, colour: 3 },
    { id: 'br', label: 'Breaths', unit: 'a minute', value: 15, low: 8, high: 24, min: 0, max: 40, wave: 'breath', colour: 4 },
  ], { hr: [72, 73, 71, 74, 72, 70], ox: [97, 97, 98, 97, 96], br: [15, 15, 16, 14] });
  return <div style={{ maxWidth: 720 }}><Vitals person="Maud Okonkwo" place="Room 3" channels={c} onLimitsChange={limits} /></div>;
}
```
