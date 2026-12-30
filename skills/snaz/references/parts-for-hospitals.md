# For hospitals

## Match check (`match-check`)

Person, item and amount must fit together before anything can be pressed. Every code is cut into its own edge. The right one closes, a wrong one hits the teeth and stops.. On a phone: Hold the phone to the wristband, then to the pack. Pull a wrong piece out to the side to read again. The last button is as wide as the hand.

Do: Giving medicine, handing out blood, taking samples, a pharmacy counter. Handing over a parcel, a rental car or a child at the school gate. Set `freshFor`, so a wristband that was read ten minutes ago has to be read again. Compare on your server too, and have a clinician check your steps before real use. The part only compares what you give it. List only the reasons in `anyway` that your rules really accept. Leave it out for the person.
Avoid: Working out a dose, or turning grams into milligrams. It compares, it never calculates. A plain "Are you sure?". That is `confirm`. Counting stock. That is `code-scan`.

**MatchCheck** Person, item and amount, each one half of a joint. The right one closes. A wrong one runs into its teeth and stops, and nothing can be pressed.
- `checkId`: `string`. The number of this order. Another number starts from nothing, so no reading travels to the next person.
- `steps`: `MatchCheckStep[]`. What has to agree, in the order it is checked. The person first.
- `reads?`: `MatchCheckReads`. What was read so far, by step.
- `defaultReads?`: `MatchCheckReads`
- `onReadsChange?`: `(reads: MatchCheckReads) => void`
- `onRead?`: `(step: MatchCheckStep) => Found \| Promise<Found>`. Somebody pressed an open half. Open your camera or reader and give back what it saw.
- `onCode?`: `(code: string, step: MatchCheckStep) => Found \| Promise<Found>`. What a code belongs to. Used for scanners that type like a keyboard, and for numbers typed by hand.
- `go`: `string`. What happens at the end: "Give".
- `onGo`: `(result: MatchCheckResult) => Promise<unknown> \| void`
- `inOrder?`: `boolean`. Off: the steps may be read in any order.
- `now?`: `number`
- `locale?`: `string`
- `words?`: `Partial<MatchCheckWords>`

## Score chart (`score-chart`)

Readings over time inside the bands of your score, with the total. The number itself is the point on the chart. Slide the ruler to any round and the total, the values and what they were before change with it. What was not taken is a hole.. On a phone: Slide a thumb across the chart. The ruler jumps from round to round and older rounds come in at the edge.

Do: Early warning scores, pain, fluids, a stable or a kennel, cold rooms, machines on a round, anything with published bands. Copy every band exactly from the source, and say in `source` which edition it is. A clinician must check it before real use. Give `min` and `max` of what can be real, so a typing mistake is not scored. Leave out a reading that was not taken. The total then says that it is not finished.
Avoid: Inventing a score, or changing a published one. This part has none of its own. Live signals from a monitor. That is `vitals`. Using it as the only place where somebody learns that a patient is worse. Your alarms and calls stay as they are.

**ScoreChart** Readings over time inside the bands of a published score. Slide the ruler to any round and read its total and what changed.
- `who`: `string`. Whose readings, as it should stand on the paper too: name, day of birth, number.
- `rows`: `ScoreChartRow[]`. The rows of your score with their bands, exactly as published.
- `source`: `string`
- `rounds`: `ScoreChartRound[]`
- `alerts?`: `ScoreChartAlert[]`, default `[]`. Your sentences for a total or a single reading. They come from your rules, never from this part.
- `nextBy?`: `number`
- `round?`: `number`. The round that is read out, by its time.
- `defaultRound?`: `number`
- `onRoundChange?`: `(at: number) => void`
- `now?`: `number`
- `locale?`: `string`
- `words?`: `Partial<ScoreChartWords>`

## Wait line (`wait-line`)

The most urgent first, each with the time they may still wait. Everybody has a fuse. Whoever is over the time sticks out at the front, and you can pull the wall to see who is next.. On a phone: Pull the word "now" to the side and see who will wait too long in 20 minutes. Press a person, then the wide button with their name.

Do: Emergency rooms, requests at a doctor’s practice, samples in a laboratory, claims, help desks, breakdown calls. Give the levels, words, minutes and colours of the scale you really use. Scales differ: the first level is red in one and blue in another. Set `asOf` to the moment the list was fetched, so an old list says that it is old. Use `again` when somebody who waits has to be looked at again. On a screen that everybody in the room can see, give numbers in place of names.
Avoid: Deciding how urgent somebody is. A clinician does that, and must check your scale before real use. A shop queue where everybody is served in turn. That is `chair-booking` or `ticket`. Telling patients how long they will wait. These are limits, not promises.

**WaitLine** The most urgent first, and everybody with a fuse as long as the time they may still wait. Whoever is over it sticks out at the front.
- `items`: `WaitLineItem[]`
- `levels`: `WaitLineLevel[]`
- `order?`: `'level' \| 'due'`, default `'level'`. `level`: the most urgent first, and within a level whoever is closest to the time. `due`: only the time counts.
- `soon?`: `number`, default `10`. Minutes before the time is up in which somebody counts as about to be over.
- `onTake?`: `(item: WaitLineItem) => Promise<unknown> \| void`. Somebody takes the next one. The button always says the name. Return a promise: another press waits for it.
- `asOf?`: `number`. When this list was last fetched, in milliseconds. Older than `staleAfter` seconds, and the part says so.
- `staleAfter?`: `number`, default `120`
- `max?`: `number`, default `10`. How many stand on the screen. Whoever is over the time always stands there too.
- `now?`: `number`
- `locale?`: `string`
- `words?`: `Partial<WaitLineWords>`

