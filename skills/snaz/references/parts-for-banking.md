# For banking

## Bank card (`bank-card`)

A bank card people can turn, read and freeze. Freezing slides the chip out of the card. Every finish draws its own face. On a phone: Turn it with a finger, as fast as you like. It always lands on a side.

Do: Banking, gift cards, membership and fuel cards. Pass onReveal: the number is fetched only when somebody asks, and hidden again after 30 seconds.
Avoid: Collecting a card number. Use the card field. Logos of card networks: they have rules of their own.

**BankCard** A bank card you can turn with a finger. Every finish draws its own face. Freezing takes the chip out of it.
- `bank`: `string`. Name of the bank.
- `holder`: `string`
- `last4`: `string`
- `kind?`: `string`, default `'Debit'`
- `color?`: `string`
- `face?`: `string`
- `art?`: `React.ReactNode`
- `side?`: `'front' \| 'back'`
- `defaultSide?`: `'front' \| 'back'`, default `'front'`
- `onSideChange?`: `(side: 'front' \| 'back') => void`
- `frozen?`: `boolean`
- `defaultFrozen?`: `boolean`, default `false`
- `onFrozenChange?`: `(frozen: boolean) => void \| Promise<unknown>`
- `onReveal?`: `() => Promise<BankCardSecrets>`. Fetches the number when someone asks for it. Nothing secret is on the page before that. Check who is asking first.
- `hideAfter?`: `number`, default `30`
- `controls?`: `boolean`. Buttons under the card.
- `words?`: `BankCardWords`
- `still?`: `boolean`

**BankCardFace** Only the drawing, for lists and for choosing a card.
- `seed`: `string`
- `color?`: `string`
- `face?`: `string`

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function Ferrow() { return <div style={{ display: 'grid', justifyItems: 'center', paddingBlock: 8 }}><BankCard bank="Ferrow" holder="Noor Haddad" last4="4021" controls onFrozenChange={() => wait(500)} onReveal={async () => { await wait(700); return { number: '5555 0186 7730 4021', expires: '09/29', code: '318' }; }} /></div>; }
```

## Card controls (`card-controls`)

Where, how much and when a card may pay. The card stands in a pocket: how far it is pulled out is how much it may spend, and pushed all the way in it is frozen. On a phone: Pull the card up or down. The studs and the two ends of the stitches are 44 px and more.

Do: The settings of one card: your own, a child's, one for a team. Return a promise from `onRulesChange`. The card goes back when it was not saved.
Avoid: Rules for many cards at once. Use a table.

**CardControls** A card in its pocket. How far it stands out is how much it may spend, pushed all the way in it is frozen, the studs say where it may pay and the stitches when. Anything stricter counts at once. Anything looser asks first.
- `bank`: `string`
- `last4`: `string`
- `color?`: `string`
- `currency`: `string`
- `locale?`: `string`, default `'en'`
- `spent?`: `number`, default `0`
- `max?`: `number`, default `1000`
- `step?`: `number`
- `rules?`: `CardRules`
- `defaultRules?`: `CardRules`
- `onRulesChange?`: `(rules: CardRules, before: CardRules) => Promise<unknown> \| void`
- `places?`: `readonly CardPlace[]`, default `PLACES`. Ways to pay that can be closed, four or five.
- `words?`: `Partial<CardControlsWords>`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), box = { maxWidth: 440, marginInline: 'auto' } as const;
export function OneCard() { return <Card style={box}><CardControls bank="Kasse Nord" last4="4021" currency="EUR" spent={212.4} max={1000} defaultRules={{ limit: 600, places: ['shops', 'online', 'cash'], from: 7, to: 23 }} onRulesChange={() => wait(700)} /></Card>; }
```

## Goal jar (`goal-jar`)

Save for one thing, in the shape of that thing. Pull the next layer thicker and the ready date comes closer. On a phone: Pull the handle up or down. The date changes while you hold it.

Do: Savings goals, alone or together. Pass your own path as the shape: a guitar, a bike, a wedding cake.
Avoid: Progress that nobody can change. Use a progress bar.

