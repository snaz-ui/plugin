# Forms

## Address field (`address-field`)

One envelope instead of seven boxes. People write their address, and it finds the street, the town and the postcode. When nothing is missing, the stamp gets its postmark with the town and the postcode on it.. On a phone: Room to write with a thumb, a stamp big enough to tap, and the countries rise as a sheet.

Do: Save `text` for the label on the parcel. The parts are for search, tax and delivery prices. Put the countries you deliver to in `only` or `suggested`. Give a `lookup` if you have an address service. It gets what people type, so say so in your privacy text.
Avoid: Asking again for a town or a postcode somewhere else in the same form. Blocking people whose address looks unusual. They can say that it is right as it is, and `sure` tells you.

**AddressField** One box for an address. People write it the way they would on an envelope, and it finds the street, the town and the postcode by itself.
- `value?`: `string`. The address as people write it, with line breaks.
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string, details: AddressValue) => void`
- `country?`: `string`. Two letters. Left out, it is guessed from the device, and it follows what people write.
- `defaultCountry?`: `string`
- `onCountryChange?`: `(country: string) => void`
- `suggested?`: `string[]`. Countries to put first.
- `only?`: `string[]`
- `locale?`: `string`, default `'en'`
- `lookup?`: `(asked: AddressValue, signal: AbortSignal) => Promise<AddressMatch[]>`. Finds addresses while people type. The field itself never sends a letter anywhere: this function is the only way out, and it is yours.
- `words?`: `Partial<AddressWords>`. The words of the field, for another language.

```tsx
export function Delivery() {
  const [v, set] = React.useState<AddressValue>();
  return (
    <Card style={{ maxWidth: 480 }}>
      <CardHeader><CardTitle>Where should it go?</CardTitle><CardDescription>Two linen shirts, size M. They leave the shop on Monday.</CardDescription></CardHeader>
      <Field label="Delivery address"><AddressField defaultCountry="GB" suggested={['GB', 'IE', 'DE', 'FR']} onValueChange={(_, d) => set(d)} /></Field>
      <CardFooter style={{ justifyContent: 'space-between' }}><Text size="sm" ink={2}>{v?.complete ? 'Arrives on Wednesday' : 'Free from 60 GBP'}</Text><Button disabled={!v?.complete}>Continue</Button></CardFooter>
    </Card>
  );
}
```

## Amount (`amount`)

One number, changed the way your product chose. Steps, a drag, a bar, a knob, a wheel or writing it: the same part, one setting.. On a phone: Bar, knob and wheel are made for a thumb. Steps have large buttons.

Do: Use a wheel or steps for small ranges, a bar or a knob for feeling your way.
Avoid: Phone numbers and codes. Those are not amounts.

**Amount** One number, changed the way your product likes: steps, a drag, a bar, a knob, a wheel, or just writing it.
- `label`: `string`. What the number is: "Guests".
- `value?`: `number`
- `defaultValue?`: `number`
- `onValueChange?`: `(value: number) => void`
- `min?`: `number`
- `max?`: `number`
- `step?`: `number`
- `unit?`: `string`
- `way?`: `'steps' \| 'drag' \| 'slide' \| 'dial' \| 'wheel' \| 'type'`. Use this mechanism here, whatever the product chose: steps, drag, slide, dial, wheel or type.
- `disabled?`: `boolean`
- `className?`: `string`

```tsx
export function FollowsTheProduct() { return <div style={{ maxWidth: 260 }}><Amount label="Guests" min={1} max={12} defaultValue={4} /></div>; }
```

## Card field (`card-field`)

Card number, expiry and security code in one field that moves along by itself. One field for the whole card. It moves on by itself as each part is right.. On a phone: The number gets its own row, with the date and code under it. Phones offer the saved card or the camera.

Do: Send the numbers straight to your payment company. Never save them yourself. If your payment company has its own card field, use that one. It is safer. Show `error` under the field. It only appears when something is wrong.
Avoid: Asking for the brand. The number already says it. Asking for the name on the card unless your bank needs it.

**CardField** Card number, expiry and security code as one field. Hand the numbers straight to your payment provider and never store or log them. If your provider has its own hosted card field, using that keeps the numbers off your site altogether. The values are left out of the form's own data on purpose, so they cannot be sent to your server by accident.
- `onValueChange?`: `(card: CardValue) => void`
- `size?`: `'md' \| 'lg'`, default `'md'`
- `disabled?`: `boolean`
- `invalid?`: `boolean`
- `labels?`: `{ number: string; expiry: string; code: string }`, default `{ number: 'Card number', expiry: 'Expiry date', code: 'Security code' }`

```tsx
export function Checkout() {
  const [card, set] = React.useState<CardValue>();
  return (
    <Card pad="lg" style={{ maxWidth: 460 }}>
      <CardHeader><CardTitle>Pay €64.00</CardTitle></CardHeader>
      <FieldGroup>
        <Field label="Card" error={card?.error} hint={card?.complete ? `${card.brandName ?? 'Card'} ending in ${card.number.slice(-4)}` : 'To try it, type 4242 all the way.'}><CardField onValueChange={set} /></Field>
        <Field label="Postcode"><Input autoComplete="postal-code" placeholder="4050-262" style={{ maxWidth: 160 }} /></Field>
      </FieldGroup>
      <CardFooter><Button size="lg" block disabled={!card?.complete}>Pay €64.00</Button></CardFooter>
    </Card>
  );
}
```

## Checkbox (`checkbox`)

Picks any number of things, or agrees to one. Twelve boxes that answer you differently: one stroke, a stamp, a drop, a leaf. Any look can borrow the answer of another with `feel`.. On a phone: The box grows to 24px and the whole row is a 44px target.

Do: Pass `label`, so the words can be tapped too. Write labels as yes: "Send me receipts". Add a `parent` box when there are more than about five.
Avoid: Settings that change right away. Use a switch. Picking exactly one. Use a radio group.

**Checkbox** For choices that wait for a Save button, and for picking several things. If it takes effect at once, use a switch.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `label?`: `React.ReactNode`. Text beside the box. The whole row can be tapped.
- `hint?`: `React.ReactNode`. A second, quieter line under the label.

**CheckboxGroup** Several checkboxes, one list of values. Add `allValues` and a `<Checkbox parent>` first to get "select all" with a half-way state.
- `orientation?`: `'vertical' \| 'horizontal'`, default `'vertical'`

```tsx
const EXPORTS = [['orders', 'Orders', '2,318 rows'], ['customers', 'Customers', '940 rows'], ['refunds', 'Refunds', '37 rows'], ['payouts', 'Payouts', 'Weekly, since March 2024']] as const;
export function SelectAll() {
  const [v, set] = React.useState<string[]>(['orders', 'refunds']);
  return (
    <Card style={{ maxWidth: 400 }}>
      <CardHeader><CardTitle>Export your shop</CardTitle><CardDescription>One spreadsheet for each thing you tick.</CardDescription></CardHeader>
      <CheckboxGroup value={v} onValueChange={set} allValues={EXPORTS.map(e => e[0])} aria-label="What to export">
        <Checkbox parent label="Everything" />
        {EXPORTS.map(([id, name, note]) => <Checkbox key={id} value={id} label={name} hint={note} />)}
      </CheckboxGroup>
      <CardFooter><Button block disabled={!v.length}>{v.length ? `Export ${v.length} ${v.length === 1 ? 'sheet' : 'sheets'}` : 'Nothing ticked'}</Button></CardFooter>
    </Card>
  );
}
```

## Choice cards (`choice-card`)

Big options with a price, an icon or a reason. Pick one or several. The card you pick does something of its own: the block opens around it, a seam is sewn round it, or it is thrown on top of the pile.. On a phone: Side-by-side cards stack, and the whole card is the target.

Do: When people need more than a word to decide: plans, delivery, rooms. Put what differs in the same place on every card. Use `children` for the follow-up question. It opens inside the card.
Avoid: More than about five cards. Cards that go to another page. Those are links.

**ChoiceCardGroup** Options big enough to hold a price, an icon and a reason, cut from one block.
- `multiple?`: `false`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `axis?`: `'x' \| 'y'`, default `'y'`. Side by side (`x`) or stacked (`y`).
- `stackOnPhones?`: `boolean`, default `true`. Side-by-side cards stack on phones, and wherever each would be narrower than 150px. Turn it off for short tiles like sizes.
- `name?`: `string`
- `disabled?`: `boolean`
- `required?`: `boolean`
- `tone?`: `string`

**ChoiceCard**
- `value`: `string`
- `title`: `React.ReactNode`
- `description?`: `React.ReactNode`
- `icon?`: `React.ReactNode`
- `aside?`: `React.ReactNode`. Price, time or another short fact, on the far side.
- `disabled?`: `boolean`
- `children?`: `React.ReactNode`. Shown only while this card is picked: a date, an address, the small print.

```tsx
export function Delivery() {
  return (
    <div style={{ maxWidth: 460, display: 'grid', gap: 14 }}>
      <Heading level={3}>How should it get to you?</Heading>
      <ChoiceCardGroup defaultValue="courier" aria-label="Delivery">
        <ChoiceCard value="post" icon={<Package />} title="Post" description="Tuesday 29 December" aside="Free" />
        <ChoiceCard value="courier" icon={<Bike />} title="Bike courier" description="Today, before 19:00" aside="€6.50"><Input aria-label="Note for the courier" placeholder="Note for the courier" /></ChoiceCard>
        <ChoiceCard value="pickup" icon={<Store />} title="Pick up in Graça" description="Ready in 40 minutes" aside="Free"><Text size="sm" ink={2}>Rua da Graça 112, open until 20:00.</Text></ChoiceCard>
      </ChoiceCardGroup>
      <Button size="lg" block>Continue</Button>
    </div>
  );
}
```

## Contact form (`contact-form`)

It starts with "Dear" and ends with your name. It says who answers, and when. A letter you sign, with a promise. On a phone: The paper takes the full width, and the text you write is never smaller than 16 px.

Do: Say who answers and by when, and keep to it. Two to five topics send it to the right desk.
Avoid: Asking for a phone number, a company or a subject line you will not use. Hiding your phone number behind it.

**ContactForm** A letter you sign, not a form you fill in. It says who answers, and when.
- `to`: `string`. Who it is for, after "Dear": a person or your product.
- `onSend`: `(v: ContactMessage) => Answer`
- `topics?`: `string[]`. Two to five words people can pick from, so it lands on the right desk.
- `answers?`: `{ name: string; photo?: string; when: string }`
- `defaultName?`: `string`, default `''`
- `defaultEmail?`: `string`, default `''`
- `placeholder?`: `string`, default `'What can we do for you?'`
- `limit?`: `number`, default `4000`
- `formProps?`: `AskFormProps`. Anything for the `<form>`, like `action`. It posts unless you say otherwise.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function InAPage() { return <Moment kind="contact" world={shop} name="Orrin" layout="split" page={false}><ContactForm to="Orrin" topics={['My order', 'A repair', 'Something else']} answers={{ name: 'Inês Duarte', when: 'by Monday at 10:00' }} placeholder="Tell us what happened. A number from your order helps." onSend={() => wait(900)} /></Moment>; }
```

