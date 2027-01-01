# AI

## Agent run (`agent-run`)

Follows a long piece of work: what is happening, what it took, and what it cost. One block of time, cut into steps. Slow steps are taller slices.. On a phone: Steps that ran together stack up, and the clock moves into the slices.

Do: Write steps as people would say them, not as function names. Put the question inside the step that waits for an answer. End with one sentence about the outcome.
Avoid: A log of everything. Keep the raw log behind a link. More than about twelve main steps.

**AgentRun** A long piece of work, cut into its steps. Slow steps are taller slices, steps that ran together lie side by side, and the bar shows where the time or the money went.
- `title`: `string`. What was asked.
- `status`: `'done' \| 'failed' \| 'running' \| 'waiting' \| 'stopped'`
- `steps`: `AgentRunStep[]`
- `ms`: `number`
- `cost?`: `number`
- `currency?`: `string`, default `'$'`
- `summary?`: `React.ReactNode`. One sentence about the outcome, when it is over.
- `onStop?`: `() => void`
- `actions?`: `React.ReactNode`
- `measure?`: `'time' \| 'cost'`. Cut the bar by time or by cost.
- `defaultMeasure?`: `'time' \| 'cost'`, default `'time'`
- `onMeasureChange?`: `(m: 'time' \| 'cost') => void`

```tsx
const s = 1000, P = (id: string, title: string, from: number, to: number, cost: number, doing: string, after: string, more: Partial<Plan> = {}): Plan => ({ id, title, from: from * s, to: to * s, cost, doing, after, ...more });
export function LookingBack() {
  const T = (id: string, title: string, status: AgentRunStep['status'], start: number, ms: number, cost: number, note: string, more: Partial<AgentRunStep> = {}): AgentRunStep => ({ id, title, status, start: start * s, ms: ms * s, cost, note, ...more });
  return <div style={{ maxWidth: 720 }}><AgentRun defaultMeasure="cost" title="Compare three offers for the office floor" status="failed" ms={388 * s} cost={0.94} summary="Two of three offers are compared. The third file is locked." actions={<Button iconStart={<RotateCw />}>Try the third again</Button>} steps={[T('a', 'Open the offers', 'done', 0, 9, 0.02, '2 of 3 files could be read'), T('b', 'Read Vloer & Zonen', 'done', 9, 124, 0.41, '€11,240 for 160 m², in week 4'), T('c', 'Read Nordgulv', 'done', 133, 151, 0.44, '€12,900 for 160 m², in week 2, removal included'), T('d', 'Read Parketta', 'failed', 284, 12, 0, 'The file asks for a password'), T('e', 'Write the comparison', 'done', 296, 92, 0.07, 'One page, with a gap for Parketta')]} /></div>;
}
```

## Approval (`approval`)

Asks before the agent does something that matters, and shows exactly what will happen. What cannot be undone has weight: you have to hold the button down.. On a phone: Buttons go full width with the main one on top. Risky actions are held for a second, and you feel it.

Do: Show the real thing: the full email, the exact command, the exact amount. Use `risk="high"` for anything that cannot be undone. Say what "always" covers.
Avoid: Asking for harmless things. People stop reading. Vague questions like "Continue?"

**ApprovalHold** Press and hold. Let go early and nothing happens. With a keyboard, hold Enter or Space. For screen readers, two separate presses do the same.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `onDone`: `() => void`
- `ms?`: `number`, default `1000`

**Approval** Asks before doing something that matters, and shows exactly what it is. After the answer it folds into one line that stays as a record.
- `id?`: `string`. One for each request. An answer belongs to one request: with a new `id`, title or command the question is open again.
- `title`: `string`. The question, with a verb: "Send this email to Mara?"
- `reason?`: `React.ReactNode`. Why the agent wants to. One sentence.
- `icon?`: `React.ReactNode`
- `details?`: `{ label: string; value: React.ReactNode }[]`. Exactly what will happen, as label and value.
- `command?`: `string`. The command that will run, word for word.
- `children?`: `React.ReactNode`. Anything else to show before deciding: a letter, a diff, a picture.
- `risk?`: `'normal' \| 'high'`. `high` is for things that cannot be undone. The button then has to be held.
- `warning?`: `React.ReactNode`
- `scope?`: `string`. What "always" covers: "in this project". Leave out to hide the choice.
- `allowLabel?`: `string`
- `denyLabel?`: `string`
- `decision?`: `'once' \| 'always' \| 'deny'`
- `onDecide?`: `(d: ApprovalDecision, id?: string) => void`

```tsx
const box = { maxWidth: 480, display: 'grid', gap: 12, justifyItems: 'stretch' } as const;
export function SendEmail() {
  const [d, set] = React.useState<ApprovalDecision>();
  return (
    <div style={box}>
      <Approval key={d ? 'x' : 'y'} icon={<Mail />} title="Send this email to Mara Lindqvist?" reason="You asked me to move Tuesday’s review." scope="for this trip" decision={d} onDecide={set}
        details={[{ label: 'To', value: 'mara@lindqvistbygg.example' }, { label: 'Subject', value: 'Review moved to Thursday 7 January' }, { label: 'Message', value: 'Hi Mara, could we move the review to Thursday at 10:00? I am travelling back on Tuesday. Thanks, Tomas' }]} />
      {d && <Button size="sm" variant="ghost" style={{ justifySelf: 'start' }} onClick={() => set(undefined)}>Ask again</Button>}
    </div>
  );
}
```

## Artifact (`artifact`)

Something the assistant made that you keep, next to the conversation about it. The page is cut in two and you hold the cut. Old versions are slices you slide along.. On a phone: Rises as a sheet over the conversation. Flick it down to go back to talking.

Do: Give each version a note that says what changed. Open it by itself the first time, and from its card after that.
Avoid: Using it for answers that are one paragraph long.

**Artifact** Something the assistant made that you keep: a page, a letter, a program. Its versions lie along the bottom as slices. Run a finger along them to go back in time.
- `title`: `string`
- `views?`: `ArtifactView[]`
- `view?`: `string`
- `defaultView?`: `string`
- `onViewChange?`: `(id: string) => void`
- `children?`: `React.ReactNode`
- `versions?`: `ArtifactVersion[]`, default `[]`. Oldest first. With one, nothing is shown.
- `version?`: `number`
- `defaultVersion?`: `number`
- `onVersionChange?`: `(index: number) => void`
- `onRestore?`: `(index: number) => void`
- `writing?`: `boolean`. More is being written.
- `actions?`: `React.ReactNode`
- `onClose?`: `() => void`