**GoalJar** Saving for one thing. Every deposit is a layer, poured into the shape of what it is for. Pull the next layer thicker and the date comes closer.
- `name`: `string`. What it is for: "A week in Lisbon".
- `goal`: `number`
- `deposits`: `readonly GoalDeposit[]`
- `shape?`: `GoalShape \| (string & {})`, default `'jar'`
- `monthly?`: `number`. What goes in every month from now on.
- `defaultMonthly?`: `number`, default `0`
- `onMonthlyChange?`: `(value: number) => void`
- `step?`: `number`, default `10`
- `by?`: `string`
- `from?`: `string`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`, default `'en'`
- `children?`: `React.ReactNode`

```tsx
const d = (label: string, value: number, who?: string): GoalDeposit => ({ id: `${label}${who ?? ''}`, label, value, who }), lisbon = [d('August', 80), d('September', 120), d('October', 60), d('November', 140), d('December', 110)];
export function Lisbon() { const [parts, add] = React.useState(lisbon); return <Card style={{ maxWidth: 600, marginInline: 'auto' }}><GoalJar name="A week in Lisbon" shape="case" goal={1400} deposits={parts} defaultMonthly={110} from="2026-12" by="2027-06"><Button size="sm" onClick={() => add(p => [...p, d(`Extra ${p.length}`, 50)])}>Add €50 now</Button></GoalJar></Card>; }
```

## Look twice (`look-twice`)

Lays an account number, an address or a name on the one you know, before money or a password goes there. What does not fit drops out of the line, and you put your thumb on the gap.. On a phone: The line breaks into rows of twelve, all as large as each other, so the middle is as easy to read as the ends. Hold a dropped piece and it goes back up to show that it does not fit.

Do: Before the first payment to a new number, and whenever a number changed since last time. After pasting a wallet address: give `known` every address you sent to before. When a page asks for a password and its address is nearly the one you saved. `unchecked` when the bank could not check a name. That is not the same as a name that does not fit.
Avoid: Giving `known` addresses that only turned up in a history. Fakes are put there on purpose. Taking it as proof. It shows what is different, not who is honest. Every payment to somebody you pay each month. When nothing changed, nothing has to be pressed.

**LookTwice** Lays the line you are about to use on the one you know. What differs drops out, and you put your thumb on the gap to say you saw it.
- `value`: `string`. What is about to be used, exactly as it came.
- `known?`: `string \| LookTwiceKnown \| (string \| LookTwiceKnown)[]`, default `[]`. The one you know, or all you ever used: then the nearest one is taken.
- `kind?`: `'text' \| 'name' \| 'account' \| 'crypto' \| 'web'`, default `'account'`. It decides what counts. In an account number spaces mean nothing, in a Bitcoin address a capital does.
- `onSeen?`: `(value: string) => void`. All gaps were pressed, or there were none to press and the person went on. Gets the value that was on the screen.
- `onUse?`: `(value: string) => unknown`. Adds the button that goes on. It stays closed until every gap was pressed. Return a promise and it waits.
- `onKeep?`: `(known: string) => void`. Adds the safe way out: take the one you know instead.
- `unchecked?`: `boolean`. The bank could not check the name. That is not the same as a name that does not fit.
- `locale?`: `string`
- `words?`: `Partial<LookTwiceWords>`

```tsx
const box = { maxWidth: 900, margin: '0 auto' };
const KNOWN = '0x71C7656EC7ab88b098defB751B7401B5f6d8976F';
export function PastedAddress() {
  const [now, set] = React.useState('0x71C7a93fE02b5D19c04eA6618B3dF20754bE976F'), [sent, done] = React.useState('');
  return <div style={box}>{sent ? <div style={{ display: 'grid', gap: 12, justifyItems: 'start' }}><p style={{ margin: 0 }}>{sent === KNOWN ? 'You go on with the address you know.' : 'You go on with the new address.'}</p><Button variant="link" onClick={() => { done(''); set('0x71C7a93fE02b5D19c04eA6618B3dF20754bE976F'); }}>Look again</Button></div>
    : <LookTwice kind="crypto" value={now} known={[{ value: KNOWN, name: 'Tomás Oyarzún', note: 'you sent to this address on 9 December' }, { value: '0x9f2A41b06CDe7745F1aA8c3e0D2b96B7C5d418E3', name: 'Cold storage' }]} onUse={done} onKeep={done} />}</div>;
}
```

## Match sides (`match-sides`)

Two or three lists that have to agree: the bank and the books, slips and card, what was ordered and what came. Amounts stand face to face across a cut. Lines that belong together reach over it, touch, and leave as one piece.. On a phone: Both lists stay side by side, with the words under the amounts. Press a line, or push it sideways into its partner to join them.

Do: A bank statement against invoices. It knows one payment for several of them, a fee, and a few days in between. Slips against the company card, a till against its receipts. `count` with three sides for order, delivery and invoice. Give `reasons` if a rest may be booked. Without them only exact sums can be joined.
Avoid: Joining by yourself what is only a guess. Guesses have a dashed line here and wait for a person. Calling it finished when the difference is nought and lines are still open. The part does not either.

**MatchSides** Lists that have to agree, side by side. Press a line and its likely partners come beside it. Joined, they slide into one piece and leave. What is left over is the difference.
- `sides`: `MatchSide[]`. Two or three lists.
- `joined?`: `MatchJoin[]`
- `defaultJoined?`: `MatchJoin[]`, default `[]`
- `onJoinedChange?`: `(all: MatchJoin[]) => void`
- `currency?`: `string`. Money, matched by amount: "EUR".
- `count?`: `boolean`
- `fee?`: `{ share: number; fixed: number }`. A payment fee: at most this share, plus this much.
- `days?`: `number`, default `4`
- `reasons?`: `MatchReason[]`, default `[]`. What a rest can be booked as. Without any, only lines that fit exactly can be joined.
- `height?`: `number`, default `460`. Height of the table in pixels.
- `locale?`: `string`
- `words?`: `Partial<MatchSidesWords>`

## Money exchange (`money-exchange`)

Change one currency into another, and see where every cent goes. All your money is one string: pull one end, the other gives, and it comes out in another colour. On a phone: Pull either tag up or down with a thumb. The numbers can also be typed, from both sides.

Do: Travel money, paying abroad, wallets with more than one currency. Give `middle`, the rate between banks, and the cost that hides in the rate is said out loud. Type what should arrive, and what you pay is worked out, fee and all.
Avoid: Money that stays in one currency. Use Transfer.

**MoneyExchange** Two currencies on one string. All your money is the string: what comes over on one side is gone on the other, and it comes out in another colour, on another ruler.
- `from`: `string`. Three letters: "EUR".
- `to`: `string`
- `balance`: `number`
- `rate`: `ExchangeRate \| null`. Leave it empty while there is none.
- `lasts?`: `number`, default `60`
- `onRefresh?`: `() => Promise<unknown> \| void`
- `amount?`: `number \| null`. What you pay, in `from`.
- `defaultAmount?`: `number \| null`, default `null`
- `onAmountChange?`: `(amount: number \| null) => void`
- `fee?`: `(amount: number) => number`. Your fee for an amount, both in `from`.
- `onExchange?`: `(order: MoneyExchangeOrder) => Promise<unknown>`. Does it. Reject with `{ moved: false }` when nothing was changed, and with `{ moved: false, why: 'rate' }` when only the rate was gone. Anything else is shown as "we do not know yet". Without it, the part only calculates.
- `onTurn?`: `() => void`. Changes the two round.
- `onPick?`: `(side: 'from' \| 'to') => void`
- `locale?`: `string`, default `'en'`
- `words?`: `Partial<MoneyExchangeWords>`
- `height?`: `number`, default `330`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), box = { maxWidth: 440, marginInline: 'auto' } as const;
const useRate = (value: number, middle: number, source?: string, ago = 8000) => { const [r, set] = React.useState<ExchangeRate>(() => ({ value, middle, source, at: Date.now() - ago })); return [r, async () => { await wait(700); set({ value: +(value * (0.999 + Math.random() * 0.002)).toFixed(4), middle, source, at: Date.now() }); }] as const; };
export function EurosToDollars() { const [have, set] = React.useState(1240), [rate, renew] = useRate(1.0765, 1.0789, 'Kasse Nord'); return <Card style={box}><MoneyExchange from="EUR" to="USD" balance={have} defaultAmount={500} rate={rate} onRefresh={renew} fee={v => 1.2 + v * 0.0035} onExchange={async o => { await wait(1100); set(h => +(h - o.pay).toFixed(2)); }} /></Card>; }
```

