# Sections

## Auth form (`auth-form`)

Sign in, sign up, a link by email and a code, in one form that remembers your email. Five ways in, one form, and your email never has to be typed twice.. On a phone: The picture becomes a strip. Phones offer to fill in the code and to make the password.

Do: Put the ways that need no typing first. Return a sentence when something is wrong, and it lands under the right field. Ask only for what you need today.
Avoid: Asking for the password twice. Saying whether an email has an account, if that could hurt someone.

**AuthForm** Every way into an account, in one place. The email you typed stays with you from one way to the next.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `view?`: `'code' \| 'link' \| 'sign-in' \| 'sign-up' \| 'sent' \| 'forgot'`
- `defaultView?`: `'code' \| 'link' \| 'sign-in' \| 'sign-up' \| 'sent' \| 'forgot'`, default `'sign-in'`
- `onViewChange?`: `(v: AuthView) => void`
- `name`: `string`
- `brand?`: `React.ReactNode`
- `providers?`: `(AuthProvider \| 'google' \| 'apple')[]`, default `[]`. Other ways in. They sit above the email, because one tap beats typing. `google` and `apple` get their real buttons, with their sign and their words.
- `onProvider?`: `(id: string) => AuthResult`
- `onPasskey?`: `() => AuthResult`
- `onSignIn?`: `(v: { email: string; password: string }) => AuthResult`. Leave it out while `onLink` is there, and nobody is asked for a password.
- `onSignUp?`: `(v: { email: string; password: string; name: string }) => AuthResult`
- `onLink?`: `(email: string) => AuthResult`
- `onForgot?`: `(email: string) => AuthResult`
- `onCode?`: `(code: string, email: string) => AuthResult`. Checks the code from the email.
- `codeLength?`: `4 \| 6 \| 8`, default `6`
- `onResend?`: `(email: string) => AuthResult`
- `defaultEmail?`: `string`, default `''`
- `terms?`: `React.ReactNode`
- `level?`: `1 \| 2`, default `1`
- `titles?`: `Partial<Record<AuthView, string>>`

**AuthPage** A whole sign-in page: the form on one side, a picture running off the other.
- `media?`: `React.ReactNode`
- `caption?`: `React.ReactNode`

**AuthStage** The front of the house: your drawing on a wall in your colour, with small signs that say what is inside. For the free side of a sign-in page.
- `picture?`: `React.ReactNode`. The thing your product is about: a drawing, an image. It fills the space it gets.
- `inside?`: `{ label: string; icon?: React.ReactNode }[]`, default `[]`. What waits inside, in one word each. Three are enough: your places, not promises.
- `pattern?`: `(typeof AUTH_STAGES)[number]`, default `'rays'`. What the wall behind it looks like.

```tsx
const wait = (ms = 800) => new Promise<void>(r => setTimeout(r, ms));
const acts = { onSignIn: async () => { await wait(); return 'That password does not fit. Three more tries.'; }, onSignUp: () => wait(), onLink: () => wait(), onForgot: () => wait(), onPasskey: async () => { await wait(); return 'No passkey on this device yet. You can add one after you sign in.'; }, onCode: async (c: string) => { await wait(700); if (c !== '481516') return 'That code is not right. The newest email has the one that works.'; } };
const terms = <>By making an account you agree to our <Link href="#terms">terms</Link>. We never sell your address.</>;
export function Page() {
  return <div style={{ borderRadius: 'var(--sz-r-card)', overflow: 'clip', border: '1px solid var(--sz-line)' }}><AuthPage media={<img src="./photos/room.jpg" alt="" />} caption="Your bookings, your keys, and the number of whoever lives downstairs."><AuthForm name="Upstairs" brand="Upstairs" level={2} providers={['google', 'apple']} onProvider={async () => { await wait(); return 'This is only a demo, so nobody was signed in.'; }} terms={terms} {...acts} /></AuthPage></div>;
}
```

## Call to action (`call-to-action`)

The last thing on a page: one question, one answer. The page ends in one solid piece with one button on it.. On a phone: The button fills the width, near the thumb.

Do: The same words on the button as in the hero. What happens after the tap, in the note. Once, near the end.
Avoid: A new offer that was not on the page before. "Get started".