**ArtifactLayout** The page, cut in two. Drag the cut. Where there is no room for two, the artifact rises as a sheet, and the conversation stays where it was.
- `children`: `React.ReactNode`. The conversation.
- `artifact?`: `React.ReactNode`
- `open?`: `boolean`, default `!!artifact`
- `onOpenChange?`: `(open: boolean) => void`
- `defaultSize?`: `number`, default `56`. Percent of the width for the artifact.
- `saveAs?`: `string`
- `label?`: `string`, default `'Document'`

**ArtifactCard** What was made, in the conversation. The cut in it opens when the artifact does.
- `title`: `string`
- `detail?`: `React.ReactNode`
- `preview?`: `React.ReactNode`
- `active?`: `boolean`
- `writing?`: `boolean`

## Branch switcher (`branch-switcher`)

Moves between versions of the same answer. Every version is a small slice, and the one you read stands up.. On a phone: The arrows look small but each one accepts a 44px tap.

Do: Put it under the answer it changes. Keep what came after each version, so nothing people wrote is lost.
Avoid: Paging through different answers. This is for versions of one.

**BranchSwitcher** Steps through the versions of one answer. Each is a slice, and the one you read stands up. Above six it counts instead.
- `count`: `number`. How many versions there are. With one, nothing is shown.
- `index?`: `number`. Which one is shown, counted from 0.
- `defaultIndex?`: `number`, default `0`
- `onIndexChange?`: `(index: number) => void`
- `label?`: `string`, default `'Answer'`. What people are switching between.

```tsx
const NAMES = ['How about **Sundial**. It is short, it says "time" without saying it, and sundial.coffee is free.', 'Try **Second Cup**. People already say it, so they will remember it.', 'What about **Kettle & Main**? You are on Main Street, and it sounds like it has been there for years.'];
export function Overview() {
  const [i, set] = React.useState(1);
  return <div style={{ maxWidth: 460, display: 'grid', gap: 8 }}><Text style={{ minHeight: '3em' }}>{NAMES[i]!.split('**').map((t, n) => n % 2 ? <strong key={n} style={{ fontWeight: 620 }}>{t}</strong> : t)}</Text><BranchSwitcher count={3} index={i} onIndexChange={set} style={{ marginInlineStart: -6 }} /></div>;
}
```

## Chat (`chat`)

A conversation that follows new words only while you read them. Scroll up and it lets go. What arrives meanwhile waits behind a cut, and nothing moves the line you are on.. On a phone: Scrolls with your finger and never fights it. The field at the bottom stays above the keyboard.

Do: Give the box around it a height. Keep the messages in one flat list with stable keys. Choose `follow="question"` when answers are long.
Avoid: Scrolling the page yourself while it is open. More than one thread on a phone screen.

**Chat** The thread. It follows new words only while you are reading them. Scroll up and it lets go, and nothing that loads above or below moves the line you are on.
- `children?`: `React.ReactNode`. `Message`, `ChatDate` and anything else, oldest first. Give each a stable `key`.
- `header?`: `React.ReactNode`. Stays above the thread.
- `footer?`: `React.ReactNode`
- `empty?`: `React.ReactNode`
- `hasOlder?`: `boolean`. There is more before the first message.
- `loadingOlder?`: `boolean`
- `onLoadOlder?`: `() => void`
- `follow?`: `'end' \| 'question'`, default `'end'`. `end` follows the newest words. `question` puts what you asked at the top and lets the answer grow under it without moving, which is calmer for long answers.
- `label?`: `string`, default `'Conversation'`
- `newLabel?`: `(count: number) => string`, default `n => n === 1 ? '1 new message' : `${n} new messages``
- `freshLabel?`: `string`, default `'New since you scrolled up'`
- `handle?`: `React.Ref<ChatHandle>`
- `onFollowingChange?`: `(following: boolean) => void`

**ChatDate** The day, between messages. It stays at the top while you read that day.
- `date`: `Date \| string \| number`
- `now?`: `Date \| string \| number`
- `locale?`: `string`
- `today?`: `string`, default `'Today'`
- `yesterday?`: `string`, default `'Yesterday'`

## Code block (`code-block`)

Shows code that people can read, copy and trust. Long code is one block with a cut in it. Press the cut and it opens.. On a phone: Scrolls sideways under the finger, or wraps with a hanging indent when you tap the wrap button.

Do: Give it a file name when the code belongs in a file. Point at the lines that changed with `highlight`. One line? It becomes a slim command with a copy button.
Avoid: Screenshots of code. Turning `collapse` off for files over 60 lines.

