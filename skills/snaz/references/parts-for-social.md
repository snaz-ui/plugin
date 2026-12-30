# For social

## Common time (`common-time`)

Finds the hour a group can meet. Everybody strokes the hours they could over one shared week. The more people can, the thicker and more solid the hour. The best one lifts out of the week.. On a phone: Every day is a line, so a thumb strokes sideways and the page still scrolls. Touch an hour to see who can.

Do: A band, a class, a table of friends, a team over three time zones. `needed` for the person without whom it makes no sense. `enough` when it is not worth waiting for the last answer. `length` for a longer meeting: only hours with room for all of it are offered.
Avoid: Booking a free appointment with one person. That is `booking-slots`. More than two weeks at once.

**CommonTime** Everybody strokes the hours they could over one shared week. The more people can, the more solid the hour, and the best one lifts out.
- `people`: `CommonTimePerson[]`. Everybody, you included.
- `me?`: `string`
- `mine?`: `CommonTimeSpan[]`. Your hours.
- `defaultMine?`: `CommonTimeSpan[]`
- `onChange?`: `(mine: CommonTimeSpan[]) => void`
- `start`: `Date \| string`. The first day: "2027-01-04".
- `days?`: `number`, default `7`
- `from?`: `number`, default `8`
- `to?`: `number`, default `22`
- `step?`: `number`, default `30`
- `length?`: `number`, default `60`. How long it will take, in minutes.
- `enough?`: `number`
- `zone?`: `string`
- `now?`: `Date`
- `fixed?`: `CommonTimeFixed \| null`. The time that was taken. Everything else steps back.
- `onFix?`: `(time: CommonTimeFixed \| null) => void`
- `locale?`: `string`
- `words?`: `Partial<CommonTimeWords>`

```tsx
const box = { maxWidth: 860, margin: '0 auto' }, h = (day: number, a: number, b: number, must?: boolean) => ({ from: Date.UTC(2027, 0, 4 + day, 0, a * 60), to: Date.UTC(2027, 0, 4 + day, 0, b * 60), ...(must && { must }) });
const BAND: CommonTimePerson[] = [
  { id: 'me', name: 'Ines', hours: [h(1, 18, 21), h(3, 18, 22)] }, { id: 'tomas', name: 'Tomás', hours: [h(0, 17, 20), h(1, 19, 22), h(3, 17, 21.5), h(5, 10, 16)], needed: true }, { id: 'aoife', name: 'Aoife', hours: [h(1, 17, 20, true), h(2, 18, 22), h(3, 18.5, 22), h(5, 11, 18)] },
  { id: 'yusuf', name: 'Yusuf', hours: [h(0, 18, 22), h(3, 16, 22), h(4, 14, 19, true), h(5, 9, 14)] }, { id: 'mina', name: 'Mina', hours: [h(1, 18, 22), h(3, 19, 22, true), h(5, 12, 20), h(6, 10, 15)] }, { id: 'piotr', name: 'Piotr' },
];
export function BandPractice() { return <div style={box}><CommonTime people={BAND} me="me" start="2027-01-04" from={9} to={22} length={120} zone="Europe/Lisbon" locale="en-GB" /></div>; }
```

## Poll (`poll`)

Ask people something. After a vote, every answer is as big as the share it won. You vote, and the block is cut again by who got what.. On a phone: The whole answer is the button. Tap another to move your vote.

Do: Feeds, group chats, live events, a question at the end of a lesson. It adds up to exactly 100, also with three equal answers. `multiple` with `max` for "pick two".
Avoid: More than ten answers. Use a list with search. Real elections.

**Poll** Everyone starts equal. When you vote, the same block is cut again, and each answer gets the room it won.
- `question`: `React.ReactNode`
- `options`: `PollOption[]`
- `value?`: `string[]`. What you picked. Empty until you vote.
- `defaultValue?`: `string[]`, default `[]`
- `onValueChange?`: `(ids: string[]) => void`
- `multiple?`: `boolean`. People may pick several, and press a button to send.
- `max?`: `number`
- `closes?`: `Date`. When it ends.
- `closed?`: `boolean`
- `peek?`: `boolean`, default `true`
- `now?`: `Date`. A fixed "now", for tests.
- `locale?`: `string`
- `words?`: `Partial<typeof WORDS>`

