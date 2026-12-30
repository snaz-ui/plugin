# For teams and work

## Flow Builder (`flow-builder`)

Build an automation by filling in sentences. Then roll a bead through it and see what happens. One strip you read like a sentence. A choice cuts it lengthwise into lanes.. On a phone: The same strip. The open lane takes the width and the other waits as a sliver at the side, one tap away.

Do: Write each kind of step as a full sentence with two or three blanks. Give `onTry`, so people can see it work before it is real. Give blanks a sensible `start`, so most steps are ready at once.
Avoid: Flows that jump back to an earlier step. More than three lanes in one choice.

**FlowBuilder** One strip, read from top to bottom like a sentence. A choice cuts it lengthwise into lanes. A gap opens to take a new step.
- `steps?`: `FlowStep[]`
- `defaultSteps?`: `FlowStep[]`, default `[]`
- `onStepsChange?`: `(steps: FlowStep[]) => void`
- `kinds`: `FlowKind[]`. Every kind of step people can add.
- `label`: `string`. What the flow does. Read by screen readers.
- `onTry?`: `(step: FlowStep) => FlowOutcome \| void \| Promise<FlowOutcome \| void>`. Runs one step of a try with real or made-up data. Leave it out and there is no "Try it".
- `actions?`: `React.ReactNode`. Goes to the right of "Try it", such as a switch that turns the flow on.
- `readOnly?`: `boolean`
- `locale?`: `string`
- `words?`: `Partial<FlowWords>`

## Gantt (`gantt`)

A plan you take hold of: drag, stretch and link, and see at once when everything is ready. Links are ropes. Loose while there is time to spare, tight when there is not, and then one task pulls the next along.. On a phone: Names stand over their bars and stay in view. Hold a bar to drag it, or tap it and use the plus and minus buttons.

Do: Give a `deadline`, so people see how many days are left over. Link only what truly has to wait. Everything in colour decides the end. Use `group` for rooms, teams or phases.
Avoid: Plans of less than five tasks. Use a list with `look="rail"`. Hours and minutes. Use a schedule.

**Gantt** A plan you can take hold of. Links are ropes: loose while there is time to spare, tight when there is none, and then one task pulls the next along.
- `tasks?`: `GanttTask[]`
- `defaultTasks?`: `GanttTask[]`, default `[]`
- `onTasksChange?`: `(tasks: GanttTask[]) => void`
- `label`: `string`. What the plan is for. Read by screen readers.
- `defaultScale?`: `'days' \| 'weeks' \| 'months'`, default `'days'`
- `deadline?`: `{ date: PlanDate; label: string }`. The day everything has to be ready for.
- `today?`: `PlanDate`. The day it is now.
- `weekends?`: `boolean`. Set when people also work on Saturdays and Sundays.
- `readOnly?`: `boolean`. Nobody can change anything, only look.
- `onOpen?`: `(task: GanttTask) => void`
- `height?`: `number \| string`
- `locale?`: `string`
- `empty?`: `React.ReactNode`. Shown when there are no tasks.
- `words?`: `Partial<GanttWords>`

```tsx
const SHOW: GanttTask[] = [
  { id: 'dark', name: 'Paint the hall black', group: 'Hall', start: '2027-01-04', end: '2027-01-06', who: 'Tomas Berg', done: 1 },
  { id: 'rig', name: 'Hang the ceiling frame', group: 'Hall', start: '2027-01-07', end: '2027-01-12', who: 'Kwame Mensah', done: 0.4, after: ['dark'] },
  { id: 'power', name: 'Run power to the frame', group: 'Hall', start: '2027-01-13', end: '2027-01-14', who: 'Kwame Mensah', after: ['rig'] },
  { id: 'glass', name: 'Blow 214 glass drops', group: 'Work', start: '2027-01-04', end: '2027-01-13', who: 'Ines Duarte', done: 0.55 },
  { id: 'ship', name: 'Glass arrives', group: 'Work', start: '2027-01-18', end: '2027-01-18', point: true, after: ['glass'] },
  { id: 'hang', name: 'Hang the drops', group: 'Work', start: '2027-01-19', end: '2027-01-22', who: 'Ines Duarte', after: ['power', 'ship'] },
  { id: 'light', name: 'Set the light', group: 'Work', start: '2027-01-25', end: '2027-01-26', who: 'Yuki Tanaka', after: ['hang'] },
  { id: 'text', name: 'Write the wall text', group: 'Visitors', start: '2027-01-11', end: '2027-01-14', who: 'Salma Haddad' },
  { id: 'print', name: 'Print the wall text', group: 'Visitors', start: '2027-01-20', end: '2027-01-22', who: 'Salma Haddad', after: ['text'] },
  { id: 'open', name: 'First visitors, by invitation', group: 'Visitors', start: '2027-01-27', end: '2027-01-27', who: 'Asha Rai', after: ['light', 'print'] },
];
export function Exhibition() { return <Gantt label="Winter light, hall 3" defaultTasks={SHOW} deadline={{ date: '2027-01-29', label: 'Opening night' }} today="2027-01-08" locale="en-GB" />; }
```

