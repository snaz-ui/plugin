# How things act

```tsx
<SnazProvider behave={{ press: 'squash', pace: 'calm', confirm: 'hold', amount: 'dial', pick: 'cards', rows: 'swipe' }}>
```

Set it once. `Confirm`, `Amount`, `PickOne` and `RowActions` follow it. A `way` on one of them wins, for a single place that needs something else. Give a component instead of a name to use a mechanism of your own; it gets the same props.

## `press`: when you press

- `own`: The press that comes with the look. (normal)
- `sink`: Goes down, like a key.
- `shrink`: Pulls in from all sides.
- `squash`: Gets wide and flat, like rubber.
- `tilt`: Tips over a little.
- `jump`: Hops up to meet you.
- `flash`: Colours swap for a moment.
- `still`: Only the shade changes.

## `pace`: how fast it moves

- `quick`: For tools people use all day.
- `natural`: As designed. (normal)
- `calm`: Slower, for places people come to rest.

## `confirm`: before something big

- `ask`: A question with two clear answers. (normal)
- `hold`: Keep pressing until it fills.
- `slide`: Push it all the way across.
- `type`: Write the name to go on.
- `undo`: It waits five seconds, and you can take it back.

## `amount`: changing a number

- `steps`: Minus and plus. (normal)
- `drag`: Pull the number sideways.
- `slide`: One thick bar.
- `dial`: Turn a knob.
- `wheel`: Spin it like a lock.
- `type`: Just write it.

## `pick`: choosing one

- `bar`: Side by side, one tap. (normal)
- `list`: One under the other, with details.
- `cards`: Big areas for a thumb.
- `menu`: Folded away until needed.
- `wheel`: Spin to it.

## `rows`: more for each row

- `swipe`: Pull the row aside.
- `more`: A small menu at the end. (normal)
- `show`: Always in sight.
- `hold`: A menu under the finger. Right click with a mouse.

Choose for the people: quick pace and steps for tools used all day, hold or slide for hands that are busy, ask for people who are new to it. Never use `undo` for something that cannot come back: set `final` on `Confirm` and it asks instead.

# How the look answers

```tsx
<SnazProvider finish="press" feel="hop" chosen="lamp" lists="rack">
```

Every look brings its own of these. Take one from another look when the product asks for it: a bank that ticks like a machine, a school that hops. Change one or two, not all, and set them once on `SnazProvider`. The name of a look works too, such as `feel="candy"`.

In a project that holds the files itself (it has a `look.tsx`), do not write these by hand: `npx snaz-ui theme --answers hop --chosen lamp --lists rack` rewrites `look.tsx` and its styles together, so they can not drift apart. `--answers` is `feel`. `behave` has no styles: add it to the provider in `look.tsx`.

## `feel`: how it ticks, says no, waits and says it is done

- `stroke`: Drawn in one exact stroke. It says no with a single nudge, and yes with a nod.
- `stamp`: Stamped with ink, slightly turned. It says no by striking the answer through.
- `blink`: There in one frame, then it blinks twice. It says no by turning negative twice.
- `slap`: Slapped on, from big to small. It says no with three hard knocks.
- `hop`: Hops up and lands soft. It says no by shaking its head.
- `step`: Fills up from one corner, square by square. It says no by flipping to its negative, once.
- `focus`: Comes into focus, like a lens. It says no by fogging over.
- `bead`: A bead drops in and one ring spreads. It says no by dipping and going dark.
- `thumb`: Pressed in with a thumb. It says no by squashing sideways.
- `thread`: A thin thread, pulled slowly. It says no with one slow sway.
- `click`: Clicks down one pixel, and the lamp comes on a moment later. It says no by springing back with two red blinks.
- `sprout`: Sprouts up from below. It says no by wilting, and then it stands up again.

## `chosen`: how the chosen one shows

- `lift`: A clean white piece, lifted out of the row.
- `ink`: The chosen one turns dark. Nothing else moves.
- `rule`: No box at all: a thick rule under the word.
- `pane`: A second sheet of glass over the first.
- `dent`: Pressed in, like a thumb into clay.
- `bracket`: Two brackets close around it, as on a terminal.
- `paint`: Filled with your colour, thick edge and all.
- `pearl`: One small dot under the word. Nothing else.
- `lamp`: A key with a small light on it.
- `leaf`: Your colour, thinned until it is almost a leaf.
- `pop`: Your colour, and it jumps a little.
- `invert`: A black square with the word cut out.

## `lists`: how a list is built

- `cut`: One block, cut into pieces with an exact gap.
- `inset`: One quiet card. The lines begin where the words begin.
- `ruled`: Thin rules across the whole page, as in a newspaper.
- `sheet`: One sheet of glass, scored with light.
- `slabs`: Every row its own piece, set down with room around it.
- `cells`: A tight table with a line around everything.
- `frames`: Thick frames that share their edges.
- `air`: No box and no line across. A short stroke, then space.
- `rack`: Modules in a rack, with a groove between them.
- `branch`: Leaves on a branch: every second one turns the other way.
- `beads`: Round and separate, close enough to belong together.
- `bars`: Heavy bars hold the rows, and nothing stands at the sides.

## `opening`: how menus, windows and pages open

- `cut`: One line that pulls apart.
- `swell`: Rises out of the dark and comes into focus.
- `page`: Uncovered from the side, the way you read.
- `clear`: Mist that turns into glass.
- `plop`: Dropped in, squashes, settles.
- `scan`: Drawn line by line, in a blink.
- `slam`: Slapped onto the page.
- `curtain`: Two halves part, without hurry.
- `latch`: Swings down on a hinge and clicks.
- `grow`: Opens outward from the stem.
- `pop`: Jumps up with a small twist.
- `grid`: Grows from one corner, along the grid.

## `tags`: the shape of labels

- `slice`: A sliver cut from the front carries the colour.
- `gloss`: A full bead of colour.
- `underline`: A word with a rule under it.
- `lens`: A clear drop with a lit edge.
- `puff`: Soft and full, like something you could squeeze.
- `bracket`: A value, the way a machine writes it.
- `sticker`: Full colour with a thick edge.
- `thread`: Spaced letters on a single thread.
- `tape`: Pressed into label tape.
- `leaf`: Round on three corners, pointed on one.
- `key`: A small flat key.
- `block`: A square of solid colour, nothing else.

## `pencil`: how something an AI filled in looks until a person keeps it

- `marked`: Thin lines that cross at the corners, where the piece will be cut. The piece itself is not there yet.
- `graphite`: Hatched by hand, lighter toward the end.
- `scan`: A picture that has not settled: only every fourth line is there.
- `barrier`: Fat stripes, as on the tape around something that is not open yet.
- `wrapper`: Still in its wrapper, twisted at both ends.
- `cells`: Only the dots of the grid. The squares are not filled in.
- `breath`: Written on glass you breathed on. The drops are still hanging from the edge.
- `coat`: One thin coat of paint. The brush marks still show, and the end is bare.
- `chalk`: A smear of chalk, rubbed on with the side of the stick.
- `thread`: A thread under the words that nobody has pulled tight.
- `lamps`: A row of small lamps that blinks a few times and stays lit: waiting for you.
- `buds`: A stem with its buds still closed.
