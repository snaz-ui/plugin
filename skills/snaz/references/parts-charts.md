# Charts

## Activity rings (`activity-rings`)

Shows how close a few daily goals are. Go past your goal and the ring laps itself. On a phone: The same rings, a little bigger. Closing one gives a double tap you can feel.

Do: Two or three goals that start again every day. Fitness, study time, water, saving streaks.
Avoid: One goal. Use a gauge or a progress ring. More than four rings.

**ActivityRings** Progress toward a few daily goals. A ring that passes its goal laps itself, so extra effort shows.
- `data`: `readonly ActivityRing[]`
- `size?`: `number`
- `list?`: `boolean`, default `true`
- `children?`: `React.ReactNode`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
export function Today() {
  const [n, set] = React.useState(0); return <Card style={{ maxWidth: 440 }}><ActivityRings title="Saturday" action={<Button size="sm" variant="soft" iconStart={<Plus />} onClick={() => set(v => (v + 1) % 4)}>Log a run</Button>} data={[{ label: 'Move', value: 412 + n * 186, goal: 520, unit: 'kcal', icon: <Flame />, color: 4 }, { label: 'Exercise', value: 24 + n * 18, goal: 30, unit: 'min', icon: <Dumbbell />, color: 1 }, { label: 'Stand', value: 9 + Math.min(n, 2), goal: 12, unit: 'hours', icon: <PersonStanding />, color: 3 }]} /></Card>;
}
```

## Area chart (`area-chart`)

Shows an amount over time, and what it is made of. A block of colour that parts under your finger at the day you are reading. On a phone: Slide a finger to read a day. Two fingers measure a change. The legend wraps under the title and each name is a full-size button.

Do: Amounts that start at zero: visitors, energy, money. Stack when the parts add up to something real.
Avoid: Overlapping several filled areas. Use lines, or stack them. Temperatures and prices. Their zero means nothing, so use a line.

**AreaChart** An amount over time. The filled part starts at zero, so its size is honest. Stack series to show what the total is made of.
- `stacked?`: `boolean`
- `data`: `readonly T[]`
- `x`: `keyof T & string`
- `series`: `readonly ((keyof T & string) \| LineSeries<keyof T & string>)[]`
- `format?`: `ChartFormat`
- `xFormat?`: `(v: any) => string`
- `curve?`: `'auto' \| Curve`
- `zero?`: `boolean`. Start the y axis at zero.
- `min?`: `number`
- `max?`: `number`
- `headline?`: `'last' \| 'sum' \| 'mean' \| false`. The big number. `last` is for levels such as a balance, `sum` and `mean` are for amounts per day. `false` hides it.
- `caption?`: `React.ReactNode`
- `goodWhen?`: `'up' \| 'down' \| 'neither'`
- `references?`: `readonly LineReference[]`. Horizontal lines: a goal, a limit, an average.
- `annotations?`: `readonly LineAnnotation[]`
- `legend?`: `'auto' \| boolean`. `auto` names lines at their ends when there is room, and falls back to a legend.
- `yAxis?`: `boolean`
- `onScrub?`: `(index: number \| null) => void`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`

```tsx
const solar = (() => { const r = rng(21); return Array.from({ length: 49 }, (_, i) => { const h = i / 2, sun = Math.max(0, Math.sin((h - 6.2) / 13 * Math.PI)); return { at: new Date(2026, 5, 21, 0, i * 30), rooftop: h < 6.2 || h > 19.2 ? 0 : Math.round(sun ** 1.2 * 5.6 * (1 - Math.max(0, bell(r)) * 0.09) * 100) / 100 }; }); })();
export function Solar() { return <Card><AreaChart title="Solar power" data={solar} x="at" series={[{ key: 'rooftop', label: 'Rooftop' }]} headline="sum" caption="Made on 21 June" format={v => `${(v > 20 ? v / 2 : v).toFixed(1)} kW${v > 20 ? 'h' : ''}`} height={230} annotations={[{ x: solar.reduce((a, b) => b.rooftop > a.rooftop ? b : a).at, label: 'Peak' }]} /></Card>; }
```

## Bar chart (`bar-chart`)

Compares amounts side by side. Touch a bar and it comes free of its base, on a ground that goes along with your finger. A stack opens between its parts. On a phone: Slide a finger across to read each bar, or tap one to keep it open. Sideways bars put the name above, so long names stay whole.

Do: Comparing a handful of things: weekdays, products, teams. Turn it sideways when names are long or there are more than eight. Stack parts that add up to a total people care about.
Avoid: More than about 30 bars. Use a line. Starting the scale above zero. It makes small differences look huge.