**CallToAction** The last thing on a page: one question, one answer.
- `layout?`: `'band' \| 'split' \| 'line'`, default `'band'`. `band`: a block in your colour. `split`: a picture with the words cut into its side. `line`: the question itself is the link, as large as the page allows.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `actions?`: `React.ReactNode`
- `note?`: `React.ReactNode`
- `media?`: `React.ReactNode`. For `split`.
- `href?`: `string`
- `pattern?`: `LatticePattern \| 'none'`, default `'dovetail'`
- `tone?`: `string`, default `'accent'`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
export function Band() { return <CallToAction title="Your next shoot is on Tuesday" text="Put the crew in today, and send the first call sheet tonight." actions={<Button size="lg" variant="plate">Start a production</Button>} note="Free for ten people. No card." />; }
```

## Changelog (`changelog`)

What changed and when, in words for the people who use it. Every change has a date you can send to someone.. On a phone: The date sits above each entry. The filter stays one tap.

Do: Say what people can do now, not what you built. Every date is a link you can send.
Avoid: "Various bug fixes and improvements". Version numbers as titles.

**Changelog** What changed and when, in words for the people who use it.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `releases`: `Release[]`
- `locale?`: `string`, default `'en-GB'`
- `labels?`: `Partial<Record<ChangeKind \| 'all', string>>`
- `filter?`: `boolean`, default `true`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
export function Log() {
  return <Changelog title="What is new in Callsheet" text="We send something out most Fridays." action={<Link href="#feed" variant="standalone">Get these by email</Link>} releases={[
    { id: 'december-18', date: '2026-12-18', version: '8.4', title: 'The weather now moves your schedule', text: 'When rain is likely, Callsheet shows you which outdoor scenes could swap with an indoor one, and who would have to be told. You decide.', media: <img src="./photos/stage.jpg" alt="A stage with lights" />, changes: [{ kind: 'new', text: 'Swap two shooting days with one drag' }, { kind: 'better', text: 'Sunset times follow the hill in front of you, not the horizon' }, { kind: 'fixed', text: 'Call times no longer shift by an hour when a crew crosses a border' }] },
    { id: 'december-4', date: '2026-12-04', version: '8.3', title: 'Receipts, straight from the van', changes: [{ kind: 'new', text: 'Photograph a pile of receipts and get one line for each' }, { kind: 'better', text: 'Totals by department are ready at noon instead of midnight' }] },
    { id: 'november-20', date: '2026-11-20', version: '8.2', title: 'A smaller app for older phones', changes: [{ kind: 'better', text: 'Opens in under a second on a phone from 2019' }, { kind: 'fixed', text: 'Names with apostrophes sort where you expect them' }] }]} />;
}
```

## Cookie consent (`cookie-consent`)

Yes and no at the same size, one tap each. Yes and no are one block, cut exactly in half.. On a phone: A panel at the bottom that never blocks the page behind it.

Do: Only if you set cookies that need a yes. Load nothing extra until `onChoice` runs. `useCookieChoice` for a "Cookie settings" link in the footer.
Avoid: A bright yes beside a grey no. Covering the page. Switches that are already on.

**CookieConsent** Yes and no are one block cut exactly in half. Nothing is switched on for you.
- `title?`: `React.ReactNode`, default `'Cookies, or not'`
- `text`: `React.ReactNode`
- `categories`: `CookieCategory[]`
- `onChoice?`: `(ids: string[]) => void`
- `storageKey?`: `string \| false`, default `'cookie-choice'`. Remembers the answer in this browser under this name, so nobody is asked twice. `false` leaves it to you.
- `version?`: `string`, default `'1'`
- `open?`: `boolean`
- `place?`: `'corner' \| 'bar' \| 'inline'`, default `'corner'`
- `links?`: `React.ReactNode`
- `words?`: `Partial<Record<'all' \| 'none' \| 'choose' \| 'save' \| 'always', string>>`

```tsx
const CATS: CookieCategory[] = [{ id: 'need', label: 'Necessary', text: 'Keeps your basket and keeps you signed in.', required: true }, { id: 'count', label: 'Counting', text: 'Tells us which pages are read. Stays on our own server.' }, { id: 'video', label: 'Videos from elsewhere', text: 'Lets films play here instead of on another site.' }];
export function Corner() {
  const { ids, askAgain } = useCookieChoice('snaz-demo-cookies');
  return <div style={{ position: 'relative', height: 460, borderRadius: 'var(--sz-r-card)', overflow: 'clip', transform: 'translateZ(0)', background: 'url(./photos/dunes.jpg) center / cover' }}><CookieConsent storageKey="snaz-demo-cookies" text="We need a few to keep your basket. The rest is up to you." links={<Link href="#cookies">What we store</Link>} categories={CATS} style={{ maxHeight: 'calc(100% - 32px)' }} />{ids && <div className="sz-float" style={{ position: 'absolute', insetInlineStart: 16, insetBlockEnd: 16, padding: '14px 16px', display: 'grid', gap: 10, maxWidth: 300 }}><Text>You allowed {ids.length === 1 ? 'only what is necessary' : ids.length === 3 ? 'everything' : 'some of it'}.</Text><Button size="sm" variant="plate" onClick={askAgain}>Cookie settings</Button></div>}</div>;
}
```

## Error page (`error-page`)

Says what happened, whose fault it is, and where to go now. A piece is missing from the block, and you can put it back.. On a phone: The loose piece follows your finger and drops back into its place.

