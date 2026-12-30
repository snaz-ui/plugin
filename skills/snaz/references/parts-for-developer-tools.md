# For developer tools

## Log stream (`log-stream`)

Logs you can read while they are still coming. The same line again becomes one line with a count. The edge shows where it went wrong.. On a phone: The coloured edge is wide enough for a thumb: slide along it to the red parts.

Do: Anything that writes while people watch: servers, imports, builds. Send `data` with a line, and keep the text short.
Avoid: What people did in your product. Use Activity feed for that.

**LogStream** Logs you can read while they run. A line that comes again joins the one that is there, so a thousand lines become twelve. The edge shows where things went wrong: slide along it.
- `lines`: `LogLine[]`
- `live?`: `boolean`
- `fold?`: `boolean`, default `true`
- `levels?`: `LogLevel[]`
- `defaultQuery?`: `string`, default `''`
- `label?`: `string`, default `'Logs'`
- `locale?`: `string`, default `'en-GB'`
- `empty?`: `React.ReactNode`, default `'Nothing was written yet.'`
- `actions?`: `React.ReactNode`

```tsx
const T0 = Date.UTC(2026, 11, 26, 9, 41, 2);
export function shopLog(i: number): LogLine {
  const at = T0 + i * 380, r = (n: number, k = 7) => ((i * 7919 + k * 104729) % 9973) % n, bad = i % 97 > 57 && i % 97 < 72;
  if (bad && i % 4 === 0) return { id: `l${i}`, at, level: 'error', source: 'shipping', text: `Carrier did not answer after ${3000 + r(9)} ms`, data: { order: `ord_${48200 + i}`, carrier: 'Noord Post', tries: 3, next: 'use the flat price of €4.95' } };
  if (i % 41 === 17) return { id: `l${i}`, at, level: 'warn', source: 'database', text: `Slow question: ${410 + r(300)} ms for the price list`, data: { rows: 1240, table: 'prices' } };
  if (i % 67 === 30) return { id: `l${i}`, at, source: 'deploy', text: 'Version 4.2.1 is live in Frankfurt', data: { by: 'Noor Visser', changes: 3 } };
  if (i % 3 === 0) return { id: `l${i}`, at, source: 'web', text: `GET /products/${2000 + r(900)} 200 in ${8 + r(60)} ms` };
  if (i % 3 === 1) return { id: `l${i}`, at, source: 'health', text: `GET /health 200 in ${1 + r(5)} ms` };
  return i % 6 === 5 ? { id: `l${i}`, at, source: 'web', text: `POST /cart 201 in ${20 + r(80)} ms` } : { id: `l${i}`, at, source: 'mail', text: `Receipt sent to customer_${900 + r(80)}` };
}
```

## Request panel (`request-panel`)

Try a request to an interface, see the answer, take the code. The request is the form. You change the address and the body where they stand.. On a phone: Everything you can change is marked and tall enough to press. The page does not zoom when you type.

Do: The page about one endpoint in your documentation. Give every parameter one plain sentence.
Avoid: Requests that change real data without a test key.

**RequestPanel** The request is the form: change the address and the body where they stand, send it, and the answer opens underneath. The code to copy changes along.
- `endpoint`: `RequestEndpoint`
- `values?`: `RequestValues`
- `defaultValues?`: `RequestValues`
- `onValuesChange?`: `(v: RequestValues) => void`
- `onSend`: `(request: ReturnType<typeof buildRequest>) => Promise<RequestAnswer> \| RequestAnswer`. Sends it. Throw to show that nothing came back.
- `note?`: `React.ReactNode`
- `languages?`: `RequestLang[]`, default `['curl', 'js', 'python']`
- `language?`: `'curl' \| 'js' \| 'python'`
- `onLanguageChange?`: `(l: RequestLang) => void`
- `sendLabel?`: `string`, default `'Send'`

## Terminal (`terminal`)

Commands and what they printed, one piece each. Lines that say nothing close up into a cut, so the error is never two hundred lines up.. On a phone: A row of keys the phone keyboard does not have. Slide over it to move the cursor.

Do: Build logs, install steps, a console in your product. Give it the output as it is. Colour codes work.
Avoid: Programs that draw their own screen, like an editor.

**Terminal** Every command is one piece with its own output. Lines that say nothing close up into a cut, so the error is never two hundred lines up.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `entries`: `TerminalEntry[]`
- `onRun?`: `(command: string) => void`
- `onStop?`: `(id: string) => void`
- `path?`: `string`, default `'~'`
- `suggestions?`: `string[]`, default `[]`
- `fold?`: `boolean`, default `true`
- `placeholder?`: `string`, default `'Type a command'`
- `label?`: `string`, default `'Terminal'`

## Trace view (`trace-view`)

Where the time of one request went, from seconds down to microseconds. Only the time that counted is dark. The rest could be slower and nobody would notice.. On a phone: Pinch to go deeper, slide to move, tap for the details. Rows are tall enough for a thumb.

Do: Finding out why one request was slow. Times are in milliseconds and may be fractions, so 0.004 is four microseconds.
Avoid: Tasks over days. Use Gantt for that.

**TraceView** Where the time went. The work that decided the end is dark, everything that could be slower without anyone noticing is pale. Pinch from seconds down to microseconds.
- `spans`: `TraceSpan[]`
- `title`: `React.ReactNode`
- `selected?`: `string \| null`
- `defaultSelected?`: `string \| null`, default `null`
- `onSelectedChange?`: `(id: string \| null) => void`
- `renderDetail?`: `(span: TraceSpan) => React.ReactNode`. Extra lines in the details of a span.
- `answers?`: `number`, default `3`
- `actions?`: `React.ReactNode`
- `maxRows?`: `number`, default `12`

## Uptime bars (`uptime-bars`)

Was it working? Ninety days at one glance, and the exact minutes when you ask. What was down is cut out of the day, at the hour it happened.. On a phone: Slide a finger over the days. You feel a stronger tap on a day with trouble.

Do: Status pages and the front page of a service. Mark slow apart from down. People feel the difference.
Avoid: Fewer than seven days.

**UptimeBars** Every day is a bar from midnight to midnight. When something was down, that piece is cut out of the day, at the hour it happened.
- `name`: `React.ReactNode`
- `days`: `UptimeDay[]`
- `now?`: `'up' \| 'slow' \| 'down'`, default `'up'`
- `selected?`: `string \| null`
- `defaultSelected?`: `string \| null`, default `null`
- `onSelectedChange?`: `(date: string \| null) => void`
- `locale?`: `string`, default `'en-GB'`
- `minBar?`: `number`, default `9`

```tsx
export function lastDays(n: number, cuts: Record<number, UptimeCut[]> = {}, since = Infinity): UptimeDay[] { return Array.from({ length: n }, (_, i) => { const ago = n - 1 - i; return { date: new Date(Date.UTC(2026, 11, 26) - ago * 864e5).toISOString().slice(0, 10), cuts: cuts[ago], unknown: ago > since || undefined, until: ago ? undefined : 581 }; }); }
```
