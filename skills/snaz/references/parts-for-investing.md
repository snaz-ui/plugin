# For investing

## Holdings cut (`holdings-cut`)

What you own, as one block cut to size. A piece is as thick as what you paid and as long as what became of it; pull its end, and the line through the whole block shows what that would change. On a phone: Pull a piece sideways with a thumb. Press it to read about it. The page still scrolls up and down.

Do: The first screen of an investing app, a pension, a wallet of tokens. Give the time of the prices. It is always shown. Put buying and selling in the open piece, not on the block.
Avoid: Prices over time. Use Line chart. Things without a cost, such as accounts. Use Treemap.

**HoldingsCut** What you own, as one block. Every piece is as thick as what you paid for it and as long as what has become of it, so its size is what it is worth. Pull the end of a piece, and the line through the whole block moves with it: a lot for a thick one, hardly at all for a thin one.
- `holdings`: `readonly Holding[]`
- `currency`: `string`
- `locale?`: `string`, default `'en'`
- `asOf`: `number \| Date`
- `selected?`: `string \| null`. The one that is open.
- `defaultSelected?`: `string \| null`, default `null`
- `onSelect?`: `(id: string \| null) => void`
- `children?`: `(holding: Holding) => React.ReactNode`
- `turns?`: `Readonly<Record<string, number>>`. Price changes you are only thinking about: `{ nord: -0.3 }`.
- `defaultTurns?`: `Readonly<Record<string, number>>`, default `NONE`
- `onTurnsChange?`: `(turns: Readonly<Record<string, number>>) => void`
- `height?`: `number`, default `380`. Height of the block in pixels.
- `words?`: `Partial<HoldingsCutWords>`

```tsx
const FRI = Date.UTC(2026, 11, 24, 16, 30), OWNED: Holding[] = [
  { id: 'nord', name: 'Nordlys Shipping', shares: 118, price: 40.57, paid: 5710.2 }, { id: 'have', name: 'Havre Rail', shares: 64.25, price: 71.18, paid: 3480 }, { id: 'miel', name: 'Mielec Glassworks', shares: 210, price: 12.92, paid: 2650.5 },
  { id: 'tide', name: 'Tidewell Pumps', shares: 9.4137, price: 188.2, paid: 1500 }, { id: 'oslo', name: 'Oslofjord Bakeries', shares: 40, price: 11.05, paid: 390 }, { id: 'kiln', name: 'Kiln & Daughters', shares: 22, price: 9.4, paid: 260.75 }, { id: 'reed', name: 'Reedmace Paper', shares: 3.5, price: 61, paid: 201.1 },
], box = { maxWidth: 520, marginInline: 'auto' } as const;
export function OneBlock() { return <Card style={box}><HoldingsCut holdings={OWNED} currency="EUR" asOf={FRI} defaultTurns={{ nord: -0.3 }} /></Card>; }
```

## Order book (`order-book`)

Everyone who wants to buy and sell, as a shape you can read. Point at a price and it shows what going that deep would really cost. On a phone: Tap a price to measure to it. The numbers hold still while you do.

Do: Trading, auctions, tickets and any market with two sides. Pass take to show how deep an order cuts before it is sent.
Avoid: A history of prices. Use the candlestick chart.