**BarChart** Compares amounts. The bar always starts at zero, because its length is the message.
- `data`: `readonly T[]`
- `x`: `keyof T & string`
- `series`: `readonly ((keyof T & string) \| BarChartSeries<keyof T & string>)[]`
- `stacked?`: `boolean`. Cut each bar into its parts instead of putting them side by side.
- `horizontal?`: `boolean`
- `format?`: `ChartFormat`
- `xFormat?`: `(v: any) => string`
- `min?`: `number`
- `max?`: `number`
- `headline?`: `'sum' \| 'mean' \| 'last' \| false`, default `false`. The big number. Off unless you ask.
- `caption?`: `React.ReactNode`
- `goodWhen?`: `'up' \| 'down' \| 'neither'`
- `references?`: `readonly { value: number; label: string }[]`, default `[]`. Lines across the bars: a goal, an average.
- `highlight?`: `readonly (string \| number \| Date)[]`
- `values?`: `'auto' \| boolean`, default `'auto'`. Numbers at the end of the bars. `auto` shows them when they fit, and then drops the scale.
- `legend?`: `boolean`
- `onScrub?`: `(index: number \| null) => void`
- `onSelect?`: `(row: T, index: number) => void`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const week = [['Mon', 182, 164], ['Tue', 204, 171], ['Wed', 196, 188], ['Thu', 231, 179], ['Fri', 318, 262], ['Sat', 402, 371], ['Sun', 287, 301]].map(([day, thisWeek, lastWeek]) => ({ day: day as string, thisWeek: thisWeek as number, lastWeek: lastWeek as number }));
export function Week() { return <Card><BarChart title="Orders this week" data={week} x="day" series={[{ key: 'lastWeek', label: 'Last week', muted: true }, { key: 'thisWeek', label: 'This week' }]} headline="sum" height={230} /></Card>; }
```

## Budget bar (`budget-bar`)

One amount, cut into parts, that you can cut again by hand. The gaps are the handles: drag a cut to move money from one part to the next. On a phone: Each cut has a wide invisible grip and ticks as money moves over it. Names and amounts sit below.

Do: Budgets, time in a week, storage, a plan of any kind. Up to about seven parts.
Avoid: Comparing many bars. Use a stacked bar chart.

**BudgetBar** One bar, cut into the parts of a budget. Take hold of a cut to move money from one part to the next.
- `parts?`: `readonly BudgetPart[]`. The parts, in the order they are cut.
- `defaultParts?`: `readonly BudgetPart[]`
- `onPartsChange?`: `(parts: BudgetPart[]) => void`
- `total?`: `number`
- `step?`: `number`
- `format?`: `ChartFormat`
- `restLabel?`: `string`, default `'Left to give'`
- `overLabel?`: `string`, default `'Over'`
- `list?`: `boolean`, default `true`
- `thickness?`: `number`, default `44`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
export function January() { return <Card style={{ maxWidth: 560 }}><BudgetBar title="Plan for January" total={2900} format={eur} defaultParts={[{ id: 'rent', label: 'Rent', value: 1180, fixed: true, note: 'Paid on the 1st' }, { id: 'food', label: 'Food', value: 520 }, { id: 'kids', label: 'Childcare', value: 460 }, { id: 'fun', label: 'Going out', value: 240 }, { id: 'save', label: 'Saving', value: 300 }]} /></Card>; }
```

## Bump chart (`bump-chart`)

Shows who overtook whom, place by place. Every name has a lane, and a crossing goes over the other like a bridge. On a phone: Slide a finger over the lanes to light one up. Tap to keep it lit.

Do: Leagues, best sellers, searches, votes. When the order matters more than the amount.
Avoid: Showing how big the lead is. Use lines. More than about twelve names.