## Cookie choice (`cookie-choice`)

A page or a settings panel where people decide which cookies come in. Every cookie waits outside until you carry it in.. On a phone: Full width. Each row is one large target, and both answers stay side by side.

Do: A cookie page, or the privacy part of your settings. Inside a `Moment`, when you ask before the first page. With the same `storageKey` as `CookieConsent`: one answer counts for both, and `useCookieChoice` reads it.
Avoid: Starting with a kind already inside. Calling something needed when the page works without it. Asking at all if you only store what is needed.

**CookieChoice** Every kind of cookie starts outside. You carry in what you want, or keep it all out with one press.
- `categories`: `CookieCategory[]`. What you would like to store. Everything that is not `required` starts outside.
- `onChoice?`: `(ids: string[]) => void`. Gets the ids that were allowed. Load nothing before this runs.
- `storageKey?`: `string \| false`, default `'cookie-choice'`. Where the answer is kept. The same name as in `CookieConsent`, so the banner does not ask again. `false` leaves it to you.
- `version?`: `string`, default `'1'`. Change it when you add a kind, and people are asked again.
- `links?`: `React.ReactNode`. A link to what you store and for how long.
- `words?`: `Partial<Words>`

```tsx
const SHOP: CookieCategory[] = [{ id: 'need', label: 'Your basket', text: 'Keeps what you picked, and keeps you signed in.', required: true }, { id: 'count', label: 'Counting visits', text: 'Tells us which pages are read. Kept on our own server for 30 days.' }, { id: 'film', label: 'Films from elsewhere', text: 'Plays them here. The film site then sees that you watched.' }];
export function Choice() { return <CookieChoice storageKey={false} categories={SHOP} links={<Link href="#stored">What we store</Link>} />; }
```

## Currency field (`currency-field`)

An amount of money, written the way people write it. Type 2.5k and it becomes 2,500, with the sign and the cents where that country puts them.. On a phone: Opens the number keypad. The big version fills the screen and shrinks to fit long amounts.

Do: Set `currency` and `locale`. The symbol goes on the right side by itself. Use `big` when the amount is the whole point of the screen. Pasting "$1,299.00" or "1.299,00 €" both work.
Avoid: Amounts that are not money. Use a number field. Making people type the decimals.