**CodeBlockCopy** The copy button of a code block. The same one as `CopyButton`, kept under this name for code that already uses it.
- `text`: `CopySource`. What lands on the clipboard. A function is asked when someone presses, and may take its time.
- `label?`: `string`. The name when there are no words in the button.
- `done?`: `string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `refused?`: `'show' \| 'say'`. What to do when the browser refuses, as it does on http pages and in some embedded frames. `show` opens the text, selected, to copy by hand. `say` only says so: for card numbers and secrets.
- `blocked?`: `string`. The line people read when it is refused.
- `onCopied?`: `(text: string) => void`
- `onRefused?`: `(text: string \| null) => void`
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

**CodeBlock** Code people will read, copy and trust. Cut from one block: the name, the code, and what is folded away.
- `code`: `string`
- `lang?`: `string`. "tsx", "python", "bash"… Guessed from `title` when left out.
- `title?`: `string`. File name or what this is. Shown at the top.
- `lineNumbers?`: `boolean`
- `startLine?`: `number`, default `1`
- `highlight?`: `(number \| [number, number])[]`. Lines to point at: `[3, [6, 9]]`.
- `collapse?`: `number \| false`, default `24`. Folds what comes after this many lines. `false` always shows everything.
- `wrap?`: `boolean`. Break long lines instead of scrolling sideways.
- `defaultWrap?`: `boolean`, default `false`
- `onWrapChange?`: `(wrap: boolean) => void`
- `actions?`: `React.ReactNode`. Extra buttons before Copy, like Run or Insert.
- `bare?`: `boolean`. Leave out the surface, for code inside something that already has one.
- `streaming?`: `boolean`. More is on its way.

**CodeLine** One line of coloured code. Diff view and tool results use it too.
- `tokens`: `CodeToken[]`

```tsx
const CHECKOUT = `import { useState } from 'react';
import { Button } from '@snaz-ui/react/button';
import { Sheet, SheetContent } from '@snaz-ui/react/sheet';

type Item = { id: string; name: string; price: number };

// Prices are kept in cents so nothing is lost to rounding.
export function Basket({ items }: { items: Item[] }) {
  const [open, setOpen] = useState(false);
  const total = items.reduce((sum, item) => sum + item.price, 0);

  return (
    <Sheet open={open} onOpenChange={setOpen}>
      <SheetContent>
        {items.map(item => <Row key={item.id} {...item} />)}
        <Button block size="lg">Pay \${(total / 100).toFixed(2)}</Button>
      </SheetContent>
    </Sheet>
  );
}`;
export function File() { return <div style={{ maxWidth: 680 }}><CodeBlock title="app/basket.tsx" code={CHECKOUT} lineNumbers highlight={[10, 16]} actions={<IconButton label="Run" size="sm"><Play /></IconButton>} /></div>; }
```

## Composer (`composer`)

Where people write, dictate and add files. One block, cut into a field and a row of real keys. One block cut into a field and a row of real keys, each as large as a thumb.. On a phone: Keys are 52px tall and span the width. The field stays above the keyboard, Return makes a new line, and the lists for @ and / open right above it.

Do: Set `busy` while it answers, and give `onStop`. Keep the bar to five keys. Put more tools behind one. Pass `ComposerPiece` as the trigger of `ModelPicker`, and it becomes a key.
Avoid: Disabling the field while it answers. People think ahead. A second send button elsewhere.

**Composer** Where people talk to the assistant. One block, cut into a field and a bar of real keys: nothing floats, nothing is hidden, and every key is as large as a thumb.
- `value?`: `string`
- `defaultValue?`: `string`, default `''`
- `onValueChange?`: `(text: string) => void`
- `onSend?`: `(message: ComposerMessage) => void`
- `busy?`: `boolean`, default `false`. The assistant is answering: the send button becomes Stop.
- `onStop?`: `() => void`
- `queue?`: `boolean`
- `placeholder?`: `string`, default `'Ask anything'`
- `label?`: `string`, default `'Message'`
- `autoFocus?`: `boolean`
- `disabled?`: `boolean`
- `files?`: `ComposerFile[]`
- `defaultFiles?`: `ComposerFile[]`
- `onFilesChange?`: `(files: ComposerFile[]) => void`
- `attach?`: `boolean`, default `true`
- `accept?`: `string`
- `maxFiles?`: `number`, default `10`
- `maxSize?`: `number`
- `mentions?`: `ComposerOption[]`. Things to name with
- `commands?`: `ComposerOption[]`
- `onCommand?`: `(id: string) => void \| false`
- `tools?`: `ComposerOption[]`. Things the assistant may use, switched on and off here.
- `activeTools?`: `string[]`
- `defaultActiveTools?`: `string[]`
- `onActiveToolsChange?`: `(ids: string[]) => void`
- `controls?`: `React.ReactNode`. Your own pieces in the bar: a `ModelPicker` with `trigger={<ComposerPiece />}`.
- `voice?`: `ComposerVoice`
- `notice?`: `React.ReactNode`. A line on top, cut from the same block: a limit, a reply you quote, a warning.
- `onEditLast?`: `() => void`

**ComposerPiece** One key in the bar. Give it to `ModelPicker` as `trigger`, or use it for your own buttons.
- `label?`: `string`
- `icon?`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `active?`: `boolean`

## Context meter (`context-meter`)

Shows how full the memory of a chat is, in pages instead of tokens. A small stack that fills up, counted in pages instead of tokens.. On a phone: The small gauge accepts a 44px tap and opens a sheet.

Do: Say what happens when it is full. Offer one button that frees space.
Avoid: Showing it before people have written anything. Raw token counts without words.

**ContextMeter** How full the memory of this chat is: a small gauge that fills up, a stack of pages, a page of text, a glass, a pile of pebbles. Open it to see what takes the space, in words.
- `used`: `number`
- `max`: `number`
- `parts?`: `ContextMeterPart[]`
- `cost?`: `React.ReactNode`. What this chat has cost so far: "€0.42".
- `note?`: `React.ReactNode`, default `'When it is full, the oldest messages are summarised.'`. What happens when it is full, in one sentence.
- `onMakeRoom?`: `() => void`
- `makeRoomLabel?`: `string`, default `'Make room now'`
- `compact?`: `boolean`. Only show the small gauge, without the number.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

```tsx
const PARTS: ContextMeterPart[] = [{ label: 'Your files', tokens: 46800 }, { label: 'This chat', tokens: 21400 }, { label: 'Instructions', tokens: 6200 }];
export function Overview() {
  const [parts, set] = React.useState(PARTS), used = parts.reduce((a, p) => a + p.tokens, 0);
  return <ContextMeter used={used} max={200000} parts={parts} cost="$0.42" onMakeRoom={() => set(p => p.map(x => x.label === 'This chat' ? { ...x, tokens: 5200 } : x))} />;
}
```

## Diff view (`diff-view`)

Shows what changed in code or text, down to the word. Changes are marked down to the word, and no line ever runs off the screen.. On a phone: One column with one line number, and long lines wrap instead of scrolling sideways.

Do: Show it before you ask for permission to change something. Use the text version for letters and articles.
Avoid: Colour alone. Every changed line also has a plus or a minus.

**DiffView** What changed, down to the word. Lines wrap instead of running off the screen, so it can be read on a phone.
- `before`: `string`
- `after`: `string`
- `title?`: `string`
- `lang?`: `string`
- `layout?`: `'split' \| 'unified'`. One column, or old next to new. Narrow places always get one column.
- `defaultLayout?`: `'split' \| 'unified'`, default `'unified'`
- `onLayoutChange?`: `(l: DiffViewLayout) => void`
- `context?`: `number`, default `3`. Unchanged lines to keep around each change.
- `startLine?`: `number`, default `1`
- `foldable?`: `boolean`. Lets people fold the whole file by its name.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `true`
- `onOpenChange?`: `(open: boolean) => void`
- `actions?`: `React.ReactNode`. Buttons at the end of the bar, like Undo.

**DiffViewText** For letters and articles: one text, with the old words struck through where the new ones begin.
- `before`: `string`
- `after`: `string`
- `show?`: `'changes' \| 'after'`, default `'changes'`

```tsx
const BEFORE = `import { formatMoney } from './money';

const SHIPPING = 6.5;

export interface Line {
  name: string;
  price: number;
  quantity: number;
}

/** What the customer pays. */
export function total(lines: Line[], country: string) {
  let sum = 0;
  for (const line of lines) {
    sum += line.price * line.quantity;
  }
  sum += SHIPPING;
  return formatMoney(sum);
}

export function isEmpty(lines: Line[]) {
  return lines.length === 0;
}

export function countItems(lines: Line[]) {
  return lines.reduce((n, line) => n + line.quantity, 0);
}
`;
const AFTER = `import { formatMoney } from './money';

const SHIPPING = 6.5;
const FREE_FROM = 75;

export interface Line {
  name: string;
  price: number;
  quantity: number;
}

/** What the customer pays. */
export function total(lines: Line[], country: string) {
  const goods = lines.reduce((sum, line) => sum + line.price * line.quantity, 0);
  const shipping = goods >= FREE_FROM ? 0 : SHIPPING;
  return formatMoney(goods + shipping, country);
}

export function isEmpty(lines: Line[]) {
  return lines.length === 0;
}

export function countItems(lines: Line[]) {
  return lines.reduce((count, line) => count + line.quantity, 0);
}
`;
export function OneFile() { return <DiffView title="src/cart/total.ts" before={BEFORE} after={AFTER} context={2} actions={<IconButton label="Undo this change" size="sm"><Undo2 /></IconButton>} />; }
```

## Feedback (`feedback`)

Thumbs up or down, and one good question after a thumbs down. The thumb you choose pushes the other one aside.. On a phone: The question rises as a sheet with big answers, so nobody has to type.

Do: Write reasons that your team can act on. Save the thumb at once, even if the question is skipped.
Avoid: Asking after a thumbs up. Making the comment required.

**Feedback** Was this useful? One tap is enough. After a thumbs down it asks one question, and people can ignore it.
- `value?`: `'up' \| 'down' \| null`
- `defaultValue?`: `'up' \| 'down' \| null`, default `null`
- `onValueChange?`: `(v: 'up' \| 'down' \| null) => void`
- `question?`: `string`, default `'What went wrong?'`. Asked after a thumbs down.
- `reasons?`: `string[]`, default `['Wrong facts', 'Did not do what I asked', 'Too long', 'Out of date', 'Something else']`. Short answers to pick from.
- `onSend?`: `(r: FeedbackReport) => void`. The follow-up was sent. Thumbs up and skipped follow-ups only call `onValueChange`.
- `size?`: `'xs' \| 'sm' \| 'md'`, default `'sm'`

```tsx
export function Overview() { return <div style={{ maxWidth: 460, display: 'grid', gap: 6 }}><Text>A sourdough starter is ready when it doubles within six hours of feeding and a spoonful floats in water. Yours took nine, so give it two more days somewhere warmer.</Text><Feedback style={{ marginInlineStart: -8 }} /></div>; }
```

## Image result (`image-result`)

Pictures the model makes, arriving in blocks that get smaller until they close. Pictures arrive as blocks that get smaller until the cuts between them close.. On a phone: Actions stay visible under the picture. Variations are large enough to judge with a thumb.

Do: Send early versions to `src` while `progress` grows, if the model gives them. Describe each picture in `alt`.
Avoid: A spinner on an empty box for twenty seconds. Actions that only show on hover.

**ImageResultReveal** A picture that arrives in large pieces first, then smaller ones, until nothing is left between them. What a piece is comes from `feel`: strips, dots of ink, lamps, leaves, threads.
- `src?`: `string`
- `alt`: `string`
- `progress?`: `number`, default `1`
- `ratio?`: `number`, default `1`

**ImageResult** Pictures the model made. Variations are cut from one block: pick the piece you like and it steps forward.
- `images`: `ImageResultItem[]`. One picture, or variations to choose from.
- `ratio?`: `number`, default `1`
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string) => void`
- `prompt?`: `React.ReactNode`. What was asked for.
- `actions?`: `React.ReactNode \| ((image: ImageResultItem) => React.ReactNode)`
- `onRetry?`: `(id: string) => void`
- `note?`: `React.ReactNode`

