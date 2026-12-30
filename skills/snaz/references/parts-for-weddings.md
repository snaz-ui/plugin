# For weddings

## Day run (`day-run`)

A whole day on one line, for the couple, the band and the kitchen, that knows what happens when something runs late. The line is pleated where there is air. Pull what runs late, and the pleats give before anything else moves.. On a phone: Pull the grip down with a finger. Press a moment for what everybody does then, and for buttons that do the same as the grip.

Do: Weddings, parties, shows, moving day: many people, one order. Mark what cannot wait with `fixed`, and the line says so when somebody runs into it. Give `onTell` to send word to exactly the people whose moments moved.
Avoid: Meetings in a week. Use `calendar-week`. What already happened. Use `timeline`.

**DayRun** The whole day on one line, straight where something happens and pleated where there is air. When something runs late you pull it, and the pleats give before anything else moves.
- `moments`: `DayMoment[]`
- `roles?`: `DayRole[]`, default `[]`
- `who?`: `string \| null`. Whose day is shown. `null` is everyone's.
- `defaultWho?`: `string \| null`, default `null`
- `onWhoChange?`: `(who: string \| null) => void`
- `delays?`: `Record<string, number>`. Minutes each moment takes longer than planned, by id.
- `defaultDelays?`: `Record<string, number>`, default `{}`
- `onDelaysChange?`: `(delays: Record<string, number>) => void`
- `now?`: `DayTime`. The time it is. The line behind you is filled, and the moment that runs has the grip.
- `onTell?`: `(roles: DayRole[], rows: DayRow[]) => void \| Promise<unknown>`. Tell the people whose moments moved. Their button only shows when you give this.
- `most?`: `number`, default `120`. The most one moment can be pulled.
- `readOnly?`: `boolean`
- `locale?`: `string`
- `timeZone?`: `string`
- `words?`: `Partial<DayWords>`
- `label?`: `string`

## Gift list (`gift-list`)

One gift from several people, and never the same gift twice. Every part wraps a piece of the picture. What is wrapped all the way is taken.. On a phone: Pull the roll of paper across the picture with a finger, or press “Give a part” and type. The page still scrolls under your thumb.

Do: Weddings, births, a leaving present from the whole office. Reserve on your server in `onGive`, and answer `{ left }` when somebody was quicker. Give the couple `secret`: they see it getting wrapped, not by whom. It never shows how much each person gave.
Avoid: Donations without a goal. Use `give-amount`. Saving for yourself. Use `goal-jar`.

**GiftList** Gifts that several people give together. Every part wraps a piece of the picture, and what is wrapped all the way is taken.
- `gifts`: `Gift[]`. Yours to keep fresh: after a gift was given, pass the new list.
- `currency?`: `string`, default `'EUR'`
- `locale?`: `string`
- `onGive?`: `(gift: Gift, amount: number) => void \| { left: number } \| Promise<void \| { left: number }>`. Reserve it, for real. Answer `{ left }` when somebody was quicker, and nothing counts as given. Throw when it could not be saved.
- `onTakeBack?`: `(gift: Gift) => void \| Promise<unknown>`. Lets people take back what they gave.
- `secret?`: `boolean`. For the couple: shows how far a gift is wrapped, and keeps who gave it a secret.
- `step?`: `number`. What one step of the roll is worth.
- `words?`: `Partial<GiftWords>`
- `label?`: `string`
- `formProps?`: `Omit<React.ComponentProps<'form'>, 'onSubmit' \| 'children' \| 'className'>`. Anything for the `<form>` itself, like `action`. It posts unless you say otherwise, so nothing typed ends up in the address.

## RSVP card (`rsvp-card`)

An invitation that asks everything at once: who comes, on which days, and what each of them eats. The card has a fold for each of you. Who comes stands open, who stays at home is folded back.. On a phone: The folds open downward, one under the other. Push the tab on a crease up, or tap it, and that person stays at home.