Do: `404` with links to the pages people were after. `500` with a reference for support. `offline` closes by itself when the connection is back.
Avoid: "Oops!" Blaming the visitor. A home button as the only way out.

**ErrorPage** Says what happened, whose fault it is, and where to go now.
- `kind?`: `'404' \| '500' \| 'offline'`, default `'404'`. `404`: a piece is missing, and you can put it back. `500`: they fell over. `offline`: two halves that close by themselves when you are connected again.
- `title?`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `actions?`: `React.ReactNode`
- `links?`: `{ label: string; href: string; text?: string }[]`
- `reference?`: `string`. A number for your support team. Shown with a copy button.
- `onRetry?`: `() => void`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `level?`: `1 \| 2 \| 3`, default `1`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.

```tsx
export function NotFound() { return <ErrorPage level={2} space="sm" actions={<Button size="lg">Search the shop</Button>} links={[{ label: 'All chairs', href: '#chairs', text: 'Eleven of them' }, { label: 'Your orders', href: '#orders', text: 'And where they are now' }, { label: 'Repairs', href: '#repairs', text: 'A week, usually' }]} />; }
```

## FAQ (`faq`)

Answers next to a way to ask a person. The question that is not on the list has its own place.. On a phone: Title first, then the questions, each row tall enough for a thumb.

Do: Questions people have sent you, in their words. The awkward ones first: price, leaving, what goes wrong. An `id` on each, so support can link to it.
Avoid: Marketing dressed up as questions. Hiding something people must know before they pay.

**Faq** The questions people really send, answered in full sentences. Search on the page finds closed answers too.
- `layout?`: `'fold' \| 'open'`, default `'fold'`. `fold` opens one at a time. `open` shows every answer, better for six or fewer short ones.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `items`: `FaqItem[]`
- `ask?`: `React.ReactNode`. What to do when the answer is not here: a person, an address, hours.
- `defaultOpen?`: `string`
- `data?`: `boolean`. Adds the questions as data for search engines. Only for questions that are visible on the page.
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
export function Fold() {
  return <Faq title="Before you buy a chair" text="Asked at the workshop door, most weeks." defaultOpen="back" items={[
    { id: 'back', question: 'What if I do not like it?', answer: 'Live with it for sixty days. If it is not right, write to us and Mads collects it, usually within a week. You get everything back, including delivery. Used chairs go to the school next door.' },
    { id: 'wear', question: 'How long does the wool last?', answer: 'Between eight and fifteen years, depending on cats. Reweaving costs €90 and takes a week. We lend you a stool for that week.' },
    { id: 'stain', question: 'Someone spilled red wine on it.', answer: 'Cold water first, straight away, and no rubbing. If you can still see it tomorrow, send a photo and we tell you what to do next.' },
    { id: 'assemble', question: 'Do I have to put it together?', answer: 'No. It comes as a chair. Measure your stairwell: it needs 54 cm.' },
    { id: 'price', question: 'Why does it cost €420?', answer: 'Ash €61, wool €48, eleven hours of work €236, delivery €35, rent and coffee €40.' }]}
    ask={<div style={{ display: 'flex', gap: 14, alignItems: 'center' }}><Avatar name="Mads Lorentzen" size="lg" /><div><Text>Not here? Ask Mads.</Text><Link href="tel:+4533120908">+45 33 12 09 08</Link><Text size="sm" ink={2}>Weekdays 8 to 16. He may be sawing.</Text></div></div>} />;
}
```

## Features (`features`)

Four ways to show what a product does, none of them three icons in a row. Point at a line, and the picture shows that part.. On a phone: Every line keeps its own picture. Pins on a picture become numbers with a list below.

Do: `rows` for a story in order. `bento` when parts can be tried right there. `callouts` for one object with good details. `spec` for people about to buy.
Avoid: Icons that stand in for a picture. A piece with nothing to see in it.

**Features** What the product does, shown and not just said.
- `layout?`: `'rows' \| 'bento' \| 'callouts' \| 'spec'`, default `'rows'`. `rows`: a list that changes one large picture as you read. `bento`: pieces cut from one block, with things that work inside. `callouts`: one picture with lines to its parts. `spec`: the sheet people compare with.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `items?`: `Feature[]`, default `[]`
- `media?`: `React.ReactNode`
- `specs?`: `SpecGroup[]`, default `[]`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
const img = (f: string, alt: string) => <img src={`./photos/${f}.jpg`} alt={alt} />;
export function Rows() {
  return <Features layout="rows" title="From the tree to your cup in nineteen days" text="We buy from four farms and we know which dog barks at each of them." items={[
    { title: 'Picked by hand, three times over', text: 'Cherries on one branch do not ripen together. Doña Inés sends her pickers back every six days until only green ones are left.', media: img('cactus', 'Plants in clay pots') },
    { title: 'Roasted on Tuesday', text: 'Eleven minutes at most. We stop when it smells of bread, not when it looks dark.', media: img('coffee', 'A cup of coffee from above') },
    { title: 'In your letterbox on Thursday', text: 'The bag is flat, so you do not have to be home. It is best between day five and day thirty.', media: img('citrus', 'A bowl of citrus fruit') }]} />;
}
```