**CurrencyField** An amount of money. Separators appear while people type, and "2.5k" becomes 2,500.
- `value?`: `number \| null`. The amount in whole units: 12.5 is 12 euros and 50 cents.
- `defaultValue?`: `number \| null`, default `null`
- `onValueChange?`: `(value: number \| null) => void`
- `currency?`: `string`, default `'USD'`. A three-letter code: "EUR", "INR", "JPY". Sets the symbol and the decimal places.
- `locale?`: `string`, default `'en'`. How numbers are written: "en", "de", "en-IN".
- `max?`: `number`. The most that can go in.
- `big?`: `boolean`. One huge number on its own, for sending money or setting a price. It shrinks to fit.
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`

```tsx
export function SendMoney() {
  const [v, set] = React.useState<number | null>(248.5), over = (v ?? 0) > 1840.22;
  return (
    <Card pad="lg" style={{ maxWidth: 400 }}>
      <div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><Avatar name="Kwame Boateng" /><div><Text weight="medium">Kwame Boateng</Text><Text size="xs" ink={2}>Last paid on 2 December</Text></div></div>
      <div style={{ textAlign: 'center' }}><CurrencyField big aria-label="Amount" currency="EUR" value={v} onValueChange={set} max={1840.22} /><Text size="sm" ink={2} num tone={over ? 'bad' : undefined} style={over ? { color: 'var(--sz-bad-text)' } : undefined}>{over ? 'That is more than you have' : 'You have €1,840.22'}</Text></div>
      <div style={{ display: 'flex', gap: 8, justifyContent: 'center' }}>{[20, 50, 100].map(n => <Button key={n} variant="plate" size="sm" onClick={() => set(x => Math.round(((x ?? 0) + n) * 100) / 100)}>+ €{n}</Button>)}</div>
      <Button size="lg" block disabled={!v || over}>Send money</Button>
    </Card>
  );
}
```

## Field (`field`)

Ties a label, help and an error to the thing they are about. A mistake never looks alike: a tab cut from the field, a note in the margin, a speech bubble, a drop. It says how to fix it, and goes when you do.. On a phone: Same shape. Tapping the label also opens the keyboard.

Do: Give every control a visible label. Leave `error` out and the field finds the words: it knows the label, the limits and what is typed so far. Give an `example` for emails, links and codes. The message shows it. Mark the optional fields, not the required ones.
Avoid: Errors that only say "Invalid". Checking while someone types for the first time. The field waits until they leave it.

**Field** Joins a control to its label, help and error, for the eye and for screen readers. It keeps quiet while someone types, speaks when they leave, and stops the moment the answer is right.
- `label?`: `React.ReactNode`
- `hint?`: `React.ReactNode`
- `error?`: `React.ReactNode`
- `example?`: `string`
- `optional?`: `boolean`
- `layout?`: `'stack' \| 'row'`, default `'stack'`
- `orientation?`: `'vertical' \| 'horizontal'`
- `pencil?`: `string \| Omit<PencilProps, 'children'>`

**FieldError** Shows by itself when the field is wrong, and says how to fix it. A tab cut from the field's own corner: it opens like a cut, and turns into a tick as it closes.
- `errors?`: `({ message?: string } \| undefined)[]`

```tsx
export function Overview() {
  return (
    <Card style={{ maxWidth: 460 }}>
      <FieldSet>
        <FieldLegend>Your studio page</FieldLegend>
        <FieldGroup>
          <Field label="Studio name"><Input defaultValue="Kiln & Clay" autoComplete="organization" /></Field>
          <Field label="Web address" hint="You can change this once every 30 days."><Input defaultValue="kiln-and-clay" end=".myshop.com" autoCapitalize="none" /></Field>
          <Field label="VAT number" optional><Input placeholder="PT 501 964 843" /></Field>
          <Field layout="row" label="Show opening hours" hint="Visitors see when the studio is open."><Switch defaultChecked /></Field>
        </FieldGroup>
      </FieldSet>
      <CardFooter><Button>Save page</Button><Button variant="ghost">Preview</Button></CardFooter>
    </Card>
  );
}
```

## Form (`form`)

Checks the fields, saves, and says plainly what went wrong. The button counts what is left to fix, and takes you there.. On a phone: After a failed try it opens on the first wrong field with the keyboard up. The unsaved bar stays above the home line.

Do: Give every `Field` a `name`. That is how errors find it. Return `{ errors: { email: "…" } }` from `onSave` and each message lands on its field. Use `FormUnsavedBar` on settings pages, and a plain button on short forms.
Avoid: A disabled button with no reason. Let people press it and tell them what is missing. Checking a field while someone is still typing in it.

**Form** Checks the fields, saves, shows what the server says, and knows when something has not been saved. Give each `Field` a `name`.
- `onSave?`: `(values: V, more: { /** The fields that were filled in by AI and that nobody has kept yet. */ pencil: string[] }) => void \| FormResult \| Promise<void \| FormResult>`. Runs once everything passes. Return a promise and the button shows it. Return `{ errors }` or `{ error }` when the server refuses, or throw.
- `pencil?`: `keyof typeof PENCIL`, default `'unsure'`. When AI filled something in. `unsure` refuses to send while a value it was not sure of is open, `block` while any of them is, `allow` never.
- `errors?`: `FormErrors`. Errors you already have, by field name.
- `onDiscard?`: `() => void`. Runs when someone throws their changes away. Needed only for values you keep in your own state.

**FormSubmit** Sends the form. Turns while it saves, then shows a tick. After a failed try it counts what is left, and pressing it goes to the next one.
- `variant?`: `'solid' \| 'soft' \| 'plate' \| 'ghost' \| 'link' \| 'default' \| 'secondary' \| 'outline' \| 'destructive'`. How loud it is. One `solid` per view. shadcn names (`default`, `secondary`, `destructive`, `outline`, `link`) work too.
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
- `saved?`: `string`, default `'Saved'`
- `left?`: `(count: number) => string`, default `n => `${n} left to fix``

**FormUnsavedBar** Rises from the bottom when something has changed and has not been saved yet.
- `save?`: `string`, default `'Save'`
- `discard?`: `string`, default `'Discard'`
- `warn?`: `boolean`, default `true`

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function BookAStudio() {
  return (
    <Card pad="lg" style={{ maxWidth: 460 }}>
      <CardHeader><CardTitle>Book the ceramics studio</CardTitle><CardDescription>Saturday 9 January, 10:00 to 13:00. Clay is included.</CardDescription></CardHeader>
      <Form<{ email: string }> onSave={async v => { await wait(1100); if (v.email === 'ines@duarte.studio') return { errors: { email: 'This email already has a booking that day.' } }; }}>
        <FormErrorSummary />
        <Field name="name" label="Name" validate={v => v ? null : 'Tell us who is coming.'}><Input autoComplete="name" placeholder="Ines Duarte" /></Field>
        <Field name="email" label="Email" validate={v => !v ? 'We send the door code here.' : /^[^\s@]+@[^\s@]+\.[^\s@.]+$/.test(String(v)) ? null : 'That is missing an @ or an ending.'}><Input type="email" autoComplete="email" placeholder="ines@duarte.studio" /></Field>
        <Field name="people" label="People"><NumberField min={1} max={6} defaultValue={2} /></Field>
        <Field name="rules" validate={v => v ? null : 'Please agree to the studio rules.'}><Checkbox label="I will clean the wheel after I use it" /></Field>
        <CardFooter><FormSubmit size="lg" block saved="Booked">Book for €48</FormSubmit></CardFooter>
      </Form>
    </Card>
  );
}
```

## Inline edit (`inline-edit`)

Click a piece of text, change it, press Enter. No form, no dialog. The words stay exactly where they are. Only the page around them opens.. On a phone: A dotted line shows what can be changed. A tick and a cross appear under the text, big enough for a thumb.

Do: Put it inside your heading or paragraph. It takes that font. Return a promise from `onSave` to show it saving. Throw an error with a plain sentence to refuse a change.
Avoid: A page that is all fields. Use a form. Facts about one person or thing are fine. Anything that is hard to undo.

**InlineEdit** Text that turns into a field when you click it. It takes the font of whatever it sits in, so put it inside your heading.
- `label`: `string`. What this is, for screen readers: "Project name".
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `onSave?`: `(value: string) => unknown`. Runs before the change sticks. Return a promise to show it saving. Throw an `Error` to refuse: its message shows and the text stays open.
- `validate?`: `(value: string) => string \| null \| undefined \| false`. Return a message when the text will not do.
- `placeholder?`: `string`, default `'Add text'`
- `multiline?`: `boolean`. Several lines. Shift with Enter starts a new one, or Enter on a phone.
- `required?`: `boolean`. Emptying it puts the old text back.
- `blur?`: `'save' \| 'cancel'`, default `'save'`. What a click elsewhere does.
- `buttons?`: `'touch' \| 'always' \| 'never'`, default `'touch'`. The tick and cross. Phones have no Esc key, so they show there by default.
- `maxLength?`: `number`
- `disabled?`: `boolean`
- `name?`: `string`

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function EventDetails() {
  return (
    <Card pad="lg" style={{ maxWidth: 460 }}>
      <div style={{ display: 'grid', gap: 10 }}>
        <Heading level={3} size="2xl"><InlineEdit label="Event name" required defaultValue="Winter menu tasting" onSave={() => wait(800)} /></Heading>
        <Text ink={2}><InlineEdit multiline label="Notes" defaultValue="Seven small plates and two pairings. Noor is allergic to walnuts, so the kitchen swaps the third course." placeholder="Add notes for the kitchen" /></Text>
      </div>
      <div style={{ display: 'grid', gridTemplateColumns: 'auto 1fr', gap: '14px 24px', alignItems: 'baseline', fontSize: 'var(--sz-t-sm)' }}>
        <Text size="sm" ink={3}>Where</Text><InlineEdit label="Place" defaultValue="Rua das Flores 41, upstairs" />
        <Text size="sm" ink={3}>Guests</Text><InlineEdit label="Number of guests" defaultValue="12" validate={v => /^\d+$/.test(v) ? null : 'Write it as a number.'} />
        <Text size="sm" ink={3}>Dress code</Text><InlineEdit label="Dress code" placeholder="Add a dress code" />
      </div>
    </Card>
  );
}
```

## Input (`input`)

One line of text. Every look has its own way to wake up, say yes, say no and let go of the text. A line, a ball or a leaf goes with your cursor.. On a phone: Grows to 46px with 16px text, so the screen never zooms in. The right keyboard opens for emails, numbers and links.

Do: Set `type` and `autoComplete` so the phone can fill it in. Keep the label above the field. A placeholder disappears when people start typing. Put units and icons inside with `start` and `end`.
Avoid: Using the placeholder as the label. More than a few words of help inside the field.

**Input** Set `type`, `inputMode` and `autoComplete`: they choose the right phone keyboard and let the phone fill it in.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `clearable?`: `boolean`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`

```tsx
export function Overview() {
  return (
    <Card style={{ maxWidth: 440 }}>
      <CardHeader><CardTitle>Where should we send it?</CardTitle><CardDescription>The print arrives in 3 to 5 working days.</CardDescription></CardHeader>
      <FieldGroup>
        <Field label="Full name"><Input autoComplete="name" defaultValue="Ingrid Solheim" /></Field>
        <Field label="Email" hint="Only for the tracking link."><Input type="email" autoComplete="email" start={<Mail />} placeholder="you@example.com" /></Field>
        <Field label="Address"><Input autoComplete="street-address" start={<MapPin />} defaultValue="Markveien 35, 0554 Oslo" clearable /></Field>
      </FieldGroup>
      <CardFooter><Button block>Continue to payment</Button></CardFooter>
    </Card>
  );
}
```

## Markdown field (`markdown-field`)

A text area that shows what its marks do. Bold looks bold, and what you store is plain text. The marks stay, but step back. Where the cursor stands they come forward again.. On a phone: The tools slide under the thumb. It is a real text area, so every keyboard, dictation and spelling help work as usual.