```tsx
export function OnePicture() {
  const { time, done, restart } = useSimulatedClock(true, 6500, { every: 120 });
  return <div style={{ maxWidth: 460 }}><ImageResult ratio={4 / 3} images={[{ id: 'a', src: './photos/lake.jpg', alt: 'a mountain lake at dusk', progress: done ? 1 : time / 6500 }]} note="Painting a mountain lake at dusk" prompt="A mountain lake at dusk, pink light on the peaks, no people" actions={<ButtonGroup><Button variant="plate" iconStart={<Download />}>Download</Button><IconButton label="Change something" variant="plate"><Pencil /></IconButton><IconButton label="Make it again" variant="plate" onClick={restart}><RotateCw /></IconButton></ButtonGroup>} /></div>;
}
```

## Markdown (`markdown`)

Turns what a model writes into clean, readable pages, safely. Half finished text is held back until it makes sense, so symbols never flash by.. On a phone: Wide tables and code scroll inside their own box. The page itself never moves sideways.

Do: Set `streaming` while text arrives. Half a table looks like a table, not like a row of bars. Pass `sources` and write [1] in the text to get citations.
Avoid: Turning on `images` for text you do not trust. A picture address can carry private words to another server.

**Markdown** Formatted text from a model, drawn safely. It never turns the text into HTML, so a clever prompt cannot put a script on your page.
- `children`: `string`. The text. While streaming, everything received so far.
- `streaming?`: `boolean`. More is on its way. Words arrive evenly and half-finished tables, links and code look right.
- `sources?`: `SourceItem[]`. Makes `[1]` in the text a citation of the first source.
- `images?`: `boolean \| ((src: string) => boolean)`, default `false`. Pictures written by a model are shown as links by default, because loading one can leak what was said to another server. `true` allows all, a function decides for each address.
- `renderCode?`: `(block: { lang?: string; title?: string; code: string; streaming: boolean }) => React.ReactNode`. Draw fenced code yourself, for charts or live previews. Return undefined to keep the normal block.
- `breaks?`: `boolean`. Every line stays a line of its own. For text people typed; a model breaks its lines by itself.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

## Message (`message`)

One turn in a conversation, from a person, an assistant or the app itself. What you attach and what you say are cut from one piece. Answers run across the page.. On a phone: Buttons under a message are always visible, because a phone cannot hover.

Do: Let long answers run across the page. Only people get bubbles. Say what went wrong and offer one button. Keep the tools to four or five.
Avoid: Avatars when there are only two of you. Hiding an error behind an icon.

