# For music and film

## Clip trim (`clip-trim`)

Cuts a film or a sound to length. What you cut off comes loose and waits beside the clip. Touch it and it goes back. On a phone: Pull your finger away from the strip while you drag, and the cut gets finer.

Do: Clips, voice notes, ringtones, stories. Set `max` when there is a limit, like 60 seconds.
Avoid: Many clips after each other. That is an editor.

**ClipTrim** Cut a clip to length. What you cut off comes loose and waits beside it, so you can put it back.
- `duration`: `number`. Seconds of the whole clip.
- `value?`: `ClipRange`
- `defaultValue?`: `ClipRange`
- `onValueChange?`: `(range: ClipRange) => void`
- `onValueCommit?`: `(range: ClipRange) => void`
- `min?`: `number`, default `0.5`. Shortest and longest part allowed.
- `max?`: `number`
- `strip`: `(g: CanvasRenderingContext2D, from: number, to: number, width: number, height: number) => void`
- `stripKey?`: `string \| number`
- `getTime?`: `() => number`. Where playing is now. Read on every frame.
- `onSeek?`: `(time: number) => void`
- `height?`: `number`, default `64`
- `label?`: `string`, default `'Trim'`

## Lyrics (`lyrics`)

Words that light up as they are sung. Touch a line to go there. A silence is a real gap in the page, and it closes exactly as the next line comes. On a phone: Scroll by hand to read ahead. It waits, then offers the way back to the song.

Do: Songs, language lessons, audio books, talks. Give `words` when you know them. Without them it spreads the line by the length of the words.
Avoid: Captions on a film. `VideoPlayer` has them.

**Lyrics** Words in time with the music. A silence is a real gap in the page, and it closes as the next line comes.
- `lines`: `LyricLine[]`
- `getTime`: `() => number`
- `onSeek?`: `(time: number) => void`
- `playing?`: `boolean`, default `true`
- `duration?`: `number`
- `rest?`: `number`, default `0.32`. Where the current line rests, from 0 at the top to 1.
- `size?`: `'md' \| 'lg'`, default `'lg'`
- `credit?`: `React.ReactNode`
- `label?`: `string`, default `'Lyrics'`

```tsx
const LINES: LyricLine[] = [[8, 'We left the kitchen light on'], [12, 'for no one in particular'], [16.5, 'The kettle sang a low note'], [20.5, 'and you sang it a third higher'], [33, 'Second cup, second cup'], [36, 'the street is still asleep'], [40, 'Second cup, second cup'], [43, 'tell me the part you keep']].map(([at, text], i) => ({ at: at as number, text: text as string, other: i === 3 || i === 7 }));
const PEAKS = peaksOf(1, 58), SRC = () => song(1, 58, 165);
export function WithTheDeck() {
  const deck = React.useRef<PlayerDeckHandle>(null), [on, set] = React.useState(false);
  return <Device height={760}><div style={{ height: '100%', display: 'grid', gridTemplateRows: 'auto 1fr', padding: '0 22px 34px' }}><div style={{ ['--sz-pdeck-size' as string]: '236px' }}><PlayerDeck handle={deck} title="Second cup" by="Oda Fjeld" cover="./photos/coffee.jpg" duration={58} peaks={PEAKS} src={SRC} start={17.4} playing={on} onPlayingChange={set} /></div><Lyrics lines={LINES} getTime={() => deck.current?.get() ?? 17.4} onSeek={t => { deck.current?.glide(t); set(true); }} playing={on} size="md" rest={0.2} style={{ minHeight: 0 }} /></div></Device>;
}
```

## Mixer (`mixer`)

Faders and meters for sound with more than one part. The sound rises inside the block, behind the fader. Sweep across the strips to set them all in one stroke. On a phone: Move a fader from anywhere on its strip, it never jumps to your finger. Scroll with the names below.

Do: Music, podcasts, calls, game sound. Read real levels in `meter`, with an AnalyserNode for example.
Avoid: One volume. Use `Slider`.

**Mixer** A mixing desk. Each strip is one block, and the sound rises inside it, behind the fader.
- `value?`: `MixerChannel[]`
- `defaultValue?`: `MixerChannel[]`, default `[]`
- `onValueChange?`: `(channels: MixerChannel[]) => void`
- `meter?`: `(id: string \| number, channel: number) => number`. How loud a channel is right now before its fader, 0 to 1. Read on every frame.
- `master?`: `number`
- `onMasterChange?`: `(level: number) => void`
- `height?`: `number`, default `260`
- `label?`: `string`, default `'Mixer'`

