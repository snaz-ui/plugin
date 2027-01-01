# Actions

## Button (`button`)

Starts something. The label says what will happen. On a phone: Grows to 46px, gives a light tap you can feel, and `block` stretches it to full width.

Do: One solid button per view, for the thing most people came to do. Start the label with a verb: "Save changes", not "OK". Set `loading` instead of disabling, so people know it worked.
Avoid: Two solid buttons side by side. Going to another page. Use a link.

**Button**
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`, default `'solid'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`, default `'md'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`, default `'default'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`, default `'light'`. The tap you feel on a phone. `false` turns it off.

**IconButton** A button with only an icon. The label is required because nobody can hear an icon.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`, default `'ghost'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.
- `label`: `string`
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl'`, default `'md'`

**ButtonGroup** Buttons cut from one block.
- `orientation?`: `'horizontal' \| 'vertical'`, default `'horizontal'`

```tsx
const row: React.CSSProperties = { display: 'flex', flexWrap: 'wrap', gap: 10, alignItems: 'center' };
export function Variants() {
  return <div style={row}><Button>Save changes</Button><Button variant="soft">Add to list</Button><Button variant="plate">Preview</Button><Button variant="ghost">Cancel</Button><Button variant="link">Read the terms</Button></div>;
}
```

## Confirm (`confirm`)

Asks before something big, in the way your product chose. One part, five mechanisms. Change the setting once and every big button in the product follows.. On a phone: Hold and slide work with a thumb. Ask and type come up from the bottom.

Do: Name it after what it does: "Delete 3 invoices". Give `match` for things that would hurt to lose, so `type` can be used. Set `final` when nobody can bring it back.
Avoid: Small things people do all day. Just do them. More than one mechanism in the same product, except for the biggest action of all.

**Confirm** One way to say yes to something big, everywhere in the product. You choose which: a question, a hold, a slide, writing the name, or a few seconds to undo.
- `children`: `string`. What it does, starting with the verb: "Delete 3 invoices".
- `onConfirm`: `() => Promise<unknown> \| void`. Runs once people have confirmed. Return a promise to show that it is busy.
- `question?`: `React.ReactNode`. The question for `ask` and `type`. Left out, it is the words on the button with a question mark.
- `detail?`: `React.ReactNode`. What will be lost, with numbers.
- `match?`: `string`. The words to write for `type`: the name of the thing.
- `done?`: `string`. Said when it is done: "3 invoices deleted".
- `final?`: `boolean`. It really cannot be taken back. `undo` then becomes `ask`, whatever the product chose.
- `way?`: `'ask' \| 'hold' \| 'slide' \| 'type' \| 'undo'`. Use this mechanism here, whatever the product chose: ask, hold, slide, type or undo.
- `cancel?`: `string`. Words on the safe answer.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `size?`: `'md' \| 'lg'`
- `icon?`: `React.ReactNode`
- `block?`: `boolean`
- `disabled?`: `boolean`
- `className?`: `string`

```tsx
const base: Omit<ConfirmProps, 'way'> = { children: 'Delete 3 invoices', detail: 'Two of them are not paid yet.', match: 'invoices', done: 'Deleted', icon: <Trash2 />, onConfirm: wait };
export function FollowsTheProduct() { return <Confirm {...base} />; }
```

## Copy button (`copy-button`)

Copies a link, a code or a whole text, and says honestly whether it worked. The back sheet goes with you, the front one gets a tick. When the browser refuses, the text opens already selected.. On a phone: Taps land on 44 points or more. If copying is refused, the text rises in a sheet to hold and copy.

Do: Links, order numbers, bank details, code: anything people would otherwise select by hand. Use `CopyField` when they should see what they copy. Set `refused="say"` for a card number or a password, so it is never shown.
Avoid: Saying "Copied" yourself. The part waits for the browser to confirm. Copying without being asked.

**CopyMark** Two sheets of paper. The back one goes with you, and the front one gets a tick.
- `state?`: `'idle' \| 'done' \| 'refused'`, default `'idle'`

**CopyButton** Copies, and tells the truth about it. Without words it is only the two sheets.
- `text`: `CopySource`. What lands on the clipboard. A function is asked when someone presses, and may take its time.
- `label?`: `string`, default `'Copy'`. The name when there are no words in the button.
- `done?`: `string`, default `'Copied'`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `refused?`: `'show' \| 'say'`, default `'show'`. What to do when the browser refuses, as it does on http pages and in some embedded frames. `show` opens the text, selected, to copy by hand. `say` only says so: for card numbers and secrets.
- `blocked?`: `string`, default `'Copying is blocked here.'`. The line people read when it is refused.
- `onCopied?`: `(text: string) => void`
- `onRefused?`: `(text: string \| null) => void`
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