**BumpChart** Who overtook whom. Places over time, not amounts.
- `periods`: `readonly string[]`
- `data`: `readonly BumpSeries[]`
- `highlight?`: `readonly string[]`
- `onHighlightChange?`: `(names: string[]) => void`
- `rowHeight?`: `number`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const league = [['Kestrel', 3, 2, 2, 1, 1, 1, 2, 1], ['Harbour Nine', 1, 1, 1, 2, 3, 2, 1, 2], ['Oakfield', 6, 5, 4, 4, 2, 3, 3, 3], ['Red Lantern', 2, 3, 3, 3, 4, 5, 5, 4], ['Union Mile', 7, 7, 6, 5, 5, 4, 4, 5], ['Saltmarsh', 4, 4, 5, 6, 7, 7, 6, 6], ['Tern Bay', 5, 6, 7, 7, 6, 6, 7, 7]].map(([name, ...ranks]) => ({ name: name as string, ranks: ranks as number[] }));
export function League() { return <Card style={{ maxWidth: 680 }}><BumpChart title="Winter league, week by week" periods={['W1', 'W2', 'W3', 'W4', 'W5', 'W6', 'W7', 'W8']} data={league} highlight={['Kestrel', 'Oakfield']} /></Card>; }
```

## Candlestick chart (`candlestick-chart`)

Shows how a price opened, closed and swung in each period. Take hold of your stop and target and drag them on the price itself. On a phone: Slide to move through time, with momentum. Pinch to zoom. Hold still for a moment and a crosshair follows your finger.

Do: Shares, currencies, energy and other traded prices. People who know how to read candles.
Avoid: A general audience. Most people want a line. Values with no opening or closing price.

**CandlestickChart** Open, high, low and close. Rising candles are hollow and falling ones are solid, so colour is never the only clue.
- `data`: `readonly Candle[]`. Oldest first. Days without trading are simply left out.
- `format?`: `ChartFormat`
- `volumeFormat?`: `ChartFormat`
- `visible?`: `number`
- `volume?`: `boolean`, default `true`
- `controls?`: `boolean`, default `true`
- `headline?`: `boolean`, default `true`
- `facts?`: `boolean`, default `true`
- `levels?`: `readonly CandleLevel[]`
- `onLevelChange?`: `(id: string, price: number) => void`
- `tick?`: `number`, default `0.01`
- `onReachStart?`: `() => void`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const share = walk(41, 560, 38.2, 0.016, 0.0009, i => { const back = 559 - i, w = new Date(2026, 11, 26 - back).getDay(), d = day(back); return w === 0 || w === 6 || d === '2026-12-25' ? null : d; }), nok = { style: 'currency', currency: 'NOK', currencyDisplay: 'narrowSymbol' } as const;
export function Share() { return <Card><CandlestickChart title="Nordlys Energi, Oslo" data={share} format={nok} /></Card>; }
```

## Chart frame (`chart`)

The part every chart shares, ready for a drawing of your own. It hands your drawing the finish: the size, the gap, the corner and the line. On a phone: The scrubbing hook follows a finger, leaves scrolling alone, and answers to arrow keys too.

Do: A chart that this library does not have, that should still look like it belongs. Titles, legends, loading, empty and table states, for free. Your brand is always the first line, in your own colour. A line that would look like it steps aside: lighter, darker or another hue. That holds for colour-blind eyes too. Only the order is fixed, so do not count on line 3 being green.
Avoid: Any shape that is already here. Use that chart.

**ChartNumber** Digits roll to their new place. Everything else just changes. Screen readers get plain text.
- `children`: `string`

**ChartChange** How much something moved. Arrow, sign and colour say the same thing three ways.
- `value`: `number`
- `children?`: `React.ReactNode`
- `goodWhen?`: `'up' \| 'down' \| 'neither'`, default `'up'`
- `note?`: `React.ReactNode`
- `locale?`: `string`

**ChartKey**
- `color?`: `string`
- `mark?`: `'line' \| 'square' \| 'bar' \| 'dot' \| 'triangle' \| 'diamond' \| 'dash'`, default `'bar'`

**ChartLegend** Names the series. A colour belongs to a series for good: hiding one never repaints the others.
- `items`: `ChartLegendItem[]`
- `hidden?`: `ReadonlySet<string>`
- `onToggle?`: `(key: string) => void`
- `onPeek?`: `(key: string \| null) => void`

**ChartTooltip** The reading at one point. It never carries anything that the chart, its labels or its table do not.
- `x`: `number`
- `y`: `number`
- `title?`: `React.ReactNode`
- `rows?`: `ChartTooltipRow[]`
- `children?`: `React.ReactNode`
- `side?`: `'beside' \| 'above'`, default `'beside'`
- `gap?`: `number`, default `14`

