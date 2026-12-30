# Foundations

## Key (`kbd`)

Shows a key or a shortcut. Shows the keys of the keyboard you are really using.. On a phone: Leave shortcuts out on phones. There is no keyboard to press them on.

Do: Next to a command, so people learn the faster way. `keys="mod+k"` shows ⌘ on a Mac and Ctrl everywhere else.
Avoid: As the only way to explain an action. For anything that can be clicked. Use Button.

**Kbd** `keys="mod+k"` shows ⌘K on a Mac and Ctrl K elsewhere.
- `keys?`: `string`

```tsx
const KEYS = [['Search everything', 'mod+k'], ['New note', 'mod+n'], ['Undo', 'mod+z'], ['Do it again', 'mod+shift+z'], ['Move a line up', 'alt+up'], ['Close', 'esc']] as const;
export function Shortcuts() { return <CardStack style={{ maxWidth: 420, marginInline: 'auto' }}>{KEYS.map(([t, k]) => <Card key={k} pad="sm"><div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', gap: 16 }}><Text>{t}</Text><Kbd keys={k} /></div></Card>)}</CardStack>; }
```

## Spinner (`spinner`)

For a short wait. It says more after ten seconds, and offers a way out after thirty. No turning ring. Every look is busy in its own way, and fills up once it knows how far it is.. On a phone: The same. It takes the size of the text beside it.

Do: `SpinnerWait` for anything that may take longer than a few seconds. Pass `value` as soon as you know how far it is. An empty `label` when text nearby already says it.
Avoid: On its own in the middle of an empty page. Use `Skeleton`. For less than half a second. Show nothing.

**SpinnerMark** The drawing only: twelve ways of being busy, one for each feel. It has no words and no role, so put it inside something that has.
- `at?`: `number \| null`, default `null`. 0 to 1 when it is known how far along it is, and `null` when it is not.
- `feel?`: `string`. Borrow the way another look waits.

**Spinner** Shows that something is busy. Every look has its own way: a cut that travels, a line of type being set, a ball that hops, a sprout that sways.
- `label?`: `string`, default `'Loading'`. Read aloud by screen readers. Pass an empty string when text nearby already says it.
- `size?`: `number \| string`, default `'1.15em'`. Pixels, `sm` to `xl`, or any CSS length. It follows the text beside it when left out.
- `value?`: `number \| null`, default `null`. 0 to 1, as soon as you know how far along it is. The same drawing then fills instead of moving.
- `feel?`: `string`. Wait the way another look does: stroke, stamp, blink, slap, hop, step, focus, bead, thumb, thread, click or sprout.

**SpinnerWait** A wait that keeps talking: it says what is happening, says more after ten seconds, and offers a way out after thirty.
- `label`: `React.ReactNode`. What is happening, in a few words: "Asking your bank".
- `value?`: `number \| null`, default `null`. 0 to 1 when you know. It then also says how much time is left.
- `onRetry?`: `() => void`. After half a minute there is a button that tries again.
- `onCancel?`: `() => void`. After half a minute there is a button that stops the wait.
- `cancelLabel?`: `React.ReactNode`, default `'Stop'`
- `retryLabel?`: `React.ReactNode`
- `longText?`: `React.ReactNode`. Your own words after ten seconds. Say why it takes long, when you know.
- `stuckText?`: `React.ReactNode`. Your own words after half a minute.
- `look?`: `'row' \| 'page'`, default `'row'`. `row` sits in a line of text. `page` stands in the middle of an empty place.
- `feel?`: `string`
- `voice?`: `'plain' \| 'warm' \| 'brief'`
- `locale?`: `string`
- `since?`: `number`. When it began, as a time stamp. Use it for work that started before this was on screen.
- `quiet?`: `number`, default `400`. Milliseconds before anything shows. Quick answers should never flash.
- `long?`: `number`. Milliseconds before it says something more. `Infinity` keeps it quiet.
- `stuck?`: `number`. Milliseconds before it offers a way out.

```tsx
export function ItKeepsTalking() {
  const [run, again] = React.useState(0), now = React.useMemo(() => Date.now(), [run]);
  return <Card style={{ maxWidth: 460 }}><div key={run} style={{ display: 'grid', gap: 26 }}>
    <SpinnerWait label="Asking your bank" since={now - 2000} />
    <SpinnerWait label="Fetching 2,140 photos" value={0.38} since={now - 14000} />
    <SpinnerWait label="Looking for a table in Porto" since={now - 40000} onRetry={() => again(run + 1)} onCancel={() => again(run + 1)} />
  </div></Card>;
}
```

## Text and headings (`text`)

Every size, weight and ink of type, already in proportion. What a heading means and how large it looks are two different choices.. On a phone: Reading text never goes below 16px, so phones do not zoom in.

Do: `level` for the order of the page, `size` for the eye. `ink={2}` for text that supports, not for text people need. `num` for figures under each other.
Avoid: A size you made up. There are seven. Bold to shout. One strong thing for each part of the page.

**Text**
- `as?`: `'symbol' \| 'object' \| 'style' \| 'div' \| 'a' \| 'abbr' \| 'address' \| 'area' \| 'article' \| 'aside' \| 'audio' \| 'b' \| 'base' \| 'bdi' \| 'bdo' \| 'big' \| 'blockquote' \| 'body' \| 'br' \|...`, default `'p'`
- `size?`: `'2xs' \| 'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| '2xl'`, default `'md'`
- `ink?`: `1 \| 2 \| 3 \| 'tone'`, default `1`
- `weight?`: `'normal' \| 'medium' \| 'strong'`, default `'normal'`
- `num?`: `boolean`
- `mono?`: `boolean`
- `clamp?`: `number`
- `tone?`: `string`
- `htmlFor?`: `string`
- `ref?`: `React.Ref<any>`

**Heading** `level` is for screen readers and search. `size` is for the eye. They are separate on purpose.
- `level?`: `1 \| 2 \| 3 \| 4 \| 5 \| 6`, default `2`
- `size?`: `'sm' \| 'md' \| 'lg' \| 'xl' \| '2xl' \| '3xl' \| '4xl'`

```tsx
export function APage() { return <article style={{ maxWidth: 560, display: 'grid', gap: 14 }}><Text size="sm" ink={2}>Saturday 26 December</Text><Heading level={2} size="4xl">The last ferry leaves at four</Heading><Text size="lg" ink={2}>After that you stay the night, which is what most people hoped for anyway.</Text><Text>There are eleven rooms on the island and one kitchen. Ingrid cooks what the boat brought, and dinner is at seven whether you are there or not.</Text><Text size="sm" ink={2}>Rooms from €94, breakfast included.</Text></article>; }
```
