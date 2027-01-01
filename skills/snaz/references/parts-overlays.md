# Overlays

## Action sheet (`action-sheet`)

Two to six clear choices, big enough to hit without looking. No panel. The choices are the pieces, and the page shows through the cuts.. On a phone: Separate pieces at the bottom of the screen, with Cancel on its own underneath. Swipe down to dismiss.

Do: Choices that follow a tap: where a photo comes from, what to do with a person. Put the destructive choice last.
Avoid: More than six choices. Use a dropdown menu. A yes or no question. Use an alert dialog.

**ActionSheet** A few clear choices, big enough to hit without looking.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `desktop?`: `'menu' \| 'sheet'`, default `'menu'`
- `children?`: `React.ReactNode`

**ActionSheetTrigger**
- `asChild?`: `boolean`

**ActionSheetContent**
- `title`: `string`
- `hideTitle?`: `boolean`
- `description?`: `React.ReactNode`
- `cancel?`: `React.ReactNode`, default `'Cancel'`
- `align?`: `DropdownMenuContentProps['align']`
- `side?`: `DropdownMenuContentProps['side']`
- `className?`: `string`
- `children?`: `React.ReactNode`

**ActionSheetItem**
- `icon?`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `variant?`: `'default' \| 'destructive'`
- `disabled?`: `boolean`
- `onSelect?`: `(event: Event) => void`
- `className?`: `string`
- `children?`: `React.ReactNode`

```tsx
export function AddAFile() {
  return (
    <ActionSheet>
      <ActionSheetTrigger render={<Button iconStart={<Camera />} />}>Add a receipt</ActionSheetTrigger>
      <ActionSheetContent title="Add a receipt" description="We read the date and the total for you." align="start">
        <ActionSheetItem icon={<ScanLine />}>Scan with the camera</ActionSheetItem>
        <ActionSheetItem icon={<Images />}>Choose a photo</ActionSheetItem>
        <ActionSheetItem icon={<FileUp />} description="PDF, up to 20 MB">Upload a file</ActionSheetItem>
        <ActionSheetItem icon={<Pencil />}>Type it in</ActionSheetItem>
      </ActionSheetContent>
    </ActionSheet>
  );
}
```

## Alert dialog (`alert-dialog`)

Stops people before something that cannot be undone, and asks for a clear answer. The words you must type wait in grey and take colour letter by letter.. On a phone: A card at the bottom with both answers under the thumb. It cannot be swiped away. Use `hold` instead of typing where you can.

Do: Say what will be lost, with numbers. Name the button after what it does: "Delete 3 invoices". Return a promise from `onClick` and the button waits for it.
Avoid: Things people can undo. Do it and offer Undo in a toast. Good news. Use a toast.

**AlertDialogContent**
- `size?`: `'sm' \| 'md'`, default `'md'`

**AlertDialogCancel** The safe answer. It gets the focus when the dialog opens, so pressing Enter by habit does no harm.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`, default `'plate'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`. What it means. `bad` for things that destroy.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

**AlertDialogAction**
- `onClick?`: `(event: React.MouseEvent<HTMLElement>) => unknown`. Return a promise and the button shows that it is working, then closes the dialog when it is done. If it fails, the dialog stays.
- `hold?`: `boolean \| number`. Ask for a press and hold instead of a tap. `true` is 1.2 seconds, or give milliseconds.
- `done?`: `boolean \| string`. It worked: a tick stands in place of the words, for as long as this is set. Pass the words that say what happened, like "Saved", and people who cannot see the tick hear them.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'bad'`. What it means. `bad` for things that destroy.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| 'icon' \| 'icon-sm' \| 'icon-lg' \| 'default'`
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`. Full width. The usual choice for the main action on a phone.
- `shape?`: `'default' \| 'pill' \| 'circle'`
- `iconStart?`: `React.ReactNode`
- `iconEnd?`: `React.ReactNode`
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

**AlertDialogConfirm** For things that hurt: the button stays off until the exact words are typed. The words wait in the field and fill with colour.
- `match`: `string`
- `label?`: `React.ReactNode`
- `onMatchChange?`: `(matches: boolean) => void`

**AlertDialogTrigger**
- `asChild?`: `boolean`

**AlertDialogPortal** Not needed, kept so shadcn/ui code works.
- `children?`: `React.ReactNode`