**OrderBook** Everyone who wants to buy and to sell, as two solid shapes with a real gap between them. It holds still while you point at it.
- `bids`: `readonly OrderLevel[]`. People who want to buy, in any order.
- `asks`: `readonly OrderLevel[]`
- `label`: `string`
- `last?`: `number`
- `tick?`: `number`, default `0.01`. The smallest step in price.
- `groups?`: `readonly number[]`
- `group?`: `number`
- `defaultGroup?`: `number`
- `onGroupChange?`: `(tick: number) => void`
- `rows?`: `number`, default `8`
- `take?`: `{ side: OrderSide; size: number } \| null`. Shows how deep an order of this size would cut.
- `onPick?`: `(pick: OrderBookPick) => void`
- `every?`: `number`, default `250`
- `flipColors?`: `boolean`
- `priceFormat?`: `(n: number) => string`
- `sizeFormat?`: `(n: number) => string`
- `locale?`: `string`, default `'en'`
- `unit?`: `string`, default `''`
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`, default `'No orders right now'`

```tsx
export function Nordlys() { const b = useDemoBook(412.6, { tick: 0.2, size: 160 }), [p, set] = React.useState<OrderBookPick | null>(null); return <Card style={{ maxWidth: 500, marginInline: 'auto' }}><OrderBook label="Orders for Nordlys Energi" {...b} bids={b.bids.map(x => x.price === 411.2 ? { ...x, own: 120 } : x)} tick={0.2} groups={[0.2, 1, 5]} unit="shares" onPick={set} />{p && <Text size="sm" ink={2} style={{ marginBlockStart: 8 }}>Picked: {p.side} {p.size} at {p.price.toFixed(1)}</Text>}</Card>; }
```

## Price alert (`price-alert`)

Put a wire across the price and be told when it is touched. While you pull the wire, it shows every time the price has been there before, and says whether that is a rise or a fall. On a phone: The tag at the end of the wire is 44 px high. The rest of the page still scrolls.

Do: Watching a share, a flight, an exchange rate, the price of power. The last point is the price now, and its time is always shown.
Avoid: Orders. A wire only sends a message. Use Trade ticket.

**PriceAlert** Put a wire across the price and be told when it is touched. Where it has been touched before is shown while you pull.
- `name`: `string`. What it is the price of.
- `points`: `readonly PricePoint[]`
- `currency`: `string`
- `locale?`: `string`, default `'en'`
- `price?`: `number`. The price the wire is at.
- `defaultPrice?`: `number`
- `onPriceChange?`: `(price: number) => void`
- `step?`: `number`
- `wires?`: `readonly PriceWire[]`, default `[]`. The wires that are up.
- `onAdd`: `(price: number, when: 'falls' \| 'rises') => Promise<unknown> \| void`
- `onRemove?`: `(id: string) => Promise<unknown> \| void`
- `height?`: `number`, default `230`
- `words?`: `Partial<PriceAlertWords>`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), box = { maxWidth: 520, marginInline: 'auto' } as const, END = new Date(2026, 11, 24, 17, 30).getTime();
const NORD = walk(11, 40.57, 0.045);
export function OneWire() { const [wires, set] = React.useState<PriceWire[]>([{ id: 'a', price: 45 }]); return <Card style={box}><PriceAlert name="Nordlys Shipping" points={NORD} currency="EUR" defaultPrice={38.2} wires={wires} onAdd={async price => { await wait(700); set(l => [...l, { id: String(price), price }]); }} onRemove={id => set(l => l.filter(x => x.id !== id))} /></Card>; }
```

## Trade ticket (`trade-ticket`)

An order that starts with how much you can lose. Say what you can lose, and the size works itself out. On a phone: Pull the red and the green end. Then slide to send.

Do: Shares, power, currencies: anything with a price and a way out. Resolve onSend with the price it really got.
Avoid: Shops. There the size comes first.