Do: Weddings, birthdays, dinners, anything where one invitation goes to a whole household. Give `parts` when it lasts several days, and each person chooses their own. Return a promise from `onSend`. The card closes when it is saved, and keeps everything when it is not.
Avoid: One yes or no without names. Use a `segmented` or two buttons.

**RsvpCard** A card with a fold for everybody it is for. Who comes stands open, who stays at home is folded back, and closed it is as thick as the number of you who come.
- `hosts`: `string`. Whose day it is: "Noor & Elias", "Grandpa Nabil".
- `occasion?`: `string`
- `when?`: `Date \| string \| number`
- `end?`: `Date \| string \| number`
- `where?`: `string`
- `timeZone?`: `string`
- `people`: `RsvpPerson[]`. Everybody the card is for. Each of them becomes a fold.
- `extra?`: `number`, default `0`
- `meals?`: `RsvpMeal[]`, default `[]`
- `parts?`: `RsvpPart[]`, default `[]`
- `until?`: `Date \| string \| number`
- `answer?`: `RsvpAnswer \| null`. The answer they gave before. The card then starts closed, with that answer on it.
- `onSend?`: `(answer: RsvpAnswer) => void \| Promise<unknown>`
- `closed?`: `React.ReactNode`. Too late: shows your sentence instead of the two answers.
- `words?`: `Partial<RsvpWords>`
- `locale?`: `string`
- `children?`: `React.ReactNode`

```tsx
const later = <T,>(x: T, ms = 900) => new Promise<T>(r => setTimeout(() => r(x), ms)), box = { maxWidth: 1080, marginInline: 'auto' };
export function OneFamily() {
  return <div style={box}><RsvpCard hosts="Noor & Elias" occasion="marry in Kraków" when="2027-01-16T15:00+01:00" timeZone="Europe/Warsaw" where="Old Kiln, Zabłocie" until="2027-01-02" locale="en-GB" people={[{ id: 'y', name: 'Yasmin' }, { id: 'g', name: 'Georges' }, { id: 'l', name: 'Lina', child: true }]}
    meals={[{ id: 'lamb', name: 'Slow lamb', note: 'Seven spices, apricots, rice', only: 'adults' }, { id: 'char', name: 'Arctic char', note: 'Brown butter, dill, potatoes', only: 'adults' }, { id: 'aub', name: 'Aubergine', note: 'Walnut, pomegranate. Vegan', only: 'adults' }, { id: 'soup', name: 'Dumplings in broth', only: 'children' }, { id: 'pasta', name: 'Plain pasta', only: 'children' }]} onSend={() => later(null)} /></div>;
}
```

## Seating plan (`seating-plan`)

Who sits beside whom, for a table of eight or a hall of two hundred. It knows who belongs together and who should stay apart. Hold a guest and turn the table. The circle opens between the two people they will sit between.. On a phone: One table fills the width and turns under your thumb. The others stand in a row below it. Nothing has to be dragged.

Do: Weddings, birthdays, banquets, school dinners, workshops in groups. Say who belongs `together` and who stays `apart`. It warns, offers one move that settles it, and never stops you. Call `seatRest` yourself to fill the tables on a server. Set `readOnly` for a screen at the door where guests find their chair.
Avoid: Rows with numbered seats. Use `seat-map`. Booking a table in a restaurant. Use `table-map`.

**SeatingPlan** Hold a guest and turn the table: the circle opens between the two people they will sit between.
- `guests`: `SeatGuest[]`
- `tables`: `SeatTable[]`
- `value?`: `Seating`
- `defaultValue?`: `Seating`, default `{}`
- `onValueChange?`: `(seating: Seating) => void`
- `front?`: `string \| null`. The guest who is turned to the front. Set it to walk to somebody: from a list, or from a search of your own.
- `onFrontChange?`: `(guest: string \| null, table: string) => void`
- `readOnly?`: `boolean`. Only look: guests find their own chair, nobody can move.
- `words?`: `Partial<SeatingWords>`
- `locale?`: `string`
- `label?`: `string`
- `together?`: `string[][]`
- `apart?`: `[string, string][]`