```tsx
export function TypeToConfirm() {
  return (
    <AlertDialog>
      <AlertDialogTrigger render={<Button tone="bad" variant="soft" />}>Delete database</AlertDialogTrigger>
      <AlertDialogContent>
        <AlertDialogHeader><AlertDialogMedia><DatabaseZap /></AlertDialogMedia><AlertDialogTitle>Delete the orders database?</AlertDialogTitle><AlertDialogDescription>48,210 orders and every backup go with it. Nobody can bring them back, not even us.</AlertDialogDescription></AlertDialogHeader>
        <AlertDialogBody><AlertDialogConfirm match="orders-prod" /></AlertDialogBody>
        <AlertDialogFooter><AlertDialogCancel>Keep it</AlertDialogCancel><AlertDialogAction onClick={() => new Promise(r => setTimeout(r, 1400))}>Delete database</AlertDialogAction></AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

## Command (`command`)

Everything the app can do, one search away. It forgives typos, accents and word order. Type it wrong and it still finds it.. On a phone: Fills the screen with big rows and the keyboard ready. Swipe down or press Back to leave.

Do: Put the things people do most at the top. Give rows `keywords` for the words people really use. Set `recents` and the last few picks wait at the top.
Avoid: The only way to reach something. Not everyone finds it.

**Command** Everything the app can do, one search away.
- `label?`: `string`, default `'Commands'`. What it searches, read by screen readers.
- `shouldFilter?`: `boolean`, default `true`. Set to `false` when your server does the searching.
- `filter?`: `(value: string, search: string, keywords?: string[]) => number`, default `commandScore`. Your own ranking: 0 hides a row, higher comes first.
- `recents?`: `string`. A name to remember picks under. The last few then wait at the top, and rank a little higher.
- `recentsMax?`: `number`, default `3`. How many recents to show.
- `loading?`: `boolean`, default `false`. Results are on their way.
- `loop?`: `boolean`, default `true`. Jump from the last row to the first.

**CommandInput**
- `value?`: `string`
- `onValueChange?`: `(value: string) => void`

**CommandEmpty** Shown when nothing matches. Give it a function to use the words that were typed.
- `children?`: `React.ReactNode \| ((search: string) => React.ReactNode)`

**CommandGroup**
- `heading?`: `React.ReactNode`
- `value?`: `string`
- `forceMount?`: `boolean`

**CommandItem**
- `value?`: `string`. What it is found by. The text of the row, unless you set it.
- `keywords?`: `string[]`. Other words people may use for it.
- `disabled?`: `boolean`
- `onSelect?`: `(value: string) => void`
- `description?`: `React.ReactNode`. A quieter second line.
- `page?`: `string`. Opens the `CommandPage` with this id.
- `preview?`: `React.ReactNode`. Shown at the side while the row is highlighted, on wide screens.
- `forceMount?`: `boolean`. Never filtered out. Sits at the end, for things like "Ask about…".
- `keepOpen?`: `boolean`. In a dialog, keep it open after picking this.

**CommandPage** Rows behind a row. Open it with `<CommandItem page="id">`, leave it with Backspace or Esc.
- `id`: `string`
- `title?`: `string`
- `placeholder?`: `string`
- `children?`: `React.ReactNode`

**CommandDialog** In the middle of a computer screen, and the whole screen on a phone.
- `onOpenChange?`: `(open: boolean) => void`
- `title?`: `string`, default `'Commands'`
- `description?`: `string`, default `'Search for a command'`
- `hotkey?`: `string \| false`, default `false`
- `label?`: `string`. What it searches, read by screen readers.
- `filter?`: `(value: string, search: string, keywords?: string[]) => number`. Your own ranking: 0 hides a row, higher comes first.
- `loading?`: `boolean`. Results are on their way.
- `shouldFilter?`: `boolean`. Set to `false` when your server does the searching.
- `recents?`: `string`. A name to remember picks under. The last few then wait at the top, and rank a little higher.
- `recentsMax?`: `number`. How many recents to show.
- `loop?`: `boolean`. Jump from the last row to the first.

**CommandTrigger** A button that looks like a search field and says which keys do the same.
- `keys?`: `string`, default `'mod+k'`

**CommandShortcut** Keys at the end of a row. `keys="mod+n"`. It only shows them, your app listens for them.
- `keys?`: `string`

## Context menu (`context-menu`)

The menu behind a right click, for the thing you clicked on. The thing you hold gives way under your finger.. On a phone: Press and hold: the item gives under your finger, then the menu rises as a sheet.

Do: As a shortcut for people who know. Show the same actions in a button too. On rows, pictures, messages and canvases.
Avoid: Making it the only way to do something.

**ContextMenuTrigger** The area that answers to a right click. Give it a visible button with the same menu too, because not everyone finds a hidden one.
- `asChild?`: `boolean`

**ContextMenuContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

**ContextMenuPortal** Not needed, kept so shadcn/ui code works.
- `children?`: `React.ReactNode`

**ContextMenuLabel**
- `inset?`: `boolean`

**ContextMenuItem**
- `variant?`: `'default' \| 'destructive'`. `destructive` for things that delete or remove.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `description?`: `React.ReactNode`. A quiet second line.
- `inset?`: `boolean`. Line the words up with rows that have an icon. Happens by itself when the menu has icons.
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `asChild?`: `boolean`

**ContextMenuCheckboxItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**ContextMenuRadioGroup**
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`

**ContextMenuRadioItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**ContextMenuShortcut**
- `keys?`: `string`

**ContextMenuSubTrigger**
- `description?`: `React.ReactNode`
- `inset?`: `boolean`
- `asChild?`: `boolean`

**ContextMenuSubContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

## Dialog (`dialog`)

One short task that must be finished before anything else. One dialog, two bodies: the middle of a computer, the thumb end of a phone.. On a phone: Becomes a sheet at the bottom of the screen. Swipe down to close it. Buttons stack with the main one under the thumb.

Do: Make the title the question: "Delete 3 invoices?" Name the buttons after what they do.
Avoid: Long forms. Give them a page. Opening one dialog from another.

**Dialog**
- `mobile?`: `'sheet' \| 'dialog'`, default `'sheet'`

**DialogContent**
- `className?`: `string`
- `size?`: `'sm' \| 'md' \| 'lg' \| 'xl' \| 'full'`, default `'md'`
- `showClose?`: `boolean`, default `true`

**DialogTrigger**
- `asChild?`: `boolean`

**DialogClose**
- `asChild?`: `boolean`

```tsx
export function Basic() {
  return (
    <Dialog>
      <DialogTrigger render={<Button variant="plate" />}>Edit profile</DialogTrigger>
      <DialogContent>
        <DialogHeader><DialogTitle>Edit profile</DialogTitle><DialogDescription>This is what people see when you share a file with them.</DialogDescription></DialogHeader>
        <DialogBody><FieldGroup><Field label="Name"><Input defaultValue="Asha Rai" autoComplete="name" /></Field><Field label="Handle" hint="Letters, numbers and dashes."><Input defaultValue="asha" start="@" autoCapitalize="none" /></Field></FieldGroup></DialogBody>
        <DialogFooter><DialogClose render={<Button variant="plate" />}>Cancel</DialogClose><DialogClose render={<Button />}>Save profile</DialogClose></DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

## Dropdown menu (`dropdown-menu`)

A list of things you can do, opened from a button. Sections are cut apart, not divided by a line.. On a phone: Rises as a sheet with taller rows. Submenus push in from the side inside the same sheet, with a way back at the top. Shortcuts are hidden.

Do: Put the thing people do most at the top. Keep destructive rows last, after a cut. Name the menu on phones with `heading`.
Avoid: Choosing a value in a form. Use a select. More than two levels of submenus.

**DropdownMenuTrigger**
- `asChild?`: `boolean`

**DropdownMenuPortal** Not needed, kept so shadcn/ui code works. The content already draws itself above the page.
- `children?`: `React.ReactNode`

**DropdownMenuContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

**DropdownMenuLabel**
- `inset?`: `boolean`

**DropdownMenuItem**
- `variant?`: `'default' \| 'destructive'`. `destructive` for things that delete or remove.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `description?`: `React.ReactNode`. A quiet second line.
- `inset?`: `boolean`. Line the words up with rows that have an icon. Happens by itself when the menu has icons.
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `asChild?`: `boolean`

**DropdownMenuCheckboxItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**DropdownMenuRadioGroup**
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`

**DropdownMenuRadioItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**DropdownMenuShortcut**
- `keys?`: `string`

**DropdownMenuSubTrigger**
- `description?`: `React.ReactNode`
- `inset?`: `boolean`
- `asChild?`: `boolean`

**DropdownMenuSubContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

## Hover card (`hover-card`)

A look at what is behind a link, before you go there. Press and hold a link to look behind it, without leaving.. On a phone: Press and hold a link to see the card as a sheet. A tap still follows the link.

