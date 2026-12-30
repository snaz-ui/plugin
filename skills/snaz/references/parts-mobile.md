# Mobile

## AI consent (`ai-consent`)

Shows what an AI company would receive, who it is, and asks. Saying no is as easy as saying yes. What you keep moves across the cut and stays with you.. On a phone: The two answers sit side by side at the thumb, the same size and colour.

Do: Before the first time personal words, pictures or sound go to an AI company. Apple asks for this. Show the real text that would be sent, not a category. Put it in your settings too, so people can change their answer.
Avoid: One bright button and one pale link. Asking again after a no.

**AiConsent** What is sent, to whom, and two answers of the same size. Things move across the cut when people decide to keep them.
- `title`: `React.ReactNode`. What the AI would do for them, as a question.
- `items`: `AiConsentItem[]`
- `to`: `AiConsentTo`
- `never?`: `string[]`, default `[]`. Things that never leave, whatever they choose: "Your name", "Photos".
- `without`: `React.ReactNode`. What still works if they say no.
- `value?`: `AiConsentChoice \| null`
- `onChoose?`: `(choice: AiConsentChoice \| null) => void \| Promise<void>`
- `yesLabel?`: `(count: number) => string`, default `n => (n === 1 ? 'Send 1 thing' : `Send ${n} things`)`. Left out, it counts: "Send 2 things".
- `noLabel?`: `string`, default `'Send nothing'`
- `hereLabel?`: `string`, default `'Stays with you'`
- `goesLabel?`: `string`

```tsx
const to = { name: 'Norrsken AI', where: 'Sweden', keeps: '30 days, then deleted', trains: false, href: '#norrsken' };
export function Summary() {
  return <AiConsent title="Let an AI sum up this visit?" to={to} never={['your name', 'photos', 'where you live']} without="you can write the summary yourself, nothing else changes."
    items={[{ id: 'note', label: 'The note from today', example: 'Knee still sore on stairs, better after the second week', icon: <NotebookPen />, needed: 'It has nothing to sum up without it' }, { id: 'sound', label: 'The recording, 14 minutes', example: 'So the stairs are the worst part, going down', icon: <Mic /> }, { id: 'visits', label: 'Your three earlier visits', example: '2 December, 18 November, 4 November', icon: <CalendarDays /> }]} />;
}
```

## Bottom bar (`bottom-bar`)

Keeps the main button where your thumb is, even when the keyboard is up. It floats only while something is under it. At the end of the page it settles in. On a phone: It rides on top of the keyboard and stays clear of the home bar.

Do: Buy, save, send, continue. With `hidden`, for actions on things people have chosen.
Avoid: Going between parts of the app. That is `TabBar`. More than one main button.

**BottomBar** Holds the main action where the thumb is. It rides on top of the keyboard instead of hiding behind it.
- `variant?`: `'bar' \| 'float'`, default `'bar'`. `bar` runs edge to edge, `float` is a block with space around it.
- `inset?`: `number`. How far to lift it, in pixels. Left out, it follows the phone's keyboard by itself.
- `hidden?`: `boolean`. Take it away, for example while nothing is chosen. It leaves and comes back the way things do in this look.
- `above?`: `React.ReactNode`. Something above the row, like a total or a warning.

## Delete account (`delete-account`)

Lets people leave: what is deleted, what you must keep and for how long, what happens to a subscription, and a way back. While you hold the button, what goes is pulled away from what stays.. On a phone: Both app stores ask for this inside the app. It fits a settings page or a sheet, and holding works with a thumb.

Do: Every app where people can make an account. Google also wants a web page where people can ask for it. Put the same part there. Say what the law makes you keep, with the number of years.
Avoid: Making people write to you, call you or give a reason. Turning an account off and calling it deleted.

**DeleteAccount** Deleting an account, honestly: what goes, what stays and why, what happens to the money, and a way back until it starts.
- `name`: `string`
- `email`: `string`
- `image?`: `string`
- `deletes`: `DeletedThing[]`
- `keeps?`: `KeptThing[]`, default `[]`
- `subscription?`: `RunningSubscription \| null`
- `graceDays?`: `number`, default `30`. Days people can change their mind. Deleting at once is always offered too: Apple asks for it.
- `onExport?`: `() => void \| Promise<void>`. Gives them a copy of everything first.
- `onDelete`: `(choice: { when: DeleteWhen; /** The day it starts. */ on: Date }) => void \| Promise<void>`
- `onUndo?`: `() => void \| Promise<void>`
- `onCancel?`: `() => void`
- `scheduledFor?`: `Date \| null`. Set this while a deletion is waiting, for example after they sign in again.
- `today?`: `Date`
- `locale?`: `string`
- `takes?`: `string`, default `'up to 2 days'`
- `way?`: `'ask' \| 'hold' \| 'slide' \| 'type'`. How people say yes. Left out, it is what the product chose, or a hold that pulls the two halves apart. With `type` they write their e-mail address.

