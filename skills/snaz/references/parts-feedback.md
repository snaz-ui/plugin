# Feedback

## Alert (`alert`)

A note that stays on the page, next to what it is about. The cut tells the kind: round for good news, slanted for a warning, torn when something is wrong.. On a phone: Bigger text, and buttons go under the words where the thumb reaches them.

Do: Something people should know before they act. A list of what is wrong with a form, with `AlertFields`.
Avoid: What just happened. Use a toast. The whole app is affected. Use a banner. More than one or two on a page.

**Alert** A note that stays next to what it is about.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `variant?`: `'soft' \| 'plate' \| 'default' \| 'destructive'`, default `'soft'`. `soft` is tinted. `plate` sits on a card, for places that are already colourful. shadcn names work too.
- `icon?`: `React.ReactNode`. Every tone brings its own. `null` shows none. An icon as the first child works too.
- `dismissible?`: `boolean`. Adds a close button.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `true`
- `onOpenChange?`: `(open: boolean) => void`

**AlertProblem** Something failed: what happened, what is safe, and one button that fixes it.
- `error`: `unknown`. A thrown error, a response or a status number.
- `onFix?`: `(fix: Fix, problem: Problem) => unknown`. What the button does. Return a promise and it shows the work. When people were offline, it runs by itself once they are back.
- `title?`: `React.ReactNode`. Your own words instead of the ones we choose.
- `description?`: `React.ReactNode`
- `actionLabel?`: `React.ReactNode`
- `voice?`: `'plain' \| 'warm' \| 'brief'`
- `onOpenChange?`: `(open: boolean) => void`
- `open?`: `boolean`
- `variant?`: `'soft' \| 'plate' \| 'default' \| 'destructive'`. `soft` is tinted. `plate` sits on a card, for places that are already colourful. shadcn names work too.
- `icon?`: `React.ReactNode`. Every tone brings its own. `null` shows none. An icon as the first child works too.
- `dismissible?`: `boolean`. Adds a close button.
- `defaultOpen?`: `boolean`

**AlertFields** What went wrong in a form, as links. Each one scrolls to its field and puts the cursor in it.
- `fields`: `{ /** The `id` of the field. */ id: string; message: React.ReactNode }[]`
- `className?`: `string`

**AlertAction**
- `side?`: `boolean`

```tsx
export function Tones() {
  return (
    <div style={{ display: 'grid', gap: 12, maxWidth: 560 }}>
      <Alert tone="warn"><AlertTitle>Your trial ends on Sunday</AlertTitle><AlertDescription>After 27 December the studio turns read-only. Nothing gets deleted.</AlertDescription><AlertAction><Button size="sm">Choose a plan</Button><Button size="sm" variant="ghost">Remind me tomorrow</Button></AlertAction></Alert>
      <Alert tone="info" dismissible><AlertTitle>Prices now include VAT</AlertTitle><AlertDescription>We changed this on 1 December for customers in the EU.</AlertDescription></Alert>
      <Alert tone="good"><AlertTitle>Your domain is connected</AlertTitle><AlertAction side><Button size="sm" variant="plate">Visit</Button></AlertAction></Alert>
      <Alert tone="bad"><AlertTitle>We could not renew your card</AlertTitle><AlertDescription>The card ending in 4417 expired in November.</AlertDescription></Alert>
      <Alert variant="plate"><AlertTitle>Only you can see this page</AlertTitle><AlertDescription>Share it when you are ready.</AlertDescription></Alert>
    </div>
  );
}
```

## Banner (`banner`)

One line across the top of the app, for something that concerns everything. The page opens and the message lies in the gap, with a torn edge when something is wrong.. On a phone: The button moves under the text when the line gets long.

Do: Planned downtime, a lost connection, an unpaid invoice. Set `remember` so a closed banner stays closed.
Avoid: More than one at a time. Advertising. People learn to stop reading it.