**Message** One turn in a conversation.
- `from`: `'user' \| 'assistant' \| 'system'`. Who is speaking. People get a quiet bubble. The assistant speaks straight onto the page, because long answers do not belong in a balloon.
- `status?`: `'sending' \| 'waiting' \| 'streaming' \| 'done' \| 'error'`, default `'done'`. `waiting` shows that it is working, `streaming` that words are coming, `error` that it stopped.
- `children?`: `React.ReactNode`. A string is formatted as Markdown for the assistant and kept as typed for people.
- `before?`: `React.ReactNode`. Shown above the text: thinking, tool calls, a plan.
- `after?`: `React.ReactNode`
- `look?`: `'bubble' \| 'headline'`, default `'bubble'`. For people: a quiet piece on their side, or the headline of the answer that follows.
- `name?`: `string`. Name and picture. Leave out when there are only two of you.
- `avatar?`: `React.ReactNode`
- `time?`: `string`
- `attachments?`: `MessageAttachment[]`
- `sources?`: `SourceItem[]`
- `markdown?`: `Partial<Omit<MarkdownProps, 'children'>>`
- `actions?`: `React.ReactNode`. Buttons under the message. Start with `MessageCopy`.
- `error?`: `React.ReactNode`. Says what went wrong and what to do.
- `onRetry?`: `() => void`
- `onEdit?`: `(text: string) => void`. Lets people change what they wrote. The new text is sent again.
- `waitingLabel?`: `string`, default `'Thinking'`

**MessageAction** One small button under a message.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `label`: `string`

**MessageCopy** Copies the text and draws a check.
- `text`: `string`

**MessageRetry** Ask for a new answer. The arrow turns once.
- `onClick`: `() => void`
- `label?`: `string`, default `'Try another answer'`

## Model picker (`model-picker`)

Helps people choose a model by what it is good at, how long they wait and what it costs. Compares models the way you would tell a friend: what for, how long you wait, what a reply costs.. On a phone: Rises as a sheet. Speed and cost move under the name, so nothing is cut off.

Do: Three to five models. More is work. Write costs per reply, not per million tokens. Say why a model is locked.
Avoid: Version numbers as the only name. Benchmark scores.

**ModelPicker** Which model, compared by what matters: what it is good at, how long you wait, and what a reply costs. No scores, no charts.
- `models`: `ModelPickerModel[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(id: string) => void`
- `efforts?`: `ModelPickerEffort[]`. How long it may think. Shown as one row of choices under the models.
- `effort?`: `string`
- `defaultEffort?`: `string`
- `onEffortChange?`: `(id: string) => void`
- `trigger?`: `React.ReactElement<{ className?: string }>`. Your own button. The name of the model is put inside.
- `side?`: `'top' \| 'bottom'`, default `'top'`
- `align?`: `'start' \| 'center' \| 'end'`, default `'start'`
- `disabled?`: `boolean`
- `defaultOpen?`: `boolean`
- `className?`: `string`

```tsx
export function Overview() { return <ModelPicker side="bottom" models={DEMO_MODELS} defaultValue="atlas" efforts={DEMO_EFFORTS} defaultEffort="normal" />; }
```

## Pencil (`pencil`)

Shows which values an AI filled in, and lets a person make them theirs. What AI wrote is pencil. It turns to ink when you keep it.. On a phone: The keys grow to the size of a thumb, and the note about where a value comes from rises as a sheet.

Do: Around every value an AI put into a form, a table, a calendar or a draft. Say where the value comes from. People trust what they can check. Use `unsure` as soon as the AI had to guess, with the two or three likeliest answers. Use `asking` before anything real happens: money, messages, prices. Do the work in `onYes` and nowhere else. Send `pencilValues` along, so you know later who wrote what.
Avoid: Every sentence of a chat answer. Everybody knows who wrote that. Values your own rules worked out, such as a total or a tax. Those are not a guess. More than about a third of a page for long. If everything is pencil, nothing is: ask the person to look, then let it turn to ink. A way to hide mistakes. Pencil is a promise that somebody will look.

**Pencil** What a person wrote is ink. What an AI wrote is pencil, until a person keeps it. Put it around anything: a field, a table cell, a card, a few words. Typing makes a value ink at once. Everything it shows is text, never HTML.
- `state?`: `'kept' \| 'unsure' \| 'writing' \| 'draft' \| 'asking'`. Left out, `draft`.
- `by?`: `string`
- `from?`: `string \| PencilSource \| (string \| PencilSource)[]`
- `why?`: `string`. For `unsure`: what made it guess, in one line.
- `options?`: `PencilOption[]`
- `will?`: `string`. For `asking`: exactly what will happen, and to whom.
- `yes?`: `string`
- `no?`: `string`
- `name?`: `string`. The name of the value in `usePencil`. Inside a `PencilGroup` that is all it needs: state, source and answers come from there.
- `label?`: `string`. What the value is called: "Amount". A `Field` passes it on by itself.
- `fit?`: `'field' \| 'block' \| 'text'`. `field` puts the keys beside a control, `block` puts them under a card or a paragraph, `text` turns a few words into one small button, for tables and sentences. Found out by itself.
- `onKeep?`: `(how: PencilHow) => void`. A person made it theirs: kept as it is, typed over, or picked from the answers. Never use this to do something real, that is what `onYes` is for.
- `onClear?`: `() => void`. Thrown away. Put back what was there before. For `asking` it means no.
- `onPick?`: `(value: any) => void`. Chose one of `options`.
- `onYes?`: `() => void`
- `onStop?`: `() => void`. For `writing`: stop.
- `onAsk?`: `() => void`

**PencilBar** How many values are still in pencil, and what to do with all of them. "Keep" leaves out those that need a look.
- `pencil?`: `PencilKit`. What `usePencil` gave you. Inside a `PencilGroup` it is found by itself.
- `stick?`: `boolean`. Stays at the bottom of the screen while there is something to look at.

**PencilGroup** Holds the values that belong together, most often one form. It tells screen readers how many are left, and gives them one shortcut.
- `pencil?`: `PencilKit`. What `usePencil` gave you for this form. Left out, the group starts a set of its own.
- `shortcut?`: `string \| false`, default `JUMP`
- `children?`: `React.ReactNode`

## Reasoning (`reasoning`)

Shows that the model is thinking, and folds the thoughts away when it is done. A small piece of work lies on the table and gets one move at a time: a cut, a letter, a stitch. Each look works on something else, and nothing repeats.. On a phone: The same row, tall enough for a thumb. The small window keeps thoughts from pushing the answer off the screen.

