# Design guidelines

The knob is small, round, and used without looking at it for long: a glance and a turn. These guidelines keep apps
quick to use and consistent with each other and with Knob OS.

## Do one job well

- **One app, one purpose.** "Lights" or "Main display", not "Everything about my PC".
- **The first screen does the main job.** Opening the app should put the most common action one turn or one press
  away. Displays opens straight on the displays; Kitchen Timer opens ready to set.
- **Few screens, shallow.** Two levels (a list, then one item) is plenty for most apps.

## Pick the right screen

```mermaid
flowchart TD
    Q{"What does the user do<br/>on this screen?"}
    Q -- "turns one value" --> V{"Also a switch<br/>or a choice for it?"}
    V -- no --> Dial["Dial"]
    V -- yes --> Controls["Controls"]
    Q -- "picks one of several things" --> P{"How many,<br/>and how big?"}
    P -- "a few, each worth<br/>a big icon and name" --> Cards["Cards"]
    P -- "any number, or<br/>rows with details" --> List["List"]
    Q -- "sees a few things side by side<br/>and opens one" --> Tiles["Tiles"]
    Q -- "watches a number or a short text,<br/>maybe with progress" --> Ring["Ring"]
    Q -- "controls something playing" --> Media["Media"]
```

See [Screens](Screens) for each one.

## Turning, pressing and back

- **Turning changes or moves; pressing confirms.** Turning should never do something that's hard to undo. Choosing
  something expensive or disruptive (switching the main display, starting a call) is a press on a card or a row, not a
  turn.
- **Back always means one step back.** The first screen closes the app (`Host.Close()`), deeper screens go one up.
  Never ignore `Back`, and never use it for anything else.
- **When you come back to a list, land on the item you came from** (`Focus`), not on the first row.
- **Press again to undo where it makes sense**, as Kitchen Timer's start and stop do.

## Show the truth, quickly

- **Turning feels instant**: dials, controls and media move the value on the knob right away. Apply the change and
  send the real value back, so the screen ends up showing what actually happened.
- **Mark the current choice** with `Selected` (a tick on a list row, a green tick on a card).
- **Show work in progress** for anything that takes more than a moment: `Busy` on the screen (a spinner over it
  that blocks everything but Back, while nothing else should be started), `Busy` on a tile, a toast such as
  "Starting AudioDesk...", or a label that says what's happening. Don't leave a screen busy for ever: give up after
  a few seconds if the answer never comes.
- **Follow changes made elsewhere** while the app is open: if the user changes the thing from the PC, the knob
  should show it. Poll or listen for changes, and update only when something changed.

## When something's missing

When what the app controls isn't available (the program isn't running, a device is unplugged, no network), say so
on the knob and say what to do:

<img src="images/screen-list-empty.png" width="150" />

- An empty [list](Screens#list) with a `Note` saying what's wrong ("AudioDesk isn't running") and a `Hint` saying what
  to do ("Open it on your PC"), or a row that fixes it ("Start AudioDesk").
- `EmptyText` on a [cards screen](Screens#cards).
- When it becomes available again, come back by yourself to the screen the user was on.

Never leave the knob on a screen that silently does nothing.

## Words

- **Short.** The screen is about 3 cm across. Labels of one or two words; hints of three or four ("Press to choose").
- **Plain and specific.** "Couldn't reach the lights", not "Error 503". "Speakers", not "Default render endpoint".
- **Titles and the dial's and controls' labels in capitals** (`"VOLUME"`), like Knob OS's own screens. Everything else
  in sentence case.
- **Toasts for results and problems**, not for every action: "Time's up", "Couldn't switch the main display". A turn
  that worked doesn't need a toast; the screen already shows it.
- **Latin text only** in your own texts: see [text the knob can't draw](Icons-and-pictures#text-the-knob-cant-draw).

## Colour

- **One accent per app**, the `color` in `app.json`, used for the screens too. It's how people recognise your app.
- **Bright colours on black.** Dark colours (dark blue, dark red, brown) disappear on the knob.
- **Colour items to tell them apart**, as AudioDesk's channels are blue, orange and purple.
- **Green means on or done, red means off or a problem.** Knob Hub's apps use `#4ADE80` and `#F87171`.

Colours that read well on black (most of them from Knob Hub's own apps):

| | | | | | |
|---|---|---|---|---|---|
| `#4CC2FF` blue | `#FF9F43` orange | `#C084FC` purple | `#8B7CF6` violet | `#2DD4BF` teal | `#38BDF8` sky |
| `#4ADE80` green | `#F87171` red | `#F59E0B` amber | `#A3E635` lime | `#F472B6` pink | `#F2F3F5` white |

## Icons

- **Simple, bold shapes** read best at the knob's sizes (from about 12 px in a list row to 28 px on a card).
- **Start your icon names with your app's id** (`myapp.logo`), so they never clash with another app's.
- **Use a built-in icon** when one fits: they match the rest of the knob.

## Be a good neighbour

- **Do nothing while you're not needed.** Poll only while the app is open, unless the app's job needs it (a timer).
- **Don't flood the knob.** Send updates when something changed, pictures only when they change.
- **Don't wake the screen** for routine changes; updates don't, and that's on purpose. A toast does, so keep them for
  things worth waking the screen for.
- **Return quickly from `Open` and `Input`.** Knob Hub and every other app wait while your code runs on the UI thread.