```tsx
const today = new Date(2026, 11, 26, 9), wait = () => new Promise<void>(r => setTimeout(r, 900));
const things = [{ label: 'Photos', detail: '1,204' }, { label: 'Messages, for you and the people you wrote to', detail: '38 talks' }, { label: 'Your name, picture and birthday' }];
export function Account() {
  return <DeleteAccount today={today} name="Ana Beltrán" email="ana.beltran@example.com" deletes={things} keeps={[{ label: 'Receipts', why: 'Tax law asks for them', until: '5 years' }]} subscription={{ name: 'Kelp Plus', price: '€4.99 a month', renews: new Date(2027, 0, 14, 9), paidThrough: 'app-store' }} onExport={wait} onDelete={wait} onUndo={wait} onCancel={() => {}} />;
}
```

## Device (`device`)

A phone, tablet or browser window with a working screen inside. The screen inside is real: you can scroll it, type in it and swipe it at its true size. On a phone: The screen gets narrower like a smaller phone, and only then shrinks to fit.

Do: Show an app on its marketing page or in a design review. Test the phone form of a screen without leaving your computer.
Avoid: Wrapping your real app in it. It is a frame for showing, not for shipping.

**Device** A phone, tablet or browser window with a real screen inside. Sheets, bars and dialogs opened in it stay in it.
- `form?`: `'phone' \| 'tablet' \| 'browser'`, default `'phone'`. What it looks like. `phone` and `tablet` switch everything inside to its phone form. `browser` keeps the computer form.
- `width?`: `number`. Screen size in real pixels, before any shrinking. A browser with no width fills the space it is given.
- `height?`: `number`
- `landscape?`: `boolean`. Turns a tablet on its side.
- `scale?`: `number`. Fixed size, 0.5 is half. Left out, it fits the space: first the screen gets narrower like a smaller phone, then it shrinks.
- `time?`: `string`. Clock in the corner. Runs live unless you set it, for example "9:41".
- `statusBar?`: `'auto' \| 'light' \| 'dark' \| 'hidden'`, default `'auto'`. Colour of the clock and icons. `light` is for pictures behind them.
- `homeBar?`: `'auto' \| 'light' \| 'dark' \| 'hidden'`, default `'auto'`. Colour of the bar at the very bottom.
- `bleed?`: `boolean`. Let content run under the clock and the home bar. Use `--sz-safe-t` and `--sz-safe-b` to stay clear of them.
- `casing?`: `'dark' \| 'light'`, default `'dark'`. Colour of the casing.
- `camera?`: `boolean`, default `true`. The camera hole. Turn it off when something else sits there, like an `Island`.
- `url?`: `string`, default `'yourapp.com'`. Address shown in a browser. An empty text leaves the bar out.
- `overlay?`: `React.ReactNode`. Layer above the app and below the casing, such as an `Island`.
- `label?`: `string`. What a screen reader calls it.
- `dir?`: `'ltr' \| 'rtl'`. Which way it reads. Left out, it follows the page: the nearest element with a `dir`, or `<html>`.
- `brand?`: `string`. Any hex colour. Contrast is handled for you.
- `mode?`: `Mode \| 'system' \| 'auto'`. 'system' follows the device.
- `finish?`: `string`. One of the twelve finishes: plane, press, signal, block, candy, grid, frost, lacquer, clay, velvet, console, meadow.
- `roundness?`: `number`. Multiplies every corner. 0 is square, 1 is as designed.
- `density?`: `number`. Multiplies control sizes.

## Island (`island`)

A small pill at the top that says what is going on, and opens when you tap it. One black shape that opens and breaks into pieces: the buttons are cut free from the bottom. On a phone: Tap or pull down to open, push up or tap outside to close.

Do: Things that are happening right now: a call, a timer, a delivery. Keep the compact form to one icon and one number.
Avoid: Adverts and tips. Errors. They need words and a button.

**Island** A small dark pill that tells you what is going on, and opens when you want more. One shape that stretches; it never swaps.
- `state?`: `'hidden' \| 'compact' \| 'minimal' \| 'expanded'`
- `defaultState?`: `'hidden' \| 'compact' \| 'minimal' \| 'expanded'`, default `'compact'`
- `onStateChange?`: `(state: IslandState) => void`
- `start?`: `React.ReactNode`. Small things on either side while compact: an icon, a face, a number.
- `end?`: `React.ReactNode`
- `minimal?`: `React.ReactNode`. The round form. Uses `start` if left out.
- `label`: `string`. What is going on, for screen readers: "Call with Ines, 4 minutes".
- `children?`: `React.ReactNode`. Everything shown when it opens.
- `actions?`: `IslandAction[]`. Buttons that break off from the bottom as it opens. Up to four.
- `maxWidth?`: `number`, default `366`. Widest it may open.
- `activity?`: `string \| number`. Change this when the content becomes something else, and the old one melts into the new.

## Keypad (`keypad`)