```tsx
const now = new Date(2026, 11, 26, 18, 30);
export function WhereNext() {
  return <Card style={{ maxWidth: 460 }}><Poll now={now} question="Where do we hold the spring swap?" closes={new Date(2026, 11, 28, 12)} options={[{ id: 'mill', label: 'The old mill', votes: 118 }, { id: 'boat', label: 'On the ferry, back and forth', votes: 64 }, { id: 'school', label: 'School gym', votes: 23 }, { id: 'nadia', label: 'Nadia’s barn', votes: 9 }]} /></Card>;
}
```

## Post (`post`)

Something someone said, with pictures, a poll or a link, and everything people do with it. Few words are set large, long ones fold, and pictures keep their own shape.. On a phone: Tap a picture twice to love it. Hold the face to choose another feeling.

Do: Feeds, team news, updates from a shop, a class or a band. Finds @names, #tags and links by itself, in any alphabet. Say why people see something they did not ask for.
Avoid: Covering things nobody would mind. Use `sensitive` with care.

**Post** Something someone said. Few words are set large, long ones fold, and pictures keep their own shape.
- `name`: `string`
- `avatar?`: `string`
- `note?`: `React.ReactNode`
- `at`: `Date`
- `edited?`: `boolean`
- `text?`: `string`, default `''`
- `media?`: `PostMedia[]`, default `[]`
- `why?`: `string`. Why they see this, when they do not follow the person: "Because you follow Weaving".
- `sensitive?`: `string`
- `children?`: `React.ReactNode`. Another post, a poll, a link card, a map.
- `reaction?`: `string \| null`
- `onReactionChange?`: `(id: string \| null) => void`
- `reactions?`: `ReactionProps['counts']`
- `reactionOptions?`: `ReactionProps['options']`
- `onOpenPeople?`: `() => void`
- `replies?`: `number`, default `0`
- `onReply?`: `() => void`
- `onShare?`: `() => void`
- `saved?`: `boolean`
- `onSavedChange?`: `(saved: boolean) => void`
- `linkTo?`: `(kind: 'person' \| 'tag' \| 'link', value: string) => string`, default `(k, v) => (k === 'link' ? v : `#${k}-${v}`)`. Where a name, tag or link goes. Return an address.
- `onOpenMedia?`: `(index: number) => void`
- `menu?`: `React.ReactNode`
- `now?`: `Date`
- `locale?`: `string`

## Profile cover (`profile-cover`)

The top of someone’s page: picture, face, a few words, and Follow. The picture is cut around their face. Press it and the cut opens.. On a phone: `bleed` runs to the edges of the phone, with room for back and more on the picture.

Do: People, teams, shops, bands, places. No wide picture? It draws one from the name. Your own follow is counted at once.
Avoid: Counting followers where it does not help anyone. Leave `facts` out.

**ProfileCover** The top of someone's page. The picture is cut around their face, and the cut opens when you press it.
- `name`: `string`
- `avatar?`: `string`
- `status?`: `React.ComponentProps<typeof Avatar>['status']`
- `cover?`: `string`
- `coverAlt?`: `string`, default `''`
- `coverFocus?`: `string`
- `note?`: `React.ReactNode`. The line under the name: a handle, a town.
- `bio?`: `React.ReactNode`
- `facts?`: `ProfileFact[]`, default `[]`
- `following?`: `boolean`
- `defaultFollowing?`: `boolean`, default `false`
- `onFollowingChange?`: `(following: boolean) => void`
- `followLabel?`: `string`, default `'Follow'`
- `followingLabel?`: `string`, default `'Following'`
- `countIn?`: `string`
- `actions?`: `React.ReactNode`. Buttons beside Follow.
- `start?`: `React.ReactNode`
- `end?`: `React.ReactNode`
- `bleed?`: `boolean`. Runs to the edges of the screen, without round corners.
- `height?`: `number`, default `172`
- `locale?`: `string`
- `own?`: `boolean`

```tsx
export function Person() {
  return <div style={{ maxWidth: 560 }}><ProfileCover name="Ingrid Solheim" status="online" cover="./photos/lake.jpg" coverAlt="Mountains over a still lake" note="@ingrid, Bergen" bio="Knits everything twice. Fixing my grandmother’s patterns, one mistake at a time." facts={[{ label: 'followers', value: 2418, onClick: () => {} }, { label: 'following', value: 186, onClick: () => {} }, { label: 'finished', value: 41 }]} countIn="followers" actions={<IconButton label="Write to Ingrid" variant="plate"><MessageCircle /></IconButton>} /></div>;
}
```

## Reaction (`reaction`)