**Banner** One line across the top of the app, for something that concerns everything.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'neutral'`
- `variant?`: `'soft' \| 'solid'`, default `'soft'`. `solid` is loud. Keep it for something that affects everyone now.
- `icon?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `dismissible?`: `boolean`. Adds a close button.
- `remember?`: `string`. A name to remember that it was closed, so it does not come back on the next visit.
- `sticky?`: `boolean`. Stays at the top while the page scrolls.
- `floating?`: `boolean`. Rounded, for use inside a page instead of across it.
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `true`
- `onOpenChange?`: `(open: boolean) => void`

**BannerConnection** Tells people when the connection drops, and says so when it is back. Then it leaves by itself.
- `online?`: `boolean`
- `offlineText?`: `React.ReactNode`, default `'You are offline. We keep your changes here until you are back.'`
- `onlineText?`: `React.ReactNode`, default `'You are back online'`
- `sticky?`: `boolean`. Stays at the top while the page scrolls.
- `variant?`: `'soft' \| 'solid'`. `solid` is loud. Keep it for something that affects everyone now.
- `dismissible?`: `boolean`. Adds a close button.
- `action?`: `React.ReactNode`
- `remember?`: `string`. A name to remember that it was closed, so it does not come back on the next visit.
- `floating?`: `boolean`. Rounded, for use inside a page instead of across it.

```tsx
const App = ({ children, title, text }: { children: React.ReactNode; title: string; text: string }) => <Card pad="none" style={{ maxWidth: 720, overflow: 'clip' }}>{children}<div style={{ padding: 24, minHeight: 104 }}><Heading level={3} size="lg">{title}</Heading><Text size="sm" ink={2} style={{ marginTop: 4 }}>{text}</Text></div></Card>;
export function Announcement() {
  const [open, setOpen] = React.useState(true);
  return <div style={{ display: 'grid', gap: 12, justifyItems: 'start' }}><div style={{ width: '100%' }}><App title="Deliveries" text="14 parcels leave today, the first one at 08:30."><Banner tone="info" dismissible open={open} onOpenChange={setOpen} action={<Button size="xs" variant="plate">See the plan</Button>}><strong>Maintenance on Sunday.</strong> Tracking stops from 02:00 to 03:30.</Banner></App></div><Button size="sm" variant="plate" onClick={() => setOpen(!open)}>{open ? 'Hide it' : 'Show it again'}</Button></div>;
}
```

## Empty (`empty`)

What people see when there is nothing here yet, and what to do about it. Three blank pieces wait to be filled: fanned, hung on threads, stacked in a rack, grown like leaves.. On a phone: Buttons stretch and stack so the main one is easy to reach.

Do: Say what will appear here and how to make it happen. For a search with no results, repeat what they searched for and offer a way out.
Avoid: Jokes when something went wrong. More than two buttons.

**Empty** What people see when there is nothing here yet. Say why, and what to do next.
- `outline?`: `boolean`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

**EmptyMedia**
- `variant?`: `'default' \| 'icon' \| 'cards'`, default `'default'`. `icon` puts it on a tile. `cards` lays three blank pieces behind it, the way the look of the product would.

```tsx
export function FirstTime() {
  return <Card style={{ maxWidth: 560 }}><Empty><EmptyMedia variant="cards"><Inbox /></EmptyMedia><EmptyHeader><EmptyTitle>No orders yet</EmptyTitle><EmptyDescription>Your first order will land here. Share your shop and it might be today.</EmptyDescription></EmptyHeader><EmptyContent><Button>Copy shop link</Button><Button variant="plate">See a sample order</Button></EmptyContent></Empty></Card>;
}
```

## Notification list (`notification-list`)

What happened while you were away, and a way to answer it on the spot. Messages from one place lie in a stack that comes apart when you press it.. On a phone: Swipe right to mark as read, left to archive. Press and hold shows the same choices as a menu.

Do: Let people answer in the list: accept, reply, pay. Put several from one place in a `NotificationStack`.
Avoid: Things that need an answer now. Use an alert dialog. Your own news. That belongs in a banner.

**NotificationHeader**
- `title?`: `React.ReactNode`, default `'Notifications'`
- `unread?`: `number`, default `0`
- `onReadAll?`: `() => void`
- `readAllLabel?`: `React.ReactNode`, default `'Mark all as read'`

**NotificationGroup** A day, or any other heading.
- `heading?`: `React.ReactNode`