## Org Switch (`org-switch`)

Goes from one company, team or shop to another, and says where something new is waiting. A deck of cards. The one you are in lies in front.. On a phone: The deck opens as a sheet from the bottom.

Do: Top of a side bar, above everything that belongs to the company. Give `unread`, so people know why they would switch.
Avoid: Switching between two views of the same thing. Use `segmented`.

**OrgSwitch** Goes from one company, team or shop to another. They are a deck of cards: the one you are in lies in front.
- `orgs`: `Org[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(id: string, org: Org) => void`
- `onCreate?`: `() => void`. Shows "Start a new one" under the cards.
- `compact?`: `boolean`. Only the logo, for a folded side bar.
- `words?`: `Partial<OrgWords>`
- `side?`: `'top' \| 'bottom' \| 'right'`, default `'bottom'`

```tsx
const ORGS: Org[] = [{ id: 'oak', name: 'Oakline Joinery', about: 'Your own shop, 14 people' }, { id: 'hall', name: 'Hall 3', about: 'Guest until March', unread: 4 }, { id: 'nord', name: 'Nordlys Lighting', about: '62 people', unread: 1 }, { id: 'tin', name: 'Tin Roof Studio', about: '5 people' }];
export function Deck() { return <OrgSwitch orgs={ORGS} onCreate={() => {}} />; }
```

## Permission Grid (`permission-grid`)

Who may do what. Press a cell to raise it, drag to copy it, and read the result as a sentence. The higher a cell is filled, the more somebody can do.. On a phone: One role at a time. Every row has steps to climb, each a full finger wide.

Do: Three or four levels that each hold all of the ones below. Set `care` where the highest level can do harm. Lock the owner, so nobody can shut themselves out.
Avoid: Rights that do not build on each other. Use checkboxes.

**PermissionGrid** Who may do what. The higher a cell is filled, the more somebody can do, so a role is a skyline you compare at a glance.
- `roles`: `PermissionRole[]`
- `things`: `PermissionThing[]`
- `levels?`: `PermissionLevel[]`, default `LEVELS`. From nothing to everything.
- `value?`: `PermissionValue`. `{ role: { thing: level } }`. A level is its place in `levels`.
- `defaultValue?`: `PermissionValue`, default `{}`
- `onValueChange?`: `(value: PermissionValue) => void`
- `onSave?`: `(value: PermissionValue, changes: PermissionChange[]) => void \| Promise<void>`. Shows a bar with what changed and a button to save it.
- `label`: `string`
- `readOnly?`: `boolean`
- `words?`: `Partial<PermissionWords>`

```tsx
const ROLES = [{ id: 'owner', name: 'Owner', about: 'Marta', locked: true }, { id: 'manager', name: 'Manager', about: '3 people' }, { id: 'kitchen', name: 'Kitchen', about: '9 people' }, { id: 'floor', name: 'Floor', about: '14 people' }];
const THINGS = [{ id: 'orders', name: 'Orders', group: 'Every day' }, { id: 'menu', name: 'The menu', about: 'Dishes and prices', group: 'Every day' }, { id: 'tables', name: 'Bookings', group: 'Every day' }, { id: 'hours', name: 'Working hours', group: 'The team' }, { id: 'pay', name: 'Pay', about: 'Wages and tips', group: 'The team', care: 'This includes what everybody earns.' }, { id: 'money', name: 'The bank account', group: 'The team', care: 'This includes sending money.' }];
const START = { owner: { orders: 3, menu: 3, tables: 3, hours: 3, pay: 3, money: 3 }, manager: { orders: 3, menu: 2, tables: 3, hours: 2, pay: 1 }, kitchen: { orders: 2, menu: 1, hours: 1 }, floor: { orders: 2, menu: 1, tables: 2, hours: 1 } };
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function Restaurant() { return <PermissionGrid label="What each role can do" roles={ROLES} things={THINGS} defaultValue={START} onSave={() => wait(900)} />; }
```

