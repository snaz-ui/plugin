# For games

## Match bracket (`match-bracket`)

A knock-out for 4 to 128 players that grows its own tree from the first round and the results. There are no lines. Whoever wins takes the place of both, until one piece is left.. On a phone: One round stands in front and the next one beside it. Swipe, and every two pieces close into one. The player you follow stays under your eye.

Do: Tennis, football, chess, esports, a school quiz: anything where the loser goes home. `seedDraw(ids)` for the first round, so the best two only meet at the end. A free place as `null`. The other one goes through and starts with the height of two.
Avoid: Leagues where everybody plays everybody. That is a table.

**MatchBracket** A knock-out without a single line: whoever wins takes the place of both, until one piece is left. On a phone you swipe from round to round, and two pieces close into one.
- `players`: `BracketPlayer[]`
- `rounds`: `BracketMatch[][]`. First round first, matches from top to bottom. Give the first round and the results; who meets whom after that is worked out. `seedDraw(ids)` makes a first round for you.
- `follow?`: `string \| null`. The player whose road is lit.
- `defaultFollow?`: `string \| null`, default `null`
- `onFollowChange?`: `(id: string \| null) => void`
- `round?`: `number`. The round in front, when not all of them fit. 0 is the first.
- `defaultRound?`: `number`
- `onRoundChange?`: `(round: number) => void`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const OPEN = people('Amara Obi#1|Jana Kovář|Mei Lin Tan|Rosa Quintero#8|Freja Holm#5|Nadia El Amrani|Anouk Visser|Teresa Machado#4|Yuki Arakawa#3|Clara Stein|Ife Balogun|Marta Wójcik#6|Lucía Peralta#7|Hanna Lindqvist|Zoe Papadaki|Elif Demir#2');
const SINGLES: BracketMatch[][] = [
  [{ a: 'p0', b: 'p1', score: [[6, 2], [6, 3]] }, { a: 'p2', b: 'p3', score: [[7, 6, 5], [4, 6], [6, 4]] }, { a: 'p4', b: 'p5', score: [[3, 6], [6, 7, 4]] }, { a: 'p6', b: 'p7', winner: 'p7', state: 'walkover' }, { a: 'p8', b: 'p9', score: [[6, 1], [6, 0]] }, { a: 'p10', b: 'p11', score: [[6, 4], [3, 6], [7, 5]] }, { a: 'p12', b: 'p13', score: [[4, 6], [2, 6]] }, { a: 'p14', b: 'p15', score: [[1, 6], [6, 7, 8]] }],
  [{ score: [[6, 4], [7, 6, 3]] }, { score: [[6, 3], [2, 6], [6, 2]] }, { score: [[6, 4], [6, 4]] }, { score: [[6, 3], [4, 5]], state: 'live', where: 'Centre court' }],
  [{ at: '2026-12-27T11:00', where: 'Centre court' }, { at: '2026-12-27T14:30', where: 'Centre court' }], [{ at: '2026-12-28T15:00', where: 'Centre court' }],
];
export function WinterOpen() { return <MatchBracket aria-label="Winter Open, women’s singles" players={OPEN} rounds={SINGLES} defaultFollow="p0" locale="en-GB" />; }
```

## Rank ladder (`rank-ladder`)

Only the people near you, as far apart as their points are. Whoever you pass slides into the place you left. Pull yourself up the ladder, and it counts what that takes.. On a phone: Your own piece is the handle. Pull it up with your thumb, let go, and the furthest one you got past becomes your goal.

Do: Weekly leagues, chess ratings, step counts, sales teams, reading clubs. `ways`, so that a number becomes something to do. `marks` for a best week or the next league, so there is always something close by.
Avoid: A full list of everybody. That is a table. Money. Nobody should have to pull at what others earn.

**RankLadder** The people just above and below you, as far apart as their points are. Pull yourself up, and it counts what that takes.
- `people`: `LadderPerson[]`. Everybody you know of, or only the ones near you. The order does not matter.
- `me`: `string`
- `ways?`: `LadderWay[]`, default `[]`. What brings points, so a number becomes something to do.
- `marks?`: `LadderMark[]`, default `[]`
- `goal?`: `string \| null`. Who you are aiming for.
- `defaultGoal?`: `string \| null`, default `null`
- `onGoalChange?`: `(id: string \| null) => void`
- `rank?`: `number`. Your place in the whole list, and how many there are. It is only shown in the upper half, where it is good news.
- `total?`: `number`
- `above?`: `number`, default `4`. How many people to show above and below.
- `below?`: `number`, default `1`
- `unit?`: `string`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const WAYS: LadderWay[] = [{ points: 8, say: n => `${n} ${n === 1 ? 'win' : 'wins'}` }, { points: 3, say: n => `${n} ${n === 1 ? 'puzzle' : 'puzzles'}` }];
const CLUB: LadderPerson[] = [{ id: 'a', name: 'Ines Carvalho', points: 1322, note: 'Played today' }, { id: 'b', name: 'Tobias Rehm', points: 1289 }, { id: 'c', name: 'Wanjiru Kamau', points: 1261, note: 'Played today' }, { id: 'd', name: 'Leo Marchetti', points: 1255 }, { id: 'me', name: 'Sanne de Wit', points: 1238 }, { id: 'e', name: 'Oskar Lund', points: 1229 }];
export function ClubLadder() { const [p, set] = React.useState(CLUB); return <div style={{ width: '100%', maxWidth: 460, display: 'grid', gap: 12 }}><RankLadder people={p} me="me" ways={WAYS} marks={[{ label: 'Your best', points: 1275 }]} rank={18} total={64} locale="en-GB" /><Button variant="soft" onClick={() => set(l => l.map(x => (x.id === 'me' ? { ...x, points: x.points + 8 } : x)))}>Win a game</Button></div>; }
```

