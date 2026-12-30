# For news and reading

## Long read (`long-read`)

A long text set like a good magazine. The lines bend around the first letter, and notes stand in the margin.. On a phone: There is no margin, so the text is cut open under the line and the note sits inside.

Do: Stories, essays, case studies, letters to customers. One picture that leaves the column for every four paragraphs. Together with `ReaderTools`.
Avoid: Help pages people scan. Use `Reading`. Notes longer than three sentences.

**LongRead** A long text, set like a good magazine: a capital the lines bend around, notes in the margin, pictures that leave the column.
- `title`: `React.ReactNode`
- `deck?`: `React.ReactNode`
- `byline?`: `React.ReactNode`
- `opening?`: `string`. The first paragraph, as plain text. Its first letter becomes the drop capital.
- `dropLines?`: `0 \| 2 \| 3 \| 4 \| 5`, default `4`
- `media?`: `React.ReactNode`. The opening picture.
- `look?`: `'cover' \| 'beside' \| 'plain'`, default `media ? 'cover' : 'plain'`
- `settings?`: `ReaderSettings`, default `{}`
- `level?`: `1 \| 2 \| 3`, default `1`

**Note** A note to the words just before it. It stands in the margin, and where there is no margin the text is cut open under that line.
- `children`: `React.ReactNode`
- `label?`: `string`, default `'Note'`
- `defaultOpen?`: `boolean`, default `false`

**Picture**
- `children`: `React.ReactNode`
- `caption?`: `React.ReactNode`
- `credit?`: `React.ReactNode`
- `span?`: `'text' \| 'wide' \| 'full' \| 'beside'`, default `'wide'`

**PullQuote** One sentence, taken out and set large.
- `by?`: `React.ReactNode`

## News stack (`news-stack`)

A front page with a different cut every day, and never a hole in it. You say how much each story matters, and the page lays itself out.. On a phone: One column with the same order of importance, and small pictures at the side to keep it moving.

Do: News, magazines, company news, what is on this week. `weight` 5 for one story a day at most. `inserts` for the weather, a puzzle or a box about yourself.
Avoid: Giving everything a 5. Then nothing is. Fewer than three stories on a wide page.

**NewsStack** A front page that lays itself out. Give it stories and how much each one matters. When that changes, everything moves to its new place.
- `stories`: `NewsStory[]`
- `label?`: `string`, default `'Front page'`
- `level?`: `2 \| 3`, default `2`
- `inserts?`: `{ after: number; node: React.ReactNode }[]`, default `[]`
- `onOpen?`: `(s: NewsStory) => void`
- `tool?`: `(s: NewsStory) => React.ReactNode`
- `briefsTitle?`: `string`, default `'In short'`
- `linkLabel?`: `(s: NewsStory) => string`

## Quote share (`quote-share`)

Turns a sentence people like into a picture they can send, in your own type. Mark a sentence, and it is cut out of the page as a card.. On a phone: Mark with a long press. The picture goes straight to the apps on the phone.

Do: Around the text of an article, a review or a speech. It works without a server: the picture is painted on the device.
Avoid: Around forms and code. Letting people cut out half a page. `max` keeps it short.

**QuoteCard** The sentence as a card, in your own type and colours.
- `quote`: `string`
- `by?`: `string`
- `source`: `string`
- `from?`: `string`
- `shape?`: `'square' \| 'wide' \| 'tall'`, default `'square'`
- `paper?`: `'page' \| 'tone' \| 'ink'`, default `'page'`

**QuoteShare** Wrap it around a text. Mark a sentence, and it is cut out of the page as a card to send.
- `source`: `string`. Your name on the card.
- `from?`: `string`
- `by?`: `string`
- `url?`: `string`
- `min?`: `number`, default `16`
- `max?`: `number`, default `240`
- `words?`: `Partial<Record<'cut' \| 'title' \| 'copy' \| 'copied' \| 'save' \| 'share' \| 'square' \| 'tall' \| 'wide' \| 'long', string>>`

```tsx
export function MarkSomething() { return <QuoteShare source="The Ferry" from="The last ferry out" by="Ingrid Vik, passenger" url="https://example.com/last-ferry" style={{ maxWidth: 560, padding: '24px 20px 70px' }}><Heading level={2} size="2xl">Mark a sentence below</Heading><Text size="lg" style={{ marginBlockStart: 14, lineHeight: 1.6 }} id="quote-me">You can be glad about a thing and still miss the other thing. She says it to the window. Then she packs up the thermos, because the horn goes in two minutes, and on this boat you do not wait for the horn.</Text></QuoteShare>; }
```

## Reader tools (`reader-tools`)

Size, spacing, line length and paper, for people who read for a while. You set the text by pulling at the text itself.. On a phone: The marks are as large as a thumb. In a `Popover` it rises from the bottom.

Do: With `LongRead`: give both the same value. `useReaderSettings` keeps the choice for next time. A sample from the text people are reading.
Avoid: Resetting it for every article. Changing the size of the whole app with it.

**ReaderTools** You set the text by pulling at the text: a corner for size, a line for spacing, an edge for width.
- `value?`: `ReaderSettings`
- `defaultValue?`: `ReaderSettings`, default `{}`
- `onValueChange?`: `(v: ReaderSettings) => void`
- `sample?`: `string`, default `'A boat that leaves every day at the same time is a kind of clock, and on Hestøy nobody owned another one that mattered.'`
- `papers?`: `{ id: NonNullable<ReaderSettings['paper']>; label: string }[]`, default `[...PAPERS]`
- `faces?`: `boolean`, default `true`
- `words?`: `Partial<Record<'size' \| 'spacing' \| 'width' \| 'paper' \| 'face' \| 'own' \| 'plain' \| 'reset' \| 'help', string>>`

```tsx
export function OnItsOwn() { return <div className="sz-card" style={{ maxWidth: 440, padding: 18 }}><ReaderTools /></div>; }
```