## Hero (`hero`)

The first screen of a website, in five layouts that do not look like each other. Five first screens, and none of them is a centred headline.. On a phone: Words first, then the picture, then the action. Checked down to 340px.

Do: `mosaic` for one product with a price. `poster` when the picture sells it. `stage` to show software working. `ledger` when words are the product. Facts people came for: price, date, place.
Avoid: A slogan that could stand on any page. Three buttons.

**Hero** The first screen of a page: what it is, what it looks like, and the one thing to do.
- `layout?`: `'mosaic' \| 'poster' \| 'split' \| 'ledger' \| 'stage'`, default `'mosaic'`. Five different pages. `mosaic`: title, picture and price as pieces cut from one block. `poster`: one large picture with the action in a corner cut out of it. `split`: words, and a picture that runs off the edge. `ledger`: type only. `stage`: the product itself, standing on the bottom edge.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `actions?`: `React.ReactNode`. One main button, and at most one quieter one.
- `note?`: `React.ReactNode`. A few honest words under the button: what it costs, what happens next.
- `media?`: `React.ReactNode`. The picture, or a working piece of the product. An `img` fills its place by itself.
- `facts?`: `HeroFact[]`, default `[]`. Facts people look for: price, date, size, place. Two or three.
- `focus?`: `string`. Position of the picture inside its frame, like `50% 70%`.
- `level?`: `1 \| 2 \| 3`, default `1`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
const img = (f: string, alt: string) => <img src={`./photos/${f}.jpg`} alt={alt} />;
export function Mosaic() {
  return <Hero level={2} layout="mosaic" title="A chair you will still be sitting in at eighty" text="Ash, wool and eleven joints. No screws, no glue, nothing to work loose. When the seat wears through, we weave you a new one." media={img('chair', 'A chair with a blue wool seat and ash legs')} facts={[{ value: '€420', label: 'Delivered, with nothing to assemble' }, { value: '3 weeks', label: 'From your order to your table' }]} actions={<><Button size="lg" variant="plate">Choose your wool</Button></>} note="Sit in it for 60 days. If it is not right, Mads collects it and you get your money back." />;
}
```

## Logo row (`logo-row`)

Companies you work with, in one colour and at one visual size. Every logo weighs the same to the eye.. On a phone: Two to a row, or a slow drift you can push.

Do: Say what they are to you: customers, partners, shops. Ask first, every time. `ledger` when what they do with it is the interesting part.
Avoid: "Trusted by" over names who once took a trial. Sample marks on a live page.

**LogoRow** Companies you work with. One colour and one visual size, so no one shouts.
- `layout?`: `'row' \| 'cells' \| 'ledger' \| 'move'`, default `'row'`. `row` on one line. `cells` in a cut grid. `ledger`: one line each, with what they use it for. `move` drifts, for more than eight.
- `text?`: `React.ReactNode`. A plain sentence: who they are, and what they are to you.
- `logos`: `Logo[]`
- `speed?`: `number`, default `34`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`, default `'sm'`. Room above and below. The section owns it, so nothing collapses between neighbours.

**SampleMark** A made-up logo for layouts and demos. Swap it for a real one, and only with permission.
- `name`: `'fold' \| 'halden' \| 'oro' \| 'vilt' \| 'tern' \| 'kobb' \| 'mane' \| 'nolla' \| 'aster'`

```tsx
const cap = (s: string) => s[0]!.toUpperCase() + s.slice(1), one = (n: SampleMarkName, text?: string, scale?: number): Logo => ({ name: cap(n), mark: <SampleMark name={n} />, text, scale });
export function Row() { return <LogoRow text="Studios that ran their last shoot on Callsheet. All of them are made up, like this page." logos={[one('halden', undefined, .86), one('oro'), one('tern'), one('vilt', undefined, 1.05), one('kobb', undefined, .95), one('nolla', undefined, 1.1)]} />; }
```

## Newsletter (`newsletter`)

One field, one button, and the last letters you sent. Read the last letter before you give your address.. On a phone: The keyboard for email comes up by itself. The button takes a full line.

Do: Say how often and how to leave. Show the last few. They convince better than you do. Return a sentence from `onSubscribe` if it fails, and it appears under the field.
Avoid: A pop-up that covers what people came for. Asking for a name you will not use.