## Settle it (`settle-it`)

Ends the talk about where to eat. Choices lie on the table, and everybody takes turns to throw one out. The table is cut into the choices. Throw one off and the others close up, until the last one is the whole table.. On a phone: Flick a piece off the table in any direction. Or touch it and press the button. Pass the phone on, or play on several.

Do: Film night, dinner, a name for the cat, where to go in summer. Three to seven choices. It is over in twenty seconds. On several phones: `me`, and send what `onChange` gives to the others. One choice more than a round of throws, so that everybody throws equally often.
Avoid: Decisions that matter. Those need reasons, not a throw. Votes that have to be counted and kept. That is `poll`.

**SettleIt** A handful of choices, cut from one table. Take turns to throw one out, and the last one standing is it.
- `choices`: `SettleChoice[]`. What there is to choose from. Three to seven is best.
- `people?`: `SettlePerson[]`, default `[]`
- `first?`: `number`, default `0`
- `me?`: `string`. On several phones: who holds this one. Then only that person can throw, and only when it is their turn.
- `out?`: `SettleThrow[]`. What was thrown out, in order. Send it to the other phones, and give it back here.
- `defaultOut?`: `SettleThrow[]`, default `[]`
- `onChange?`: `(out: SettleThrow[]) => void`
- `onSettle?`: `(choice: SettleChoice) => void`
- `most?`: `number`, default `9`. More than this does not lie on the table.
- `height?`: `number`, default `380`
- `locale?`: `string`
- `words?`: `Partial<SettleItWords>`

```tsx
const box = { maxWidth: 760, margin: '0 auto' };
export function FilmNight() {
  const [round, again] = React.useState(0), [over, end] = React.useState(false);
  return <div style={box}><SettleIt key={round} onSettle={() => end(true)} people={[{ id: 'a', name: 'Amara' }, { id: 'j', name: 'Jonas' }]} first={round} choices={[{ id: '1', name: 'The Night Ferry', note: '20:15, 104 min' }, { id: '2', name: 'Paper Lions', note: '20:40, 91 min' }, { id: '3', name: 'Salt', note: '21:00, 118 min' }, { id: '4', name: 'Grandmother’s Radio', note: '19:50, 97 min' }, { id: '5', name: 'Kilometre Zero', note: '20:30, 126 min' }]} locale="en-GB" />{over && <Button variant="link" style={{ marginTop: 14 }} onClick={() => { end(false); again(round + 1); }}>Another evening</Button>}</div>;
}
```

## Turn table (`turn-table`)

Whose move it is, how long they have, and what the last one did, for two to eight people round one table. The table turns until the one whose move it is sits in front of you.. On a phone: Lay the phone in the middle. Press your side to end your turn, or spin the table to read what somebody else did last.

Do: Chess clocks, board games, card games, quiz teams, meetings where everybody gets two minutes. `me` when everybody has a phone of their own. `increment` for clocks that give some seconds back. `mini` in a list, to see at a glance whose move it is.
Avoid: More than eight people. The pieces get too thin to read.

**TurnTable** One table for everybody. It turns until the one whose move it is sits in front, and the edge before each player is the time they have left.
- `players`: `TurnPlayer[]`. In the order they sit, clockwise. Two to eight.
- `turn?`: `string`
- `defaultTurn?`: `string`
- `onTurnChange?`: `(next: string, done: { id: string; left?: number }) => void`. Somebody pressed their side of the table. You get who is next, and the seconds the one before has left.
- `me?`: `string`. Who is holding this phone. Only they can end their own turn. Left out, the phone goes round the table and everybody can.
- `total?`: `number`. The seconds everybody started with. The edge of the table is full at this.
- `increment?`: `number`, default `0`
- `running?`: `boolean`, default `true`
- `onTime?`: `(id: string) => void`
- `backwards?`: `boolean`. Turns the order round, as some cards do.
- `locked?`: `boolean`
- `size?`: `number`, default `340`
- `mini?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
export function TwoAtTheClock() {
  const moves = React.useRef(['Nf3', 'd5', 'c4', 'e6', 'Nc3', 'Nf6', 'Bg5', 'Be7']), k = React.useRef(1), [p, set] = React.useState<TurnPlayer[]>([{ id: 'n', name: 'Nneka Udo', left: 252, last: 'Nf3' }, { id: 't', name: 'Teodor Lind', left: 187 }]);
  return <div style={{ display: 'grid', justifyItems: 'center', width: '100%' }}><TurnTable players={p} defaultTurn="t" total={300} increment={3} locale="en-GB" onTurnChange={(_, d) => set(l => l.map(x => (x.id === d.id ? { ...x, left: d.left, last: moves.current[k.current++ % 8] } : x)))} /></div>;
}
```