```tsx
const box = { maxWidth: 940, margin: '0 auto' }, NOW = new Date(2026, 11, 27, 14, 5).getTime(), M = 60_000;
const TRIAGE: WaitLineLevel[] = [{ id: 'a', rank: 1, name: 'Now', within: 0, colour: '#c8102e' }, { id: 'b', rank: 2, name: 'Very urgent', within: 10, colour: '#f28c28' }, { id: 'c', rank: 3, name: 'Urgent', within: 60, again: 30, colour: '#ffd400' }, { id: 'd', rank: 4, name: 'Less urgent', within: 120, colour: '#2f9e44' }, { id: 'e', rank: 5, name: 'Can wait', within: 240, colour: '#1c6dd0' }];
const ROOM = [p('1', 'b', 'Ilse Brandt', 6, 'chest pain, since noon'), p('2', 'c', 'Tomás Silva', 68, 'cut on the hand'), p('3', 'c', 'Noor Haddad', 24, 'child, fever, two years'), p('4', 'c', 'Pavel Dvořák', 41, 'stomach pain', 37), p('5', 'd', 'Aroha Ngata', 52, 'ankle, cannot stand on it'), p('6', 'e', 'Göran Ek', 259, 'splinter in the foot'), p('7', 'e', 'Mei Lin Tan', 95, 'rash')];
export function EmergencyRoom() { const [items, set] = React.useState(ROOM); return <div style={box}><WaitLine items={items} levels={TRIAGE} now={NOW} locale="en-GB" onTake={x => new Promise<void>(ok => setTimeout(() => { set(l => l.filter(i => i.id !== x.id)); ok(); }, 500))} /></div>; }
```

## Who bar (`who-bar`)

Whose record this is, at the top of everything. After an interruption the person comes forward, and nobody can write until you have said who you mean.. On a phone: Stays at the top while the record scrolls. After the phone was locked it lies over the record, and one press on the right face opens it again.

Do: Any record of a person: patients, pupils, callers, clients. Animals too. Put the record inside it. While the bar is in front the record is held still, and it starts empty for the next person. Give everybody nearby in `others`. It finds the ones with nearly the same name by itself. Leave `allergies` out when nobody has asked. That is not the same as `none`. Set `change` when somebody else changed the open record.
Avoid: A profile page. That is `profile-cover`. Hiding an allergy behind an icon. Asking again every few seconds. A minute away is a good start, then ask the people who use it.

**WhoBar** Whose record this is. It stays at the top, and after an interruption it comes forward and asks before anybody can write.
- `person`: `WhoBarPerson`
- `others?`: `WhoBarPerson[]`, default `[]`
- `children?`: `React.ReactNode`. The record. It is held still while the bar is in front, and starts from nothing for another person, so unsaved words never travel.
- `change?`: `string`. Set it when somebody else changed the record: "Allergy added: latex". The bar comes forward and says it.
- `askAfter?`: `number`, default `60`. Seconds away from the page after which it asks again. 0 switches it off.
- `idleAfter?`: `number`, default `0`
- `defaultForward?`: `boolean`. Starts in front, for the first moment after opening.
- `onConfirm?`: `(person: WhoBarPerson, why: WhoBarReason) => void`. Somebody looked and said: this one.
- `onSwitch?`: `(person: WhoBarPerson) => void`
- `onLeave?`: `() => void`
- `onHold?`: `(held: boolean) => void`. True while nothing may be written.
- `max?`: `number`, default `5`. Allergies shown before the rest is folded behind a button that says how many.
- `now?`: `number`
- `locale?`: `string`
- `words?`: `Partial<Omit<WhoBarWords, 'why'>> & { why?: Partial<WhoBarWords['why']> }`

```tsx
const box = { maxWidth: 940, margin: '0 auto' }, NOW = new Date(2026, 11, 27, 14, 5).getTime();
const AMARA: WhoBarPerson = { id: 'NG-4417208', family: 'Okafor', given: 'Amara', born: '1961-03-14', number: 'NG-4417208', place: 'Bay 4, bed 2', allergies: ['penicillin, swelling of the face', 'latex'] };
const WARD: WhoBarPerson[] = [AMARA, { id: 'NG-4417331', family: 'Okoro', given: 'Amara', born: '1961-03-02', number: 'NG-4417331', place: 'Bay 4, bed 3', allergies: 'none' }, { id: 'NG-4409915', family: 'Hayashi', given: 'Kenji', born: '1954-09-30', number: 'NG-4409915', place: 'Bay 2, bed 1' }, { id: 'NG-4412870', family: 'Lindqvist', given: 'Marta', born: '1988-11-19', number: 'NG-4412870', place: 'Bay 2, bed 4', allergies: 'none' }];
const Note = ({ children = 'Slept well. Walked to the window and back with one person beside her.' }: { children?: string }) => <Textarea aria-label="Note for the next shift" defaultValue={children} rows={5} />;
export function TwoOnTheWard() {
  const [id, open] = React.useState(AMARA.id), p = WARD.find(x => x.id === id)!;
  return <div style={box}><WhoBar person={p} others={WARD} now={NOW} locale="en-GB" onSwitch={x => open(x.id)}><Note /><div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, marginTop: 14 }}><Button variant="secondary" onClick={() => open(WARD[(WARD.indexOf(p) + 1) % WARD.length]!.id)}>Next person</Button></div></WhoBar></div>;
}
```