**NotificationItem** One notification. Swipe it on a phone, or use the buttons that show up on a computer.
- `picture?`: `React.ReactNode`. An `Avatar`, or an icon together with `tone`.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `title`: `React.ReactNode`
- `quote?`: `React.ReactNode`
- `time?`: `React.ReactNode`. "4 min", "Tuesday".
- `unread?`: `boolean`
- `actions?`: `React.ReactNode`. Buttons that answer it on the spot.
- `onOpen?`: `() => void`
- `onUnreadChange?`: `(unread: boolean) => void`
- `onArchive?`: `() => void`. Takes it off the list. The row closes up first.
- `label?`: `string`. Names the row for screen readers. Needed when `title` is not plain text.
- `below?`: `React.ReactNode`

**NotificationStack** Several from the same place, kept as one stack until you open it. Put `NotificationItem`s inside.
- `more?`: `(hidden: number) => React.ReactNode`, default `n => `${n} more``
- `less?`: `React.ReactNode`, default `'Show less'`
- `defaultOpen?`: `boolean`, default `false`

## Progress (`progress`)

Shows how much of a task is done, and speaks up when it stands still. Every look fills it another way: a cut that moves, a bead on a wire, a row of lamps, a stem that grows leaves.. On a phone: Same shape. Put it where the task was started, not in a new screen.

Do: Say what is happening and how long is left: "Uploading 3 photos, 12 seconds left". Use `segments` when the steps can be counted. Leave `value` out only while you truly cannot know. Give it `onCancel` or `onRetry`. When it stands still for half a minute, it offers them.
Avoid: Waits under a second. Show nothing, or a skeleton. Measuring something that is not a task, like storage. Use a meter.

**Progress** Shows how much is done, in the body that belongs to the look: a cut that moves, a bead on a wire, a row of lamps, a stem that grows leaves.
- `value?`: `number \| null`, default `null`. How far along, from `min` to `max`. `null` when you cannot know.
- `label?`: `React.ReactNode`. What is happening, above the bar.
- `showValue?`: `boolean \| React.ReactNode`. Shows the number at the end. Pass your own words instead: `"4 of 9 files"`.
- `hint?`: `React.ReactNode`. Help or time left, below the bar.
- `showTimeLeft?`: `boolean`. Works out the time that is left and says it below the bar.
- `segments?`: `number`. Cut the bar into this many steps.
- `buffer?`: `number`. How much is loaded ahead, for video and audio.
- `size?`: `'xs' \| 'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `onCancel?`: `() => void`. Work that can be stopped. The button shows once it has stood still for half a minute.
- `cancelLabel?`: `React.ReactNode`, default `'Stop'`
- `onRetry?`: `() => void`. Work that can be started again. The button shows once it has stood still for half a minute.
- `retryLabel?`: `React.ReactNode`
- `voice?`: `'plain' \| 'warm' \| 'brief'`
- `locale?`: `string`. The locale used by `Intl.NumberFormat` when formatting the value. Defaults to the user's runtime locale. When server rendering, `en-US` is used until hydration.
- `long?`: `number`. Milliseconds before it says something more. `Infinity` keeps it quiet.
- `since?`: `number`. When it began, as a time stamp. Use it for work that started before this was on screen.
- `stuck?`: `number`. Milliseconds before it offers a way out.

```tsx
export function Upload() {
  const [v, set] = React.useState(62), [on, run] = React.useState(false), done = v >= 100;
  React.useEffect(() => { if (!on || done) return; const t = setInterval(() => set(p => Math.min(100, p + 3 + Math.random() * 6)), 420); return () => clearInterval(t); }, [on, done]);
  return (
    <Card pad="sm" style={{ maxWidth: 420 }}><div style={{ display: 'flex', alignItems: 'center', gap: 14 }}>
      <img src="./photos/dunes.jpg" alt="" style={{ width: 52, height: 52, objectFit: 'cover', borderRadius: 'min(var(--sz-r-1), 11px)' }} />
      <div style={{ flex: 1, minWidth: 0 }}><Progress value={v} tone={done ? 'good' : undefined} label="Merzouga-dunes.mov" showValue hint={<span className="sz-num">{done ? '148 MB uploaded' : `${Math.round(v * 1.48)} of 148 MB${on ? `, ${Math.max(1, Math.ceil((100 - v) / 14))} s left` : ', paused'}`}</span>} /></div>
      <IconButton label={done ? 'Start again' : on ? 'Pause upload' : 'Resume upload'} variant="soft" tone="neutral" shape="circle" onClick={() => { if (done) { set(0); run(true); } else run(!on); }}>{done ? <RotateCcw /> : on ? <Pause fill="currentColor" /> : <Play fill="currentColor" />}</IconButton>
    </div></Card>
  );
}
```

## Progress ring (`progress-ring`)

Progress in a small, round space: a goal, a download, a countdown. Twelve rings in one: a cut circle, a marble on a wire, a ring of lamps, leaves that open one by one.. On a phone: Same shape. Works at 20px inside a row and at 200px on a home screen.

Do: Put the number in the middle when the ring is 56px or wider. Use `check` so the end feels like an end.
Avoid: Comparing several values. Bars are easier to compare than rings.

**ProgressRing** Progress in a small, round space. Each look has its own ring: two arcs with a gap, a bead on a wire, a circle of lamps, leaves that open.
- `value?`: `number \| null`, default `null`. How far along. `null` when you cannot know.
- `size?`: `number`, default `48`. Width and height in pixels.
- `thickness?`: `number`. Line width in pixels. Follows `size` when left out.
- `segments?`: `number`. Cut the ring into this many steps.
- `showValue?`: `boolean`. Shows the percentage in the middle. Anything else you put inside is shown instead.
- `check?`: `boolean`. Draws a check in the middle at 100%.
- `arc?`: `number`, default `1`. How much of a circle it is: 1 is a full ring, 0.75 is a dial open at the bottom.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`