Do: Leave `open` alone. It opens, follows and folds by itself, and respects what people choose. Let the model write short bold titles. They become the live status.
Avoid: Showing every thought in full above the answer. A bare spinner for anything over two seconds.

**ReasoningMark** The small sign that something is being worked on, in a row or a button. Each look waits in its own way. For the moment itself there is more room: use `ReasoningBench`.
- `size?`: `number \| string`, default `'1em'`
- `still?`: `boolean`

**ReasoningBench** Thinking, seen from outside: a small piece of work on the table and one move at a time, each time another one. It moves less often the longer it takes, so it stays calm after a minute. Only a drawing: put words beside it.
- `size?`: `number \| string`, default `'1em'`. Height of the letters beside it. It is a little over four times as wide.
- `still?`: `boolean`
- `feel?`: `string`. Borrow the way another look thinks.

**Reasoning** Thinking you can watch or ignore. While it runs you see the last few lines; when it is done it folds itself into one quiet row. If you opened it yourself, it stays open.
- `children?`: `string`, default `''`. What the model has been thinking so far. Lines in **bold** become the title while it thinks.
- `streaming?`: `boolean`, default `false`. Still thinking.
- `ms?`: `number`. How long it took, in milliseconds. Counted for you when left out.
- `open?`: `boolean`. Controls whether the thoughts are open. Leave it out and it takes care of itself: a small window while thinking, folded away after.
- `onOpenChange?`: `(open: boolean) => void`
- `defaultOpen?`: `boolean`
- `label?`: `string`. Replaces "Thinking".

## Sources (`sources`)

Shows where an answer comes from, right next to the claim. Every source is a tile cut from one strip, and the little numbers in the text open it on the spot.. On a phone: A tap on a number raises a sheet with the exact sentence. No hovering needed.

Do: Always pass `excerpt`: the sentence the claim relies on. Put the number right after the claim, before the next sentence.
Avoid: Citing a page the model did not read. Hiding sources behind hover on phones.

**SourcesCitation** A small number after a claim. Rest on it, tap it or press Enter to see where the claim comes from without leaving the page.
- `source`: `SourceItem`
- `index`: `number`

**Sources** Everything the answer used, folded into one row under it.
- `sources`: `SourceItem[]`
- `defaultOpen?`: `boolean`
- `label?`: `string`

**SourcesCitationGroup** Several citations for one claim, cut from one block.
- `children`: `React.ReactNode`

```tsx
const LIST: SourceItem[] = [
  { title: 'Induction cooktops use less energy than gas and radiant electric', url: 'https://www.energy.example/induction', site: 'Energy Office', date: '3 October 2026', excerpt: 'In our tests, 85% of the energy reached the pan on induction, against 32% on gas.' },
  { title: 'Which pans work on induction? A magnet tells you in one second', url: 'https://kitchen.example/magnet-test', site: 'Kitchen Desk', date: '14 May 2026', excerpt: 'If a fridge magnet sticks firmly to the base, the pan will work.' },
  { title: 'Circuit requirements for 7.2 kW hobs', url: 'https://wiring.example/hobs', site: 'Wiring Handbook', date: '22 January 2026', excerpt: 'A hob rated at 7.2 kW needs its own 32 A circuit and 6 mm² cable.' },
  { title: 'Nitrogen dioxide in homes with gas stoves', url: 'https://air.example/no2-homes', site: 'Air Quality Review', date: '9 September 2025', excerpt: 'Levels in the kitchen rose above the hourly guideline within 30 minutes of cooking.' },
];
export function Overview() {
  const c = (n: number) => <SourcesCitation index={n} source={LIST[n - 1]!} />;
  return (
    <div style={{ maxWidth: 600, display: 'grid', gap: 10 }}>
      <Text as="div" style={{ lineHeight: 1.65 }}>Yes, switching pays off if you cook most days. Induction puts about 85% of its energy into the pan, while gas manages 32%{c(1)}. It also keeps nitrogen dioxide out of the kitchen{c(4)}. Two things to check first: your pans have to be magnetic{c(2)}, and a full-size hob needs its own 32 A circuit<SourcesCitationGroup>{c(1)}{c(3)}</SourcesCitationGroup>.</Text>
      <Sources sources={LIST} />
    </div>
  );
}
```

## Stream text (`stream-text`)

Shows an answer while it is being written, at a calm and even pace. New words arrive wet and dry as you read, at one even pace.. On a phone: The same. It only draws when a new word is ready, so phones stay cool and scrolling stays smooth.

Do: Pass everything received so far. It works out the pace. Set `streaming` to false when the model is done, and the rest appears within half a second.
Avoid: Slowing it down for drama. People read faster than they think.

**StreamWords** Words, each put down the way the look puts things down. Keys are positions, so a word that is already there never flickers. A very long word stays plain, so that it can still break at the end of a line.
- `text`: `string`
- `tail?`: `boolean`

**StreamText** Plain text that arrives. For formatted answers use `Markdown` with `streaming`.
- `text`: `string`. Everything received so far.
- `streaming?`: `boolean`. More is on its way.
- `speed?`: `number`
- `caret?`: `boolean`, default `true`
- `as?`: `'p' \| 'span' \| 'div' \| 'h1' \| 'h2' \| 'h3'`, default `'p'`
- `onSettled?`: `() => void`. Called once the last word is on screen, which is a little after `streaming` ends.

```tsx
const LETTER = 'The Hoang Lien mountains keep their own weather. In late December the valley floor sits at eight degrees and the ridge above it below freezing, so pack for both. Start at Cat Cat before nine, follow the stream to Y Linh Ho, and stop for lunch when you smell charcoal. The last bus back to Sa Pa leaves at 16:40. Miss it and the walk is two hours, uphill, in the dark.';
export function Overview() {
  const s = useSimulatedStream(LETTER);
  return (
    <div style={{ maxWidth: 620, display: 'grid', gap: 20, justifyItems: 'start' }}>
      <StreamText text={s.text} streaming={s.streaming} style={{ fontSize: 'var(--sz-t-lg)', lineHeight: 1.6, minHeight: '9.6em' }} />
      <Button variant="plate" size="sm" iconStart={<RotateCcw />} onClick={s.restart}>Play again</Button>
    </div>
  );
}
```

## Suggestions (`suggestions`)

Good next questions, ready to tap. Next questions lie ready as slices under the answer, easy to hit with a thumb.. On a phone: The row can be swiped and runs to the edge of the screen. List rows are tall enough for a thumb.

Do: Three or four, written the way people talk. Make them specific to the last answer.
Avoid: Questions the assistant cannot answer well. More than five.