Do: Notes, comments, descriptions, posts, answers to customers. Copy from a web page, a mail or a table: it arrives as Markdown, without scripts, styles or pictures. Show it with `<Markdown breaks>{text}</Markdown>`, so lines end where people ended them. Take `markdownFromHtml` for pages you already have.
Avoid: People who should never see a star or a hash. Take an editor without marks, such as ProseMirror or Lexical. We do not build one, because phone keyboards change such a page before the editor knows, and only years of work make that safe. Pictures between the lines, comments on a word, or two people writing at once. ProseMirror is made for that. It is older and steady, and needs about eleven packages. Lexical has more ready-made parts, and is not at version 1 yet. More than 60,000 characters. It still works, but shows plain text.

**MarkdownField** A real text area that shows what its marks do. What is stored is plain text.
- `value?`: `string`. The text, as Markdown.
- `defaultValue?`: `string`, default `''`
- `onValueChange?`: `(value: string) => void`
- `rows?`: `number`, default `6`. Lines to show when it is empty.
- `maxRows?`: `number`, default `16`
- `tools?`: `readonly (readonly MarkdownTool[])[] \| false`, default `TOOLS`. The tools, in groups. `false` leaves only the shortcuts.
- `preview?`: `boolean \| Omit<MarkdownProps, 'children'>`, default `true`. Shows how it will read. Give it the props of `Markdown`, or `false` to leave it out.
- `footer?`: `React.ReactNode`. Buttons or text on the bottom edge.
- `words?`: `Partial<typeof WORDS>`

```tsx
const NOTE = `# Kiln day at Oost
Saturday, **27 December**. Bring *dry* pieces only.

## Before you come
- [x] Glaze is dry
- [x] Name scratched into the foot
- [ ] Cone 6 clay, ~~no~~ earthenware

1. Load from the back
2. Leave a finger between pots
   1. two for lids

> Ines opens the door at 9. Ring twice.