Big keys for amounts and codes, with a number that rolls as you type. One plate cut into twelve keys, and a number that rolls into place as you type. On a phone: Every key is at least 58px tall and gives a tap you can feel. Hold delete to clear.

Do: Sending money, tips, weights, quantities. Unlocking an app with a code.
Avoid: Long numbers like a card number. The phone can fill those in by itself.

**KeypadAmount** A big amount whose digits roll in and out, and make room for each other.
- `value`: `string`
- `prefix?`: `React.ReactNode`
- `suffix?`: `React.ReactNode`
- `group?`: `string`, default `','`
- `point?`: `string`, default `'.'`
- `decimals?`: `number`, default `2`

**Keypad** Type an amount with your thumb. Works from a real keyboard too.
- `value?`: `string`. Plain digits with a point: "1250.5".
- `defaultValue?`: `string`, default `''`
- `onValueChange?`: `(value: string) => void`
- `prefix?`: `React.ReactNode`. Before or after the number, like "€" or "kg".
- `suffix?`: `React.ReactNode`
- `decimals?`: `number`, default `2`. 0 for whole numbers.
- `max?`: `number`
- `hint?`: `React.ReactNode`. Shown under the number. Turns into a warning when the limit is hit.
- `limitHint?`: `React.ReactNode`
- `presets?`: `{ label: string; value: string }[]`. Quick amounts above the keys.
- `group?`: `string`
- `point?`: `string`, default `'.'`
- `disabled?`: `boolean`

**PinKeypad** Enter a code. Dots only, never the digits.
- `length?`: `number`, default `4`
- `onComplete`: `(code: string) => unknown`
- `title?`: `React.ReactNode`
- `wrongText?`: `string`, default `'Wrong code. Try again'`
- `corner?`: `React.ReactNode`
- `cornerLabel?`: `string`
- `onCorner?`: `() => void`
- `disabled?`: `boolean`

```tsx
export function SendMoney() {
  const [v, set] = React.useState('1250.5');
  return (
    <Card style={{ maxWidth: 400 }}>
      <div style={{ display: 'flex', alignItems: 'center', gap: 10 }}><Avatar name="Wanjiru Kamau" size="sm" /><Text size="sm" ink={2}>To <span style={{ color: 'var(--sz-ink)' }}>Wanjiru Kamau</span></Text></div>
      <Keypad aria-label="Amount to send" value={v} onValueChange={set} prefix="€" max={2418.6} hint="€2,418.60 in Everyday" limitHint="You have €2,418.60" presets={[{ label: '€20', value: '20' }, { label: '€50', value: '50' }, { label: '€100', value: '100' }]} />
      <Button size="lg" block disabled={!Number(v)}>Continue</Button>
    </Card>
  );
}
```

## Onboarding (`onboarding`)

A few pages that show what an app is for, with pictures that have depth. Pictures are made of layers at different depths, and they slide apart as you turn the page. On a phone: Swipe between pages. Things close to you move faster than things far away.

Do: Three pages or fewer, one thought each. Always let people skip.
Avoid: Explaining buttons. Show them when they matter. Asking for permissions here.

**Onboarding** The first minute with an app: a few pages you swipe through, with pictures that move at their own speeds.
- `children`: `React.ReactNode`. `OnboardingPage`s. Three is plenty.
- `value?`: `number`
- `defaultValue?`: `number`, default `0`
- `onValueChange?`: `(page: number) => void`
- `onDone?`: `() => void`. Runs from the last page.
- `onSkip?`: `() => void`
- `nextLabel?`: `string`, default `'Next'`
- `doneLabel?`: `string`, default `'Get started'`
- `skipLabel?`: `string`, default `'Skip'`
- `footer?`: `React.ReactNode`
- `label?`: `string`, default `'Welcome'`

**OnboardingPage**
- `art?`: `React.ReactNode`
- `title`: `React.ReactNode`
- `children?`: `React.ReactNode`

**OnboardingLayer** Something in the picture with its own distance. Place it with `style`.
- `depth?`: `number`, default `0.3`
- `turn?`: `number`, default `0`

## Peek (`peek`)

Hold something to lift it off the page, look closer, and act on it. What you hold is lifted off the page and becomes the preview, then goes back to its own place. On a phone: It gives under your finger, then springs up. Keep holding, slide to a row and let go: one move.

Do: Photos, messages, links and files in a list. Turn on `more` when the actions exist nowhere else.
Avoid: Hiding the main action in here.

**Peek** Press and hold to lift something off the page and see what you can do with it. Slide to a row and let go, all in one move.
- `label`: `string`. What it is, for screen readers: "Dunes at noon".
- `menu`: `React.ReactNode`. The rows of the menu: `PeekItem`, `PeekSeparator`.
- `preview?`: `React.ReactNode`. A bigger look at the thing. Left out, the thing itself lifts off the page.
- `previewWidth?`: `number`, default `340`. How wide the preview may get.
- `onOpen?`: `() => void`. A plain tap, and a tap on the lifted preview.
- `more?`: `boolean`. Shows a small button with the same menu, for people who do not know about holding.
- `delay?`: `number`, default `420`. Milliseconds to hold.
- `disabled?`: `boolean`
- `onPeekChange?`: `(peeking: boolean) => void`