**Suggestions** Good next questions, ready to tap. They were written for you and nobody has said them yet, so they stand there in pencil. Tap one and it turns to ink.
- `items`: `(SuggestionItem \| string)[]`
- `onPick?`: `(prompt: string, item: SuggestionItem) => void`
- `layout?`: `'list' \| 'row' \| 'grid'`, default `'list'`. `list` for follow-ups under an answer, `row` for a single line you can swipe, `grid` for an empty chat.
- `label?`: `string`, default `'Suggestions'`. Read out before the choices.

```tsx
export function EmptyChat() {
  const [said, say] = React.useState('');
  return (
    <div style={{ maxWidth: 640, display: 'grid', gap: 18 }}>
      <Heading size="xl">What are you working on, Tomas?</Heading>
      <Suggestions layout="grid" label="Ideas to start with" onPick={say} items={[
        { icon: <Receipt />, label: 'Sort my receipts', detail: 'Drop in photos, get a table for your accountant' },
        { icon: <FileText />, label: 'Explain a contract', detail: 'What you owe, what they owe, and when you can leave' },
        { icon: <Route />, label: 'Plan a long weekend', detail: 'Trains, two nights and one very good dinner' },
        { icon: <Camera />, label: 'Sell something', detail: 'Three photos in, a listing with a fair price out' }]} />
      <Text size="sm" ink={3} style={{ minHeight: '1.5em' }}>{said && `You picked: ${said}`}</Text>
    </div>
  );
}
```

## Task plan (`task-plan`)

The steps an agent will take, and which one it is on. The bar is the plan, cut into one piece for each step.. On a phone: Folds to a title, a bar and the current step, so it can sit above the message box without taking over.

Do: Name steps by result: "Match payments to invoices". Add steps while it runs. They slide in.
Avoid: More than about eight steps. Group them. Fake steps that only fill time.

**TaskPlanGlyph** One sign for how a step is going: always the same check, cross and pause, made the way the look makes things. It answers when the state changes, not when the page opens.
- `status`: `'done' \| 'failed' \| 'waiting' \| 'skipped' \| 'todo' \| 'doing'`
- `label?`: `string`

**TaskPlan** What the agent said it would do, and how far it is. Folded, it still tells you the current step.
- `title`: `string`
- `steps`: `TaskPlanStep[]`
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `true`
- `onOpenChange?`: `(open: boolean) => void`
- `foldWhenDone?`: `boolean`. Fold by itself a moment after the last step is done.

```tsx
const at = (t: number, from: number, to: number): TaskPlanStatus => t >= to ? 'done' : t >= from ? 'doing' : 'todo';
export function Live() {
  const { time: t, done, restart } = useSimulatedClock(true, 15000);
  const steps: TaskPlanStep[] = [
    { id: 'read', title: 'Read the December invoices', status: at(t, 0, 3400), note: t < 3400 ? `Reading ${Math.min(38, Math.floor(t / 85))} of 38` : undefined, meta: t >= 3400 ? '38 files' : undefined },
    { id: 'match', title: 'Match payments to invoices', status: at(t, 3400, 7600), note: t >= 3400 && t < 7600 ? 'Comparing with the Nordea statement' : undefined, meta: t >= 7600 ? '35 matched' : undefined },
    ...(t >= 6200 ? [{ id: 'dup', title: 'Look at two payments with the same reference', status: at(t, 7600, 10400), note: t >= 7600 && t < 10400 ? 'INV-2291 was paid twice, €1,480 each' : undefined, meta: t >= 10400 ? '1 refund due' : undefined }] : []),
    { id: 'late', title: 'List who still has to pay', status: at(t, 10400, 13000), meta: t >= 13000 ? '€6,320' : undefined },
    { id: 'draft', title: 'Draft the reminders', status: at(t, 13000, 15000), note: t >= 13000 && t < 15000 ? 'Writing to Lindqvist Bygg' : undefined, meta: t >= 15000 ? '3 drafts' : undefined },
  ];
  return <div style={{ maxWidth: 440, display: 'grid', gap: 14, justifyItems: 'start' }}><TaskPlan title="Close the books for December" steps={steps} style={{ width: '100%' }} />{done && <Button variant="plate" size="sm" iconStart={<RotateCcw />} onClick={restart}>Run it again</Button>}</div>;
}
```

## Tool call (`tool-call`)

Shows what the model did outside the chat, in words anyone understands. Each thing it did is a slice of one block, in plain words. Open it to see exactly what went in and out.. On a phone: Rows are 52px tall. Long details wrap under the title instead of being cut off.

Do: Write the title as an action: "Search flights". Say what went wrong in one sentence and offer a retry. Group calls that answer one question.
Avoid: Function names as titles. Showing raw JSON before someone asks for it.