**CopyField** A link, a key or a code, cut from one block with the key that copies it. Too long: the middle gives way and both ends stay.
- `value`: `string`. What is shown and copied.
- `text?`: `CopySource`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `tail?`: `number`, default `6`
- `label?`: `string`, default `'Copy'`. The name when there are no words in the button.
- `done?`: `string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `blocked?`: `string`. The line people read when it is refused.
- `refused?`: `'show' \| 'say'`. What to do when the browser refuses, as it does on http pages and in some embedded frames. `show` opens the text, selected, to copy by hand. `say` only says so: for card numbers and secrets.
- `onCopied?`: `(text: string) => void`
- `onRefused?`: `(text: string \| null) => void`

```tsx
export function PayByTransfer() {
  return (
    <Card style={{ maxWidth: 420 }}>
      <CardHeader><CardTitle>Pay by bank transfer</CardTitle><CardDescription>€1,240.00 to Atelier Moreira, by 9 January</CardDescription></CardHeader>
      <FieldGroup>
        <Field label="Account"><CopyField value="PT50 0002 0123 1234 5678 9015 4" text="PT50000201231234567890154" label="Copy the account number" /></Field>
        <Field label="Write this in the message"><CopyField value="AM-2026-0417" label="Copy the reference" /></Field>
        <CopyButton block size="lg" variant="soft" text={'Atelier Moreira\nPT50 0002 0123 1234 5678 9015 4\n€1,240.00\nAM-2026-0417'} done="All four copied">Copy everything</CopyButton>
      </FieldGroup>
    </Card>
  );
}
```

## Hold to confirm (`hold-to-confirm`)

A button you press and hold until it fills. Letting go early does nothing. You see what holding does: a cut travels, ink gets darker, lacquer rises, grass grows, lamps come on. Let go and it goes back the same way. On a phone: Ticks get stronger as it fills, so you can feel how close you are.

Do: Deleting, stopping, or anything you would otherwise ask "Are you sure?" about. Say "Hold to" in the label. With `strong` and half a second it can be the one act of an app. Then a plain button beside it does the same.
Avoid: Small things people do all day. More than two seconds.

**HoldToConfirm** Fills while you hold it and drains when you let go. Release early and nothing happens.
- `onConfirm`: `() => Promise<unknown> \| void`. Runs when the hold is complete. Return a promise and it says "done" only once that has worked.
- `seconds?`: `number`, default `1.2`. Seconds to hold. Longer for bigger consequences.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'bad'`
- `size?`: `'md' \| 'lg' \| 'xl'`, default `'md'`
- `icon?`: `React.ReactNode`
- `block?`: `boolean`
- `strong?`: `boolean`. Full colour from the start, for the one thing people came to do. Without it the button is pale, as for something that should not happen by accident.
- `shape?`: `'bar' \| 'ring'`, default `'bar'`. `ring` is a round button with the progress around it. Children become its label below.
- `hint?`: `string`, default `'Keep holding'`. Said when someone lets go too soon.
- `doneLabel?`: `string`, default `'Done'`
- `failLabel?`: `string`, default `'That did not work'`
- `againLabel?`: `string`, default `'Press again to confirm'`

```tsx
export function Delete() {
  return <Card style={{ maxWidth: 420 }}><CardHeader><CardTitle>Delete the Bergen workspace</CardTitle><CardDescription>214 files and 9 members. You can bring it back for 30 days.</CardDescription></CardHeader><CardFooter><HoldToConfirm icon={<Trash2 />} doneLabel="Deleted" onConfirm={() => {}}>Hold to delete</HoldToConfirm><Button variant="ghost">Keep it</Button></CardFooter></Card>;
}
```

## Quick actions (`quick-actions`)

The three or four things people came to do, as round buttons with their names under them. What does not fit waits behind one button and opens in place, not in a menu. On a phone: The same: made for a thumb.

Do: Send, ask, split and freeze under a balance. Call, map and book on the page of a place.
Avoid: More than eight. Then it is a menu.

**QuickActions** A row of round buttons, each with its name. The rest opens under it, in the same row pattern.
- `actions`: `readonly QuickAction[]`
- `show?`: `number`, default `4`
- `label?`: `string`, default `'Quick actions'`
- `words?`: `{ more?: string; less?: string; waiting?: string }`

```tsx
export function Money() { return <QuickActions label="Money" actions={[{ id: 'send', label: 'Send', icon: <ArrowUpRight />, main: true }, { id: 'ask', label: 'Request', icon: <ArrowDownLeft />, badge: 2 }, { id: 'split', label: 'Split', icon: <Split /> }, { id: 'freeze', label: 'Freeze card', icon: <Snowflake /> }, { id: 'plan', label: 'Scheduled', icon: <CalendarClock /> }, { id: 'lend', label: 'Lend', icon: <HandCoins /> }]} />; }
```