**PeekItem** One thing to do. `variant="destructive"` for things that delete.
- `variant?`: `'default' \| 'destructive'`. `destructive` for things that delete or remove.
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`
- `description?`: `React.ReactNode`. A quiet second line.
- `inset?`: `boolean`. Line the words up with rows that have an icon. Happens by itself when the menu has icons.
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `asChild?`: `boolean`

**PeekCheckboxItem**
- `onSelect?`: `(event: Event) => void`. Runs when the row is chosen. Call `event.preventDefault()` to keep the menu open.
- `description?`: `React.ReactNode`. A quiet second line.

```tsx
const PHOTOS = [['dunes', 'Dunes at noon', 'Merzouga, 12 Oct'], ['lake', 'Before the wind', 'Sorapis, 4 Sep'], ['cat', 'Miso, waiting', 'Home, Tuesday'], ['stage', 'Third row', 'Bergen, 2 Nov'], ['coffee', 'First of three', 'Lisbon, 18 Aug'], ['cactus', 'Kitchen window', 'Home, 9 Jun']] as const;
export function Photos() {
  const [liked, like] = React.useState<string[]>(['cat']);
  return (
    <Device height={680}><div style={{ padding: '8px 14px 20px', display: 'grid', gap: 16 }}><Heading size="xl">Album</Heading>
      <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 10 }}>{PHOTOS.map(([p, name, where]) => (
        <Peek key={p} label={name} preview={<><img src={`./photos/${p}.jpg`} alt="" style={{ display: 'block', width: '100%', aspectRatio: '4/3', objectFit: 'cover' }} /><div style={{ padding: '12px 16px 14px' }}><Text weight="medium">{name}</Text><Text size="sm" ink={2}>{where}</Text></div></>}
          menu={<><PeekItem onSelect={() => like(l => (l.includes(p) ? l.filter(x => x !== p) : [...l, p]))}><Heart fill={liked.includes(p) ? 'currentColor' : 'none'} />{liked.includes(p) ? 'Take out of favourites' : 'Add to favourites'}</PeekItem><PeekItem><Share />Share</PeekItem><PeekItem><Copy />Copy</PeekItem><PeekSeparator /><PeekItem variant="destructive"><Trash2 />Delete photo</PeekItem></>}>
          <div style={{ position: 'relative', borderRadius: 'var(--sz-r-card)', overflow: 'hidden', aspectRatio: '1' }}><img src={`./photos/${p}.jpg`} alt="" style={{ display: 'block', width: '100%', height: '100%', objectFit: 'cover' }} />{liked.includes(p) && <Heart size={18} fill="#fff" color="#fff" style={{ position: 'absolute', insetInlineStart: 11, bottom: 11 }} />}</div>
        </Peek>))}</div></div></Device>
  );
}
```

## Permission ask (`permission-ask`)

Gives the reason before the phone asks for location, camera or notifications, and takes no for an answer. See the app with it and without it, before you answer.. On a phone: Both answers are thumb sized. After a no it says what still works and where to change it.

Do: At the moment the thing is needed, never when the app opens for the first time. Show a real piece of your app in both states. Apple has sent apps back because their own message had a "Not now". If that happens to you, set notNow to false for iPhone. The phone's own question still has a no.
Avoid: Calling the button "Allow". That word belongs to the phone. Asking again on the next screen.

**PermissionAsk** Your reason, before the phone asks its question. Shows the app with and without it, so people can judge for themselves.
- `kind`: `'location' \| 'camera' \| 'notifications' \| 'microphone' \| 'photos' \| 'contacts' \| 'calendar' \| 'bluetooth' \| 'motion'`
- `title`: `React.ReactNode`
- `reason`: `React.ReactNode`
- `sample?`: `{ with: React.ReactNode; without: React.ReactNode }`. A piece of your own app drawn twice: once with the permission and once without it.
- `withLabel?`: `string`, default `'With it'`
- `withoutLabel?`: `string`, default `'Without it'`
- `onAsk?`: `() => Promise<'granted' \| 'denied'>`. Asks the phone's own question. Give back what they answered. Left out, it asks the browser.
- `onNotNow?`: `() => void`. They want to decide another time. Do not ask again until they use the thing that needs it.
- `notNow?`: `boolean`, default `true`. Turn off on iPhone if Apple asks you to: its reviewers want the phone's own question to come after your words, and that question has a no.
- `notNowLabel?`: `string`, default `'Not now'`
- `continueLabel?`: `string`, default `'Continue'`
- `status?`: `'later' \| 'ask' \| 'granted' \| 'denied'`
- `onStatusChange?`: `(status: PermissionStatus) => void`
- `without?`: `React.ReactNode`. What still works after a no.
- `settings?`: `string[]`
- `onOpenSettings?`: `() => void`

```tsx
const wait = (a: 'granted' | 'denied') => () => new Promise<'granted' | 'denied'>(r => setTimeout(() => r(a), 700));
const Note = ({ who, text, time }: { who: string; text: string; time: string }) => <div className="sz-float" style={{ display: 'flex', gap: 10, alignItems: 'center', padding: '11px 12px', borderRadius: 'var(--sz-r)', width: '100%' }}><Avatar name={who} size="sm" shape="square" /><div style={{ flex: 1, minWidth: 0, fontSize: 'var(--sz-t-sm)', lineHeight: 1.35 }}><b style={{ fontWeight: 620 }}>{who}</b><br />{text}</div><span style={{ fontSize: 'var(--sz-t-xs)', color: 'var(--sz-ink-2)' }}>{time}</span></div>;
export function Notifications() {
  return <PermissionAsk kind="notifications" title="Know when your bread is out of the oven" reason="One message when your order is ready, and one if we run late. No offers, no news." onAsk={wait('granted')} settings={['Settings', 'Korn Bakery', 'Notifications']} without="Your order number is on the board in the shop, and in the app when you open it."
    sample={{ with: <Note who="Korn Bakery" text="Two rye loaves are ready. Shelf 4." time="16:52" />, without: <div style={{ textAlign: 'center' }}><div className="sz-display-type" style={{ fontSize: 'var(--sz-t-3xl)' }}>Order 31</div><div style={{ color: 'var(--sz-ink-2)', fontSize: 'var(--sz-t-sm)', marginTop: 4 }}>Ready around 16:50. Open the app to check.</div></div> }} />;
}
```

## Pull to refresh (`pull-to-refresh`)

Pull a list down past its top to load what is new. Not a spinner: every look has a small scene of its own that you play forward with your finger. On a phone: The list follows the finger and gets heavier as you pull. You feel small ticks on the way down, and a firmer one when it is far enough.

Do: Lists that change by themselves: inboxes, feeds, results. Give it a height, because it is the part that scrolls.
Avoid: Pages where nothing new can arrive.

**PullToRefresh** A list you pull to refresh. It scrolls by itself, so give it a height. The button does the same for keyboards.
- `onRefresh`: `() => Promise<unknown> \| void`. Fetch the new things. The scene keeps moving until the promise settles.
- `threshold?`: `number`, default `68`. How far the list must move before letting go refreshes it.
- `labels?`: `Partial<Record<Exclude<Phase, 'idle'>, string>>`. What it says at each step.
- `world?`: `'stroke' \| 'stamp' \| 'blink' \| 'slap' \| 'hop' \| 'step' \| 'focus' \| 'bead' \| 'thumb' \| 'thread' \| 'click' \| 'sprout' \| React.ReactElement`. The little scene above the list. It follows how things answer here (`feel`). Name another one, or give a drawing of your own: `--sz-pull` runs from 0 to 1 while the list comes down.
- `disabled?`: `boolean`

```tsx
function Board({ fail }: { fail?: boolean }) {
  const [n, set] = React.useState(0), rows = [...NEW.slice(0, n).reverse(), ...OLD];
  return (
    <PullToRefresh style={{ height: '100%' }} onRefresh={() => new Promise<void>((ok, no) => setTimeout(() => { if (fail) no(new Error('offline')); else { set(x => Math.min(3, x + 1)); ok(); } }, 1300))}>
      <div style={{ padding: '6px 16px 40px', display: 'grid', gap: 14 }}><Heading size="xl">Departures</Heading>
        <CardStack>{rows.map(([a, b, c]) => <Card pad="sm" key={a}><div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><div style={{ flex: 1 }}><Text weight="medium">{a}</Text><Text size="sm" ink={2}>{b}</Text></div><Text num weight="medium">{c}</Text></div></Card>)}</CardStack></div>
    </PullToRefresh>
  );
}
export function Trains() { return <Device height={680}><Board /></Device>; }
```

## Reorder list (`reorder-list`)

A list people put in order by hand. The list is one block cut into rows. Lift one out and the others close the gap around your hand. On a phone: Press and hold anywhere on a row to lift it. The others step aside, and the list scrolls when you reach an edge.

Do: Queues, priorities, stops on a trip, home screens. Save the order when `onItemsChange` runs.
Avoid: Lists sorted by date or name. Let people change the sort instead.

**ReorderList** A list people put in order by hand. Press and hold to lift a row, or use the handle, or the keyboard.
- `items`: `T[]`
- `onItemsChange`: `(items: T[]) => void`
- `getKey`: `(item: T) => string \| number`
- `getLabel?`: `(item: T) => string`. Name of a row for screen readers. Uses the key if left out.
- `lift?`: `'row' \| 'grip'`, default `'row'`. `row` lifts on press and hold anywhere. `grip` only from the handle.
- `grip?`: `boolean`, default `true`. Hide the handle. Keyboards still reach it.
- `disabled?`: `boolean`
- `children`: `(item: T, state: { index: number; lifted: boolean }) => React.ReactNode`. Draws one row.

```tsx
const STOPS = [{ id: 'a', n: 'Trondheim', d: '2 nights', img: 'lake' }, { id: 'b', n: 'Lofoten', d: '4 nights, cabin', img: 'dunes' }, { id: 'c', n: 'Tromsø', d: '3 nights, northern lights', img: 'stars' }, { id: 'd', n: 'Alta', d: '1 night', img: 'lights' }, { id: 'e', n: 'Nordkapp', d: 'Day trip', img: 'cactus' }];
export function TripStops() {
  const [list, set] = React.useState(STOPS);
  return <ReorderList style={{ maxWidth: 440 }} aria-label="Stops" items={list} onItemsChange={set} getKey={x => x.id} getLabel={x => x.n}>{(x, { index }) => <div style={{ display: 'flex', alignItems: 'center', gap: 14 }}><img src={`./photos/${x.img}.jpg`} alt="" draggable={false} style={{ width: 52, height: 52, objectFit: 'cover', borderRadius: 'var(--sz-r-in)' }} /><div style={{ flex: 1, minWidth: 0 }}><Text weight="medium">{x.n}</Text><Text size="sm" ink={2}>{x.d}</Text></div><Text num size="sm" ink={3}>{index + 1}</Text></div>}</ReorderList>;
}
```

## Report and block (`report-block`)

Lets people report something, block someone, or both, and shows what happens after. The bad thing is covered the moment you name it.. On a phone: One tap to say what is wrong, one to send. Fits a sheet over the post.

Do: Every app where people can post or write to each other, and every app that shows answers from an AI. Promise only times you can keep. The three steps are yours to write. Give the number to call when someone may be in danger.
Avoid: Asking for a long explanation. Telling the other person who reported them.

**ReportBlock** Report something, block someone, or both. The thing is covered at once, and what happens next is on the page before anything is sent.
- `about`: `ReportAbout`
- `reasons?`: `ReportReason[]`, default `REPORT_REASONS`
- `next?`: `ReportNext[]`. What happens after sending, in order. People see it before they send. Promise only what you do.
- `onReport`: `(report: ReportSent) => void \| Promise<void>`
- `onBlock?`: `(blocked: boolean) => void \| Promise<void>`
- `onDone?`: `() => void`
- `help?`: `React.ReactNode`. Shown for an urgent reason: who to call right now.
- `contact?`: `{ label: string; href: string }`

```tsx
const wait = () => new Promise<void>(r => setTimeout(r, 700));
export function APost() {
  return <ReportBlock about={{ kind: 'post', by: 'Bogdan Ilić', when: '14 min', text: 'Everyone who voted against the new skate ramp should be ashamed. I know where most of you live, so think again before Thursday.' }} onReport={wait} onBlock={wait} onDone={() => {}} contact={{ label: 'Write to the safety team', href: '#contact' }}
    help={<>If someone is in danger now, do not wait for us. Call <a href="tel:112">112</a>.</>} />;
}
```

## Row actions (`row-actions`)

What else a row can do, reached the way your product chose. Swipe, three dots, buttons or press and hold: the same actions, one setting.. On a phone: A swipe by default. Every way also works without a gesture.

Do: Two or three actions. The first one matters most.
Avoid: Hiding the main action of the row in here.

**RowActions** What else a row can do, reached the way your product likes: a swipe, three dots, buttons in sight, or press and hold.
- `actions`: `SwipeAction[]`. Two or three at most. The first one matters most.
- `label`: `string`. Names the row for screen readers: "Ines Duarte".
- `children`: `React.ReactNode`
- `way?`: `'swipe' \| 'more' \| 'show' \| 'hold'`. Use this mechanism here, whatever the product chose: swipe, more, show or hold.
- `className?`: `string`

```tsx
const ACTS = [{ label: 'Archive', icon: <Archive />, tone: 'accent' as const, onSelect: () => {} }, { label: 'Later', icon: <Clock />, onSelect: () => {} }, { label: 'Delete', icon: <Trash2 />, tone: 'bad' as const, onSelect: () => {} }];
const Row = ({ who, what }: { who: string; what: string }) => <div style={{ padding: '14px 16px' }}><b style={{ fontWeight: 600 }}>{who}</b><div style={{ color: 'var(--sz-ink-2)', fontSize: 'var(--sz-t-sm)' }}>{what}</div></div>;
export function FollowsTheProduct() { return <RowActionsList style={{ maxWidth: 420 }}><RowActions label="Ines Duarte" actions={ACTS}><Row who="Ines Duarte" what="The proofs are ready to look at" /></RowActions></RowActionsList>; }
```

## Slide to confirm (`slide-to-confirm`)

A press nobody makes by accident. Slide it to the end to do it. The track is missing a piece at the end, and you are holding it. What it is made of decides how it slides and what it leaves behind: ink, a stem with leaves, a thread, teeth. On a phone: The bar follows the thumb and springs back if you let go early. Tapping twice works too.

Do: Paying, sending money, unlocking, starting a ride. Put the amount or the name in the label.
Avoid: Everyday actions. It should feel rare.

**SlideToConfirm** For things that must not happen by accident. Slide it, or press twice.
- `label`: `string`. What sliding does: "Slide to pay €48.20".
- `onConfirm`: `() => Promise<unknown> \| void`. Runs at the end of the track. Return a promise to show progress until it settles.
- `busyLabel?`: `string`, default `'One moment'`
- `doneLabel?`: `string`, default `'Done'`
- `failedLabel?`: `string`, default `'That did not work. Try again'`
- `againLabel?`: `string`, default `'Press again to confirm'`
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'accent'`
- `icon?`: `React.ReactNode`
- `disabled?`: `boolean`
- `resetAfter?`: `number`. Go back to the start this many milliseconds after success.

