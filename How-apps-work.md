# How apps work

This page is the reference for everything apart from the screens themselves (see [Screens](Screens)).

- [The parts of an app](#the-parts-of-an-app)
- [app.json](#appjson)
- [The app's life](#the-apps-life)
- [The host: talking to the knob](#the-host-talking-to-the-knob)
- [Input](#input)
- [Showing and updating screens](#showing-and-updating-screens)
- [Moving between screens](#moving-between-screens)
- [Threads](#threads)
- [Errors](#errors)
- [Settings](#settings)
- [Keeping your own data](#keeping-your-own-data)
- [When the knob disconnects](#when-the-knob-disconnects)
- [Installing, updating and removing](#installing-updating-and-removing)

## The parts of an app

An app is a `.knobapp` file: a zip with these files at its top level.

| File | What it is |
|---|---|
| `app.json` | What the app is: its id, name, icon, colour, version, and where its code is |
| `YourApp.KnobApp.dll` | Your code: a .NET 10 class library with one public class that derives from `KnobHub.Sdk.KnobApp` |
| `YourApp.KnobApp.deps.json` | Lists your dependencies, so Knob Hub can find them (made by the build) |
| Other `.dll` files | Your NuGet dependencies, if any |
| `YourApp.KnobApp.pdb` (optional) | Debug symbols: file names and line numbers in the log's stack traces |

The project file in [Getting started](Getting-started#3-create-your-apps-project) makes this zip on every build.

The **SDK** is the `KnobHub.Sdk` library in Knob Hub's repository (`hub/KnobHub.Sdk`). It has two files worth reading:
`KnobApp.cs` (the app, the host, input, icons, settings) and `Screens.cs` (every screen and its fields). Every type
and member is documented there.

## app.json

```json
{
  "id": "kitchentimer",
  "name": "Kitchen Timer",
  "subtitle": "Turn to set",
  "description": "A countdown timer: turn to set the minutes, press to start",
  "icon": "timer",
  "color": "#F59E0B",
  "version": "1.0.0",
  "author": "Your name",
  "assembly": "KitchenTimer.KnobApp.dll",
  "type": "KitchenTimer.KnobApp.TimerApp"
}
```

| Field | Required | What it's for |
|---|---|---|
| `id` | Yes | The app's unique id. Letters, digits, `-`, `_` and `.` only; it can't start with `.` or contain `..`. It names the folder Knob Hub installs the app in, and an app with the same id replaces it (that's how updates work), so pick something distinctive and never change it. `media`, `clock` and `settings` are taken |
| `name` | Yes | Shown on the knob's Home ring, the Apps page and Add apps. Keep it short: one or two words |
| `subtitle` | No | The line under the name on the Home ring, e.g. "Turn to set". A few words |
| `description` | No | One sentence on the Apps page, on Add apps and in the GitHub release |
| `icon` | No | The name of the icon on the Home ring and in Knob Hub: a [built-in icon](Icons-and-pictures#built-in-icons) or [one of your own](Icons-and-pictures#your-own-icons) |
| `color` | No | `#RRGGBB`, the app's colour on the Home ring (default `#8B7CF6`). Pick a bright colour: the knob's background is black |
| `version` | No, but needed to publish | Three numbers, e.g. `1.0.0`. Add apps compares versions to offer updates |
| `author` | No | Your name. Knob Hub shows it when asking whether to install the app |
| `assembly` | Yes | Your DLL's file name (no folders) |
| `type` | Yes | The full name (namespace and class) of your `KnobApp` class |

Field names aren't case sensitive. Knob Hub checks the required fields when installing and refuses the file with a
message if one is wrong.

## The app's life

Knob Hub creates **one instance** of your class (it needs a public constructor with no parameters) when the app is
turned on: when Knob Hub starts, when you install the app, or when you tick its **On the knob** box on the Apps page. It keeps
that instance until the app is turned off, removed or updated, or Knob Hub exits.

```mermaid
flowchart TD
    Off(["Not running"]) -- "turned on: Start()" --> Idle["Running,<br/>not on the knob's screen"]
    Idle -- "opened from Home: Open()" --> Open["Open on the knob"]
    Open -- "turned, pressed, tapped: Input()" --> Open
    Open -- "Host.Close(), back to Home or<br/>another app opened: Closed()" --> Idle
    Idle -- "turned off, removed, updated<br/>or Knob Hub exits: Stop()" --> Off
```

If the app is open when it's turned off, removed or updated, or when Knob Hub exits, it gets `Closed()` and then
`Stop()`.

| Method | Called when | Do this |
|---|---|---|
| `Start()` | The app is turned on (before anything else, after `Host` is set) | Connect to whatever the app controls, start listening for its changes. Optional |
| `Open()` | The app is opened on the knob | **Show the first screen** with `Host.Show` (until then the knob shows "Opening..."). Required. Show fresh state: `Open` is called again every time the app is opened |
| `Input(input)` | Something was done on one of the app's screens | React: change something, update the screen, show another, or close on back |
| `Closed()` | The app left the knob's screen: `Host.Close()`, the knob went back to Home, another app was opened, or the app was turned off while open | Forget per-visit state (e.g. which screen was on show). Keep running what should keep running |
| `Stop()` | The app is turned off or removed, is being replaced by an update, or Knob Hub is exiting | Stop **everything**: timers, threads, connections, event handlers |
| `Settings` | Knob Hub builds the Apps page | Return the app's settings (see [Settings](#settings)) |
| `SettingChanged(id)` | A setting was changed on the Apps page | Apply it |
| `Icons` | Knob Hub needs one of the app's icons | Return the app's own icons (see [Icons](Icons-and-pictures#your-own-icons)) |

<img src="images/knob-opening.png" width="150" align="right" alt="The knob opening an app" />

Only `Open` is required; the rest have empty defaults. While Knob Hub waits for `Open` to show a screen, the knob
shows the app's icon and "Opening..." (right).

If `Start` (or the constructor) throws, the app isn't put on the knob and the Apps page shows **Couldn't start:**
with the exception's message.

## The host: talking to the knob

Your app reaches the knob through `Host` (an `IKnobHost`), set before `Start`. You can call it from any thread.

| Member | What it does |
|---|---|
| `Show(screen, content)` | Shows a screen. `screen` is your own name for it; `content` is one of the [screen types](Screens). It replaces whatever is on the knob's screen, even a screen of the same name (which is then rebuilt from scratch) |
| `Update(screen, changes)` | Changes parts of the screen on show without rebuilding it. Ignored unless that screen is the one on show. See [Showing and updating screens](#showing-and-updating-screens) |
| `Close()` | Closes the app: the knob goes back to Home, and `Closed` is called |
| `Toast(text)` | Shows a short message for a few seconds over whatever the knob shows, even when your app isn't open. It wakes the knob's screen if it was off |
| `KeepAwake(on)` | Keeps the knob's screen on while `on` is true: it doesn't time out or dim, even when your app isn't open (e.g. while a timer runs). Turn it off as soon as you can; Knob Hub turns it off when your app stops. Needs Knob Hub and Knob OS 1.0.1 |
| `Log(message)` | Writes a line to Knob Hub's log (`%LOCALAPPDATA%\KnobHub\knobhub.log`), starting with your app's name |
| `Setting(id)` | The chosen option's index of one of your [settings](#settings) |
| `IsOpen` | Whether your app is on the knob's screen right now |
| `ScreenSize` | The knob's screen diameter in pixels: 240 (CrowPanel 1.28"), 360 (CrowPanel 1.46"), or 480 when no knob is connected (Knob Hub's preview). Only needed for [pictures you draw](Icons-and-pictures#pictures) |

`Show`, `Update` and `Close` do nothing while your app isn't open, so a background thread can call `Update`
without checking first.


### From the knob to your app and back

This is what happens when someone opens your app and turns the knob on a dial:

```mermaid
sequenceDiagram
    actor User
    participant Knob as Knob (Knob OS)
    participant Hub as Knob Hub
    participant App as Your app
    User->>Knob: Presses on your app's page on Home
    Knob->>Knob: Shows "Opening..."
    Knob->>Hub: open
    Hub->>App: Open() on the UI thread
    App->>Hub: Host.Show("volume", new DialScreen { ... })
    Hub->>Knob: screen (template "dial" + data)
    Knob->>Knob: Draws the dial
    User->>Knob: Turns one click to the right
    Knob->>Knob: Moves the value by 2 right away
    Knob->>Hub: input (screen "volume", kind "rotate", delta 1)
    Hub->>App: Input(KnobAppInput) on the UI thread
    App->>App: Changes the real volume
    App->>Hub: Host.Update("volume", new { value = 42 })
    Hub->>Knob: update
    Knob->>Knob: Shows 42
    User->>Knob: Long press
    Knob->>Hub: input (kind "back")
    Hub->>App: Input(KnobAppInput)
    App->>Hub: Host.Close()
    Hub->>Knob: close
    Hub->>App: Closed()
    Knob->>Knob: Back to Home
```

## Input

`Input` gets a `KnobAppInput`:

| Field | What it is |
|---|---|
| `Screen` | The name of the screen it happened on, as you gave it to `Show` |
| `Kind` | What happened: one of the `InputKind` values below |
| `Item` | The id of the item it happened on (a list row, tile, card, pill, button, picker option), or `""` |
| `Delta` | For `rotate`: +1 per click to the right, -1 to the left. For a toggle: 1 = now on, 0 = now off. For a segmented choice: the newly chosen option's index. Otherwise 0 |

| `InputKind` | Meaning | Comes from |
|---|---|---|
| `Press` (`"press"`) | Pressed the knob (or tapped) on an item, or on the screen | Every screen apart from media |
| `Tap` (`"tap"`) | Tapped a control: a pill, a button, a toggle, a media button | Tiles, dial, controls, media |
| `Rotate` (`"rotate"`) | Turned the knob where turning changes a value | Dial, controls, ring, media |
| `Select` (`"select"`) | Picked an option in a picker | Controls |
| `Back` (`"back"`) | Long press, or a swipe to the right | Every screen |

Screens that show several things to choose from (list, tiles, cards) handle turning themselves: turning moves the
focus, and you only hear about the press. [Screens](Screens) lists exactly what each one reports.

**Back is yours to handle.** Knob OS doesn't leave your app by itself: on the first screen call `Host.Close()`, and
on a deeper screen show the one above it. An app that ignores `Back` traps the user on its screen.

## Showing and updating screens

**`Show`** sends the whole screen. Use it for the first screen, for moving to another screen, and when the screen
changes completely. The knob builds the screen afresh, so focus goes back to where the screen starts it.

**`Update`** changes the screen on show in place. The knob keeps the focus and anything in progress (a knob being
turned, a picker being scrolled); the one exception is a list, whose focus moves to the selected row when an update
brings new rows (see [List](Screens#list)). Use it for everything that changes while a screen is on show: a value, a label, an
item list. You can pass:

- **Only what changed**, as an anonymous object whose property names are the screen's fields in snake_case:

  ```csharp
  Host.Update("volume", new { value = 40, muted = false });
  Host.Update("volume", new { button = new { id = "device", label = "Speakers" } });
  ```

  Fields you leave out stay as they are.

- **The whole screen again** (`Host.Update("timer", Describe())`). This is the simplest way to keep the screen in
  step with your state. Every field is sent, including defaults such as `Value = 0` or `Muted = false`, so describe the
  screen completely.

Lists of things (`items`, `pills`, a picker's `options`) are always replaced as a whole: send the full list.

**Fields newer than the user's Knob Hub.** Your app is built against the SDK you have, but runs on the Knob Hub the
user has installed. If you set a screen property that their Knob Hub's SDK doesn't have yet (for example
`RingScreen.Colors`, new in Knob Hub 1.0.8), .NET can't find it and your app stops with a `MissingMethodException`.
To use a new field and still run on older Knob Hubs, leave the property alone and send the field as data: an
anonymous object with the snake_case name goes to the knob on any Knob Hub, and a knob that doesn't know the field
ignores it.

```csharp
Host.Show("lights", new RingScreen { Text = "ON", Value = 100, Color = "#F5B83D" });
Host.Update("lights", new { colors = new[] { "#FF3B30", "#34C759", "#3478F6" }, spin = 10 });
```

[Screens](Screens) says which Knob Hub and Knob OS each newer field needs.

Updates are cheap but not free (each is a message to the knob). Send one when something changed, not on a fast timer
"just in case"; compare with what's on show first, as the Displays app does.

**Turning feels instant.** Where turning changes a value (dial, controls, media), the knob moves the value itself
right away and reports the turn. Apply the change and update the screen with the real value; the knob shows yours
from then on.

## Moving between screens

An app can have as many screens as it likes. Give each a name, remember which one is on show, and handle `Back` on
each:

```mermaid
flowchart LR
    Home(("Home ring")) -- "pressed on the app<br/>Open() shows rooms" --> Rooms["rooms<br/>a ListScreen"]
    Rooms -- "Press on a row<br/>show room" --> Room["room<br/>a DialScreen"]
    Room -- "Back<br/>show rooms again" --> Rooms
    Rooms -- "Back<br/>Host.Close()" --> Home
```

```csharp
public sealed class RoomsApp : KnobHub.Sdk.KnobApp
{
    private const string Rooms = "rooms", Room = "room";
    private string? _room;  // the room opened, so the list comes back on it

    public override void Open()
    {
        _room = null;
        ShowRooms();
    }

    public override void Input(KnobAppInput input)
    {
        switch (input.Screen, input.Kind)
        {
            case (Rooms, InputKind.Back): Host.Close(); break;                     // first screen: back to Home
            case (Rooms, InputKind.Press): _room = input.Item; ShowRoom(); break;  // a row: open it
            case (Room, InputKind.Back): ShowRooms(); break;                       // deeper: one screen up
            case (Room, InputKind.Rotate): /* change the room's brightness */ break;
            case (Room, InputKind.Press): /* the knob went to 0 (off) or 100: input.Delta */ break;
        }
    }

    private void ShowRooms() => Host.Show(Rooms, new ListScreen
    {
        Title = "ROOMS",
        Items = [new ListRow("kitchen", "Kitchen", Icon: "lights"), new ListRow("office", "Office", Icon: "lights")],
        Focus = _room,  // back on the room that was open
    });

    private void ShowRoom() => Host.Show(Room, new DialScreen { Label = _room?.ToUpperInvariant(), Icon = "lights", Value = 60, Hint = "Turn to dim" });
}
```

Switch on `input.Screen`, not on a field saying which screen you think is on show: an input that was sent just
before you changed screens still says which screen it came from.

## Threads

- **Knob Hub calls your app on its UI thread**: `Start`, `Open`, `Input`, `Closed`, `Stop`, `SettingChanged`. While
  your method runs, Knob Hub's window and every other app wait. Return quickly: do anything slow (files, network,
  other programs, Windows calls that can take a while) on another thread, e.g. with `Task.Run`, and update the screen
  when it's done.
- **`Host` is safe from any thread.** Calls from other threads are passed to the UI thread in the order you make them.
- **Guard shared state.** If a timer or a background task changes fields that `Input` also uses, protect them with a
  `lock`, as the [Kitchen Timer](Tutorial-Kitchen-Timer#4-press-to-start-and-stop) does.
- **Don't run two slow jobs at once by accident.** A user can press again before the first job is done. Keep a flag
  (the Displays app's `_switching`) and ignore presses while a job runs.

```csharp
case InputKind.Press when input.Item != "":
    if (_busy) return;
    _busy = true;
    Task.Run(() =>
    {
        try { DoTheSlowThing(input.Item); }
        catch (Exception ex) { Host.Log("Couldn't do it: " + ex.Message); Host.Toast("Couldn't do it"); }
        finally { _busy = false; }
        Host.Update(Screen, Describe());
    });
    break;
```

## Errors

| Where the exception happens | What Knob Hub does |
|---|---|
| The constructor or `Start` | The app isn't on the knob. The Apps page shows **Couldn't start:** and the message |
| `Open`, `Input`, `Closed` | Logs it with its stack trace, and the knob shows "*Your app* ran into a problem". The app keeps running |
| `SettingChanged` | Logged |
| `Stop`, `Icons` | Ignored, so other apps aren't affected |
| **Your own threads, timers, `async void` methods, event handlers called by other code** | **Nothing can catch it: Knob Hub closes.** Wrap that code in `try`/`catch` |

When something fails that the user should know about, tell them on the knob with `Host.Toast` ("Couldn't reach the
lights") and write the details to the log with `Host.Log`.

## Settings

An app can have settings that people change on Knob Hub's Apps page. Each is a drop-down with a list of options, on
the app's row (AudioDesk's **Volume step** here):

![Knob Hub's Apps page](images/hub-apps.png)

```csharp
public override IReadOnlyList<AppSetting> Settings { get; } =
[
    new AppSetting("step", "Volume step", ["1%", "2%", "5%", "10%"], Default: 1),
    new AppSetting("units", "Units", ["Celsius", "Fahrenheit"]),
];

public override void SettingChanged(string id)
{
    if (id == "step" && Host.IsOpen) Host.Update("volume", new { step = StepPercent });
}

private int StepPercent => new[] { 1, 2, 5, 10 }[Host.Setting("step")];
```

| | |
|---|---|
| `AppSetting(Id, Label, Options, Default = 0)` | `Id` is your name for it; `Label` is shown next to the drop-down; `Options` are the choices; `Default` is the index chosen until someone changes it |
| `Host.Setting(id)` | The chosen option's index, always within the options (from any thread, and already in `Start`) |
| `SettingChanged(id)` | Called on the UI thread after a change on the Apps page |

Knob Hub saves the choices in its own settings file and keeps them when the app is updated. Settings are saved as
indexes, so in a later version add new options at the end of the list, not in the middle.

## Keeping your own data

Settings are the only thing Knob Hub saves for you. For anything else (a list of favourites, a login token, a cache)
use your own folder:

```csharp
private static readonly string DataFolder =
    Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "KnobHubApps", "kitchentimer");
```

Don't write into the folder the app is installed in (`%LOCALAPPDATA%\KnobHub\Apps\<id>`): Knob Hub deletes it and
unpacks the new version there on every update.

## When the knob disconnects

Your app doesn't need to do anything. When the knob disconnects, Knob Hub's preview takes over as the knob, and your
app keeps running. When the knob comes back with your app still open on it, the knob opens the app again: you get
`Closed` and then `Open`, and show your current screen. That's one more reason for `Open` to always show fresh state.

## Installing, updating and removing

- **Installing** unpacks the `.knobapp` into `%LOCALAPPDATA%\KnobHub\Apps\<id>`, creates the app, calls `Start`, and
  puts it on the Home ring just before Settings.
- **Updating** is installing a file with the same `id`: Knob Hub closes and stops the old version (`Closed` if open,
  then `Stop`), unloads it, and starts the new one in the same place on the Home ring, with the same settings. No
  restart needed.
- **Removing** stops the app and deletes its folder.
- **Knob Hub loads your DLL into memory** rather than running it from its folder, so your files are never locked and
  updates work while Knob Hub runs. A side effect: `Assembly.Location` is empty. To find files you ship with the app,
  embed them as resources (see how AudioDesk embeds its PNG icons in
  [Icons and pictures](Icons-and-pictures#icons-from-png-files)).
- **Each app is loaded on its own** (its own `AssemblyLoadContext`), with its own dependencies, so two apps can use
  different versions of the same library.