**TradeTicket** An order that starts with how much you can lose. Drag the two ends: the size follows, and everything it costs is on the ticket before you slide.
- `name`: `string`. What is being traded.
- `ask`: `number`
- `bid`: `number`
- `balance`: `number`
- `risk?`: `number \| null`
- `defaultRisk?`: `number \| null`, default `null`
- `onRiskChange?`: `(risk: number \| null) => void`
- `side?`: `'buy' \| 'sell'`
- `defaultSide?`: `'buy' \| 'sell'`, default `'buy'`
- `onSideChange?`: `(side: 'buy' \| 'sell') => void`
- `defaultStop?`: `number`. Where to get out when it goes wrong, and when it goes right. As prices.
- `defaultTarget?`: `number \| null`
- `tick?`: `number`, default `0.01`
- `lot?`: `number`, default `1`
- `unit?`: `string`, default `'shares'`
- `fee?`: `(size: number, price: number) => number`
- `venue`: `string`
- `onSend`: `(order: TradeTicketOrder) => Promise<{ price?: number; size?: number } \| void>`. Sends the order. Resolve with what really happened. Reject with `{ moved: false }` or a 4xx `status` when you are sure that no order went in.
- `onCheck?`: `() => void`
- `onDone?`: `() => void`
- `slip?`: `number`, default `0.001`
- `onOrderChange?`: `(order: TradeTicketOrder \| null) => void`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`, default `'en'`
- `note?`: `React.ReactNode`

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms)), fee = (n: number, p: number) => n ? Math.max(3, n * p * 0.0005) : 0;
export function Nordlys() { const b = useDemoBook(41.26, { tick: 0.02, seed: 4 }); return <Card style={{ maxWidth: 480, marginInline: 'auto' }}><TradeTicket name="Nordlys Energi" ask={b.asks[0]!.price} bid={b.bids[0]!.price} balance={12400} defaultRisk={150} tick={0.02} defaultStop={40.2} defaultTarget={43.5} fee={fee} venue="Oslo Exchange" onSend={async o => { await wait(1100); return { price: o.price }; }} /></Card>; }
```

## Watch list (`watch-list`)

The prices you follow, and who is moving. Each row slides away from yesterday, so the list draws the day. On a phone: Tap a row to set an alert. Tap a change to see it as money.

Do: Shares, currencies, power prices, stock levels: anything compared with yesterday.
Avoid: More than about twenty rows. Use the data grid.

**WatchList** Prices you follow. Every row slides away from yesterday, so the edge of the list is a chart of the day.
- `items`: `readonly WatchItem[]`
- `label`: `string`
- `reach?`: `number`, default `4`
- `show?`: `'percent' \| 'amount'`
- `defaultShow?`: `'percent' \| 'amount'`, default `'percent'`
- `onShowChange?`: `(show: 'percent' \| 'amount') => void`
- `alerts?`: `Record<string, number>`. Prices people want to hear about.
- `defaultAlerts?`: `Record<string, number>`, default `{}`
- `onAlertsChange?`: `(alerts: Record<string, number>) => void`
- `onOpen?`: `(id: string) => void`
- `openLabel?`: `string`, default `'Open'`
- `sort?`: `'own' \| 'change'`, default `'own'`
- `flipColors?`: `boolean`
- `priceFormat?`: `(n: number, item: WatchItem) => string`
- `locale?`: `string`, default `'en'`
- `empty?`: `React.ReactNode`, default `'Nothing here yet. Add something you want to follow.'`

```tsx
const rows: WatchItem[] = ([['Nordlys Energi', 'NDE', 412.6, 401.2], ['Halden Paper', 'HAP', 88.14, 87.9], ['Tidewater Pumps', 'TIP', 23.48, 24.61], ['Osprey Rail', 'OSR', 156.3, 151.1], ['Kvist Timber', 'KVT', 9.204, 9.41], ['Marram Foods', 'MRF', 61.02, 61.02], ['Blue Fjord Salmon', 'BFS', 318.4, 344.9]] as const).map(([name, code, price, from], i) => ({ id: code, name, code, price, from, data: walk(from, price, 77 + i * 31) }));
export function Today() { const [live, set] = React.useState(rows); React.useEffect(() => { const t = setInterval(() => set(l => { const k = Math.floor(Math.random() * l.length); return l.map((x, i) => i === k && x.code !== 'MRF' ? { ...x, price: +(x.price * (1 + (Math.random() - 0.5) * 0.004)).toFixed(3) } : x); }), 900); return () => clearInterval(t); }, []); return <Card style={{ maxWidth: 760, marginInline: 'auto', overflow: 'hidden' }}><WatchList label="Prices you follow" items={live} defaultAlerts={{ OSR: 160 }} onAlertsChange={() => {}} onOpen={() => {}} /></Card>; }
```