## Month cut (`month-cut`)

A month of money as one block that gets smaller. Every payment is cut off the block on its day. What is still solid is yours. On a phone: Slide a finger along the month to see what was left on any day. Hold it on a slab to read the payment.

Do: Showing how much is left, and where the rest went. Any budget that runs out: hours, data, holiday days.
Avoid: Comparing categories exactly. Use a budget bar or a donut.

**MonthCut** A month of money as one solid block. Every payment is a slab cut from the top, on the day it was paid. What is still solid is yours.
- `income`: `number`. What came in, or what may be spent. The height of the whole block.
- `payments`: `readonly MonthPayment[]`
- `month`: `string`
- `today?`: `number`
- `format?`: `ChartFormat`
- `leftLabel?`: `string`, default `'left'`. Words after the big number.
- `overLabel?`: `string`, default `'over'`
- `perDay?`: `boolean`, default `true`
- `numberInside?`: `boolean`, default `true`
- `onPaymentSelect?`: `(p: MonthPayment) => void`
- `label?`: `string`. Name for screen readers when there is no title.
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `loading?`: `boolean`
- `height?`: `number`. Height of the plot in pixels.
- `action?`: `React.ReactNode`
- `locale?`: `string`, default `'en-US'`
- `empty?`: `React.ReactNode`
- `description?`: `React.ReactNode`