## Usage Bill (`usage-bill`)

What it costs so far, where it is heading, and a limit you pull to the right height. The bill climbs like stairs. Pull the limit and read the day you reach it.. On a phone: The limit is a full finger tall to take hold of, and the choice of what happens then stands right above it.

Do: Anything people pay for by use: messages, storage, energy, phone data. Set `step` to an amount people think in.
Avoid: A bill that is always the same. Show one figure.

**UsageBill** What it costs so far, day by day like stairs, and where it is heading. Pull the limit up or down and read the day you will reach it.
- `lines`: `UsageLine[]`
- `start`: `string \| Date`
- `days`: `number`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `limit?`: `number`. The most it may cost. Leave it out and there is no line.
- `defaultLimit?`: `number`
- `onLimitChange?`: `(limit: number) => void`
- `step?`: `number`, default `5`
- `then?`: `'tell' \| 'stop'`. What happens at the limit. Shown as a choice when you listen for it.
- `defaultThen?`: `'tell' \| 'stop'`, default `'tell'`
- `onThenChange?`: `(then: 'tell' \| 'stop') => void`
- `label`: `string`
- `words?`: `Partial<UsageWords>`

```tsx
const LINES: UsageLine[] = [{ id: 'plan', name: 'Team plan', about: '14 people', fixed: 28 }, { id: 'mail', name: 'Emails', about: '31,200 of 40,000 included', daily: wave(17, 0.9, 0.4, 1) }, { id: 'ai', name: 'Answers written by AI', about: '4,180 answers', daily: wave(17, 2.8, 1.1, 0).map((v, i) => i > 9 ? v + 1.6 : v) }, { id: 'store', name: 'Pictures and files', about: '212 GB', daily: wave(17, 0.55, 0.05, 2) }];
export function Month() { return <UsageBill label="December" lines={LINES} start="2026-12-01" days={31} defaultLimit={120} locale="en-GB" />; }
```

## Work queue (`work-queue`)

One thing at a time at full size, for work that comes in piles: messages, letters, sentences, things an AI did. The next one already shows its edge, and what you decided stands in a strip you can walk back through.. On a phone: The buttons stand at the height of the thumb and the keys are gone. Drag the strip to the side to walk back through what you did.

Do: Support, applications, mail, translation, moderation, test results, returns. Checking what an AI did, one piece after the other, with an easy no. Set `due` for a promise. It comes forward by itself, but never while somebody is reading. Give the part a height, and long things scroll inside the sheet while the buttons stay where they are.
Avoid: Work where things have to be compared with each other. A list is better. Counting how fast somebody is. It says what is left, never how long you took. Asking "are you sure" on every step. Anything can be taken back.

**WorkQueue** One thing at a time at full size, the next one already showing its edge. Every decision has a key, and what you decided stands in a strip you can walk back through.
- `items`: `T[]`
- `decisions`: `WorkDecision[]`
- `children`: `(item: T) => React.ReactNode`. One thing at its full size. Also drawn below, so the next one is there before you decide.
- `name`: `(item: T) => string`
- `onDecide?`: `(item: T, decision: WorkDecision) => unknown`. Runs at once. Return a promise: when it fails, the thing comes back to the front and says so.
- `onUndo?`: `(item: T, decision: WorkDecision) => void`
- `onStop?`: `(left: T[]) => void`
- `soon?`: `number`, default `30`. Minutes before a promise runs out in which a thing jumps ahead.
- `page?`: `boolean`
- `keys?`: `Partial<WorkQueueKeys>`
- `hideLeft?`: `boolean`. Leave the number of open things out.
- `locale?`: `string`
- `words?`: `Partial<WorkQueueWords>`
