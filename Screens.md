# Screens

The knob draws a fixed set of screens. Your app picks one, fills it in, and shows it with `Host.Show`. Knob OS draws
it at the right size for the knob (240, 360 or 480 px across), handles turning and touch, sets how turning feels on
knobs with a motor, and colours the knob's LEDs from it. You never position or size anything.

| Screen | Looks like | Use it for | Example app |
|---|---|---|---|
| [`DialScreen`](#dial) | One big value on an arc | One value to turn: volume, brightness, temperature | Knob OS's brightness |
| [`TilesScreen`](#tiles) | Up to three round tiles, pills under them | A few things side by side, plus switches | AudioDesk's channels |
| [`ListScreen`](#list) | Rows, three at a time | Choosing from a list, a menu, a settings page | Knob OS's Settings |
| [`ControlsScreen`](#controls) | A value, a switch and a picker | One thing with a value, an on/off and a choice | An AudioDesk channel |
| [`RingScreen`](#ring) | Big text in a full ring | A number or a short text, with progress | Counter, Kitchen Timer |
| [`CardsScreen`](#cards) | One big item at a time, like Home | Choosing one of a few things, with the current one ticked | Displays |
| [`MediaScreen`](#media) | Now playing | Something that plays: music, video, a podcast | Media |

<table>
  <tr>
    <td align="center"><img src="images/screen-dial.png" width="150" /><br />Dial</td>
    <td align="center"><img src="images/screen-tiles.png" width="150" /><br />Tiles</td>
    <td align="center"><img src="images/screen-list.png" width="150" /><br />List</td>
    <td align="center"><img src="images/screen-controls.png" width="150" /><br />Controls</td>
  </tr>
  <tr>
    <td align="center"><img src="images/screen-ring.png" width="150" /><br />Ring</td>
    <td align="center"><img src="images/screen-cards.png" width="150" /><br />Cards</td>
    <td align="center"><img src="images/screen-media.png" width="150" /><br />Media</td>
    <td align="center"><img src="images/knob-toast.png" width="150" /><br />A toast over a screen</td>
  </tr>
</table>

## Things all screens share

- **Colours** are `"#RRGGBB"` strings. The background is always black, so use bright colours.
- **Icons** are names: a [built-in icon](Icons-and-pictures#built-in-icons) or [one of your own](Icons-and-pictures#your-own-icons).
- **Text** should be short, and the knob shows it exactly as you send it. Titles and the dial's and controls'
  labels are meant to be in capitals, like the rest of the knob: write them that way (`"VOLUME"`, or
  `name.ToUpperInvariant()`). The knob's
  font covers Latin scripts (English and most European languages); see [text the knob can't draw](Icons-and-pictures#text-the-knob-cant-draw).
- **Back** (long press, or a swipe to the right) is reported on every screen as `InputKind.Back`. Your app decides
  what it does: see [Moving between screens](How-apps-work#moving-between-screens).
- **In code**, set the C# properties. **In `Host.Update`** with an anonymous object, use the snake_case names in the
  tables (`TrackColor` → `track_color`).
- **Values** (`Value`) are 0 to 100.
- **Busy** (`busy`, any screen): while something is under way (switching a device, waiting for another program), set
  `Busy = true`. The screen dims and a spinner turns over it, and the knob ignores turns, presses and taps; only
  Back gets through. Send `new { busy = false }` with `Host.Update` when it's done. A screen you show isn't busy
  unless it says so. For one tile among others that stay usable, use the tile's own `Busy` instead (see [Tiles](#tiles)).

---

## Dial

<img src="images/screen-dial.png" width="180" align="right" />

One big value on a 270° arc, with an optional live meter, a button and a hint.

**Turning** changes the value by 2 per click on the screen right away and reports `Rotate` (+1/-1). Turning also
clears `Muted` on screen, like turning a volume knob up from mute. **Pressing** changes it on screen right away: a
dial that `Mutes` (a volume) switches between "Muted" and its value, and any other goes to `Min` (0 shows "Off") and
back to 100, like a brightness. It reports `Press` (item `""`) with the new state as `Delta`: 1 muted or 0 not, or the
new value. **Tapping the button** reports `Tap` with the button's id.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Label` | `label` | text | Above the value; write it in capitals |
| `Icon` | `icon` | icon name | Above the label |
| `Color` | `color` | colour | The arc and the icon |
| `Value` | `value` | 0-100 | The value and the arc |
| `Min` | `min` | 0-100 | The lowest value turning and pressing go to, e.g. 5 for a screen that should stay readable; 0 if not set |
| `Unit` | `unit` | text | After the value; `"%"` if not set |
| `Level` | `level` | 0-1 | A live meter inside the arc (e.g. the sound level); leave it null for none |
| `Muted` | `muted` | bool | The arc greys out and the value says "Muted" |
| `Mutes` | `mutes` | bool | Pressing mutes and unmutes, e.g. a volume, instead of going to `Min` and 100. Knob OS 1.0.2 and earlier always mute on a press |
| `OffText` | `off_text` | text | Shown instead of the value while muted or at 0, e.g. "Lights off"; "Muted" or "Off" if not set. A word too wide for the big font is drawn smaller |
| `Button` | `button` | `DialButton(Id, Label)` | A button under the value, e.g. the output device. To hide it with an update, send `new { button = false }` |
| `Hint` | `hint` | text | A small line at the bottom, e.g. "Press to mute" |

```csharp
Host.Show("volume", new DialScreen
{
    Label = "VOLUME", Icon = "speaker", Color = "#4CC2FF", Value = 64,
    Mutes = true, Button = new DialButton("device", "Speakers"), Hint = "Press to mute",
});

// On Rotate: apply it, then show the real value.
_volume = Math.Clamp(_volume + input.Delta * 2, 0, 100);
Host.Update("volume", new { value = _volume, muted = false });
```

---

## Tiles

<img src="images/screen-tiles.png" width="180" align="right" />

Up to three round tiles in a row, each with a ring showing a value, and pills under them: on/off toggles and
segmented choices.

**Turning** moves the focus over the tiles and then the pills, wrapping round. **Pressing a tile** reports `Press`
with its id. **Pressing a pill** changes it on screen and reports `Tap` with the pill's id: a toggle flips (`Delta` 1
on, 0 off), a segment moves to its next option (`Delta` is the new index). Tapping does the same.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Title` | `title` | text | At the top; write it in capitals |
| `Color` | `color` | colour | The pills' accent: a toggle that's on is filled with it |
| `Items` | `items` | list of `Tile` | The tiles (only the first three show) |
| `Selected` | `selected` | tile id | Where the focus starts. Updates keep the focus where it is |
| `Pills` | `pills` | list of `Pill` | Under the tiles |
| `Hint` | `hint` | text | A small line at the bottom |

`Tile(Id, Label, Icon, Color, Value, Tag, TagIcon, Detail, Busy, Muted)`:

| Field | What it is |
|---|---|
| `Id`, `Label`, `Icon`, `Color` | The tile's id (reported on press), its name, icon and colour |
| `Value` | 0-100: the ring round the tile |
| `Tag` | A word under the tile |
| `TagIcon` | An icon in a small badge on the tile's ring, at the bottom |
| `Detail` | Text inside the tile instead of the value's percentage (e.g. a device); long text scrolls |
| `Busy` | Something is under way (e.g. switching): an arc spins round the ring |
| `Muted` | The icon is crossed out |

Pills: `Pill.Toggle(id, label, on, icon, onColor, offColor)` or `Pill.Segment(id, options, selected)`. A toggle's
icon is `onColor` while on (default the accent) and `offColor` while off (default grey).

```csharp
Host.Show("channels", new TilesScreen
{
    Title = "ROOMS", Color = "#8B7CF6", Selected = "kitchen",
    Items =
    [
        new Tile("kitchen", "Kitchen", "lights", "#FBBF24", 80),
        new Tile("office", "Office", "lights", "#60A5FA", 40, Detail: "Reading"),
        new Tile("hall", "Hall", "lights", "#A78BFA", 0, Muted: true),
    ],
    Pills = [Pill.Toggle("all", "All on", true, icon: "power"), Pill.Segment("mode", ["Day", "Night"], 0)],
});
```

---

## List

<img src="images/screen-list.png" width="180" align="right" />

Rows, three at a time, with the position ("2 / 5") under them.

**Turning** moves the highlight, with end stops at the first and last rows. **Pressing** (or tapping a row) reports
`Press` with the row's id. Nothing is reported when the list is empty.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Title` | `title` | text | At the top; write it in capitals |
| `Color` | `color` | colour | The accent |
| `Note` | `note` | text | A small pill under the title, e.g. "Changes apply now" |
| `Items` | `items` | list of `ListRow` | The rows |
| `Focus` | `focus` | row id | The row to highlight. If not set: the selected row |
| `Hint` | `hint` | text | A small line at the bottom |

`ListRow(Id, Label, Detail, Icon, Selected, Value, Danger)`:

| Field | What it is |
|---|---|
| `Id`, `Label` | The row's id (reported on press) and its text |
| `Detail` | A smaller second line under the label |
| `Icon` | A small icon before the label |
| `Selected` | The current choice: shown with a tick on the right |
| `Value` | The row's setting, e.g. "30 s" or "On", in a second line under the label (before the detail when there's both: "30 s · Saves power") |
| `Danger` | Red text, for something destructive like "Delete" |

A line too long for its row scrolls while the row is highlighted, and ends in "…" on the other rows.

**Focus after an update:** an update that sends `items` moves the highlight to the selected row (or to `focus`, if
sent); with no selected row it stays at the same position. Send `focus` with the update to keep it on a particular
row.

**An empty list** shows the title, the note and the hint. That's the way to say "nothing here" or "not available":

<img src="images/screen-list-empty.png" width="150" />

```csharp
Host.Show("output", new ListScreen
{
    Title = "OUTPUT", Note = "Changes apply now",
    Items = devices.Select(d => new ListRow(d.Id, d.Name, Detail: d.Format, Icon: "speaker", Selected: d.IsDefault)).ToList(),
    Hint = "Press to choose",
});

// Nothing to show:
Host.Show("output", new ListScreen { Title = "OUTPUT", Note = "No devices found", Hint = "Plug one in" });
```

---

## Controls

<img src="images/screen-controls.png" width="180" align="right" />

A value (a ring and a number), with an on/off toggle and a picker card under it. The knob's **press moves between
the three**, and **turning changes the one selected**:

| Selected | Turning | Reports |
|---|---|---|
| The value | Changes it by `Step` per click, on screen right away | `Rotate` (+1/-1) |
| The toggle | Turns it on or off | `Tap`, item = the toggle's id, `Delta` 1 on, 0 off |
| The picker | Steps through the options on the card; picks one once the knob rests | `Select`, item = the option's id |

Tapping the icon or the number, or pressing the knob twice quickly, reports `Press` (e.g. to mute). Tapping the
toggle or the card selects it; tapping it again changes it.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Label` | `label` | text | Under the icon; write it in capitals |
| `Icon` | `icon` | icon name | At the top |
| `Color` | `color` | colour | The ring, the icon, the toggle's default on colour |
| `Value` | `value` | 0-100 | The ring and the number at the bottom |
| `Step` | `step` | number | How much one click changes the value (default 2) |
| `Unit` | `unit` | text | After the number; `"%"` if not set |
| `Muted` | `muted` | bool | The icon is crossed out and `MutedText` shows instead of the number |
| `MutedText` | `muted_text` | text | Default "Muted" |
| `Toggle` | `toggle` | `ControlToggle` | Optional: the pill |
| `Picker` | `picker` | `ControlPicker` | Optional: the card |

`ControlToggle(Id, Label, On, Icon, OnColor, OffColor, Hidden)`: `Hidden` hides it for now (e.g. not available).

`ControlPicker(Selected, Options, EmptyText)` with `PickerOption(Id, Name, Detail)`: `Selected` is the chosen
option's id; `EmptyText` shows when nothing is selected (default "None"). While the knob is stepping through options,
the card shows the knob's choice; updates catch up once it's picked.

```csharp
Host.Show("channel", new ControlsScreen
{
    Label = "MEDIA", Icon = "music", Color = "#FF9F43", Value = 72, Step = 2,
    Toggle = new ControlToggle("eq", "Equaliser", true, Icon: "equalizer"),
    Picker = new ControlPicker("speakers",
    [
        new PickerOption("speakers", "Speakers", "24-bit, 48 kHz"),
        new PickerOption("headset", "Headset", "16-bit, 48 kHz"),
    ]),
});
```

---

## Ring

<img src="images/screen-ring.png" width="180" align="right" />

A number or a short text in the middle of a full ring that fills clockwise from the top.

**Turning** reports `Rotate` (+1/-1) and **pressing** reports `Press` (item `""`); the screen doesn't change by
itself, so update it.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Text` | `text` | text | Drawn as big as fits inside the ring |
| `Value` | `value` | 0-100 | How far round the ring is filled |
| `Color` | `color` | colour | The fill |
| `TrackColor` | `track_color` | colour | The ring under the fill (e.g. the colour of the lap before); `""` goes back to the dark track |
| `Label` | `label` | text | Small, above the text |
| `Colors` | `colors` | list of colours | A colour wheel as the fill, instead of `Color` (Knob OS 1.0.7 and later); `[]` goes back to `Color` |
| `Spin` | `spin` | seconds | How long the colour wheel takes to go once round: more than 0 clockwise, less than 0 anticlockwise, 0 still |

Text made only of digits and ` %+,-./:` uses large number fonts, so `"25"`, `"4:59"` or `"-3.5"` come out very big.
Other text is drawn in the normal font, as big as fits.

```csharp
Host.Show("count", new RingScreen { Text = "25", Value = 25, Color = "#38BDF8", Label = "Laps" });
Host.Update("count", new { text = "26", value = 30 });
```

<img src="images/screen-ring-wheel.png" width="180" align="right" />

**A colour wheel.** `Colors` spreads its colours evenly round the ring, clockwise from the top, each blending into the
next and the last back into the first; the fill shows the part of the wheel it covers. With `Spin` the wheel turns
(it stands still while the busy spinner shows and while the knob's screen is off). Knobs older than Knob OS 1.0.7
ignore both and show `Color`, so send that too. The `Colors` and `Spin` properties are in the SDK from Knob Hub
1.0.8; on an older Knob Hub, setting them stops your app. To run there too, send them as data in an update
instead: `Host.Update("lights", new { colors = new[] { "#FF3B30", "#34C759", "#3478F6" }, spin = 10 })`.

```csharp
Host.Show("lights", new RingScreen
{
    Text = "ON", Value = 100, Color = "#F5B83D", Label = "LIGHTS",
    Colors = ["#FF3B30", "#FFCC00", "#34C759", "#00C7FF", "#3478F6", "#AF52DE"],
    Spin = 10,  // once round every 10 seconds
});
Host.Update("lights", new { colors = Array.Empty<string>(), text = "OFF", value = 0 });  // back to Color
```

---

## Cards

<img src="images/screen-cards.png" width="180" align="right" />

One item at a time, drawn like an app's page on the Home ring: an icon in a circle, the name under it, a ring in its
colour, dots for where you are and the neighbours peeking in at the sides. The current choice has a green tick.

**Turning** or **swiping** slides to the next or previous item, with end stops (no wrapping). **Pressing** or
tapping reports `Press` with the item's id. Nothing is reported when there are no items.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Color` | `color` | colour | The items' colour, unless they have their own |
| `Items` | `items` | list of `Card` | The items |
| `Focus` | `focus` | item id | The item to show. If not set: the selected one at first, and after an update the one on show (the selected one if it's gone) |
| `EmptyText` | `empty_text` | text | Shown when there are no items |

`Card(Id, Label, Icon, Color, Detail, Selected)`: `Detail` is a smaller line under the name; `Selected` puts the
green tick on the icon. Long names get a smaller font, then scroll.

```csharp
Host.Show("displays", new CardsScreen
{
    Color = "#2DD4BF",
    Items = displays.Select(d => new Card(d.Id, d.Name, "monitor", Selected: d.IsMain)).ToList(),
    EmptyText = "No displays found",
});
```

---

## Media

<img src="images/screen-media.png" width="180" align="right" />

What's playing: the title, the artist, the source, album art, a progress arc round the edge and playback buttons.

**Turning** seeks 5 s per click (the knob moves the position right away) and reports `Rotate` (+1/-1).
**Pressing** or tapping the play button reports `Tap` with item `"play"`; the other buttons report `Tap` with
`"previous"` or `"next"`. While `Playing` is true, the knob moves the position on by itself, so you don't
need to send it every second.

| Property | JSON | Type | What it is |
|---|---|---|---|
| `Title`, `Artist` | `title`, `artist` | text | Long text scrolls |
| `Source` | `source` | text | The app playing, e.g. "Spotify" |
| `Playing` | `playing` | bool | Playing or paused |
| `Position`, `Duration` | `position`, `duration` | seconds | The arc; `Duration` 0 if unknown |
| `CanSeek`, `CanPrevious`, `CanNext` | `can_seek`, `can_previous`, `can_next` | bool | Default true |
| `Color` | `color` | colour | The arc and the icon |
| `Art` | `art` | `KnobImage` | The album art, up to 80 x 80; `KnobImage.None` shows the music icon. Send it only when it changes |
| `TitleImage`, `ArtistImage` | `title_image`, `artist_image` | `KnobImage` | The title or artist drawn as a picture, for scripts the knob's font lacks (see [Icons and pictures](Icons-and-pictures#text-the-knob-cant-draw)) |

```csharp
Host.Show("now", new MediaScreen
{
    Title = "Midnight City", Artist = "M83", Source = "Spotify",
    Playing = true, Position = 60, Duration = 243, Color = "#4ADE80",
});
```

---

## What the knob does for you

You don't set any of these; they follow from the screen:

- **Haptics.** On knobs with a motor, turning has detents that match the screen (one click per list row or card, end
  stops at the ends). On knobs with a vibration motor, it ticks and bumps.
- **Lights.** On knobs with LEDs, the LEDs take the colour of the item in focus or the screen's colour, and can show
  the value as a level.
- **Screen timeout.** The screen dims and turns off after a while with no input. Your updates don't wake it (a
  `Toast` does). The first input after it went off only wakes it, and isn't reported to your app.
- **Sizes.** Everything is designed for a 240 px knob and scaled for bigger ones.

## Need a screen that doesn't exist?

Screens are generic on purpose: Knob OS knows nothing about any app. If none of them fits your app, open an issue in
the [Knob Hub repository](https://github.com/Shyam-Sangeeth/KnobHub/issues) describing what you need. A new option
or a new screen goes into Knob OS and the SDK for every app to use. An older Knob OS that gets a screen it doesn't
know shows "This knob can't show that screen yet".