```tsx
const december = [p(1, 'Rent', 1180, 1), p(2, 'Groceries', 84.3, 3), p(3, 'Train pass', 63, 4), p(5, 'Electricity', 71.4, 5), p(6, 'Dinner with Ines', 52.8, 2), p(8, 'Groceries', 96.15, 3), p(10, 'Swimming', 38, 6), p(12, 'Presents', 212, 2), p(13, 'Coffee', 4.2, 2), p(15, 'Groceries', 78.9, 3), p(17, 'Phone', 19, 5), p(18, 'Cinema', 24, 2), p(20, 'Winter boots', 139, 4), p(22, 'Groceries', 142.6, 3), p(24, 'Wine and cheese', 61.75, 2), p(28, 'Insurance', 86, 5, true), p(30, 'Gym', 29, 6, true)];
export function December() { return <Card><MonthCut title="December" month="2026-12" today={26} income={2900} payments={december} format={eur} /></Card>; }
```

## Regulars (`regulars`)

Everything that is taken every month, on its day, with a way out. The month is a river: each payment branches off as wide as it is dear, and you can pull it back to see what would stay with you. On a phone: Pull a row back towards the river with a thumb, or press it to read about it.

Do: Subscriptions, rent, insurance and loans in one place. Give `was` when something got dearer, `freeUntil` for trials and `noticeBy` for contracts. People find out in time. Return a promise from `onStop`. It only says "stopped" when it is.
Avoid: Payments that come once. Use a list. Where the money went. Use Month cut.