**Newsletter** One field, one button, and the last letters so people know what they are saying yes to.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `onSubscribe?`: `(email: string) => Promise<string \| void> \| string \| void`. Save the address. Return or throw a sentence if it did not work, and it is shown under the field.
- `buttonLabel?`: `string`, default `'Send it to me'`
- `label?`: `string`, default `'Email'`
- `placeholder?`: `string`
- `note?`: `React.ReactNode`
- `issues?`: `NewsletterIssue[]`. The last few you sent. The best argument there is.
- `issuesLabel?`: `string`, default `'The last three'`
- `done?`: `(email: string) => React.ReactNode`, default `e => <>We wrote to {e}. Open that one and you are in.</>`. Shown in place of the form. Gets the address.
- `againLabel?`: `string`, default `'Use another address'`
- `problem?`: `string`, default `'That does not look like an email address. Is something missing?'`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.

```tsx
const wait = (ms: number) => new Promise<void>(r => setTimeout(r, ms));
export function Letter() {
  return <Newsletter title="A letter from the workshop, once a month" text="What we are making, what went wrong, and which wood smells best this time." onSubscribe={async e => { await wait(900); if (e.startsWith('full')) return 'That inbox is full. Try another address?'; }} note="Twelve letters a year. Every one has a link to stop." issues={[{ title: 'We glued our own finger to a chair', date: 'December', href: '#dec' }, { title: 'How to buy a log', date: 'November', href: '#nov' }, { title: 'Eleven joints, ranked', date: 'October', href: '#oct' }]} />;
}
```

## Paywall (`paywall`)

Asks for money the way you would like to be asked. The free days are a bar cut into dates, and you can see which one costs money.. On a phone: Made for a phone first: the price today and the button stay near the thumb, the close button never hides.

Do: Say what is paid today, even when it is nothing. Real dates for the free days and the first charge. Send the reminder you promise.
Avoid: A close button that arrives late or in pale grey. A yearly price written as a small monthly one. A clock counting down to nothing.

**Paywall** Asks for money the way you would like to be asked: what, how much, when, and how to say no.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `media?`: `React.ReactNode`
- `plans`: `PaywallPlan[]`
- `defaultPlan?`: `string`
- `benefits?`: `React.ReactNode[]`, default `[]`
- `remindBefore?`: `number`, default `2`. You send a reminder this many days before the trial ends. Only say it if you do it.
- `onBuy?`: `(planId: string) => Promise<unknown> \| unknown`
- `problem?`: `(error: unknown) => React.ReactNode`
- `onClose`: `() => void`
- `closeLabel?`: `string`, default `'Not now'`
- `onRestore?`: `() => void`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`, default `'en-GB'`
- `links?`: `React.ReactNode`
- `level?`: `1 \| 2 \| 3`, default `2`
- `today?`: `Date`

```tsx
function App() {
  const [open, set] = React.useState(true), [paid, pay] = React.useState('');
  if (!open) return <div style={{ height: '100%', display: 'grid', placeContent: 'center', justifyItems: 'center', gap: 14, padding: 24, textAlign: 'center' }}><Text size="xl" weight="medium">{paid || 'All right. The free sky map stays yours.'}</Text><Button variant="plate" onClick={() => { pay(''); set(true); }}>Show it again</Button></div>;
  return <Paywall today={today} title="See the sky as it will be tonight" text="Clouds, moon and what rises over your own roof." media={<img src="./photos/stars.jpg" alt="Stars over a dark landscape" />} plans={plans} benefits={['A forecast for every hour until sunrise', 'A nudge when the station flies over', 'Works in a field without signal']} onBuy={id => new Promise<void>(r => setTimeout(() => { pay(id === 'year' ? 'Seven free days. We write to you on Thursday.' : 'Thank you. Look up around 21:40.'); set(false); r(); }, 900))} onClose={() => set(false)} onRestore={() => { pay('We found your purchase from March.'); set(false); }} links={<a href="#terms">Terms</a>} />;
}
export function OnAPhone() { return <Device form="phone" height={844} bleed statusBar="light" label="Paywall on a phone"><App /></Device>; }
```

## Price finder (`price-finder`)

Answers "what will I pay" with the visitor's own numbers, beside what others charge. You finish a sentence about yourself, and it turns into your price.. On a phone: The numbers in the sentence get buttons big enough for a thumb. Hold one to count faster.

Do: When the price depends on more than one thing. Show the sum in words, so people can check it. `others` with a link and a date, and what they do better.
Avoid: "Contact us for a price" in place of an answer. A comparison where you always win.

**PriceFinder** People finish a sentence about themselves, and it turns into their price.
- `title?`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `blanks`: `Record<string, PriceBlank>`
- `sentence`: `(b: Record<string, React.ReactNode>) => React.ReactNode`. Your question as a sentence with blanks: `b => <>We are {b.people} people.</>`
- `plans`: `FinderPlan[]`
- `others?`: `FinderOther[]`, default `[]`
- `period?`: `string`, default `'a month'`
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `grow?`: `{ id: string; word: string }`
- `footnote?`: `React.ReactNode`
- `onChange?`: `(v: PriceValues, planId: string \| undefined) => void`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.

## Pricing (`pricing`)

Plans you can compare in one look, and a bill you can work out yourself. Plans are one block, and the one to pick is the solid piece.. On a phone: Plans stack in order. The long table shows one plan at a time, with the switch held at the top.

Do: Say who each plan is for. `pick` on the one you would tell a friend to take. List only what a plan adds. `UsagePricing` when the price depends on an amount.
Avoid: "Most popular", unless you counted. A price that only appears after a call. Hiding tax or how to cancel.

**Pricing** Plans cut from one block. A bigger plan is a longer piece, so what you get for the money can be seen before it is read.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `plans`: `PricingPlan[]`
- `compare?`: `PlanCompareGroup[]`
- `unit?`: `string`, default `'a month'`. Under every price: "per person, a month".
- `yearlyNote?`: `string`
- `billing?`: `'month' \| 'year'`
- `defaultBilling?`: `'month' \| 'year'`, default `'month'`
- `onBillingChange?`: `(b: Billing) => void`
- `footnote?`: `React.ReactNode`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`