**ToolCall** One thing the model did outside the chat. The row says it in plain words; open it to see exactly what went in and what came out.
- `title`: `string`. What it does, in plain words: "Search flights".
- `detail?`: `React.ReactNode`. With what: "Lisbon to Oslo, 2 January".
- `name?`: `string`. The technical name. Only shown when opened.
- `icon?`: `React.ReactNode`
- `status`: `'done' \| 'failed' \| 'running' \| 'waiting' \| 'denied'`
- `input?`: `Record<string, unknown> \| string`. What was sent. An object becomes a readable list.
- `output?`: `unknown`. What came back: text, an object, or your own element.
- `error?`: `React.ReactNode`. What went wrong, in one sentence. Always visible.
- `onRetry?`: `() => void`
- `ms?`: `number`. How long it took, in milliseconds. Counted live while running when left out.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`
- `onOpenChange?`: `(open: boolean) => void`
- `children?`: `React.ReactNode`. Always visible under the row: a map, a chart, a result people came for.

```tsx
const st = (t: number, a: number, b: number): ToolCallStatus => t >= b ? 'done' : 'running';
export function Live() {
  const { time: t, done, restart } = useSimulatedClock(true, 6400);
  return (
    <div style={{ maxWidth: 520, display: 'grid', gap: 14, justifyItems: 'start' }}>
      <ToolCallGroup style={{ width: '100%' }}>
        <ToolCall icon={<Calendar />} title="Check your calendar" detail="2 to 9 January" name="calendar.list_events" status={st(t, 0, 1200)} ms={Math.min(t, 1200)} input={{ from: '2 January 2027', to: '9 January 2027', calendars: 'Work, Family' }} output={t >= 1200 ? 'Free from Friday 2 January at 14:00. Dentist on Thursday 8 January at 09:30.' : undefined} />
        {t > 1200 && <ToolCall icon={<Plane />} title="Search flights" detail="Lisbon to Oslo, two people" name="flights.search" status={st(t, 1200, 4300)} ms={Math.min(t - 1200, 3100)} input={{ from: 'LIS', to: 'OSL', depart: '2 January 2027', return: '7 January 2027', travellers: 2, bags: 1 }} output={t >= 4300 ? { cheapest: { airline: 'TAP Air Portugal', departs: '15:05', arrives: '20:20', price_eur: 412.6 }, options: 14 } : undefined} />}
        {t > 4300 && <ToolCall icon={<Cloud />} title="Look up the weather" detail="Oslo, first week of January" name="weather.forecast" status={st(t, 4300, 6400)} ms={Math.min(t - 4300, 2100)} input={{ place: 'Oslo', days: 7 }} output={t >= 6400 ? 'Between -9 and -3 °C. Snow on Saturday, about 12 cm.' : undefined} />}
      </ToolCallGroup>
      {done && <Button variant="plate" size="sm" iconStart={<RotateCcw />} onClick={restart}>Run again</Button>}
    </div>
  );
}
```

## Voice orb (`voice-orb`)

Shows that the assistant hears you, thinks, or talks. A solid disc in nine slices. Your voice slides them apart.. On a phone: Large enough to be seen at arm’s length, and a tap interrupts.

Do: Pass `level` as a function, so it follows every syllable. Show words too: some people cannot hear, and some rooms are loud.
Avoid: Using it as a loading sign for text.

**VoiceOrb** Something that hears you and answers. Your voice moves it from the outside in, its own voice from the inside out, and while it thinks it does something slow of its own. What it is made of comes from `feel`: a disc cut into slices, an engraving, strings, a dial with lamps, a flower. In square looks the disc is a block.
- `state?`: `'idle' \| 'listening' \| 'thinking' \| 'speaking'`, default `'idle'`
- `level?`: `number \| (() => number)`, default `0`
- `size?`: `number \| string`, default `180`
- `onClick?`: `() => void`
- `caption?`: `boolean \| string`. Words under it. `true` uses "Listening", "Thinking" and so on.
- `label?`: `string`

```tsx
const voice = () => fakeVoice(performance.now() / 1000);
export function Call() {
  const { time: t, done, restart } = useSimulatedClock(true, 15000, { every: 60 }), [mute, set] = React.useState(false), state: VoiceOrbState = t < 700 ? 'idle' : t < 5200 ? 'listening' : t < 8000 ? 'thinking' : t < 14200 ? 'speaking' : 'idle';
  React.useEffect(() => { if (!done) return; const id = setTimeout(restart, 1800); return () => clearTimeout(id); }, [done, restart]);
  const you = 'Is there a later train to Ghent if I miss the 18:22?', it = 'Yes. The 18:52 gets you there at 19:41, and it still has seats together. Shall I move both tickets?', words = (s: string, from: number, per: number) => s.split(' ').slice(0, Math.max(0, Math.floor((t - from) / per))).join(' ');
  return (
    <div style={{ maxWidth: 380, margin: '0 auto', display: 'grid', justifyItems: 'center', gap: 14, textAlign: 'center' }}>
      <VoiceOrb state={mute && state === 'listening' ? 'idle' : state} level={voice} size={230} onClick={restart} caption={mute ? 'Microphone off' : true} />
      <StreamText key={state === 'speaking' || done ? 'it' : 'you'} caret={false} text={t >= 8000 ? words(it, 8000, 290) : words(you, 900, 360)} style={{ minHeight: '4.6em', fontSize: 'var(--sz-t-lg)', textWrap: 'balance', color: t >= 8000 ? undefined : 'var(--sz-ink-2)' }} />
      <div style={{ display: 'flex', gap: 12 }}><IconButton label={mute ? 'Turn microphone on' : 'Turn microphone off'} variant="plate" size="xl" shape="circle" aria-pressed={mute} onClick={() => set(m => !m)}>{mute ? <MicOff /> : <Mic />}</IconButton><IconButton label="End call" variant="solid" tone="bad" size="xl" shape="circle"><X /></IconButton></div>
    </div>
  );
}
```

## Waveform (`waveform`)

Records and plays voice notes, with sound you can grab. The bars rise under your finger, so you can feel where you are.. On a phone: Drag anywhere on the bars. They rise under your finger and tick as you pass them.

Do: Store the peaks with the recording, so nothing has to be loaded to draw it. Add a transcript. Many people read on the bus.
Avoid: Starting sound by itself.

**Waveform** Sound you can see and grab. Bars under your finger rise a little, so you know where you are.
- `peaks`: `number[]`. Loudness over time, each from 0 to 1. Any number of them: they are fitted to the space.
- `duration`: `number`. Length in seconds.
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(seconds: number) => void`
- `onScrub?`: `(held: boolean) => void`. Called while a finger holds it, so sound can wait.
- `label?`: `string`, default `'Position'`
- `disabled?`: `boolean`

**WaveformLive** Bars that march in from the end while someone speaks.
- `level`: `number \| (() => number)`
- `paused?`: `boolean`
- `rate?`: `number`, default `14`
- `onBar?`: `(level: number) => void`

**WaveformPlayer** A voice note: play, grab the sound to move, and change the speed. Three pieces cut from one block.
- `peaks`: `number[]`
- `duration`: `number`
- `src?`: `string`
- `label?`: `string`, default `'Voice note'`
- `transcript?`: `React.ReactNode`
- `speeds?`: `number[]`, default `[1, 1.5, 2]`

**WaveformRecorder** Tap to talk, tap to keep it, or throw it away.
- `level`: `number \| (() => number)`
- `onStart?`: `() => void \| boolean \| Promise<boolean \| void>`
- `onDone?`: `(r: { seconds: number; peaks: number[] }) => void`
- `onCancel?`: `() => void`
- `max?`: `number`, default `300`
- `idleLabel?`: `string`, default `'Record a voice note'`
- `denied?`: `React.ReactNode`, default `'The microphone is off. Allow it in your browser settings.'`
- `defaultRecording?`: `boolean`, default `false`

```tsx
const NOTE = fakePeaks(42);
export function VoiceNote() { return <WaveformPlayer label="Voice note from Asha" peaks={NOTE} duration={42} transcript="Hi, it’s Asha. The tiles arrived but two boxes are cracked. I took photos. Can you ask them to swap those before Tuesday?" />; }
```