```tsx
export function DailyGoal() {
  const [n, set] = React.useState(5);
  return (
    <Card style={{ maxWidth: 400 }}><div style={{ display: 'flex', alignItems: 'center', gap: 22 }}>
      <ProgressRing value={n} max={8} segments={8} size={116} tone="info" aria-label="Glasses of water today"><Heading level={3} size="xl" className="sz-num" style={{ lineHeight: 1 }}>{n}</Heading><Text size="xs" ink={2}>of 8</Text></ProgressRing>
      <div style={{ display: 'grid', gap: 12, justifyItems: 'start', flex: 1 }}><div><Text weight="strong">{n >= 8 ? 'Goal reached' : 'Water today'}</Text><Text size="sm" ink={2} num>{n >= 8 ? '2 litres since 07:30' : `${((8 - n) * 0.25).toFixed(2)} litres to go`}</Text></div>
        <Button size="sm" variant="soft" tone="info" iconStart={n >= 8 ? <Droplet /> : <Plus />} onClick={() => set(n >= 8 ? 0 : n + 1)}>{n >= 8 ? 'Start again' : 'Add a glass'}</Button></div>
    </div></Card>
  );
}
```

## Selection bar (`selection-bar`)

Rises when something is selected, and offers what you can do with all of it at once. Rises whole, then splits into how many and what to do.. On a phone: Big buttons with their names under the icons, above the home bar. What does not fit moves into a More sheet.

Do: Lists, tables and photo grids where people pick several things. Put the most used action first and delete last.
Avoid: Actions for a single thing. Put them on the row.

**SelectionBarAction** One thing to do with everything that is selected.
- `icon?`: `React.ReactNode`
- `destructive?`: `boolean`
- `disabled?`: `boolean`
- `loading?`: `boolean`
- `onSelect?`: `() => void`
- `keys?`: `string`
- `children?`: `React.ReactNode`

**SelectionBar** Rises when something is selected, and offers what you can do with all of it at once.
- `count`: `number`. How many things are selected. The bar shows while this is above 0.
- `onClear`: `() => void`. Clears the selection. Esc does it too.
- `total?`: `number`. How many there are in total. Adds a button that selects them all.
- `onSelectAll?`: `() => void`
- `noun?`: `(count: number) => string`. What they are called: `n => n === 1 ? 'photo' : 'photos'`.
- `max?`: `number`. How many buttons fit before the rest move into a menu.
- `offset?`: `number`, default `0`. Extra space from the bottom, for example the height of a tab bar.
- `within?`: `boolean`. Stay inside the box around it instead of the screen. Put it last in a scrolling list.