**ChartFrame** Title, number, legend, plot, placeholder and table. Every Snaz chart sits in one, and so can yours: draw with the size and the finish it hands you.
- `value?`: `string`. The big number under the title. It rolls when it changes.
- `aside?`: `React.ReactNode`
- `caption?`: `React.ReactNode`
- `legend?`: `React.ReactNode`
- `footer?`: `React.ReactNode`
- `isEmpty?`: `boolean`
- `ghost?`: `'line' \| 'bars' \| 'ring' \| 'cells' \| 'rows'`, default `'line'`
- `summary?`: `string`. One or two sentences that say what the picture shows.
- `table?`: `ChartTableData`
- `auto?`: `boolean`
- `natural?`: `number \| false`, default `480`
- `children?`: `(s: ChartSpace & { mobile: boolean }) => React.ReactNode`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`, default `'chart'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`

**ChartDot** Marks one point. Round where the finish has round line ends, square where it does not. The ring keeps it readable on top of a line.
- `x`: `number`
- `y`: `number`
- `r?`: `number`, default `4.5`
- `color?`: `string`
- `round?`: `boolean`, default `true`
- `ring?`: `number`, default `2`
- `className?`: `string`

**ChartText** A label.
- `anchor?`: `'start' \| 'middle' \| 'end'`, default `'start'`
- `halo?`: `boolean`
- `room?`: `number`
- `font?`: `string`
- `children`: `string`

## Donut chart (`donut-chart`)

Shows what a whole is made of. The piece you pick steps out of the ring, and the middle speaks for it. On a phone: The ring sits above the list. Tap a piece or its name and the number in the middle rolls to it.

Do: Two to six parts of one total. When one part is clearly bigger than the rest.
Avoid: Comparing parts that are nearly the same. Use sideways bars. Changes over time. Use a stacked area.

**DonutChart** Parts of a whole, at a glance. Point at a piece, or at its name, and the middle tells you about it.
- `data`: `readonly DonutSlice[]`
- `format?`: `ChartFormat`
- `centre?`: `string`, default `'Total'`
- `list?`: `boolean`, default `true`
- `most?`: `number`, default `6`. Most pieces to draw. The smallest ones become "Other".
- `otherLabel?`: `string`
- `thickness?`: `number`, default `0.24`
- `value?`: `string \| null`. Chosen piece, by label.
- `onValueChange?`: `(label: string \| null) => void`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const spend = [{ label: 'Rent', value: 1180 }, { label: 'Groceries', value: 412.6 }, { label: 'Childcare', value: 640 }, { label: 'Transport', value: 148.2 }, { label: 'Eating out', value: 196.4 }, { label: 'Energy', value: 121.9 }, { label: 'Phones', value: 38 }, { label: 'Streaming', value: 27.97 }, { label: 'Gym', value: 24.9 }];
export function Spending() { return <Card style={{ maxWidth: 640 }}><DonutChart title="Spent in December" data={spend} format={eur} centre="So far" /></Card>; }
```

## Funnel chart (`funnel-chart`)

Shows where people drop out on the way to something. One block, cut at every step. What you lost shows as a hollow. On a phone: Turns on its side: the steps run from top to bottom, with names and numbers next to them. Tap a step for the loss.

Do: Sign-ups, checkouts, job applications. Three to six steps that everyone takes in the same order.
Avoid: Steps people can skip or repeat. Parts of a whole. Use a donut or a stacked bar.

**FunnelChart** Where people drop out on the way to something. One shape, cut at every step.
- `data`: `readonly FunnelStage[]`
- `format?`: `ChartFormat`
- `color?`: `number`, default `1`
- `headline?`: `boolean`
- `caption?`: `React.ReactNode`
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
export function Checkout() { return <Card><FunnelChart title="From basket to order" headline caption="of baskets became an order in November" data={[{ label: 'Opened basket', value: 18420 }, { label: 'Started checkout', value: 11290 }, { label: 'Chose delivery', value: 8640 }, { label: 'Paid', value: 6105 }]} /></Card>; }
```

## Gauge (`gauge`)

Shows one value between a low and a high, and whether that is good. The reading is a cut through the ring, not a needle on top of it. On a phone: The same, and as wide as its card. Crossing into another zone gives a light tap.

Do: Scores, temperatures, battery, air quality. Name every zone, so the colour is never the only signal.
Avoid: Progress toward the end of a task. Use a progress bar. Values without a natural low and high.

**Gauge** One value between a low and a high. Use zones when the number alone does not say whether it is good.
- `value`: `number`
- `min?`: `number`, default `0`
- `max?`: `number`, default `100`
- `label`: `string`
- `format?`: `ChartFormat`
- `zones?`: `readonly GaugeZone[]`
- `target?`: `number`. A mark to reach or stay under.
- `size?`: `number`, default `220`
- `sweep?`: `number`, default `240`
- `ticks?`: `number`
- `ends?`: `boolean`, default `true`
- `tone?`: `'accent' \| 'neutral' \| 'good' \| 'warn' \| 'bad' \| 'info'`, default `'accent'`
- `loading?`: `boolean`
- `locale?`: `string`, default `'en-US'`

```tsx
const AIR = [{ to: 50, tone: 'good', label: 'Good' }, { to: 100, tone: 'warn', label: 'Moderate' }, { to: 200, tone: 'bad', label: 'Unhealthy' }] as const;
export function AirQuality() {
  const [v, set] = React.useState(42), by = (n: number) => () => set(x => Math.max(0, Math.min(200, x + n))); return <Card style={{ maxWidth: 300, alignItems: 'center' }}><Gauge label="Air quality, Milan" value={v} max={200} zones={AIR} size={240} /><ButtonGroup aria-label="Try another value"><IconButton label="Cleaner" variant="plate" onClick={by(-23)}><Minus /></IconButton><IconButton label="Dirtier" variant="plate" onClick={by(23)}><Plus /></IconButton></ButtonGroup></Card>;
}
```

## Heatmap (`heatmap`)

Shows where the numbers are high and low in a big grid. One block of colour, cut into cells you can feel one by one. On a phone: Slide a finger over the cells and feel each one. The year scrolls sideways and opens on today, so days stay big enough to tap.

Do: Finding the busy hour, the quiet day, the odd one out. Streaks and habits over a year.
Avoid: Exact comparison. People cannot measure shades. More than one colour, unless values go below zero.

**Heatmap** Many numbers in a grid, read as light and dark. Good for finding the busy hour or the odd one out.
- `rows`: `readonly string[]`
- `columns`: `readonly string[]`
- `values`: `readonly (readonly (number \| null)[])[]`
- `diverging?`: `boolean`
- `showValues?`: `'auto' \| boolean`, default `'auto'`
- `rowHeight?`: `number`
- `format?`: `ChartFormat`
- `color?`: `number`, default `1`
- `max?`: `number`
- `steps?`: `number`, default `5`
- `scale?`: `boolean`, default `true`
- `onCellSelect?`: `(row: number, column: number) => void`
- `label?`: `string`. Name for screen readers when there is no title.
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `loading?`: `boolean`
- `height?`: `number`. Height of the plot in pixels.
- `action?`: `React.ReactNode`
- `locale?`: `string`, default `'en-US'`
- `empty?`: `React.ReactNode`
- `description?`: `React.ReactNode`

**HeatmapCalendar** A year of days in one look: streaks, gaps and good weeks.
- `data`: `readonly { date: string \| Date; value: number \| null }[]`
- `until?`: `string \| Date`
- `weeks?`: `number`, default `53`
- `unit?`: `string`
- `weekStart?`: `0 \| 1`, default `1`
- `format?`: `ChartFormat`
- `color?`: `number`, default `1`
- `max?`: `number`
- `steps?`: `number`, default `4`
- `scale?`: `boolean`, default `true`
- `onCellSelect?`: `(row: number, column: number) => void`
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
const year = (() => { const r = rng(77); return Array.from({ length: 371 }, (_, i) => { const back = 370 - i, d = new Date(2026, 11, 26 - back), w = d.getDay(), away = back > 128 && back < 142, base = w === 0 ? 0.3 : w === 6 ? 0.55 : 0.8, keen = 0.5 + 0.5 * i / 370; return { date: day(back), value: away || r() > base * keen + 0.12 ? 0 : Math.max(5, Math.round(28 + bell(r) * 16 + (w === 6 ? 22 : 0))) }; }); })();
export function Year() { return <Card><HeatmapCalendar title="Minutes of piano" data={year} unit="minutes" /></Card>; }
```