**Regulars** The month as a river. What you earn comes in at the top, and everything that is taken regularly branches off on its day, as wide as it is dear. Pull a branch back and see what would stay with you. Only then can it be stopped.
- `items`: `readonly Regular[]`
- `income`: `Payday`
- `currency`: `string`
- `locale?`: `string`, default `'en'`
- `today?`: `Date \| string`, default `new Date()`
- `weekend?`: `'after' \| 'same' \| 'before'`, default `'after'`
- `onStop?`: `(item: Regular) => Promise<unknown>`. Stops it. It only counts as stopped once this has worked.
- `onResume?`: `(item: Regular) => Promise<unknown> \| void`
- `words?`: `Partial<RegularsWords>`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), box = { maxWidth: 500, marginInline: 'auto' } as const;
const MINE: Regular[] = [
  { id: 'rent', name: 'Rent, Storgata 14', amount: 890, day: 1, locked: 'your rent contract runs until June' }, { id: 'power', name: 'Nordlys Energy', amount: 74.6, day: 28, was: 61.2 }, { id: 'phone', name: 'Vika Mobile', amount: 24.9, day: 28 }, { id: 'film', name: 'Lumen Film', amount: 12.99, day: 5, freeUntil: '2027-01-08' }, { id: 'gym', name: 'Climbing hall', amount: 49, day: 3, noticeBy: '2026-12-31' },
  { id: 'kid', name: 'After-school music', amount: 118, day: 11 }, { id: 'loan', name: 'Bicycle loan', amount: 96.4, day: 15 }, { id: 'car', name: 'Car insurance', amount: 486, day: 1, every: 12, month: 3 }, { id: 'water', name: 'Water', amount: 87.5, day: 20, every: 3, month: 2 },
];
export function OneMonth() { return <Card style={box}><Regulars items={MINE} income={{ name: 'Kasse Nord', amount: 2410, day: 23 }} currency="EUR" today="2026-12-29" onStop={() => wait(900)} onResume={() => wait(500)} /></Card>; }
```

## Spend entry (`spend-entry`)

One payment: who it really was, where, and whether it was yours alone. The amount is a slab that you pull apart to split it, and the cryptic line from the bank is read out piece by piece. On a phone: Pull the amount sideways: every bit further, one more person.

Do: What opens when somebody presses a payment in a list. Give the pieces of the bank line a meaning. That is what people do not understand. Give `before`. Most payments that nobody knows are remembered again with it.
Avoid: Splitting a bill dish by dish. Use Split bill.

**SpendEntry** One payment: what the shop is really called, what the line on the statement means, and an amount that can be pulled apart.
- `payment`: `SpendPayment`
- `locale?`: `string`, default `'en'`
- `picture?`: `React.ReactNode`
- `children?`: `React.ReactNode`
- `parts?`: `number`. Between how many it is shared, you included.
- `defaultParts?`: `number`, default `1`
- `onPartsChange?`: `(parts: number) => void`
- `mostParts?`: `number`, default `8`
- `onAsk?`: `(shares: number[]) => Promise<unknown> \| void`
- `onDoubt?`: `(what: SpendDoubt) => Promise<unknown> \| void`. Sends the question to the bank.
- `words?`: `Partial<SpendEntryWords>`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), box = { maxWidth: 460, marginInline: 'auto' } as const;
export function Coffee() { return <Card style={box}><SpendEntry onAsk={() => wait(700)} onDoubt={() => wait(700)} payment={{ name: 'Kaffe Lykke, Storgata', amount: 42.44, currency: 'EUR', at: new Date(2026, 11, 26, 11, 42), state: 'waiting', how: 'Card 4021, held to the reader', address: 'Storgata 14, Oslo', line: [{ text: 'KORTPUNKT *', means: 'the card reader of the shop' }, { text: 'KAFFELYK', means: 'its name, cut off' }, { text: 'OSL', means: 'Oslo' }], abroad: { amount: 486, currency: 'NOK', rate: 11.62, fee: 0.62 }, before: { times: 6, last: new Date(2026, 11, 12) } }}><MapCard seed={14} height={150} zoom={2.2} center={[0.5, 0.34]} interactive={false} pins={[{ id: 1, at: [0.5, 0.33], label: 'Kaffe Lykke, Storgata' }]} label="Map of Storgata" /></SpendEntry></Card>; }
```

## Split bill (`split-bill`)

One bill, cut fairly between the people who had it. Every line is cut into pieces, one for each person who shared it. On a phone: Pick a person at the top, then tap what they had. Works with one thumb.

Do: Dinners, trips, flats and shared orders. It counts in whole cents, so the parts always add up to the bill.
Avoid: Company costs with tax rules.