## Setup list (`setup-list`)

The few steps between signing up and the first good moment, with the next one already open. It counts minutes, not only steps, and folds itself away when it is done. On a phone: The same.

Do: The first days in an app.
Avoid: Steps that must be done in one go. Use Steps.

**SetupList** Only one step is open: the next one. What is done gets out of the way.
- `title`: `string`
- `steps`: `readonly SetupStep[]`
- `open?`: `string \| null`
- `onOpenChange?`: `(id: string \| null) => void`
- `finished?`: `React.ReactNode`, default `'All set.'`
- `onClose?`: `() => void`
- `words?`: `{ of?: (done: number, all: number) => string; left?: (minutes: number) => string; done?: string; close?: string }`

```tsx
const start: SetupStep[] = [{ id: 'mail', title: 'Confirm your email', done: true }, { id: 'shop', title: 'Name your shop', done: true, minutes: 1 }, { id: 'hours', title: 'Set your opening hours', note: 'People only see times you can really keep.', minutes: 2 }, { id: 'team', title: 'Invite your barbers', note: 'Each one gets a chair and a calendar of their own.', minutes: 3 }, { id: 'pay', title: 'Get paid in the app', note: 'You need the number of your bank account.', minutes: 4 }];
export function Shop() { const [steps, set] = React.useState(start); return <SetupList title="Open your shop" finished="Your shop is open. The first booking lands here." steps={steps.map(s => ({ ...s, action: <Button size="sm" onClick={() => set(l => l.map(x => x.id === s.id ? { ...x, done: true } : x))}>Do it now</Button> }))} onClose={() => set(start)} />; }
```

## Skeleton (`skeleton`)

Holds the place of something that is still loading. One movement crosses the whole page: a cut, a ring, a wave of small jumps, lamps that light in order.. On a phone: Same shapes. On a slow connection it matters more: the page never jumps when the content lands.

Do: Wrap the real layout in `SkeletonGroup`, so the shapes always match and nothing moves. Use `shape="person"` for a face. It takes the shape that faces have in your look, so nothing jumps when the photo arrives. Show it only if loading takes longer than about 300 ms. Give the group `onRetry`. After ten seconds it says that it is slow, after thirty it offers to try again.
Avoid: Buttons and headings that never change. Show the real ones. Waits that you know will be long. Use progress and say what is happening.

**Skeleton** Holds the place of something that is loading. Wrap the real thing and it takes the real size.
- `loading?`: `boolean`. Turns it off and shows what is inside. A `SkeletonGroup` around it sets this for you.
- `shape?`: `'block' \| 'text' \| 'person' \| 'circle'`. `text` is as tall as the words next to it. `person` is an avatar before it arrives, in the shape that avatars have in this look. `circle` is round in every look.
- `width?`: `number \| string`
- `height?`: `number \| string`

**SkeletonText** Lines of words. The last one stops early, the way a paragraph does.
- `lines?`: `number`, default `3`

**SkeletonGroup** Write the real layout once. While `loading`, every Skeleton inside covers its own content; then the content arrives where it already was. After ten seconds it says that it takes long, and after thirty it offers a way out.
- `loading?`: `boolean`, default `true`
- `label?`: `string`, default `'Loading'`
- `longText?`: `React.ReactNode`. Your own words after ten seconds. Say why it takes long, when you know.
- `onRetry?`: `() => void`. After half a minute there is a button that loads it again.
- `retryLabel?`: `React.ReactNode`
- `onCancel?`: `() => void`. After half a minute there is a button that gives up.
- `cancelLabel?`: `React.ReactNode`, default `'Stop'`
- `voice?`: `'plain' \| 'warm' \| 'brief'`
- `long?`: `number`. Milliseconds before it says something more. `Infinity` keeps it quiet.
- `since?`: `number`. When it began, as a time stamp. Use it for work that started before this was on screen.
- `stuck?`: `number`. Milliseconds before it offers a way out.