## Line chart (`line-chart`)

Shows how something changed over time. The line is cut open where you touch it, and what came later steps back. On a phone: Slide a finger along it to read a day, with a tick you can feel at each step. Two fingers measure the change between them. The line runs edge to edge and the scale sits inside it.

Do: Trends, balances, temperatures, prices. Put `null` in the data where nothing was measured. The line shows a gap instead of a guess. Mark last year or an average as `muted`, so the main line leads.
Avoid: More than five lines at once. Highlight one or draw several small charts. Categories without an order. Use a bar chart.

**LineChart** How something changed over time. Slide a finger or the mouse to read a day, drag or use two fingers to measure a change.
- `data`: `readonly T[]`
- `x`: `keyof T & string`
- `series`: `readonly ((keyof T & string) \| LineSeries<keyof T & string>)[]`
- `format?`: `ChartFormat`
- `xFormat?`: `(v: any) => string`
- `curve?`: `'auto' \| Curve`
- `zero?`: `boolean`. Start the y axis at zero.
- `min?`: `number`
- `max?`: `number`
- `headline?`: `'last' \| 'sum' \| 'mean' \| false`. The big number. `last` is for levels such as a balance, `sum` and `mean` are for amounts per day. `false` hides it.
- `caption?`: `React.ReactNode`
- `goodWhen?`: `'up' \| 'down' \| 'neither'`
- `references?`: `readonly LineReference[]`. Horizontal lines: a goal, a limit, an average.
- `annotations?`: `readonly LineAnnotation[]`
- `legend?`: `'auto' \| boolean`. `auto` names lines at their ends when there is room, and falls back to a legend.
- `yAxis?`: `boolean`
- `onScrub?`: `(index: number \| null) => void`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`

```tsx
const SPAN = { '1M': 31, '3M': 92, '1Y': 365 } as const;
export function Balance() {
  const [span, set] = React.useState<keyof typeof SPAN>('3M'), rows = React.useMemo(() => balance.slice(-SPAN[span]), [span]);
  return <Card><LineChart title="Joint savings" data={rows} x="date" series={['balance']} format={eur} height={250} caption={{ '1M': 'Past month', '3M': 'Past 3 months', '1Y': 'Past year' }[span]} action={<Segmented size="sm" aria-label="Period" options={['1M', '3M', '1Y']} value={span} onValueChange={set} />} /></Card>;
}
```

## Live chart (`live-chart`)

Draws a number as it happens, without a single jump. It draws a moment behind, so the line glides through every real reading. On a phone: Hold a finger on it to read any moment while it keeps moving. It sleeps when it is off the screen, to save the battery.

Do: Sensors, heart rate, network traffic, prices. Readings that arrive at any rhythm, even an uneven one.
Avoid: Numbers that change once a day. Use a line.

**LiveChart** Numbers as they happen. It draws a moment behind, so the line passes through every real reading and never jumps.
- `value`: `number`. The latest reading. Change it as often as you like, at any rhythm.
- `tick?`: `number \| string`
- `seed?`: `readonly number[]`
- `window?`: `number`, default `30`. Seconds from edge to edge.
- `format?`: `ChartFormat`
- `color?`: `number`, default `1`
- `limit?`: `LiveLimit`
- `min?`: `number`
- `max?`: `number`
- `area?`: `boolean`, default `true`
- `controls?`: `boolean`, default `true`
- `paused?`: `boolean`
- `onPausedChange?`: `(paused: boolean) => void`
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
function useReading(seed: number, start: number, pull: number, wild: number, every = 700) { const r = React.useRef(rng(seed)), first = React.useMemo(() => { const q = rng(seed + 1); let v = start; return Array.from({ length: 34 }, () => v += (pull - v) * 0.12 + bell(q) * wild); }, [seed, start, pull, wild]), [s, set] = React.useState({ v: first.at(-1)!, n: 0 }); React.useEffect(() => { let t: ReturnType<typeof setTimeout>; const go = () => { set(o => ({ v: o.v + (pull - o.v) * 0.12 + bell(r.current) * wild, n: o.n + 1 })); t = setTimeout(go, every * (0.6 + r.current() * 0.9)); }; t = setTimeout(go, every); return () => clearTimeout(t); }, [pull, wild, every]); return { value: s.v, tick: s.n, seed: first }; }
export function Kitchen() { const r = useReading(3, 186, 191, 3.4); return <Card><LiveChart title="Oven 2, bakery" {...r} format={v => `${v.toFixed(0)} \u00b0C`} limit={{ value: 196, label: 'Too hot' }} /></Card>; }
```