```tsx
const later = (ms: number, fail?: boolean) => new Promise<void>((ok, no) => setTimeout(() => (fail ? no(new Error('declined')) : ok()), ms));
export function Pay() {
  const [n, again] = React.useState(0);
  return (
    <Card style={{ maxWidth: 400 }}>
      <div style={{ display: 'flex', alignItems: 'baseline', gap: 12 }}><div style={{ flex: 1 }}><Text size="sm" ink={2}>To Matkroken Bergen</Text><Heading level={3} size="2xl" className="sz-num">€48.20</Heading></div><Button size="sm" variant="ghost" onClick={() => again(x => x + 1)}>Reset</Button></div>
      <SlideToConfirm key={n} label="Slide to pay €48.20" busyLabel="Paying" doneLabel="Paid at 14:06" onConfirm={() => later(1500)} />
    </Card>
  );
}
```

## Swipe deck (`swipe-deck`)

One card at a time. Throw it left, right or up to decide. The button for what you are about to do swells while you drag, so you never guess. On a phone: The card follows the thumb and leaves at the speed you throw it. Hold it low and it tilts the other way, like real paper.

Do: Quick yes or no choices, one after another. Keep the buttons. They teach the gesture and work for everyone.
Avoid: Choices that need comparing side by side. Decisions that cannot be undone.