Do: People, places and pages mentioned in text. Only things that are also on the page the link leads to.
Avoid: The only place for an important action. Explaining an icon. Use a tooltip.

**HoverCard** A look at what is behind a link, before you go there. Rest on it with a cursor, press and hold on a phone.
- `openDelay?`: `number`
- `closeDelay?`: `number`

**HoverCardTrigger** Renders a link. With an `href` a tap still goes there; without one, a tap opens the card.
- `asChild?`: `boolean`

**HoverCardContent**
- `label?`: `string`, default `'Preview'`. What the card is about, read by screen readers when it opens as a sheet.
- `pad?`: `'none' \| 'md'`, default `'md'`. `none` lets a picture reach the edge.
- `arrow?`: `boolean`, default `true`. The small tie between the card and the word it belongs to. It is there by itself, false takes it away.

## Menubar (`menubar`)

Every command of an app in one row, the way desktop apps do it. The cut widens around the menu you opened.. On a phone: The row scrolls sideways and each menu rises as a sheet.

Do: Editors and tools with dozens of commands. Keep the order people know: File, Edit, View.
Avoid: Moving between pages. Use navigation. Apps with fewer than ten commands. One dropdown menu is enough.

**MenubarTrigger**
- `strong?`: `boolean`
- `asChild?`: `boolean`

**MenubarContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

**MenubarPortal** Not needed, kept so shadcn/ui code works.
- `children?`: `React.ReactNode`

**MenubarLabel**
- `inset?`: `boolean`

**MenubarItem**
- `variant?`: `'default' \| 'destructive'`. `destructive` for things that delete or remove.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `description?`: `React.ReactNode`. A quiet second line.
- `inset?`: `boolean`. Line the words up with rows that have an icon. Happens by itself when the menu has icons.
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `asChild?`: `boolean`

**MenubarCheckboxItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**MenubarRadioGroup**
- `value?`: `V`
- `defaultValue?`: `V`
- `onValueChange?`: `(value: V) => void`

**MenubarRadioItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

**MenubarShortcut**
- `keys?`: `string`

**MenubarSubTrigger**
- `description?`: `React.ReactNode`
- `inset?`: `boolean`
- `asChild?`: `boolean`

**MenubarSubContent**
- `heading?`: `React.ReactNode`. Shown at the top on phones, so people know what the menu is about: a file name, a person.
- `atPointer?`: `boolean`

## Popover (`popover`)

A small panel next to the button that opened it, for a quick choice without leaving the page. Opens out of its button the way your brand opens things, and becomes a sheet you can pull down.. On a phone: Rises from the bottom as a sheet within reach of the thumb. Pull it down from anywhere to close it.

Do: Short tasks: picking guests, changing a view, copying a link. Set `size="trigger"` when it belongs to a field.
Avoid: A list of commands. Use a dropdown menu. Anything that must be finished first. Use a dialog.

**PopoverTrigger**
- `asChild?`: `boolean`

**PopoverClose**
- `asChild?`: `boolean`

**PopoverAnchor** Wrap something else than the trigger to place the popover next to that instead.
- `asChild?`: `boolean`

**PopoverContent**
- `size?`: `'sm' \| 'md' \| 'lg' \| 'auto' \| 'trigger'`, default `'md'`. `trigger` makes it as wide as the button that opened it.
- `pad?`: `'none' \| 'md'`, default `'md'`. `none` lets lists and pictures reach the edge.
- `arrow?`: `boolean`. How it holds on to the trigger. Every look has its own small tie. `true` makes it larger, for triggers that sit close together. `false` leaves it out.

```tsx
const row: React.CSSProperties = { display: 'flex', alignItems: 'center', gap: 12 };
export function Share() {
  const [copied, set] = React.useState(false);
  return (
    <Popover><PopoverTrigger render={<Button variant="plate" iconStart={<UserPlus />} />}>Share</PopoverTrigger>
      <PopoverContent align="start" size="lg">
        <PopoverHeader><PopoverTitle>Share “Winter menu 2027”</PopoverTitle><PopoverDescription>Three people can open this file.</PopoverDescription></PopoverHeader>
        <Input placeholder="Add a name or email" aria-label="Add a name or email" type="email" autoComplete="off" />
        <div style={{ display: 'grid', gap: 12 }}>{[['Marta Kowalczyk', 'Owner'], ['Kwame Asante', 'Can edit'], ['Yuki Tanabe', 'Can view']].map(([n, r]) => <div key={n} style={row}><Avatar name={n!} size="sm" /><Text size="sm" style={{ flex: 1 }}>{n}</Text><Text size="sm" ink={2}>{r}</Text></div>)}</div>
        <Button variant="plate" block iconStart={copied ? <Check /> : <Link2 />} onClick={() => { set(true); setTimeout(() => set(false), 1600); }}>{copied ? 'Link copied' : 'Copy link'}</Button>
      </PopoverContent></Popover>
  );
}
```