## Radar chart (`radar-chart`)

Shows the shape of a profile on several scores. Read it like a clock: circle a finger around it and every corner answers. On a phone: Slide a finger around the web like a clock hand. Each corner answers with a tick.

Do: Skills, taste, player or product profiles. Three to eight scores on the same scale.
Avoid: Comparing exact values. Use bars. More than three shapes, or corners with different units.

**RadarChart** The shape of a profile: where someone or something is strong and weak. All corners must share one scale.
- `data`: `readonly T[]`
- `axis`: `keyof T & string`
- `series`: `readonly ((keyof T & string) \| RadarSeries)[]`
- `max?`: `number`
- `format?`: `ChartFormat`
- `legend?`: `boolean`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const coffee = [{ note: 'Fruity', kenya: 8.6, sumatra: 3.1 }, { note: 'Bright', kenya: 9.1, sumatra: 2.8 }, { note: 'Sweet', kenya: 7.2, sumatra: 5.9 }, { note: 'Body', kenya: 4.8, sumatra: 9.2 }, { note: 'Earthy', kenya: 2.0, sumatra: 8.4 }, { note: 'Bitter', kenya: 3.4, sumatra: 6.3 }];
export function Tasting() { return <Card style={{ maxWidth: 440 }}><RadarChart title="Two coffees, side by side" data={coffee} axis="note" series={[{ key: 'kenya', label: 'Nyeri, Kenya' }, { key: 'sumatra', label: 'Lintong, Sumatra' }]} max={10} /></Card>; }
```

## Scatter chart (`scatter-chart`)

Shows how two things go together, one point for each case. No tiny targets: the closest point answers from anywhere. On a phone: Slide a finger and the closest point answers, so you never have to hit a tiny dot. Tap Select, then draw a box.

Do: Finding links and outliers: price against size, effort against result. Thousands of points.
Avoid: More than four groups in one chart. Change over time. Use a line.

**ScatterChart** How two things go together. Thousands of points stay quick, because they are painted on a canvas.
- `data`: `readonly T[]`
- `x`: `keyof T & string`
- `y`: `keyof T & string`
- `size?`: `keyof T & string`
- `group?`: `keyof T & string`
- `name?`: `keyof T & string`
- `xLabel?`: `string`
- `yLabel?`: `string`
- `xFormat?`: `ChartFormat`
- `yFormat?`: `ChartFormat`
- `trend?`: `boolean`
- `selectable?`: `boolean`, default `true`. Drag a box to choose points.
- `onSelectionChange?`: `(rows: T[]) => void`
- `noun?`: `string`, default `'points'`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const homes = (() => { const r = rng(19); return Array.from({ length: 168 }, (_, i) => { const a = Math.floor(r() * 3), m2 = Math.round(Math.max(26, 74 + bell(r) * 26 + a * 14)); return { address: `${STREETS[i % 6]} ${1 + Math.floor(r() * 90)}`, area: AREAS[a]!, m2, price: Math.round((m2 * [5200, 4300, 3500][a]! + 52000 + bell(r) * 38000) / 1000) * 1000 }; }); })();
export function Homes() { return <Card><ScatterChart title="Homes for sale in Lisbon" data={homes} x="m2" y="price" group="area" name="address" xLabel="Size" yLabel="Price" xFormat={v => `${v} m\u00b2`} yFormat={eur} noun="homes" /></Card>; }
```