**SwipeDeck** Cards you throw to one side to decide. Every throw can be undone, even while the card is still flying.
- `items`: `T[]`
- `getKey`: `(item: T) => string \| number`
- `getLabel?`: `(item: T) => string`
- `choices?`: `Partial<Record<SwipeDirection, SwipeChoice>>`, default `CHOICES`. What each direction means. Leave one out to turn it off.
- `onSwipe?`: `(item: T, direction: SwipeDirection) => void`
- `onUndo?`: `(item: T, direction: SwipeDirection) => void`
- `empty?`: `React.ReactNode`. Shown when every card is gone.
- `buttons?`: `boolean`, default `true`. Round buttons that do the same as the gestures.
- `actions?`: `React.RefObject<SwipeDeckActions \| null>`. Throw or take back a card from your own code.
- `children`: `(item: T) => React.ReactNode`

```tsx
const HOMES = [{ id: 1, img: 'room', n: 'Rua das Flores 41', p: '€1,150', w: 'Porto, Ribeira', t: ['62 m²', '1 bedroom', 'From 15 Jan'] }, { id: 2, img: 'chair', n: 'Studio above the bindery', p: '€890', w: 'Porto, Bonfim', t: ['38 m²', 'Furnished', 'From now'] }, { id: 3, img: 'cactus', n: 'Top floor with a terrace', p: '€1,320', w: 'Porto, Cedofeita', t: ['71 m²', '2 bedrooms', 'Cats welcome'] }, { id: 4, img: 'coffee', n: 'Two rooms over a cafe', p: '€1,040', w: 'Porto, Foz', t: ['55 m²', '1 bedroom', 'Sea in 6 min'] }];
export function Homes() {
  const deck = React.useRef<SwipeDeckActions>(null);
  return (
    <SwipeDeck actions={deck} style={{ maxWidth: 360, marginInline: 'auto' }} items={HOMES} getKey={h => h.id} getLabel={h => h.n} empty={<div style={{ display: 'grid', gap: 10, justifyItems: 'center' }}><Heading level={3} size="md">That was all of them</Heading><Text size="sm">New homes in Porto arrive most mornings.</Text><Button variant="soft" onClick={() => deck.current?.undo()}>Bring back the last one</Button></div>}>
      {h => <div style={{ height: '100%', display: 'flex', flexDirection: 'column' }}><img src={`./photos/${h.img}.jpg`} alt={h.n} draggable={false} style={{ flex: 1, minHeight: 0, width: '100%', objectFit: 'cover' }} /><div style={{ padding: '16px 20px 20px', display: 'grid', gap: 10 }}><div style={{ display: 'flex', gap: 12, alignItems: 'baseline' }}><Heading level={3} size="lg" style={{ flex: 1 }}>{h.n}</Heading><Text num weight="strong">{h.p}</Text></div><Text size="sm" ink={2} style={{ display: 'flex', alignItems: 'center', gap: 5 }}><MapPin />{h.w}</Text><div style={{ display: 'flex', gap: 6, flexWrap: 'wrap' }}>{h.t.map(t => <Badge key={t}>{t}</Badge>)}</div></div></div>}
    </SwipeDeck>
  );
}
```