**SplitBill** A bill between friends. Pick a person, then tap what they had. Each line is cut between the people on it.
- `items`: `readonly SplitBillItem[]`
- `people`: `readonly SplitBillPerson[]`
- `shares?`: `SplitBillShares`
- `defaultShares?`: `SplitBillShares`, default `{}`
- `onSharesChange?`: `(shares: SplitBillShares) => void`
- `tips?`: `readonly number[]`. Tip choices in percent. Leave it out for no tip.
- `tip?`: `number`
- `defaultTip?`: `number`, default `0`
- `onTipChange?`: `(percent: number) => void`
- `extra?`: `{ label: string; value: number }`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`, default `'en'`
- `onAsk?`: `(parts: SplitBillPart[]) => void \| Promise<unknown>`
- `onAddPerson?`: `() => void`

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
const people = [{ id: 'noor', name: 'Noor Haddad', you: true, color: 1 }, { id: 'ines', name: 'Ines Duarte', color: 2 }, { id: 'mo', name: 'Mo Farouk', color: 3 }, { id: 'elias', name: 'Elias Brandt', color: 4 }];
const dinner = [{ id: 'mezze', label: 'Mezze to share', value: 24 }, { id: 'lamb', label: 'Lamb shoulder', value: 26.5 }, { id: 'fish', label: 'Sea bream', value: 23.9 }, { id: 'pide', label: 'Pide', note: '2 x €12.50', value: 25 }, { id: 'wine', label: 'Bottle of red', value: 32 }, { id: 'tea', label: 'Mint tea', note: '3 x €3.20', value: 9.6 }];
export function Dinner() { return <Card style={{ maxWidth: 500, marginInline: 'auto' }}><SplitBill items={dinner} people={people} tips={[0, 5, 10, 15]} defaultTip={10} defaultShares={{ mezze: ['noor', 'ines', 'mo', 'elias'], lamb: ['mo'], fish: ['ines'], pide: ['noor', 'elias'], wine: ['ines', 'elias'] }} onAsk={() => wait(900)} /></Card>; }
```

## Transfer (`transfer`)

Send money to a person, and see it leave before it does. The amount is cut out of your balance in front of you. On a phone: Drag the cut, or type. The slide at the end stops accidents.

Do: Payments between people, and payouts. Reject with { moved: false } when you are sure that nothing was sent. The words change with it.
Avoid: Shop checkouts. Use a basket and a normal form.

**Transfer** Sending money. The amount is cut out of your balance in front of you, and the exact amount, fee and receiver stay in view until you slide.
- `balance`: `number`. What is in the account.
- `people`: `readonly TransferPerson[]`
- `person?`: `string`
- `defaultPerson?`: `string`
- `onPersonChange?`: `(id: string) => void`
- `amount?`: `number \| null`
- `defaultAmount?`: `number \| null`, default `null`
- `onAmountChange?`: `(amount: number \| null) => void`
- `fee?`: `(amount: number, person: TransferPerson) => number`. Cost of sending, in the same money.
- `arrives?`: `string \| ((amount: number, person: TransferPerson) => string)`
- `gets?`: `(amount: number, person: TransferPerson) => string`
- `rateNote?`: `string`
- `onSend`: `(order: TransferOrder) => Promise<unknown>`. Sends it. Reject with `{ moved: false }`, or an error with a 4xx `status`, when you are sure that nothing was sent. Anything else is shown as "we do not know yet".
- `onCheck?`: `() => void`
- `onDone?`: `() => void`
- `limit?`: `number`. The most that can go at once.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`, default `'en'`
- `children?`: `React.ReactNode`
- `step?`: `number`, default `5`

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
const people: TransferPerson[] = [{ id: 'ines', name: 'Ines Duarte', detail: 'PT50 •••• 0154', check: 'match' }, { id: 'elias', name: 'Elias Brandt', detail: 'DE89 •••• 3000', check: 'close', checkName: 'E. Brandt-Moser' }, { id: 'mo', name: 'Mo Farouk', detail: 'NL91 •••• 4300', check: 'match' }, { id: 'new', name: 'Halden Roofing', short: 'Halden Roofing', detail: 'GB29 •••• 6819', check: 'none' }];
export function ToAPerson() { const [has, setHas] = React.useState(1632.9); return <Card style={{ maxWidth: 480, marginInline: 'auto' }}><Transfer balance={has} people={people} defaultAmount={420} fee={(v, p) => p.id === 'new' ? 1.5 : 0} arrives="In a few seconds" onSend={async o => { await wait(1300); setHas(h => +(h - o.total).toFixed(2)); }}><Input placeholder="Message, if you like" aria-label="Message" /></Transfer></Card>; }
```