## Sparkline (`sparkline`)

A chart the size of a word, for text, tables and lists. It is set like a word: change the size of the text and it follows. On a phone: The same. It is sized in the text around it, so it grows when the text does.

Do: Showing the shape of a trend next to the number it belongs to. Tables where every row has a history.
Avoid: Reading exact values. Put the number beside it, or use a line chart.

**Sparkline** A word-sized chart. It sits in a sentence, a table cell or a list row, and is drawn on the server without measuring anything.
- `data`: `readonly (number \| null)[]`
- `kind?`: `'line' \| 'area' \| 'bars' \| 'steps'`, default `'line'`
- `color?`: `number \| string \| 'trend'`, default `1`. Slot 1 to 8, or any CSS colour. `trend` is green when it ends higher and red when it ends lower.
- `goodWhen?`: `'up' \| 'down'`, default `'up'`
- `dot?`: `boolean`, default `true`. Dot on the last value.
- `peaks?`: `boolean`
- `range?`: `[low: number, high: number]`
- `min?`: `number`
- `max?`: `number`
- `width?`: `number`, default `5`. Width in `em`, so it grows with the text around it.
- `height?`: `number`, default `1.15`
- `fluid?`: `boolean`
- `curve?`: `'step' \| 'smooth' \| 'straight'`
- `label?`: `string`. What is measured. The rest of the sentence is written for you.
- `format?`: `ChartFormat`
- `locale?`: `string`, default `'en-US'`

```tsx
const rows = [['Lisbon to Porto', 24.9, walk(4, 0.5), 0.14], ['Oslo to Bergen', 61.5, walk(8, -0.55), -0.21], ['Osaka to Kyoto', 3.6, walk(15, 0.02), 0.01], ['Nairobi to Mombasa', 11.2, walk(23, 0.75), 0.32], ['Lima to Cusco', 48.0, walk(31, -0.2), -0.08]] as const;
export function InATable() {
  return <Card style={{ maxWidth: 520 }}><Text weight="strong" size="sm">Train fares, past 26 weeks</Text><table style={{ width: '100%', borderCollapse: 'collapse', fontSize: 'var(--sz-t-sm)' }}><tbody>{rows.map(([route, fare, data, change]) => <tr key={route}><th scope="row" style={{ textAlign: 'start', fontWeight: 'inherit', padding: '9px 0' }}>{route}</th><td style={{ padding: '9px 12px' }}><Sparkline data={data} color="trend" goodWhen="down" label={`${route} fare`} /></td><td className="sz-num" style={{ textAlign: 'end', padding: '9px 0' }}>{'\u20ac'}{fare.toFixed(2)}</td><td className="sz-num" style={{ textAlign: 'end', color: 'var(--sz-ink-2)', width: '4.4em' }}>{change > 0 ? '+' : '\u2212'}{Math.abs(change * 100).toFixed(0)}%</td></tr>)}</tbody></table></Card>;
}
```

## Stat chart (`stat-chart`)

One number that matters, standing on its own history. The history is the floor of the card, and sliding along it takes the number back in time. On a phone: Slide a thumb along the bottom of the card and the number goes back in time.

Do: Dashboards: two to six numbers people check every day. Say in words what the change is compared with.
Avoid: Numbers nobody acts on. Reading exact history. Use a line chart.

**StatChart** A number that matters, standing on its own history. Slide along the bottom and the number goes back in time.
- `label`: `string`. What is measured.
- `data`: `readonly T[]`
- `x`: `keyof T & string`
- `y`: `keyof T & string`
- `format?`: `ChartFormat`
- `xFormat?`: `(v: any) => string`
- `value?`: `'last' \| 'sum' \| 'mean' \| string`, default `'last'`
- `change?`: `number`
- `note?`: `string`
- `goodWhen?`: `'up' \| 'down' \| 'neither'`
- `kind?`: `'area' \| 'bars'`, default `'area'`
- `color?`: `number \| string`, default `1`
- `plain?`: `boolean`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `loading?`: `boolean`
- `height?`: `number`, default `64`. Height of the plot in pixels.
- `locale?`: `string`, default `'en-US'`
- `empty?`: `React.ReactNode`