```tsx
const HOST: Host = { name: 'Ines Duarte', role: 'Potter in Coimbra', text: 'Small group classes in a riverside studio. You make two bowls, and I fire and post them to you three weeks later.', price: '€48 a person' };
const BLANK: Host = { name: 'Someone nice', role: 'Something in a town', text: '', price: '€00 a person' };
export function RealLayout() {
  const [wait, set] = React.useState(true), h = wait ? BLANK : HOST;
  return (
    <div style={{ maxWidth: 400, display: 'grid', gap: 14 }}>
      <SkeletonGroup loading={wait}><Card>
        <Skeleton shape="block" style={{ aspectRatio: '16 / 9', width: '100%', borderRadius: 'var(--sz-r-card-in)' }}>{wait ? null : <img src="./photos/bottle.jpg" alt="Stoneware bottle on a shelf" style={{ width: '100%', aspectRatio: '16 / 9', objectFit: 'cover', borderRadius: 'var(--sz-r-card-in)', display: 'block' }} />}</Skeleton>
        <div style={{ display: 'flex', gap: 12, alignItems: 'center' }}><Skeleton><Avatar name={h.name} size="lg" /></Skeleton><div><Text weight="strong"><Skeleton>{h.name}</Skeleton></Text><Text size="sm" ink={2}><Skeleton>{h.role}</Skeleton></Text></div></div>
        {wait ? <Text as="div" size="sm"><SkeletonText lines={3} /></Text> : <Text size="sm" ink={2}>{h.text}</Text>}
        <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}><Text weight="medium" num><Skeleton>{h.price}</Skeleton></Text><Skeleton><Button>Book a place</Button></Skeleton></div>
      </Card></SkeletonGroup>
      <Button variant="plate" onClick={() => set(!wait)}>{wait ? 'Finish loading' : 'Load again'}</Button>
    </div>
  );
}
```

## Toast (`toast`)

A short message that says what just happened, then leaves. It steps aside when it would lie on the button you need next.. On a phone: Fills the width above the home bar, near the thumb. Swipe it down or sideways to dismiss, tap to spread the stack.

Do: Offer Undo instead of asking "are you sure?". Use `toast.promise` for work that takes a moment. Give it `onCancel`, and after half a minute people can stop it. Put one `<Toaster />` at the top of the app, then call `toast()` anywhere.
Avoid: Errors in a form. Say it next to the field. Anything people must read. It will be gone.

**Toaster** The place where messages appear. You need it once. F6 moves the focus there. It steps aside when it would lie on the main button, or on what you just pressed.
- `position?`: `'top-left' \| 'top-center' \| 'top-right' \| 'bottom-left' \| 'bottom-center' \| 'bottom-right'`, default `'bottom-right'`
- `mobilePosition?`: `'top' \| 'bottom'`. Only the top or bottom half counts on a phone, where a message always fills the width.
- `offset?`: `number`, default `0`. Extra space from the edge, for example the height of a tab bar.
- `duration?`: `number`, default `4500`. How long a message stays, in milliseconds.
- `visibleToasts?`: `number`, default `3`. How many are visible at once.
- `toast?`: `ToastFn`, default `toast`. From `createToast()`. Leave it out for the usual one.
- `className?`: `string`