## Swipe row (`swipe-row`)

A row with quick actions behind it. Swipe to see them, swipe all the way to run the first one. The row is cut where your finger is. Keep pulling and the first action takes over the whole cut. On a phone: Follows the thumb. Press and hold opens the same actions as a menu. On a computer the menu appears on hover and right click, and two fingers on a trackpad work too.

Do: Put the action people use most at the edge. Set `removes` when the row should leave the list, and offer Undo.
Avoid: More than three actions on one side. Hiding the only way to do something behind a swipe.

**SwipeRow** A row with actions behind it. Drag to show them, keep going to run the one at the edge. The same actions are in a menu.
- `start?`: `SwipeAction[]`, default `NONE`. Actions at the reading start. The first one sits at the edge, and a full swipe runs it.
- `end?`: `SwipeAction[]`, default `NONE`. Actions at the end. The first one sits at the edge, and a full swipe runs it.
- `full?`: `boolean`, default `true`. Swiping all the way runs the edge action.
- `label?`: `string`. Names the row for screen readers: "Actions for Ines Duarte".
- `onReveal?`: `(side: 'start' \| 'end' \| null) => void`. Which side is showing.
- `disabled?`: `boolean`

## Wallet (`wallet-card`)

A pile of cards that opens, and brings the one you touch to the front. Pull the pile and it opens. Every card is one block, cut in its own way. On a phone: Pull down to spread the pile, touch a card to use it, pull it down to put it back. All of it follows your thumb.