**StatChartGroup** Several stats cut from one block.
- `columns?`: `number`

```tsx
const orders = series(12, 210, 2.4, 14), spend = series(5, 38, -0.35, 1.5).map(d => ({ ...d, n: d.n + 0.4 })), wait = series(21, 19, -0.16, 1.1);
export function Shop() { return <StatChartGroup><StatChart label="Orders" data={orders} x="date" y="n" note="in 30 days" /><StatChart label="Average basket" data={spend} x="date" y="n" format={eur} color={3} note="in 30 days" /><StatChart label="Minutes until packed" data={wait} x="date" y="n" kind="bars" goodWhen="down" color={5} note="in 30 days" /></StatChartGroup>; }
```

## Treemap (`treemap`)

Shows many parts of a whole as blocks, and groups inside groups. Touch a group and it grows until it is the whole map. A chosen block is marked in the ink of its words, never by another colour. On a phone: Tap a group and it grows to fill the map. Tap the trail above to go back.

Do: Storage, budgets, portfolios: ten to a hundred parts. Groups that contain smaller groups.
Avoid: Fewer than six parts. Use a donut or bars. Negative values.

**Treemap** Parts of a whole when there are too many for a donut. Step into a group to see what is inside.
- `data`: `readonly TreemapItem[]`
- `format?`: `ChartFormat`
- `colorBy?`: `'group' \| 'change'`, default `'group'`
- `changeMax?`: `number`, default `0.04`
- `path?`: `string[]`. Names of the groups you are inside of.
- `defaultPath?`: `string[]`, default `[]`
- `onPathChange?`: `(path: string[]) => void`
- `onItemSelect?`: `(path: string[]) => void`
- `selected?`: `string[] \| null`
- `rootLabel?`: `string`, default `'All'`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
const gb = (v: number) => `${v >= 10 ? Math.round(v) : Math.round(v * 10) / 10} GB`;
const disk = [{ name: 'Photos', children: [{ name: 'Iceland 2026', value: 48.2 }, { name: 'Family', value: 36.4 }, { name: 'Camera roll', value: 31 }, { name: 'Edits', value: 12.7 }, { name: 'Screenshots', value: 4.1 }] }, { name: 'Projects', children: [{ name: 'Atlas film', value: 61.5 }, { name: 'Client archive', value: 22.3 }, { name: 'Sketches', value: 6.8 }, { name: 'Fonts', value: 2.2 }] }, { name: 'Apps', children: [{ name: 'Editors', value: 18.6 }, { name: 'Games', value: 24.9 }, { name: 'Browsers', value: 3.8 }] }, { name: 'Music', children: [{ name: 'Recordings', value: 17.4 }, { name: 'Library', value: 14.2 }] }, { name: 'Mail', value: 9.6 }, { name: 'Downloads', value: 7.3 }];
export function Storage() { return <Card><Treemap title="What is using space" rootLabel="This laptop" data={disk} format={gb} /></Card>; }
```

## Waterfall chart (`waterfall-chart`)

Shows how one number became another, step by step. Every step starts exactly where the last one stopped, with a thread between them. On a phone: Turns on its side, so every step keeps its full name and its amount.

Do: Explaining a result: revenue to profit, last month to this month. Steps that add up exactly.
Avoid: Change over many days. Use a line. More than about ten steps.

**WaterfallChart** How one number became another, step by step.
- `data`: `readonly WaterfallStep[]`
- `format?`: `ChartFormat`
- `goodWhen?`: `'up' \| 'down'`, default `'up'`
- `title?`: `React.ReactNode`. Says what is measured. Shown above the chart and read by screen readers.
- `description?`: `React.ReactNode`
- `label?`: `string`. Name for screen readers when there is no title.
- `action?`: `React.ReactNode`
- `height?`: `number`. Height of the plot in pixels.
- `loading?`: `boolean`
- `empty?`: `React.ReactNode`
- `view?`: `'chart' \| 'table'`. `table` shows the numbers instead of the drawing.
- `locale?`: `string`, default `'en-US'`

```tsx
export function Profit() { return <Card><WaterfallChart title="From sales to profit, November" format={{ ...eur, maximumFractionDigits: 0 }} data={[{ label: 'Sales', value: 84200 }, { label: 'Ingredients', value: -26100 }, { label: 'Wages', value: -31400 }, { label: 'Catering', value: 9800 }, { label: 'Rent', value: -7900 }, { label: 'Energy', value: -3250 }, { label: 'Profit', kind: 'total' }]} /></Card>; }
```