## Sheet (`sheet`)

A panel that slides in from an edge and can be thrown back. The sheet behind always shows its edge, so you know where you are.. On a phone: Follows the finger from anywhere on it, keeps its speed when you let go, and rests at the heights you choose with `detents`.

Do: Bottom for phones, right for details and carts on a computer. Give it `detents` when people need to see what is behind it. Use `inset` for short, friendly questions.
Avoid: More than two sheets on top of each other. Hiding the main navigation in it on a computer.

**Sheet** A panel you can throw away. Follows the finger, keeps its speed, and resists when pulled too far.
- `side?`: `'top' \| 'bottom' \| 'left' \| 'right'`, default `'bottom'`. Where it comes from. On a page that reads from right to left, `left` and `right` change places, like everything else there.
- `detents?`: `(number \| string)[]`. Heights it can rest at: 0.5 is half the screen, 1 is full, '180px' is exact. Flick to jump between them.

**SheetContent**
- `inset?`: `boolean`
- `grip?`: `boolean`, default `true`
- `size?`: `'sm' \| 'md' \| 'lg' \| 'full'`, default `'md'`
- `showClose?`: `boolean`

**SheetTrigger**
- `asChild?`: `boolean`

**SheetClose**
- `asChild?`: `boolean`

## Tooltip (`tooltip`)

A few words that explain a control, shown when you rest on it. One tip glides from button to button instead of blinking.. On a phone: Press and hold a control to see it. It stays for a moment after you let go, and the control does not fire.

Do: Name every button that has only an icon. Add the shortcut with `keys`. Say why something is switched off.
Avoid: Anything people need to finish the task. Write it on the page. Links or buttons inside. Use a popover.

**TooltipProvider** Optional. Tooltips already share one delay across the page; use this to change it.
- `delay?`: `number`
- `delayDuration?`: `number`
- `skipDelayDuration?`: `number`, default `350`
- `children?`: `React.ReactNode`

**Tooltip** A few words about a control. On a phone, press and hold to see it.
- `label?`: `React.ReactNode`. The short way: `<Tooltip label="Bold" keys="mod+b"><IconButton … /></Tooltip>`.
- `keys?`: `string`. Shortcut shown after the label, like `mod+b`. Hidden on phones.
- `side?`: `'top' \| 'bottom' \| 'left' \| 'right' \| 'inline-start' \| 'inline-end'`
- `children?`: `React.ReactNode`

**TooltipTrigger**
- `asChild?`: `boolean`

**TooltipContent**
- `arrow?`: `boolean`

```tsx
export function Toolbar() {
  const tools: [string, string, React.ReactNode][][] = [[['Undo', 'mod+z', <Undo2 />], ['Redo', 'mod+shift+z', <Redo2 />]], [['Bold', 'mod+b', <Bold />], ['Italic', 'mod+i', <Italic />], ['Strike through', 'mod+shift+x', <Strikethrough />]], [['Align left', 'mod+shift+l', <AlignLeft />], ['Bulleted list', 'mod+shift+8', <List />], ['Add a link', 'mod+k', <Link2 />], ['Comment', 'mod+alt+m', <MessageSquare />]]];
  return (
    <Card style={{ maxWidth: 480 }}>
      <div role="toolbar" aria-label="Text" style={{ display: 'flex', flexWrap: 'wrap', gap: 8 }}>{tools.map((g, i) => <div key={i} className="sz-cut">{g.map(([label, keys, icon]) => <Tooltip key={label} label={label} keys={keys}><IconButton label={label} variant="plate" size="sm">{icon}</IconButton></Tooltip>)}</div>)}</div>
      <div style={{ display: 'grid', gap: 8 }}><Heading level={3} size="lg">Notes from the Lisbon workshop</Heading><Text size="sm" ink={2}>We agreed on two rounds of testing before spring. Beatriz books the studio, Oluwaseun writes the questions, and everyone brings one idea they would be happy to throw away.</Text></div>
    </Card>
  );
}
```