Tap to like. Or hold, and slide until the face feels right. One face, and your thumb changes how it feels.. On a phone: The face rides above your finger, so you always see it. Slide far away to change your mind.

Do: Posts, messages, photos, comments, feedback on an answer. Every face is a set of numbers, so you can draw your own and it will still turn into the others.
Avoid: Rating something from bad to good. Use Rating.

**ReactionFace** A single face, for lists and summaries.
- `face`: `FaceName \| FaceSpec`
- `colour?`: `ReactionColour`, default `'accent'`
- `size?`: `number \| string`, default `24`
- `label?`: `string`

**Reaction** Tap to react. Or hold, slide until the face feels right, and let go.
- `value?`: `string \| null`
- `defaultValue?`: `string \| null`, default `null`
- `onValueChange?`: `(id: string \| null) => void`
- `counts?`: `Record<string, number>`, default `{}`. How many other people chose each one. Yours is added by itself.
- `options?`: `ReactionOption[]`, default `REACTIONS`
- `tap?`: `string`
- `label?`: `string`, default `'React'`
- `showLabel?`: `boolean`, default `false`
- `onOpenPeople?`: `() => void`
- `size?`: `'sm' \| 'md' \| 'lg'`, default `'md'`

```tsx
export function OnAPost() {
  return <Card style={{ maxWidth: 440, marginTop: 96 }}><div style={{ display: 'grid', gap: 12 }}><div style={{ display: 'flex', gap: 10, alignItems: 'center' }}><Avatar name="Ingrid Solheim" /><div><Text weight="medium">Ingrid Solheim</Text><Text size="sm" ink={2}>22 min ago</Text></div></div><Text size="lg">Found my grandmother’s knitting notes behind the stove. She wrote “wrong, start again” on every page.</Text><Reaction counts={{ love: 31, thanks: 9, laugh: 14 }} onOpenPeople={() => {}} /></div></Card>;
}
```

## Since you left (`since-you-left`)

What changed since you last looked: what is asked of you, what was decided, what is new. It has an end. A cut goes through the page at the moment you last looked. Pull it up or down to see more or less.. On a phone: Pull the dark handle with a thumb, or press a place in the past to put the cut there.

Do: The first thing on the page when somebody comes back to a community, a project, a class or a patient. Give `about` wherever you can: then an ask that was settled meanwhile is not asked again, and a time that moved three times is told once. Save what `onSeen` gives you as the next `since`.
Avoid: A red number that grows. This part never counts what somebody missed. Reminders on top of it. When nothing changed it says so and lets people go.

**SinceYouLeft** A cut goes through the page at the moment you last looked. What changed since stands below it, and it has an end. Pull the cut to see more or less.
- `events`: `SinceEvent[]`. In any order.
- `since`: `Date \| string \| number`
- `onSeen?`: `(until: Date) => void`. The person is done. You get the moment of the newest thing that was on the page, so what comes in later is not lost. Save it as the next `since`.
- `action?`: `(event: SinceEvent) => React.ReactNode`. What to do about an ask: a button or two.
- `onOpen?`: `(event: SinceEvent) => void`
- `past?`: `number`, default `210`. Height of the past above the cut, at most.
- `now?`: `Date \| number`
- `locale?`: `string`
- `words?`: `Partial<SinceYouLeftWords>`

## Thread (`thread`)

Replies to replies that stay easy to follow. Fold any branch and see who is inside. A branch folds shut like paper and keeps the faces on the outside.. On a phone: Moves over less, stops after three steps, and says who is answered instead.

Do: Comments under a post, a review of a document, questions on a product. Mark the ones since the last visit with `isNew`, and a button walks through them. A removed reply keeps the ones under it.
Avoid: A chat between two people. Use Chat.

**Thread** Replies to replies. Any branch folds shut along a crease, and shows who is inside.
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.
- `replies`: `ThreadReply[]`
- `folded?`: `string[]`
- `defaultFolded?`: `string[]`, default `[]`
- `onFoldedChange?`: `(ids: string[]) => void`
- `onReply?`: `(to: string, text: string) => void \| Promise<void>`. Sends an answer. Turns the Reply button on.
- `actions?`: `(reply: ThreadReply) => React.ReactNode`
- `maxSteps?`: `number`. After this many steps to the side it stops moving over and names who is answered. Three on phones.
- `maxDepth?`: `number`, default `24`. How many answers to answers are drawn in one go. After that comes "Continue this conversation".
- `now?`: `Date`
- `locale?`: `string`