Do: Payment cards, passes, memberships, gift cards. Give `detail` what people need right then: a code, the last payments.
Avoid: More than eight. Use a list with search.

**Wallet** Cards in a pile. Pull the pile and it opens, touch one and it comes to the front, pull it down to put it back.
- `cards`: `WalletCardItem[]`
- `value?`: `string \| number \| null`
- `defaultValue?`: `string \| number \| null`, default `null`
- `onValueChange?`: `(id: string \| number \| null) => void`
- `open?`: `boolean`. Spread out so every name can be read. Closed, it is a small pile.
- `defaultOpen?`: `boolean`, default `true`
- `onOpenChange?`: `(open: boolean) => void`
- `detail?`: `(card: WalletCardItem) => React.ReactNode`
- `label?`: `string`, default `'Cards'`

```tsx
const CARDS: WalletCardItem[] = [
  { id: 'gym', name: 'Halle 9 Climbing', note: 'Until 31 Mar', line: 'Ines Duarte', mark: <Dumbbell size={24} />, color: 'var(--sz-c5)' },
  { id: 'train', name: 'Nordbahn 50', note: '−50%', line: 'Second class', mark: <TrainFront size={24} />, color: 'var(--sz-c3)' },
  { id: 'cafe', name: 'Kaffebar Nord', note: '8 of 10', line: 'Two more and one is free', mark: <Coffee size={24} />, color: 'var(--sz-c2)' },
  { id: 'joint', name: 'Home account', note: '€1,204.18', line: '•••• 7730', mark: <Nfc size={26} />, color: 'var(--sz-c4)' },
  { id: 'main', name: 'Everyday', note: '€318.40', line: '•••• 4021', mark: <Nfc size={26} />, color: 'var(--sz-c1)' },
];
const detail = (c: WalletCardItem) => PAID[c.id] ? <div style={{ display: 'grid', gap: 2 }}>{PAID[c.id]!.map(([a, b]) => <div key={a} style={{ display: 'flex', justifyContent: 'space-between', padding: '11px 4px', borderBottom: '1px solid var(--sz-line)' }}><Text>{a}</Text><Text num weight="medium">{b}</Text></div>)}</div> : <div style={{ display: 'flex', gap: 18, alignItems: 'center' }}><div style={{ width: 132, flex: 'none', background: 'white', padding: 10, borderRadius: 'var(--sz-r)' }}><TicketCode value={`PASS-${c.id}-2612`} label={`Code for ${c.name}`} /></div><div><Heading level={3} size="md">Hold this to the reader</Heading><Text ink={2} size="sm" style={{ marginTop: 4 }}>{c.line}</Text></div></div>;
export function OnAPhone() { return <Device height={720}><div style={{ padding: '4px 16px 40px', minHeight: '100%' }}><Heading size="2xl" style={{ marginBottom: 18 }}>Wallet</Heading><Wallet cards={CARDS} detail={detail} /></div></Device>; }
```