Prices are on [the studio page](https://example.com/kiln), or call \`020 555 0142\`.`;
export function KilnDay() {
  const [text, set] = React.useState(NOTE);
  return (
    <Card style={{ maxWidth: 600 }}>
      <CardHeader><CardTitle>Note to 14 members</CardTitle><CardDescription>Keramiek Oost</CardDescription></CardHeader>
      <MarkdownField aria-label="Note" value={text} onValueChange={set} rows={10} maxRows={18} />
      <CardFooter><Button>Send to everyone</Button><Button variant="ghost" tone="neutral" onClick={() => set(NOTE)}>Start again</Button></CardFooter>
    </Card>
  );
}
```

## Masked input (`masked-input`)

A field that knows the pattern: dates, number plates, account numbers, or your own. The field is cut into the pieces of the pattern. Each piece fills, closes and goes red by itself.. On a phone: Patterns of digits open the number keys, the others open capitals. The cursor never jumps.

Do: Things with one fixed shape: a date of birth, a plate, an IBAN, a member number. Write the pattern: `0` for a digit, `A` for a letter, `*` for both. Put it in a `Field`, so people read what is wrong.
Avoid: Phone numbers and card numbers: `PhoneField` and `CardField` know more about them. Picking a day in the coming weeks: use `DatePicker`. Names and addresses. They have no pattern.

**MaskedInput** One real text field, cut into the pieces of a pattern.
- `mask`: `string \| Mask`. `"00-000"`, or one of `dateMask()`, `timeMask()`, `cardDateMask()`, `ibanMask()`, `plateMask('PT')`.
- `value?`: `string`
- `defaultValue?`: `string`, default `''`
- `onValueChange?`: `(value: string, detail: MaskedDetail) => void`
- `unfinished?`: `string`. Said when people leave it half done.
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

```tsx
const PT = { PT: 'Portugal', ES: 'Spain', FR: 'France', GB: 'United Kingdom', NL: 'Netherlands', IN: 'India', BR: 'Brazil' } as const;
export function InsureACar() {
  const [land, setLand] = React.useState<PlateCountry>('PT');
  return (
    <Card style={{ maxWidth: 460 }}>
      <CardHeader><CardTitle>Insure your car</CardTitle><CardDescription>Three answers, then you see the price</CardDescription></CardHeader>
      <Form onSubmit={e => e.preventDefault()}><FieldGroup>
        <Field label="Date of birth"><MaskedInput name="born" mask={dateMask('dd/mm/yyyy', { max: '2008-12-26' })} defaultValue="04/06/1994" autoComplete="bday" required /></Field>
        <div style={{ display: 'grid', gridTemplateColumns: 'minmax(0, 1fr) minmax(0, 1fr)', gap: 12 }}>
          <Field label="Country"><NativeSelect value={land} onChange={e => setLand(e.target.value as PlateCountry)}>{Object.entries(PT).map(([k, n]) => <option key={k} value={k}>{n}</option>)}</NativeSelect></Field>
          <Field label="Number plate"><MaskedInput key={land} name="plate" mask={plateMask(land)} defaultValue={land === 'PT' ? 'BD-41' : ''} required /></Field>
        </div>
        <Field label="Account for the yearly amount" hint="The country decides how long it is."><MaskedInput name="iban" mask={ibanMask()} defaultValue="PT500002012312345678" required /></Field>
        <Button type="submit" size="lg" block>See the price</Button>
      </FieldGroup></Form>
    </Card>
  );
}
```

## Mention field (`mention-field`)

A text area where @ names a person and / runs a command. What you store stays plain text. A name is two pieces. One Backspace leaves the first name, the next takes it all.. On a phone: The list is as wide as the field and stays above the keyboard. It works with keyboards that write whole words.

Do: Comments, notes and tasks where people call each other. Give `people` a function when there are more than a few hundred. Show stored text with `MentionText`.
Avoid: A chat with an assistant: use `Composer`. Picking people without writing: use `Combobox` or `TagsInput`.

**MentionField** A text area that knows people and commands. What is stored stays plain text.
- `people?`: `readonly MentionPerson[] \| ((query: string) => Promise<readonly MentionPerson[]>)`, default `[]`. Everybody who can be named, or a function that finds them while people type.
- `commands?`: `readonly MentionCommand[]`. Opened with a slash.
- `onCommand?`: `(id: string) => void`. Runs when a command was chosen.
- `value?`: `MentionValue`. The text, and beside it who is named where.
- `defaultValue?`: `MentionValue \| string`
- `onValueChange?`: `(value: MentionValue) => void`
- `rows?`: `number`, default `3`. Lines to show when it is empty.
- `maxRows?`: `number`, default `12`
- `sign?`: `string`, default `'@'`. The sign for people.
- `footer?`: `React.ReactNode`
- `words?`: `Partial<Record<'people' \| 'commands' \| 'looking' \| 'failed', string>>`

**MentionText** Shows what a `MentionField` stored. Everything in it is text, so nothing from outside can run.
- `value`: `MentionValue`
- `href?`: `(id: string) => string`
- `onPress?`: `(id: string) => void`

```tsx
const TEAM: MentionPerson[] = [{ id: 'ines', name: 'Inês Duarte', hint: 'Kitchen' }, { id: 'ingrid', name: 'Ingrid Solheim', hint: 'Bookings' }, { id: 'tomas', name: 'Tomás Berg', hint: 'Wine' }, { id: 'nadia', name: 'Nadia Rahmani', hint: 'Dining room' }, { id: 'jonas', name: 'Jonas Weber', hint: 'Kitchen' }, { id: 'mei', name: 'Mei Lin Zhao', hint: 'Desserts' }, { id: 'all', name: 'Everybody tonight', hint: '14 people' }];
const DO: MentionCommand[] = [{ id: 'due', name: 'due', hint: 'Set a day', icon: <CalendarClock /> , text: 'by Tuesday' }, { id: 'flag', name: 'flag', hint: 'Put it on top', icon: <Flag /> }, { id: 'give', name: 'give', hint: 'Hand it to somebody', icon: <UserRoundPlus /> }];
const START: MentionValue = { text: '@Inês Duarte the last table of the evening is allergic to nuts. @Tomás Berg please open the Bical early.', mentions: [{ id: 'ines', from: 0, to: 12 }, { id: 'tomas', from: 64, to: 75 }] };
export function NoteForTheKitchen() {
  const [v, set] = React.useState(START), [flag, setFlag] = React.useState(false), who = [...new Set(v.mentions.map(m => m.id))].length;
  return (
    <Card style={{ maxWidth: 480 }}>
      <CardHeader><CardTitle>Note for tonight{flag ? ', on top' : ''}</CardTitle></CardHeader>
      <Field label="Tell the team" hint="Type @ for a person, / for a command."><MentionField value={v} onValueChange={set} people={TEAM} commands={DO} onCommand={id => { if (id === 'flag') setFlag(true); }} rows={4} name="note" /></Field>
      <CardFooter><Button disabled={!v.text.trim()}>{who ? `Tell ${who} ${who === 1 ? 'person' : 'people'}` : 'Save the note'}</Button></CardFooter>
    </Card>
  );
}
```

## Number field (`number-field`)

A number you can type, tap up and down, hold, or drag. Pull the label sideways and the number rolls like a counter.. On a phone: Minus and plus are 46px wide, one on each side, so a thumb cannot miss. Hold to go faster.

Do: For amounts people nudge: guests, quantity, size. Set `min` and `max`, so the buttons stop where they should. Give it a `unit` or a `format`.
Avoid: Phone numbers, card numbers and codes. They are text. Big jumps. Use a slider.

**NumberField** A number people can type, step, hold or drag. Shift takes big steps, Alt takes small ones.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `steppers?`: `'sides' \| 'end' \| 'none'`, default `'sides'`. Where the minus and plus go. `sides` is easiest with a thumb.
- `icon?`: `React.ReactNode`. An icon or a letter inside the field. Drag it sideways to change the number.
- `label?`: `React.ReactNode`. A label above the field that can be dragged too. Inside a `Field`, use the field's own label.
- `unit?`: `React.ReactNode`. Quiet text after the number: "kg", "per person".
- `placeholder?`: `string`
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `dragStep?`: `number`, default `4`. Pixels of dragging for one step.

```tsx
const between: React.CSSProperties = { display: 'flex', alignItems: 'center', justifyContent: 'space-between', gap: 16 };
const ROOMS = [['Adults', 'Ages 13 and up', 2, 1, 8], ['Children', 'Ages 2 to 12', 1, 0, 6], ['Pets', 'Bringing a service animal is free', 0, 0, 2]] as const;
export function Guests() {
  return (
    <Card style={{ maxWidth: 420 }}>
      {ROOMS.map(([name, note, start, min, max], i) => (
        <React.Fragment key={name}>
          {i > 0 && <Separator />}
          <div style={between}><div style={{ minWidth: 0 }}><Text weight="medium">{name}</Text><Text size="xs" ink={2}>{note}</Text></div><NumberField aria-label={name} defaultValue={start} min={min} max={max} style={{ width: 144, flex: 'none' }} /></div>
        </React.Fragment>
      ))}
    </Card>
  );
}
```

## Code field (`otp-field`)

The six numbers from a text message or an authenticator app. One ring glides from box to box, and a wrong code knocks the boxes out of line.. On a phone: The phone offers the code from the message, and one tap fills every box. The boxes share the width.

Do: Return `true` or `false` from `onComplete`. The field does the shake and the green sweep. Check by itself when the last number goes in. No button needed. Offer a new code after about 30 seconds.
Avoid: Passwords. Use a password field. Clearing the code while someone is still typing.

**InputOTP** The parts, under the names shadcn/ui uses. For most screens `OtpField` is all you need.
- `maxLength`: `number`. How many characters the code has.
- `value?`: `string`
- `defaultValue?`: `string`
- `onChange?`: `(value: string) => void`
- `onComplete?`: `(code: string) => unknown`. Runs when the last character goes in. Return `true` or `false`, or a promise of one, and the field shows checking, right or wrong by itself.
- `status?`: `'idle' \| 'right' \| 'checking' \| 'wrong'`. Set this to drive the look yourself.
- `size?`: `'md' \| 'lg'`, default `'lg'`
- `className?`: `string`
- `style?`: `React.CSSProperties`

**InputOTPSlot**
- `index`: `number`

**OtpField** The code from a text message or an app. Phones fill it in by themselves, and a paste lands in the right boxes.
- `length?`: `number`, default `6`
- `groups?`: `number[]`, default `length === 6 ? [3, 3] : length === 8 ? [4, 4] : [length]`
- `onValueChange?`: `(value: string) => void`
- `className?`: `string`
- `defaultValue?`: `string`
- `style?`: `React.CSSProperties`
- `value?`: `string`
- `status?`: `'idle' \| 'right' \| 'checking' \| 'wrong'`. Set this to drive the look yourself.
- `size?`: `'md' \| 'lg'`
- `onComplete?`: `(code: string) => unknown`. Runs when the last character goes in. Return `true` or `false`, or a promise of one, and the field shows checking, right or wrong by itself.

```tsx
const wait = (ms: number) => new Promise(r => setTimeout(r, ms));
export function CheckYourPhone() {
  const [left, tick] = React.useState(24), [error, say] = React.useState('');
  React.useEffect(() => { if (!left) return; const t = setTimeout(() => tick(n => n - 1), 1000); return () => clearTimeout(t); }, [left]);
  return (
    <Card pad="lg" style={{ maxWidth: 420 }}>
      <CardHeader><CardTitle>Check your phone</CardTitle><CardDescription>We sent a code to +351 912 ••• 407. For this demo it is 482 915.</CardDescription></CardHeader>
      <Field label="6-digit code" hint="It works for 10 minutes." error={error}><OtpField onValueChange={v => { if (v) say(''); }} onComplete={async c => { await wait(1100); const ok = c === '482915'; if (!ok) say('That code did not match. Try again.'); return ok; }} /></Field>
      <Button variant="plate" block disabled={left > 0} onClick={() => tick(24)}>{left ? <span className="sz-num">Send a new code in 0:{String(left).padStart(2, '0')}</span> : 'Send a new code'}</Button>
    </Card>
  );
}
```

## Password field (`password-field`)

A password you can look at while you type it, with honest advice. A weak password lies there in pieces. A strong one is one solid bar.. On a phone: The eye is a full 46px target, and the phone offers to fill in or create the password.

Do: Set `strength` when people pick a new password. Pass the name and email as `known`, so using them counts against it. Set `autoComplete` to `new-password` or `current-password`.
Avoid: Rules about symbols and capitals. Long beats complicated. Asking for the password twice. People can look at it. Blocking paste.

**PasswordField** Use `autoComplete="new-password"` for a new one, so the phone offers to make and save it.
- `disabled?`: `boolean`
- `value?`: `string`
- `defaultValue?`: `string`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `strength?`: `boolean`. Shows how hard it is to guess, and what to do about it. Use it when people choose a new password.
- `known?`: `string[]`. Things others could look up, like the person's name and email. Using them makes a password weaker.
- `start?`: `React.ReactNode`

```tsx
export function NewPassword() {
  return (
    <Card style={{ maxWidth: 420 }}>
      <CardHeader><CardTitle>Pick a password</CardTitle><CardDescription>You will use it to sign in to Fjord on a new device.</CardDescription></CardHeader>
      <FieldGroup>
        <Field label="Email"><Input type="email" autoComplete="username" defaultValue="noor.haddad@example.com" /></Field>
        <Field label="Password"><PasswordField strength known={['Noor Haddad', 'noor.haddad@example.com']} autoComplete="new-password" defaultValue="copper lantern 58" /></Field>
      </FieldGroup>
      <CardFooter><Button block>Create account</Button></CardFooter>
    </Card>
  );
}
```

## Phone field (`phone-field`)

A phone number from any country, spaced the way people there write it. The digits you still have to type wait as dots.. On a phone: Opens the phone keypad, and the countries rise as a sheet you can swipe away.

Do: Store the value as it comes: +9779841234567. Put the countries you serve in `suggested`. Say why you ask: "For delivery updates only".
Avoid: Flags. They stand for countries, not for languages or people, and many screens cannot draw them. Rejecting spaces, dashes or a leading zero.

**PhoneField** A phone number from anywhere. Typing or pasting "+44…" switches the country by itself.
- `value?`: `string`. The full number with its country code: "+9779841234567".
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string, details: PhoneValue) => void`. Gets the full number, and details like the country and whether it is complete.
- `defaultCountry?`: `string`. Two letters. Left out, it is guessed from the device.
- `suggested?`: `string[]`. Countries to put first.
- `only?`: `string[]`. Only these countries.
- `locale?`: `string`, default `'en'`. Language of the country names.
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `end?`: `React.ReactNode`
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

```tsx
export function SignUp() {
  const [v, set] = React.useState('+9779841234567'), [ok, done] = React.useState(true);
  return (
    <Card style={{ maxWidth: 420 }}>
      <CardHeader><CardTitle>What is your number?</CardTitle><CardDescription>We text you when the table is ready. Nothing else.</CardDescription></CardHeader>
      <Field label="Mobile"><PhoneField value={v} onValueChange={(n, d) => { set(n); done(d.complete); }} suggested={['NP', 'IN', 'PT']} /></Field>
      <CardFooter style={{ justifyContent: 'space-between' }}><Text size="xs" ink={2} num>{v ? `Saved as ${v}` : 'Nothing yet'}</Text><Button disabled={!ok || !v}>Text me</Button></CardFooter>
    </Card>
  );
}
```

## Pick one (`pick-one`)

One choice from a few, made the way your product chose. A bar, a list, cards, a menu or a wheel: the same options, one setting.. On a phone: Cards and the wheel give the thumb the most room.

Do: Give each option a `hint` when the difference is not clear from its name.
Avoid: More than about eight options. Use a combobox with search.

**PickOne** One choice from a few, made the way your product likes: a bar, a list, cards, a menu or a wheel.
- `label`: `string`. What people are choosing: "Delivery".
- `options`: `PickOption[]`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `way?`: `'bar' \| 'list' \| 'cards' \| 'menu' \| 'wheel'`. Use this mechanism here, whatever the product chose: bar, list, cards, menu or wheel.
- `className?`: `string`

```tsx
const options: PickOption[] = [{ value: 'walk', label: 'Collect', hint: 'Ready at 18:20', icon: <Footprints /> }, { value: 'bike', label: 'By bike', hint: 'About 25 minutes', icon: <Bike /> }, { value: 'van', label: 'Tomorrow', hint: 'Between 9 and 12', icon: <Truck /> }];
export function FollowsTheProduct() { return <div style={{ maxWidth: 400 }}><PickOne label="Delivery" options={options} defaultValue="bike" /></div>; }
```

## Radio group (`radio-group`)

Picks exactly one from a short list you can see. In every look the mark gets there in another way: it slides, it jumps in a curve, it falls like a drop, or the old button pops out.. On a phone: Each row is a 44px target. The mark goes to the option you tap.

Do: For 2 to 6 options that people compare. Start with the most likely one picked. Put a price or a time in `end`, so the rows can be compared. Use choice cards when each option needs a price or a picture.
Avoid: Long lists. Use a select. One option on its own. Use a checkbox.

**RadioGroup** Picks exactly one, with every option in view. In some looks the mark travels from the old choice to the new one, in others it is made again on the spot.
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `orientation?`: `'vertical' \| 'horizontal'`, default `'vertical'`

**RadioGroupItem**
- `value`: `string`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `label?`: `React.ReactNode`
- `hint?`: `React.ReactNode`
- `end?`: `React.ReactNode`

```tsx
export function Reminder() {
  return (
    <Card style={{ maxWidth: 380 }}>
      <Field label="Remind me about the dentist">
        <RadioGroup defaultValue="day">
          <RadioGroupItem value="hour" label="An hour before" hint="Wednesday 30 December at 14:15" />
          <RadioGroupItem value="day" label="The day before" hint="Tuesday 29 December at 18:00" />
          <RadioGroupItem value="both" label="Both" />
          <RadioGroupItem value="none" label="No reminder" />
        </RadioGroup>
      </Field>
      <CardFooter><Button>Save reminder</Button></CardFooter>
    </Card>
  );
}
```

## Reset form (`reset-form`)

Asks for the email, then for one new password. Or makes one in syllables you can read out. It makes a password you can say out loud. On a phone: One field at a time, and one tap makes a password nobody has to type.

Do: `onAsk` where people ask for the link, `onSave` where the link leads. Pass `known` so the new password does not hold the name or the email. End the other sessions when `everywhere` is true.
Avoid: Asking for the new password twice. People can look at it instead. Saying that an address has no account. That tells strangers who is a customer.

**ResetForm** One password, typed once. Or made for you, in syllables you can read out.
- `stage?`: `'ask' \| 'new'`. `ask` sends the link. `new` is where the link leads. Left out, it follows the functions you give.
- `onAsk?`: `(email: string) => Answer`. Sends the link. Say nothing about whether the address has an account: the form words it so nobody can find out.
- `onSave?`: `(v: { password: string; everywhere: boolean }) => Answer`. Saves the new password.
- `onDone?`: `() => void`
- `defaultEmail?`: `string`, default `''`
- `known?`: `string[]`
- `linkLasts?`: `string`, default `'one hour'`
- `formProps?`: `AskFormProps`. Anything for the `<form>`, like `action`. It posts unless you say otherwise.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function InAPage() { return <Moment kind="reset" world={civic} name="City of Averin" layout="split" page={false}><ResetForm onAsk={() => wait(800)} defaultEmail="marta@gmail.com" /></Moment>; }
```

## Search field (`search-field`)

Finds things as you type. Three pieces cut from one block, and the last always shows the key that gets you in or out.. On a phone: A Cancel button slides in beside it, and the keyboard gets a Search key.

Do: Say what can be found: "Search 1,240 recipes". Set `count`, so people hear how many there are. Search while people type. `onSearch` waits for a pause.
Avoid: A Search button beside it. Emptying the page while results load.

**SearchField**
- `value?`: `string`
- `defaultValue?`: `string`
- `className?`: `string`
- `style?`: `React.CSSProperties`
- `onSearch?`: `(query: string) => void`. Runs when typing pauses, and at once on Enter or when it is cleared.
- `delay?`: `number`, default `250`. How long a pause counts, in milliseconds.
- `shortcut?`: `string`. A key that jumps here from anywhere on the page: "/" or "mod+k". Shown in the field on computers.
- `loading?`: `boolean`. The magnifier becomes a spinner while you look.
- `count?`: `number`. How many results there are. Shown quietly and read aloud.
- `cancel?`: `boolean`. A Cancel button beside the field while searching. On by default on phones.
- `outline?`: `'plain' \| 'line' \| 'marks' \| 'edge' \| 'pill' \| 'leaf' \| 'frame'`
- `size?`: `'sm' \| 'md' \| 'lg'`

```tsx
const PEOPLE = [['Asha Rai', 'Kathmandu'], ['Tomas Berg', 'Oslo'], ['Ines Duarte', 'Porto'], ['Kwame Boateng', 'Accra'], ['Yuki Tanabe', 'Sapporo'], ['Leila Farahani', 'Shiraz'], ['Mateus Alves', 'Recife'], ['Siobhan Kelly', 'Galway'], ['Tariq Aziz', 'Lahore']] as const;
export function FindSomeone() {
  const [q, set] = React.useState(''), hits = PEOPLE.filter(p => p.join(' ').toLowerCase().includes(q.trim().toLowerCase()));
  return (
    <div style={{ maxWidth: 420, display: 'grid', gap: 12, minHeight: 330, alignContent: 'start' }}>
      <SearchField size="lg" placeholder="Search people or cities" shortcut="/" value={q} onValueChange={set} count={hits.length} />
      {hits.length ? <CardStack>{hits.slice(0, 4).map(([name, city]) => <Card key={name} pad="sm"><div style={{ display: 'flex', alignItems: 'center', gap: 12 }}><Avatar name={name} size="sm" /><Text weight="medium" style={{ flex: 1 }}>{name}</Text><Text size="sm" ink={2}>{city}</Text></div></Card>)}</CardStack>
        : <Text ink={2} style={{ padding: '18px 4px' }}>Nobody called “{q}”. Try a city, like Porto.</Text>}
    </div>
  );
}
```

## Sign-in button (`sign-in-button`)

Continue with Google, continue with Apple: made the way both companies ask for, in light and dark. Google and Apple keep their sign, their colours and their words. The corners and the press are yours.. On a phone: As wide as the page and at least 44 points high.

Do: Google and Apple under each other, equally large. An app for phones that offers Google has to offer Apple as well. Return to the page they came from. Show people something before you ask them in.
Avoid: Other words than these. Both companies refuse apps for that. A sign in your own colour.

**SignInButton** "Continue with Google" and "Continue with Apple", the way both companies ask for them: their sign, their colours, their words. The corners and the way it gives in when you press belong to your look.
- `with`: `'google' \| 'apple'`. Whose account opens the door.
- `says?`: `keyof typeof SIGN_IN_SAYS`, default `'continue'`. Use the same one on every button of a page.
- `children?`: `string`. The same sentence in another language. Anything else is not allowed by either company.
- `outline?`: `'plain' \| 'leaf' \| 'key' \| 'hang' \| 'line' \| 'ring' \| 'tab'`. Its outline: a `leaf`, a `key` with a front edge, `hang`ing from the line above, a word on a `line`, a double `ring`, or a `tab`. Left out, it is what the app says with `forms`.
- `loading?`: `boolean`. Shows a spinner in place, keeps the width, and blocks a second press.
- `block?`: `boolean`, default `true`. Full width. The usual choice for the main action on a phone.
- `feedback?`: `'tick' \| 'light' \| 'medium' \| 'heavy' \| 'success' \| 'warning' \| 'error' \| false`. The tap you feel on a phone. `false` turns it off.

```tsx
function Pair({ says }: { says?: 'continue' | 'sign-in' | 'sign-up' }) {
  const [on, set] = React.useState<string>(), go = (who: string) => async () => { set(who); await wait(); set(undefined); };
  return <div style={{ display: 'grid', gap: 10 }}><SignInButton with="google" says={says} loading={on === 'google'} onClick={go('google')} /><SignInButton with="apple" says={says} loading={on === 'apple'} onClick={go('apple')} /></div>;
}
export function Both() { return <Card pad="lg" style={{ width: '100%', maxWidth: 380, marginInline: 'auto' }}><Heading level={3} size="xl">Keep your place in the line</Heading><Text ink={2} style={{ marginBlock: '6px 18px' }}>One tap, and it is still yours tomorrow.</Text><Pair /></Card>; }
```

## Sign-in form (`sign-in-form`)

Google, Apple, a passkey, a link or a password. It remembers which way you came in, so you never have to. The door you used last stands open. On a phone: Each door is a full row. A passkey takes one press and no keyboard.

Do: Inside a sign-in `Moment`, or on any page of your own. Leave out a way in and its door is not there. Return a sentence when it did not work, and it appears beside the right field.
Avoid: Saying whether an address has an account. Say the email and password do not match.

**OpenInbox** A button that opens the right inbox. Draws nothing when it does not know the address.
- `email`: `string`
- `variant?`: `'solid' \| 'plate'`, default `'solid'`
- `block?`: `boolean`

**SignInForm** Every way in is a door, and the one you used last stands open.
- `onGoogle?`: `() => Answer`. One tap, above the doors. An app for phones that offers Google has to offer Apple as well.
- `onApple?`: `() => Answer`
- `onPasskey?`: `() => Answer`. Leave a way out and its door is not there.
- `onLink?`: `(email: string) => Answer`
- `onPassword?`: `(v: { email: string; password: string }) => Answer`
- `onForgot?`: `(email: string) => void`. Runs when someone forgot the password. Gets the email typed so far.
- `way?`: `'link' \| 'password' \| 'passkey'`. The door that stands open. Left out, this device remembers the one used last. It remembers the way in, never the address.
- `name?`: `string`, default `'app'`. Keeps the memory of two products on one address apart.
- `defaultEmail?`: `string`, default `''`
- `linkLasts?`: `string`, default `'15 minutes'`
- `after?`: `React.ReactNode`. Below the doors, such as a way to make an account.
- `formProps?`: `AskFormProps`. Anything for the `<form>`, like `action`. It posts unless you say otherwise.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function GoogleAndApple() { return <SignInForm name="demo-four" way="link" onGoogle={() => wait(1200)} onApple={async () => { await wait(900); return 'This is a demo, so Apple did not open.'; }} onLink={() => wait(700)} onPassword={() => wait(700)} />; }
```

## Sign-up form (`sign-up-form`)

Write your name on the tag, add an email, and you are in. The password is optional. A name tag you write on. On a phone: Two fields. With a passkey, nobody types a password on a phone.

Do: Ask for a name only if you will use it. Give both `onPasskey` and `onPassword`. The passkey leads, the password is one tap away. A slip like gmial.com gets a one-tap fix.
Avoid: Asking for the password twice. Asking for a birthday or a phone number before there is a reason.

**SignUpForm** A name tag instead of a form. Write your name on it, and the button says it back.
- `onPasskey?`: `(v: { name: string; email: string }) => Answer`. Makes the account with a passkey. When you give this, nobody has to think of a password.
- `onPassword?`: `(v: { name: string; email: string; password: string }) => Answer`. Makes it with a password. With both, the password is one tap away.
- `hello?`: `string`, default `'Hello, I am'`. The words printed on the tag.
- `defaultName?`: `string`, default `''`
- `defaultEmail?`: `string`, default `''`
- `emailHint?`: `React.ReactNode`
- `terms?`: `React.ReactNode`
- `formProps?`: `AskFormProps`. Anything for the `<form>`, like `action`. It posts unless you say otherwise.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function InAPage() { return <Moment kind="sign-up" world={shop} name="Orrin" layout="split" page={false}><SignUpForm onPasskey={async v => { await wait(900); if (v.email.startsWith('taken')) return 'There is an account with this address already. Sign in instead.'; }} onPassword={() => wait(900)} terms="One email when something ships. Nothing else." /></Moment>; }
```

## Switch (`switch`)

Turns one setting on or off, right away. A different kind of switch in every look: a slice cut from the track, a rocker, a ball in a groove, a thread, or two words.. On a phone: Gets bigger, and gives under your finger. You feel a tap when it lands.

Do: For things that take effect at once. Name the thing, not the state: "Wi-Fi", not "Wi-Fi is on".
Avoid: Forms with a Save button. Use a checkbox. Choosing between two things that are not on and off.

**Switch** For settings that take effect at once. If people must press Save, use a checkbox. Each look has a switch of its own kind: a slice, a stamp, a rocker, a ball in a groove, two words.
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `words?`: `[string, string]`, default `['off', 'on']`

```tsx
const ROWS = [['wifi', 'Wi-Fi', 'Casa Lisboa 5G', Wifi], ['airplane', 'Airplane mode', '', Plane], ['sleep', 'Sleep mode', '22:30 to 07:00', Moon], ['alerts', 'Time-sensitive alerts', '', BellRing]] as const;
export function Settings() {
  const [on, set] = React.useState<Record<string, boolean>>({ wifi: true, sleep: true, alerts: false, airplane: false });
  return (
    <CardStack style={{ maxWidth: 420 }}>
      {ROWS.map(([id, name, note, Icon]) => (
        <Card key={id} pad="sm">
          <label style={{ display: 'flex', alignItems: 'center', gap: 14, cursor: 'pointer', minHeight: 30 }}>
            <Icon aria-hidden="true" /><span style={{ flex: 1, minWidth: 0 }}><Text as="span" weight="medium" style={{ display: 'block' }}>{name}</Text>{note && <Text as="span" size="xs" ink={2} style={{ display: 'block' }}>{note}</Text>}</span>
            <Switch checked={on[id]} onCheckedChange={v => set(o => ({ ...o, [id]: v }))} />
          </label>
        </Card>
      ))}
    </CardStack>
  );
}
```

## Tag input (`tag-input`)

Collects a list of short things: emails, topics, skills. A comma cuts your words into a label, and removing one closes the cut again.. On a phone: Tap a suggestion to add it. Each remove button is a 44px tall target.

Do: Pass `validate`, so a wrong email is marked and can be fixed in place. Offer `suggestions` when most people pick the same few. Pasting a list from a spreadsheet works.
Avoid: Picking from a fixed list. Use a combobox. Long sentences.

**TagInput** Turns typed or pasted text into tags. Commas, new lines and Enter all split it.
- `value?`: `string[]`
- `defaultValue?`: `string[]`
- `onValueChange?`: `(tags: string[]) => void`
- `max?`: `number`, default `Infinity`. The most tags allowed.
- `validate?`: `(tag: string) => string \| null \| undefined \| false`. Return a message when a tag is wrong. It stays, marked, so it can be fixed with a click.
- `clean?`: `(raw: string) => string`, default `s => s.trim()`. Cleans up a tag before it is added. Trims by default.
- `suggestions?`: `string[]`. Quick picks shown under the field.
- `size?`: `'md' \| 'lg'`, default `'md'`

```tsx
const email = (t: string) => /^[^@\s]+@[^@\s]+\.[a-z]{2,}$/i.test(t) ? null : 'That is not a full email address.';
export function InvitePeople() {
  const [who, set] = React.useState(['ines@duarte.studio', 'tomas.berg@fjord.no', 'yuki@tanabe']), bad = who.filter(email).length;
  return (
    <Card style={{ maxWidth: 480 }}>
      <CardHeader><CardTitle>Share “Autumn catalogue”</CardTitle><CardDescription>Everyone gets a link by email. They can comment, not edit.</CardDescription></CardHeader>
      <Field label="People" error={bad ? 'One address is cut short. Click it to fix it.' : undefined} hint="Paste a whole list if you have one."><TagInput inputMode="email" value={who} onValueChange={set} validate={email} placeholder="name@company.com" /></Field>
      <CardFooter><Button block disabled={!who.length || !!bad}>{who.length ? `Send ${who.length} ${who.length === 1 ? 'invite' : 'invites'}` : 'Send invites'}</Button></CardFooter>
    </Card>
  );
}
```

## Textarea (`textarea`)

Room for more than one line. It grows as you write. The bottom edge is a ruler that fills up as you write.. On a phone: Grows with the text, so nobody has to scroll inside a tiny box with a thumb.

Do: Set `limit` when length matters. People can write past it, then trim the marked part. Match `rows` to the answer you hope for.
Avoid: One-line answers. Use an input. A counter that is always on when nobody gets close to the limit.

**Textarea** Text longer than a line. Grows as people write. ⌘ or Ctrl with Enter sends the form it is in.
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `rows?`: `number`, default `3`. Lines to show when it is empty. It grows from there.
- `maxRows?`: `number`, default `12`. Lines before it starts to scroll.
- `limit?`: `number`. A soft limit. People can write past it and trim, the extra part is marked, and a form will not send until it fits. `maxLength` stops them instead.
- `counter?`: `'near' \| 'always' \| false`, default `'near'`. `near` shows the count in the last fifth, when it matters.
- `footer?`: `React.ReactNode`. Buttons or text on the bottom edge, inside the field.
- `words?`: `Partial<typeof WORDS>`. The words beside the count, for another language. `fix` is what the browser says when the form cannot be sent.
- `outline?`: `InputProps['outline']`. Its outline, as on `Input`.

```tsx
export function ReviewBox() {
  const [t, set] = React.useState('Stayed three nights in the corner room. Breakfast on the roof, quiet street, and Rui at the desk found us a table at a place with no sign on the door. Bring shoes for the hills.');
  return (
    <Card pad="sm" style={{ maxWidth: 480 }}>
      <div style={{ display: 'flex', gap: 12, alignItems: 'center' }}><Avatar name="Marisol Vega" /><div><Text weight="medium">Marisol Vega</Text><Text size="xs" ink={2}>Reviewing Casa do Miradouro, Lisbon</Text></div></div>
      <Textarea aria-label="Your review" value={t} onValueChange={set} limit={200} rows={3} footer={<><IconButton label="Add photos" size="sm"><ImagePlus /></IconButton><IconButton label="Add a place" size="sm"><MapPin /></IconButton><IconButton label="Add a reaction" size="sm"><SmilePlus /></IconButton></>} />
      <Button block disabled={!t.trim() || [...t].length > 200}>Post review</Button>
    </Card>
  );
}
```

## Toggle (`toggle`)

A button that stays down until you press it again. Off already shows what will happen: a dot, a dotted place for a stamp, one square, a seed. On finishes it.. On a phone: A full 46px target, with a firmer tap when it goes on.

Do: For modes and marks: like, pin, mute, bold. Set `fill` on hearts, stars and bookmarks, so on and off differ in shape as well as colour. Give icon-only toggles an `aria-label`.
Avoid: Settings pages. Use a switch. Changing the label when it is on. Screen readers already say "pressed".

**Toggle** A button that stays down. Give it an `aria-label` when it only holds an icon, and keep that label the same in both states.
- `variant?`: `'default' \| 'outline'`, default `'default'`. `outline` is a raised plate, for toggles that stand alone.
- `size?`: `'default' \| 'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `fill?`: `boolean`. Fills the icon in when it is on. Right for hearts, stars and bookmarks.

```tsx
export function Reactions() {
  const [liked, like] = React.useState(true);
  return (
    <Card pad="none" style={{ maxWidth: 360 }}>
      <img src="./photos/lake.jpg" alt="A still lake at dusk with hills behind it" style={{ display: 'block', width: '100%', aspectRatio: '16 / 10', objectFit: 'cover' }} />
      <div style={{ padding: '14px 12px 14px 20px', display: 'flex', alignItems: 'center', gap: 2 }}>
        <div style={{ flex: 1, minWidth: 0 }}><Text weight="medium">Cabin at Rara Lake</Text><Text size="xs" ink={2} num>{(1284 + (liked ? 1 : 0)).toLocaleString('en')} people like this</Text></div>
        <Toggle aria-label="Like" fill tone="bad" pressed={liked} onPressedChange={like}><Heart /></Toggle><Toggle aria-label="Save" fill><Bookmark /></Toggle>
      </div>
    </Card>
  );
}
```

## Toggle group (`toggle-group`)

Toggles that belong together, cut from one block. The one you press rounds its corners and comes free of the block.. On a phone: Set `block` and the pieces share the full width, each a 46px target.

Do: For text formatting, view modes and short sets of options. Set `required` when one must always be on.
Avoid: Changing pages. Use tabs. More than about six pieces.

**ToggleGroup** Toggles cut from one block. The one that is on rounds its corners and comes free of the rest.
- `type?`: `'single'`, default `'single'`
- `value?`: `string`
- `defaultValue?`: `string`
- `onValueChange?`: `(value: string) => void`
- `size?`: `'default' \| 'sm' \| 'md' \| 'lg'`, default `'md'`
- `tone?`: `string`
- `required?`: `boolean`. One must always stay on.
- `block?`: `boolean`. Stretches to the full width in equal parts.
- `look?`: `'cut' \| 'labels'`, default `'cut'`. `cut` is one block. `labels` are separate, wrap onto more lines and take the finish's own label shape: right for filters.

**ToggleGroupItem**
- `value`: `string`. A unique string that identifies the toggle when used inside a toggle group.

```tsx
const S = { left: 'left', center: 'center', right: 'right' } as const;
export function Formatting() {
  const [f, set] = React.useState<string[]>(['bold']), [a, align] = React.useState<string>('left');
  return (
    <Card style={{ maxWidth: 460 }}>
      <div style={{ display: 'flex', flexWrap: 'wrap', gap: 10 }}>
        <ToggleGroup type="multiple" tone="neutral" value={f} onValueChange={set} aria-label="Style"><ToggleGroupItem value="bold" aria-label="Bold"><Bold /></ToggleGroupItem><ToggleGroupItem value="italic" aria-label="Italic"><Italic /></ToggleGroupItem><ToggleGroupItem value="underline" aria-label="Underline"><Underline /></ToggleGroupItem><ToggleGroupItem value="strike" aria-label="Strikethrough"><Strikethrough /></ToggleGroupItem></ToggleGroup>
        <ToggleGroup tone="neutral" required value={a} onValueChange={align} aria-label="Align"><ToggleGroupItem value="left" aria-label="Left"><AlignLeft /></ToggleGroupItem><ToggleGroupItem value="center" aria-label="Centre"><AlignCenter /></ToggleGroupItem><ToggleGroupItem value="right" aria-label="Right"><AlignRight /></ToggleGroupItem></ToggleGroup>
      </div>
      <Text size="lg" style={{ minHeight: '3em', textAlign: S[a as keyof typeof S] ?? 'left', fontWeight: f.includes('bold') ? 700 : undefined, fontStyle: f.includes('italic') ? 'italic' : undefined, textDecoration: [f.includes('underline') && 'underline', f.includes('strike') && 'line-through'].filter(Boolean).join(' ') || undefined }}>The ferry leaves at 07:40. Bring the blue folder and something warm.</Text>
    </Card>
  );
}
```

## Verify form (`verify-form`)

The numbers from the email, a button to the right inbox, and a way to fix a wrong address on the spot. Put the address right inside the sentence. On a phone: The number keys come up, and phones offer the code by themselves.

Do: Return a sentence from `onCode` when the code is wrong. Give `onResend`, or nobody can put a wrong address right.
Avoid: Asking for the code when a link would do. Letting people try for ever. Stop after a few wrong codes on your side.

**VerifyForm** The code from the email. A wrong address is put right in the sentence, without going back.
- `email`: `string`. Where the code went.
- `onCode`: `(code: string, email: string) => Answer`. Checks the code. Return a sentence when it is wrong.
- `length?`: `4 \| 6 \| 8`, default `6`
- `onResend?`: `(email: string) => Answer`. Sends a new code, also after the address was put right.
- `canChange?`: `boolean`, default `true`
- `onEmailChange?`: `(email: string) => void`
- `wait?`: `number`, default `30`. Seconds before another code can be asked for.
- `formProps?`: `AskFormProps`. Anything for the `<form>`, like `action`. It posts unless you say otherwise.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
const check = async (c: string) => { await wait(700); if (c !== '204817') return 'That is not the code. Look at the newest email.'; };
export function InAPage() { return <Moment kind="verify" world={civic} name="Averin" layout="split" page={false}><VerifyForm email="marta@gmial.com" onCode={check} onResend={() => wait(600)} /></Moment>; }
```