```tsx
const P = [2, 5, 7, 11, 13, 17].map(k => peaksOf(k, 60)), sound = (i: number) => { const t = performance.now() / 1000, beat = [2, 0.5, 1, 0.25, 0.7, 1.3][i % 6]!; return Math.max(0, P[i % 6]![Math.floor(t * 6 + i * 31) % 180]! * (0.42 + 0.5 * Math.exp(-((t * beat) % 1) * 4)) * (0.92 + 0.08 * Math.sin(t * 31 + i))); };
const BAND: MixerChannel[] = [{ id: 'voice', name: 'Mirela', level: -2.4, icon: <MicVocal /> }, { id: 'keys', name: 'Piano', level: -9.5, icon: <Piano /> }, { id: 'guitar', name: 'Guitar', level: -14, mute: true, icon: <Guitar /> }, { id: 'drums', name: 'Drums', level: -6, icon: <Drum /> }, { id: 'room', name: 'Room', level: -22 }];
export function Band() { const [c, set] = React.useState(BAND), [all, setAll] = React.useState(-1); return <Card style={{ maxWidth: 640 }}><div style={{ display: 'flex', alignItems: 'baseline', justifyContent: 'space-between', marginBottom: 18 }}><Heading level={3} size="lg">Counting to nine</Heading><Text ink={2} size="sm">Take 4</Text></div><Mixer value={c} onValueChange={set} master={all} onMasterChange={setAll} meter={(_, i) => sound(i)} height={280} /></Card>; }
```

## Player deck (`player-deck`)

A music player you put your hand on. Turn it, throw it, nudge it. The disc is the song: its groove is cut from the sound, so you can see the loud part and touch it. On a phone: Turn the disc with a finger and it follows exactly. Let go with speed and it keeps spinning. The motor takes a moment to start and stop, and the sound bends with it.

Do: Music, mixes, long recordings, sound design. Send real `peaks`: that is what people see.
Avoid: A quick preview. Use `AudioPlayer`.

**PlayerDeck** A song you can put your hand on. The disc is drawn from the sound itself: turn it, throw it, or touch any loud ring to go there.
- `title`: `React.ReactNode`
- `by?`: `React.ReactNode`
- `cover?`: `string`
- `duration`: `number`
- `peaks`: `number[]`
- `src?`: `string \| (() => string \| Promise<string>)`. The sound: an address, or a function that finds it. Without it the deck still turns.
- `playing?`: `boolean`
- `defaultPlaying?`: `boolean`, default `false`
- `onPlayingChange?`: `(playing: boolean) => void`
- `start?`: `number`, default `0`
- `onTime?`: `(time: number) => void`
- `onNext?`: `() => void`
- `onPrevious?`: `() => void`
- `onEnd?`: `() => void`
- `speed?`: `boolean`, default `false`
- `handle?`: `React.Ref<PlayerDeckHandle>`
- `show?`: `'all' \| 'disc'`, default `'all'`
- `children?`: `React.ReactNode`

```tsx
function useList() { const [i, set] = React.useState(0); return { ...LIST[i]!, next: () => set((i + 1) % 3), back: () => set((i + 2) % 3) }; }
export function OnAPhone() { const s = useList(), [on, set] = React.useState(false); return <Device height={760}><div style={{ padding: '2px 22px 40px' }}><PlayerDeck title={s.title} by={s.by} cover={s.cover} duration={s.duration} peaks={s.peaks} src={s.src} start={24} playing={on} onPlayingChange={set} onNext={s.next} onPrevious={s.back} speed /></div></Device>; }
```

## Poster rail (`poster-rail`)

A shelf of films, books or games. The one you touch opens. Closed, every film is a spine you can read. Touch one and it opens while the others make room. On a phone: Drag along the shelf and the posters open and close under your finger.

Do: Films, series, books, games, albums. Leave out `src` and it draws a poster from the title and a colour.
Avoid: Hundreds in one row. Cut it into shelves.

**PosterRail** A shelf of films. Closed, each one is a spine you can read. The one you touch opens, and the others make room.
- `items`: `PosterItem[]`
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(index: number) => void`
- `onOpen?`: `(item: PosterItem, index: number) => void`
- `size?`: `number`, default `232`. Width of the open poster.
- `ratio?`: `number`, default `1.5`
- `spine?`: `number`, default `46`
- `align?`: `'start' \| 'center'`, default `'start'`
- `detail?`: `(item: PosterItem, index: number) => React.ReactNode`
- `label?`: `string`, default `'Films'`