```tsx
const f = createToast(), g = createToast(), e = createToast(), a = createToast(), b = createToast(), c = createToast(), d = createToast();
const MAIL: [string, string][] = [['Ingrid Solheim', 'The boat is booked for Saturday'], ['Kofi Mensah', 'Two edits on the second page'], ['Rail Europe', 'Your ticket to Turin, 08:14'], ['Dana Whitlock', 'Keys are with the neighbour']];
export function Undo() {
  const [gone, setGone] = React.useState<string[]>([]), left = MAIL.filter(m => !gone.includes(m[0]));
  return (
    <Card pad="none" style={{ maxWidth: 440 }}>
      {left.map(([who, what], i) => (
        <div key={who} style={{ display: 'flex', alignItems: 'center', gap: 12, padding: '10px 10px 10px 16px', borderTop: i ? 'max(1px, var(--sz-cut-line)) solid var(--sz-line)' : undefined }}>
          <Avatar name={who} size="sm" /><div style={{ flex: 1, minWidth: 0 }}><Text size="sm" weight="strong">{who}</Text><Text size="sm" ink={2} style={{ overflow: 'hidden', textOverflow: 'ellipsis', whiteSpace: 'nowrap' }}>{what}</Text></div>
          <Button size="sm" variant="ghost" iconStart={<Archive />} aria-label={`Archive ${who}`} onClick={() => { setGone(g => [...g, who]); a.undo('Archived', { description: what, onUndo: () => setGone(g => g.filter(x => x !== who)) }); }}>Archive</Button>
        </div>
      ))}
      {!left.length && <div style={{ display: 'grid', placeItems: 'center', gap: 8, padding: 40 }}><Inbox size={22} color="var(--sz-ink-3)" /><Text size="sm" ink={2}>All done. Go outside.</Text><Button size="sm" variant="plate" onClick={() => setGone([])}>Bring them back</Button></div>}
      <Toaster toast={a} />
    </Card>
  );
}
```

## Tour (`tour`)

Shows people around. A hole in the shade glides from one thing to the next. One light goes from thing to thing, and travels the way your look moves.. On a phone: The card fills the width and moves above or below the thing it points at.

Do: Three to five steps, the first time only. Let people try the thing with `interactive`. Save `onEnd` so it does not come back.
Avoid: Explaining a screen that should explain itself. Starting before people have looked around.

**Tour** Shows people around. A hole in the shade glides from one thing to the next, and the card goes with it.
- `steps`: `TourStep[]`
- `open?`: `boolean`
- `defaultOpen?`: `boolean`, default `false`
- `onOpenChange?`: `(open: boolean) => void`
- `step?`: `number`
- `defaultStep?`: `number`, default `0`
- `onStepChange?`: `(step: number) => void`
- `onEnd?`: `(finished: boolean, step: number) => void`. `true` when they saw the last step, `false` when they left early.
- `labels?`: `{ next?: string; back?: string; done?: string; skip?: string; of?: (step: number, total: number) => string }`. The words on the buttons.
- `className?`: `string`

## Update note (`update-note`)

Tells people what an update changes for them, and lets them wait. Old words struck out, new ones written above.. On a phone: Full width, with both buttons in reach of a thumb. Sits well inside the update page.

Do: Something moved or works another way: say where it was and where it is now. Inside a `Moment` with `kind="update"`. With `storageKey`, "Later" is remembered for that version.
Avoid: "Bug fixes and improvements". `required` when the old version still works. Hiding a change people will not like. Put it first.

**UpdateNote** What an update changes, marked like a proof: the old words struck out, the new ones written above.
- `changes`: `UpdateChange[]`. The most noticeable first. Write what people will see, not what you built.
- `version`: `string`
- `cost?`: `React.ReactNode`
- `onUpdate?`: `() => void`. Starts the update. Leave it out to only tell people what changed.
- `onLater?`: `() => void`
- `required?`: `React.ReactNode`. Why it cannot wait. This takes the "Later" button away, so give the real reason.
- `progress?`: `number \| null`. How far it is, 0 to 100. `null` when you cannot know. Leave it out while nothing runs.
- `storageKey?`: `string`. Remembers "Later" in this browser under this name, once for each version.
- `show?`: `number`, default `3`. How many changes to show before "2 more".
- `words?`: `Partial<Words>`

```tsx
const TIDES: UpdateChange[] = [{ now: 'Tide times start at your harbour', was: 'Tide times start at Dover' }, { now: 'Saved moorings are on the map', was: 'Saved moorings are in Settings' }, { now: 'Works without signal for seven days' }, { now: 'Wind in knots or metres a second', was: 'Wind in knots only' }, { now: 'Photos leave out where you were', was: 'Photos show where you were' }];
export function NewVersion() {
  const [at, set] = React.useState<number>(), run = at !== undefined && at < 100;
  React.useEffect(() => { if (!run) return; const t = setInterval(() => set(n => Math.min(100, (n ?? 0) + 4)), 160); return () => clearInterval(t); }, [run]);
  return <UpdateNote version="4.2" cost="18 MB, about a minute" changes={TIDES} progress={at} onUpdate={() => set(0)} onLater={() => {}} />;
}
```