**PlanCompare** The long table. On a phone you choose one plan at a time instead of dragging a table around.
- `plans`: `PricingPlan[]`
- `groups`: `PlanCompareGroup[]`
- `price?`: `(p: PricingPlan) => React.ReactNode`
- `caption?`: `string`, default `'Compare plans'`

**UsagePricing** Pay for what you use. Slide to your own amount and read the bill you would get.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `question`: `string`
- `unit`: `string`
- `stops`: `number[]`. The amounts the slider stops at. They do not have to be evenly spaced.
- `defaultStop?`: `number`, default `Math.floor(stops.length / 3)`
- `bill`: `(n: number) => BillLine[]`. Works out the bill. Return one line for each thing charged.
- `each?`: `(n: number, total: number) => React.ReactNode`
- `action?`: `React.ReactNode`
- `footnote?`: `React.ReactNode`
- `totalLabel?`: `string`, default `'Each month'`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`

## Section (`section`)

The frame every part of a website stands in: the same margins and widths, whatever the order. One frame, so any part can stand next to any other.. On a phone: Margins and type shrink with the space it has, down to 340px.

Do: Around your own parts, so they line up with ours. `space` for more or less room, `ground` to set one part apart. `id` for links on the same page.
Avoid: Sections inside sections. A different ground for every section.

**Section** The frame around every part of a website: side margins, width, breathing room and ground. Use it for your own parts too.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`, default `'md'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`, default `'normal'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`, default `'none'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `as?`: `'section' \| 'div' \| 'header' \| 'footer' \| 'aside'`, default `'section'`. The element. Use `header` or `footer` where it is one.

**SectionHeader** The title of a section, with an optional sentence and one action.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `level?`: `1 \| 2 \| 3`, default `2`
- `layout?`: `'start' \| 'split' \| 'center'`, default `'start'`. `start` stacks at the start. `split` puts the text beside the title. `center` is for short ones.
- `size?`: `'md' \| 'lg'`, default `'md'`
- `titleId?`: `string`

```tsx
const frame: React.CSSProperties = { borderRadius: 'var(--sz-r-card)', overflow: 'clip', border: '1px solid var(--sz-line)' };
export function SplitTitle() {
  return <div style={frame}><Section space="sm" ground="raised"><SectionHeader layout="split" title="Every instrument leaves the workshop played in" text="Forty hours at the hands of Ilse Verbruggen, who has tuned for the Ghent Conservatoire since 2004." action={<Link href="#section" variant="standalone">Hear the difference</Link>} />
    <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(150px, 1fr))', gap: 24 }}>{[['Spruce', 'Val di Fiemme, felled in a waning moon'], ['Gut strings', 'Twisted by hand in Markneukirchen'], ['Varnish', 'Eleven coats, one a week']].map(([a, b]) => <div key={a} style={{ borderBlockStart: '1px solid var(--sz-line-2)', paddingBlockStart: 12 }}><Text weight="strong">{a}</Text><Text size="sm" ink={2}>{b}</Text></div>)}</div></Section></div>;
}
```

## Site footer (`site-footer`)

Where people go when they did not find it. The name of the company is the ground the page stands on.. On a phone: Two columns of links, each tall enough for a thumb.

Do: Everything that is not in the header. An address and a way to write to you. `wordmark` for a name you like looking at.
Avoid: Links that only you need. Five rows of social icons.

**SiteFooter** Where people go when they did not find it.
- `layout?`: `'sitemap' \| 'short'`, default `'sitemap'`. `sitemap`: links in columns with the name very large at the bottom. `short`: one line for small sites and apps.
- `brand`: `React.ReactNode`. Name, or mark.
- `text?`: `React.ReactNode`
- `groups?`: `FooterGroup[]`, default `[]`
- `wordmark?`: `string`. Set across the whole width and cut off by the edge of the page. Short names look best.
- `children?`: `React.ReactNode`. Newsletter, app links, anything useful.
- `legal?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`, default `'none'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
export function Sitemap() {
  return <SiteFooter brand="Callsheet" wordmark="Callsheet" text="Made in Marseille by nine people who used to stand in the rain. Rue de la République 41, 13002." groups={[
    { title: 'Product', links: [{ label: 'Call sheets', href: '#1' }, { label: 'Schedule', href: '#2' }, { label: 'Crew', href: '#3' }, { label: 'What is new', href: '#4', note: 'Friday' }] },
    { title: 'Help', links: [{ label: 'Guides', href: '#5' }, { label: 'Ask a person', href: '#6' }, { label: 'Status', href: '#7', external: true }] },
    { title: 'Company', links: [{ label: 'Who we are', href: '#8' }, { label: 'Jobs', href: '#9', note: '2 open' }, { label: 'Letters', href: '#10' }] }]}
    legal={<><span>© 2026 Callsheet SAS</span><Link variant="quiet" tone="neutral" href="#privacy">Privacy</Link><Link variant="quiet" tone="neutral" href="#terms">Terms</Link></>} end={<NativeSelect aria-label="Language" variant="ghost" size="sm" defaultValue="en"><NativeSelectOption value="en">English</NativeSelectOption><NativeSelectOption value="fr">Français</NativeSelectOption><NativeSelectOption value="de">Deutsch</NativeSelectOption></NativeSelect>} />;
}
```

## Site header (`site-header`)

The top of a website: name, links, one main action. On a phone the menu is the whole page, in type you can hit.. On a phone: Links move into a sheet near the thumb, in large type. The main action stays where it was.

Do: Three to five links and one action. `over` when the page opens with a large picture. Menus only when there are too many pages to list.
Avoid: Two buttons that both shout. Navigation inside an app. Use a sidebar or a tab bar.

**SiteHeader** The top of a website. Menus on a computer, one sheet within thumb reach on a phone, and it only draws a ground once there is something under it.
- `brand`: `React.ReactNode`. Name or mark. It becomes the link to the front page.
- `brandHref?`: `string`, default `'#'`
- `brandLabel?`: `string`
- `links?`: `SiteLink[]`, default `[]`
- `action?`: `React.ReactNode`. The one main action. It stays visible on phones too.
- `secondary?`: `SiteLink`
- `over?`: `boolean`. Lies over the picture below it, with light text, until the page is scrolled.
- `sticky?`: `boolean`, default `true`. Stays at the top while scrolling.
- `look?`: `'bar' \| 'float'`, default `'bar'`
- `width?`: `'normal' \| 'wide' \| 'full'`, default `'normal'`
- `menuLabel?`: `string`, default `'Menu'`

## Stats band (`stats-band`)

Numbers you counted, with where they come from. Every number says where it was counted.. On a phone: The important one takes the full width, the rest sit two by two.

Do: Figures someone could check. `source` with a date. A `sentence` when the numbers tell a story.
Avoid: "10x", "99.9%" and other numbers from nowhere. Four boxes of the same size.

**StatsBand** Numbers you counted, with where they come from.
- `layout?`: `'band' \| 'sentence'`, default `'band'`. `band`: figures of different widths, the important one largest. `sentence`: a paragraph with the figures set very large inside it. Pass numbers as children with `<Figure>`.
- `title?`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `stats?`: `BandStat[]`, default `[]`
- `locale?`: `string`
- `children?`: `React.ReactNode`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

**Figure** One figure. It rolls into place the first time it is seen. At rest it is always the true number, also in print and without scripts.
- `value`: `number \| string`
- `format?`: `Intl.NumberFormatOptions`
- `prefix?`: `string`
- `suffix?`: `string`
- `locale?`: `string`

```tsx
export function Sentence() {
  return <StatsBand layout="sentence" title="The workshop, this year">We made <Figure value={1204} /> chairs, mended <Figure value={318} /> old ones, and planted <Figure value={310} /> ash trees. It took <Figure value={14} /> people and <Figure value={2.4} format={{ minimumFractionDigits: 1 }} /> tonnes of wool. We also ate <Figure value={96} /> cakes.</StatsBand>;
}
```

## Team (`team`)

Who you will be talking to, and whether they are awake. You see what time it is for the person you write to.. On a phone: One person to a row, the whole row opens their page.

Do: `directory` for a small team in different places. `faces` when you have good portraits. What a person does in words their mother would use.
Avoid: Photos from five different years in five different styles. "Chief Happiness Officer".

**Team** Who you will be talking to, and whether they are awake.
- `layout?`: `'directory' \| 'faces'`, default `'directory'`. `directory`: names set large, one to a line, with their time of day. `faces`: portraits in a grid.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `action?`: `React.ReactNode`
- `people`: `TeamMember[]`
- `locale?`: `string`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

**LocalTime** The time where they are, with a small sun or moon that stands where the real one would.
- `zone`: `string`
- `locale?`: `string`

```tsx
const PEOPLE: TeamMember[] = [
  { name: 'Camille Bouvier', role: 'Started it, still answers the phone', place: 'Marseille', timeZone: 'Europe/Paris', about: 'Was a line producer for eleven years.', href: '#camille' },
  { name: 'Tomasz Wrona', role: 'Prices and invoices', place: 'Gdańsk', timeZone: 'Europe/Warsaw', about: 'Write to him about anything with a number in it.', href: '#tomasz' },
  { name: 'Ayumi Sato', role: 'The app on your phone', place: 'Sapporo', timeZone: 'Asia/Tokyo', about: 'Tests every version outside, in gloves.', href: '#ayumi' },
  { name: 'Marisol Reyes', role: 'Help for crews in the Americas', place: 'Oaxaca', timeZone: 'America/Mexico_City', about: 'Up before your first call time.', href: '#marisol' }];