## Verdict (`verdict`)

Yes, careful or no, who it is about and why, readable from two steps away. The answer is the whole panel, with its sign cut into it, so you read it from across the room.. On a phone: As wide as the screen, with the buttons under your thumb.

Do: Checking somebody in, scanning a ticket, looking up a part or a coupon. Leave `answer` out until somebody asks. Give it `next`: who is expected and not here yet, one press each. Keep `onUndo` until the next one.
Avoid: A message in passing. Use a toast. More than one on a screen.

**Verdict** A question answered so that it can be read from two steps away: yes, careful or no, who, and why.
- `answer?`: `VerdictAnswer \| undefined`. Left out, it waits, and says what to do.
- `title?`: `React.ReactNode`. Who or what it is about: a name, a ticket, a part number.
- `says?`: `React.ReactNode`. The answer in two or three words: "Can come in".
- `why?`: `React.ReactNode`. Why, in one line: "Monthly, paid until 5 January".
- `lead?`: `React.ReactNode`. Something in front of the name, such as `Avatar`.
- `action?`: `React.ReactNode`. What to do now. Buttons take the colours of the panel by themselves.
- `onUndo?`: `() => void`. Shown after it was done, and stays until the next one.
- `undoText?`: `React.ReactNode`, default `'Undo'`
- `ready?`: `React.ReactNode`, default `'Ready'`. What stands there before anybody asked.
- `readyLine?`: `React.ReactNode`
- `next?`: `VerdictNext[]`. Who or what is expected and not here yet, the next one first. When few are left for one time, go on with the next, and say in `line` what each is for. It stands there before anybody asked, one press each, so half a screen is never empty.
- `nextTitle?`: `React.ReactNode`
- `nextAct?`: `React.ReactNode`
- `onNext?`: `(id: string) => void`
- `nextMost?`: `number`, default `6`
- `moreText?`: `(n: number) => React.ReactNode`, default `n => `Show ${n} more``
- `size?`: `'md' \| 'lg'`, default `'md'`

```tsx
const PEOPLE: Record<string, { answer: VerdictAnswer; says: string; why: string; act: string }> = { 'Amara Nwosu': { answer: 'yes', says: 'Come in', why: 'Season ticket, good until 31 March.', act: 'Let her in' }, 'Joost Bakker': { answer: 'careful', says: 'One thing first', why: 'His card ran out on 18 December. The pool is paid until Friday.', act: 'Take a new card' }, 'Lena Fischer': { answer: 'no', says: 'Not today', why: 'Her ten visits are used up. The last one was on Tuesday.', act: 'Sell ten more, €68' } };
export function PoolDesk() {
  const [who, set] = React.useState<string | null>('Amara Nwosu'), [done, setDone] = React.useState(false), p = who ? PEOPLE[who]! : null, pick = (n: string | null) => { set(n); setDone(false); };
  return <div style={{ display: 'grid', gap: 14, maxWidth: 620 }}>
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8 }}>{Object.keys(PEOPLE).map(n => <Button key={n} variant={n === who ? 'solid' : 'plate'} tone="neutral" onClick={() => pick(n)}>{n}</Button>)}<Button variant="ghost" onClick={() => pick(null)}>Nobody</Button></div>
    <Verdict size="lg" answer={p?.answer} says={done ? 'She is in' : p?.says} title={who} why={done ? 'Since 10:42.' : p?.why} lead={who && <Avatar name={who} />} ready="Ready" readyLine="Type a few letters of a name, or scan a card. The answer comes up here." action={p && !done && <Button size="lg" onClick={() => p.answer === 'yes' ? setDone(true) : undefined}>{p.answer === 'yes' && <DoorOpen />}{p.act}</Button>} {...(done && { onUndo: () => setDone(false) })} />
  </div>;
}
```