export function Directory() { return <Team title="Nine of us, four on call" text="Write to a person, not to a form." action={<Link href="#jobs" variant="standalone">We are looking for a tenth</Link>} people={PEOPLE} />; }
```

## Testimonials (`testimonials`)

What people said, set large enough to be read. One voice at a time, large enough to hear.. On a phone: Faces become a row to push. The quote keeps its place while you switch.

Do: Real words from real people, with their yes. `<mark>` on the part that matters. `source` with a link, so anyone can check.
Avoid: Words you wrote yourself. Stars without a place to count them. "Amazing product!"

**Testimonials** What people said, in their words, with a name under it.
- `layout?`: `'voice' \| 'letters' \| 'strip'`, default `'voice'`. `voice`: one quote, very large, with the others a tap away. `letters`: set in columns like a page of letters to the editor. `strip`: a row you can push, for quotes with pictures.
- `title?`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `items`: `Testimonial[]`
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.

```tsx
const ITEMS: Testimonial[] = [
  { quote: <>The rain came at two. By ten past, <mark>forty people had the new plan</mark> and the caterer had moved the soup.</>, name: 'Nadia Haddad', role: 'Line producer, Marseille' },
  { quote: <>I used to sleep with my phone in my hand the night before a shoot. <mark>Now I sleep.</mark></>, name: 'Joost de Wit', role: 'First assistant director' },
  { quote: <>Our gaffer is sixty-eight and hates computers. <mark>He asked me to set it up on his other phone too.</mark></>, name: 'Priya Raman', role: 'Production manager, Chennai' }];
export function Voice() { return <Testimonials layout="voice" title="From people who call Callsheet at 5 in the morning" items={ITEMS} />; }
```

## Try it (`try-it`)

A working part of your product on the page, with a few things to do in it. Visitors do three small things in the real product, and keep what they made.. On a phone: One task at a time across the top, the others wait as numbers.

Do: Near the top of a page for software. Things that take five seconds and show the point. Let them keep the result when they sign up.
Avoid: A film of the product with a play button. Asking for an email before the first task. More than four tasks.

**TryIt** A small working part of your product, with two or three things to do in it. Doing beats reading.
- `title`: `React.ReactNode`
- `text?`: `React.ReactNode`
- `tasks`: `TryTask[]`. Two to four small things to do. Each is ticked off when the visitor really does it.
- `children`: `(tick: (id: string) => void, round: number) => React.ReactNode`. A working part of your product. Call `tick('id')` when something was done. Changing `round` means "start over".
- `keep?`: `React.ReactNode`. Shown once everything is done. The best one keeps what they just made.
- `ending?`: `React.ReactNode`
- `onFinish?`: `() => void`
- `againLabel?`: `string`, default `'Start over'`
- `id?`: `string`. For links on the page: `<a href="#pricing">`. A sticky header is allowed for.
- `width?`: `'text' \| 'normal' \| 'wide' \| 'full'`. How wide the content may grow. The side margins are the same for all of them.
- `ground?`: `'none' \| 'tone' \| 'sunken' \| 'raised' \| 'invert'`. What it stands on. `tone` is your colour. `invert` is the other mode, light on dark or dark on light.
- `space?`: `'none' \| 'sm' \| 'md' \| 'lg'`. Room above and below. The section owns it, so nothing collapses between neighbours.
- `level?`: `1 \| 2 \| 3`, default `2`. Heading level. One `1` per page, usually in the hero. Everything else starts at `2`.
