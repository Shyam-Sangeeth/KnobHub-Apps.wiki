# For AI agents

This page is for an AI coding agent asked to build a Knob Hub app. It has everything needed in one place: rules, file
templates, the full API, every screen, behaviours, patterns, verification steps and a checklist. The rest of the
wiki says the same at more length, with pictures, for people.

**Source of truth:** `hub/KnobHub.Sdk/KnobApp.cs` and `hub/KnobHub.Sdk/Screens.cs` in
https://github.com/Shyam-Sangeeth/KnobHub. If this page and the SDK source disagree, the source wins. Read both if
you have the repository.

## 1. What you're building

- A **Knob Hub app** is a .NET 10 class library (C#) loaded as a plugin by Knob Hub, a Windows tray app. It has one
  public, non-abstract class deriving from `KnobHub.Sdk.KnobApp` with a public parameterless constructor.
- The app runs **on the PC**. The knob (an ESP32 round screen running Knob OS) only draws **screens** the app sends
  as *template name + data*, and reports **input** back (`press`, `tap`, `rotate`, `select`, `back`).
- The app **never draws**: it picks one of 7 screen types (`DialScreen`, `TilesScreen`, `ListScreen`,
  `ControlsScreen`, `RingScreen`, `CardsScreen`, `MediaScreen`) and fills in properties. Knob OS lays it out for any
  screen size (240/360/480 px).
- It ships as a **`.knobapp`**: a zip with `app.json`, the DLL, `<Assembly>.deps.json` and any dependency DLLs at the
  zip's root.

## 2. Hard rules

1. Handle `InputKind.Back` on **every** screen: `Host.Close()` on the first screen, show the parent screen on deeper
   ones. Knob OS never leaves the app by itself.
2. `Open()` must call `Host.Show(...)` (otherwise the knob stays on "Opening..."), and must show fresh state: it runs
   every time the app is opened.
3. Knob Hub calls the app on its **UI thread**. Never block in `Start`, `Open`, `Input`, `Closed`, `Stop`,
   `SettingChanged`: put I/O, network, process and slow Windows calls on `Task.Run` and update the screen afterwards.
4. **Catch every exception** on threads you create: `Timer` callbacks, `Task.Run` bodies that aren't awaited,
   `async void`, event handlers invoked by other libraries. An unhandled exception there terminates Knob Hub.
5. `Stop()` must stop **everything** (timers, threads, sockets, process watchers, event subscriptions). Updates
   unload the old version; anything left running keeps it alive and still calling `Host`.
6. Guard state shared between the UI thread and background threads with a `lock`.
7. Prefix your own icon names with the app id (`myapp.logo`). Icon names are global across apps.
8. Only Latin text in your own strings (ASCII, Latin-1, Latin Extended-A, common punctuation). Write `Title`s and the
   `Label`s of `DialScreen` and `ControlsScreen` in capitals yourself (`"VOLUME"`); the knob shows text as sent.
9. Colours are `"#RRGGBB"`, bright enough for a black background.
10. Do not change Knob OS or Knob Hub for an app. If no screen fits, say so and propose a generic new template or
    option (a change to the Knob Hub repository, not to the app).
11. Don't write data into the app's install folder (`%LOCALAPPDATA%\KnobHub\Apps\<id>`): it's deleted on update. Use
    `%LOCALAPPDATA%\KnobHubApps\<id>\` or similar. `Assembly.Location` is empty (loaded from memory): embed resources.
12. The `id` in `app.json` is permanent. Bump `version` for every release.

## 3. Files

Layout, with Knob Hub's repository cloned next to the app (the SDK reference is relative):

```
<dir>/
├─ KnobHub/                       git clone https://github.com/Shyam-Sangeeth/KnobHub.git
└─ MyApp/
   ├─ MyApp.KnobApp.csproj
   ├─ app.json
   └─ MyApp.cs
```

`MyApp.KnobApp.csproj` (replace `MyApp`; nothing else needs changing):

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>MyApp.KnobApp</RootNamespace>
    <AssemblyName>MyApp.KnobApp</AssemblyName>
    <Version>1.0.0</Version>
    <EnableDynamicLoading>true</EnableDynamicLoading>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\KnobHub\hub\KnobHub.Sdk\KnobHub.Sdk.csproj" Private="false" ExcludeAssets="runtime" />
  </ItemGroup>

  <ItemGroup>
    <None Include="app.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

  <Target Name="PackKnobApp" AfterTargets="Build">
    <PropertyGroup>
      <KnobAppStaging>$(IntermediateOutputPath)knobapp\</KnobAppStaging>
    </PropertyGroup>
    <ItemGroup>
      <KnobAppFiles Include="$(OutDir)app.json;$(OutDir)*.dll;$(OutDir)$(AssemblyName).deps.json;$(OutDir)$(AssemblyName).pdb" />
    </ItemGroup>
    <RemoveDir Directories="$(KnobAppStaging)" />
    <Copy SourceFiles="@(KnobAppFiles)" DestinationFolder="$(KnobAppStaging)" />
    <ZipDirectory SourceDirectory="$(KnobAppStaging)" DestinationFile="$(OutDir)..\MyApp.knobapp" Overwrite="true" />
  </Target>

</Project>
```

- Add `<UseWPF>true</UseWPF>` only if the app uses WPF (e.g. to draw text pictures). NuGet packages work
  (`EnableDynamicLoading` copies them; the target packs every DLL and the `.deps.json`).
- Don't name the namespace after a .NET type you use (`Timer`, `Task`...): use `<Name>.KnobApp`.
- Output: `bin\Release\MyApp.knobapp` (or `bin\Debug\...`).

`app.json` (keys case-insensitive):

| Key | Req. | Rule |
|---|---|---|
| `id` | yes | `[A-Za-z0-9._-]+`, not starting with `.`, no `..`; not `media`, `clock`, `settings`. Lowercase recommended. Permanent |
| `name` | yes | 1-2 words; Home ring, Apps page, Add apps |
| `subtitle` | no | A few words under the name on Home |
| `description` | no | One sentence |
| `icon` | no | Built-in icon name or one of the app's `Icons` keys |
| `color` | no | `#RRGGBB`, default `#8B7CF6` |
| `version` | for publishing | `major.minor.patch` |
| `author` | no | Shown in the install prompt |
| `assembly` | yes | DLL file name only, = `<AssemblyName>.dll` |
| `type` | yes | Full class name, = `<namespace>.<class>` |

## 4. API (namespace `KnobHub.Sdk`)

```csharp
public abstract class KnobApp
{
    protected IKnobHost Host { get; }                        // set before Start; throws before that
    public virtual void Start() { }                          // turned on / Knob Hub started. Host.Setting works here
    public virtual void Stop() { }                           // turned off, removed, replaced by update, Knob Hub exits
    public abstract void Open();                             // opened on the knob: must Host.Show
    public virtual void Input(KnobAppInput input) { }        // input on one of the app's screens
    public virtual void Closed() { }                         // left the knob's screen (Close, Home, other app, turned off)
    public virtual IReadOnlyList<AppSetting> Settings => []; // drop-downs on Knob Hub's Apps page
    public virtual void SettingChanged(string id) { }        // UI thread, after a change on the Apps page
    public virtual IReadOnlyDictionary<string, KnobIcon> Icons { get; }  // own icons by name; use { get; } = new ...
}

public interface IKnobHost   // thread-safe; calls are marshalled to the UI thread in order
{
    bool IsOpen { get; }                             // the app is on the knob's screen
    void Show(string screen, KnobScreen content);    // replace the knob's screen (rebuilt even if same name). Ignored unless open
    void Update(string screen, object changes);      // patch the screen on show; ignored unless that screen is on show
    void Close();                                    // back to Home; Closed() follows. Ignored unless open
    void Toast(string text);                         // short message over anything, any time, wakes the screen
    void KeepAwake(bool on);                         // screen stays on (no timeout/dim) while on; off when the app stops. 1.0.1+
    void Log(string message);                        // %LOCALAPPDATA%\KnobHub\knobhub.log, prefixed with the app name
    int Setting(string id);                          // chosen option index, clamped to the options
    int ScreenSize { get; }                          // 240, 360, or 480 (no knob: Knob Hub's preview)
}

public sealed record KnobAppInput(string Screen, string Kind, string Item, int Delta);
// Screen: the name given to Show. Item: "" if none. Delta: 0 if none.

public static class InputKind
{
    public const string Press = "press", Tap = "tap", Rotate = "rotate", Select = "select", Back = "back";
}

public sealed record AppSetting(string Id, string Label, IReadOnlyList<string> Options, int Default = 0);

public abstract record KnobIcon
{
    public static KnobIcon Glyph(string text, string font = "Segoe Fluent Icons");  // font must be installed on the PC
    public static KnobIcon Image(byte[] png);    // alpha = shape; square, >= 64 px
    public static KnobIcon Path(string data);    // SVG/WPF path data, filled
}

public sealed class KnobImage   // only MediaScreen.Art / TitleImage / ArtistImage
{
    public static KnobImage None { get; }
    public static KnobImage FromBgra32(byte[] pixels, int width, int height, int stride);  // colour, sent as RGB565
    public static KnobImage FromAlpha(byte[] alpha, int width, int height);                // shape, coloured by the knob
}
```

Lifecycle: `ctor → Attach → Start → (Open → Input* → Closed)* → Stop`. If `Closed` and then `Open` arrive after a
knob reconnects, show the current state again. Exceptions: ctor/`Start` → app not started, Apps page shows "Couldn't
start: <message>"; `Open`/`Input`/`Closed` → logged with stack trace + knob toast "<Name> ran into a problem";
`SettingChanged` → logged; `Stop`/`Icons` → swallowed; own threads → **process crash**.

## 5. Screens

All are `KnobScreen` subclasses in `Screens.cs`. Serialized with snake_case names, nulls omitted. Values 0-100.
Every screen reports `back` (long press or swipe right). "Local" means the knob changes it on screen before reporting.
Every screen also has `Busy` bool (`busy`): a spinner over the dimmed screen; the knob reports only `back` while it's
on. Set it in `Show` or `Update(screen, new { busy = true })`, clear it with `new { busy = false }`; a newly shown
screen isn't busy unless it says so.

| Screen (template) | Properties (type) | Input reported | Update notes |
|---|---|---|---|
| `DialScreen` (`dial`) | `Label`, `Icon`, `Color`, `Value` int, `Min` int (lowest), `Unit` (default "%"), `Level` double? 0-1 meter, `Muted` bool, `Mutes` bool (press mutes: a volume), `OffText` (shown while muted or at 0; default "Muted"/"Off"), `Button` `DialButton(Id, Label)`, `Hint` | turn: `rotate` ±1 (local: value ±2 within Min-100, unmutes); press: `press` item "" (local: toggles muted if `Mutes`, else value to Min and back to 100; delta = 1/0 muted, or the new value); tap button: `tap` item=button id | hide button: `new { button = false }` |
| `TilesScreen` (`tiles`) | `Title`, `Color` (pill accent), `Items` `List<Tile>` (max 3), `Selected` tile id (initial focus), `Pills` `List<Pill>`, `Hint` | turning moves focus over tiles then pills (wraps); press tile: `press` item=tile id; press pill: `tap` item=pill id, delta 1/0 (toggle, local flip) or new index (segment, local advance) | focus kept; `items`/`pills` replaced whole |
| `ListScreen` (`list`) | `Title`, `Color`, `Note` (pill under title), `Items` `List<ListRow>`, `Focus` row id, `Hint` | turning moves highlight (end stops); press/tap row: `press` item=row id; nothing if empty | sending `items` moves focus to the `Selected` row (else keeps index) unless `focus` sent. Empty list shows title+note+hint: use for "unavailable" |
| `ControlsScreen` (`controls`) | `Label`, `Icon`, `Color`, `Value`, `Step` (default 2), `Unit`, `Muted`, `MutedText` (default "Muted"), `Toggle` `ControlToggle`, `Picker` `ControlPicker` | press cycles value/toggle/picker; turn on value: `rotate` ±1 (local ±Step); on toggle: `tap` item=toggle id delta 1/0; on picker: `select` item=option id once the knob rests; tap icon/number or double press: `press` | picker shows the knob's choice until picked |
| `RingScreen` (`ring`) | `Text` (as big as fits; digits and ` %+,-./:` use big number fonts), `Value` (fill, clockwise from top), `Color`, `TrackColor` ("" = default track), `Label` (small, above), `Colors` (colour wheel as the fill, clockwise from top, blended; `[]` = back to `Color`; Knob OS 1.0.7+), `Spin` (seconds per turn of the wheel; <0 anticlockwise, 0 still); both in the SDK from Knob Hub 1.0.8, on older ones send `new { colors, spin }` with `Host.Update` | turn: `rotate` ±1; press: `press` item "" | nothing local: update it |
| `CardsScreen` (`cards`) | `Color`, `Items` `List<Card>`, `Focus` id, `EmptyText` | turn/swipe moves (end stops, no wrap); press/tap: `press` item=card id; nothing if empty | keeps the card on show (or the selected one if it's gone) unless `focus` sent; first show starts on the selected card |
| `MediaScreen` (`media`) | `Title`, `Artist`, `Source`, `Playing`, `Position`/`Duration` (s), `CanSeek`/`CanPrevious`/`CanNext` (default true), `Color`, `Art` `KnobImage` (80x80 at 240 px), `TitleImage`/`ArtistImage` `KnobImage` (alpha, max 1000 px wide) | turn: `rotate` ±1 (local seek 5 s); press or play button: `tap` "play"; the other buttons: `tap` "previous"/"next" | while `Playing`, position advances locally; send art only when it changes |

Item records:

```csharp
public sealed record DialButton(string Id, string Label);
public sealed record Tile(string Id, string Label, string Icon, string Color, int Value, string? Tag = null,
    string? TagIcon = null, string? Detail = null, bool Busy = false, bool Muted = false);
public sealed class Pill { /* Pill.Toggle(id, label, on, icon?, onColor?, offColor?) | Pill.Segment(id, options, selected) */ }
public sealed record ListRow(string Id, string Label, string? Detail = null, string? Icon = null, bool Selected = false,
    string? Value = null, bool Danger = false);
public sealed record ControlToggle(string Id, string Label, bool On, string? Icon = null, string? OnColor = null,
    string? OffColor = null, bool Hidden = false);
public sealed record ControlPicker(string? Selected, List<PickerOption> Options, string? EmptyText = null);
public sealed record PickerOption(string Id, string Name, string? Detail = null);
public sealed record Card(string Id, string Label, string Icon, string? Color = null, string? Detail = null, bool Selected = false);
```

Which screen: one value → `DialScreen`; one value + on/off + choice → `ControlsScreen`; pick one of a few big things
→ `CardsScreen`; pick from many / rows with details / menus → `ListScreen`; up to 3 things side by side + switches →
`TilesScreen`; a number or short text with progress → `RingScreen`; playback → `MediaScreen`.

## 6. Behaviours to rely on

- `Show` rebuilds the screen and resets focus to the screen's starting rule. `Update` patches in place and keeps
  focus (list exception above). Use `Show` to change screens, `Update` for changes on the same screen.
- `Update(screen, changes)`: `changes` is any object, serialized with snake_case names, nulls omitted. An anonymous
  object with only the changed fields (`new { value = 40, muted = false }`) or the whole screen object (all non-null
  fields, including defaults like `Value = 0`, are sent). Arrays (`items`, `pills`, `options`) replace the whole list.
  Wrong types are ignored silently (`"40"` for an int).
- Switch on `input.Screen` to know which screen an input came from; don't rely on a "current screen" field alone.
- Icons: `Icons` is read whenever an icon is needed; return a cached dictionary. Built-in names: `music`, `media`,
  `play`, `pause`, `previous`, `next`, `game`, `headphones`, `speaker`, `volume`, `mute`, `mic`, `equalizer`, `tv`,
  `monitor`, `video`, `camera`, `phone`, `mail`, `calendar`, `clock`, `timer`, `home`, `settings`, `lights`, `sun`,
  `power`, `wifi`, `bluetooth`, `usb`, `globe`, `folder`, `search`, `star`, `heart`, `lock`, `info`, `about`, `add`,
  `check`, `trash`, `restart`, `refresh`. Icons are single-colour shapes (alpha), coloured by the knob. Embedded PNGs:
  `<EmbeddedResource Include="Icons\*.png" LogicalName="Icons.%(Filename).png" />` and
  `GetManifestResourceStream("Icons.<name>.png")`.
- Pictures you draw: size = design size × `Host.ScreenSize / 240.0`.
- Settings: stored as option indexes by Knob Hub, kept across updates. Append new options at the end.
- Screen timeout: updates don't wake the knob's screen; `Toast` does. The input that wakes it isn't reported.
- The knob handles haptics and LEDs from the screen; there's no API for them.

## 7. Patterns

Several screens with back:

```csharp
private const string Rooms = "rooms", Room = "room";
private string? _room;

public override void Open() { _room = null; ShowRooms(); }

public override void Input(KnobAppInput input)
{
    switch (input.Screen, input.Kind)
    {
        case (Rooms, InputKind.Back): Host.Close(); break;
        case (Rooms, InputKind.Press): _room = input.Item; ShowRoom(); break;
        case (Room, InputKind.Back): ShowRooms(); break;
    }
}

private void ShowRooms() => Host.Show(Rooms, new ListScreen { Title = "ROOMS", Items = [/* ... */], Focus = _room });
private void ShowRoom() => Host.Show(Room, new DialScreen { Label = _room?.ToUpperInvariant(), Value = 60 });
```

Slow action, one at a time:

```csharp
private readonly object _lock = new();
private bool _busy;

private void Run(string id)
{
    lock (_lock) { if (_busy) return; _busy = true; }
    Task.Run(() =>
    {
        try { DoSlowWork(id); }
        catch (Exception ex) { Host.Log("Failed: " + ex.Message); Host.Toast("Couldn't do that"); }
        finally { lock (_lock) _busy = false; }
        Host.Update(Screen, Describe());
    });
}
```

Following outside changes only while open (start in `Open`, stop in `Closed` and `Stop`; compare before updating):

```csharp
private Timer? _poll;
private State? _shown;

public override void Open() { _shown = Read(); _poll ??= new Timer(_ => Poll(), null, 2000, 2000); Host.Show(Screen, Describe(_shown)); }
public override void Closed() { _poll?.Dispose(); _poll = null; }
public override void Stop() => Closed();

private void Poll()
{
    try
    {
        var now = Read();
        if (Equals(now, _shown)) return;   // records compare by value
        _shown = now;
        Host.Update(Screen, Describe(now));
    }
    catch (Exception ex) { Host.Log("Poll failed: " + ex.Message); }
}
```

Unavailable state: `new ListScreen { Title = "MYAPP", Note = "MyService isn't running", Hint = "Open it on your PC" }`
(optionally one row that fixes it, e.g. `new ListRow("start", "Start MyService", Icon: "play")`), and return to the
normal screen by itself when it's available again.

## 8. Complete example

A countdown timer (ring screen, turn to set, press to start/stop, background timer, toast, setting). Tested.

```csharp
using KnobHub.Sdk;

namespace KitchenTimer.KnobApp;

public sealed class TimerApp : KnobHub.Sdk.KnobApp
{
    private const string Screen = "timer";
    private const string Accent = "#F59E0B";
    private const string StepSetting = "step";
    private static readonly int[] Steps = [1, 5];

    private readonly object _lock = new();
    private int _minutes = 5;
    private DateTime? _endsAt;
    private Timer? _tick;

    public override IReadOnlyList<AppSetting> Settings { get; } =
        [new AppSetting(StepSetting, "Turn step", ["1 minute", "5 minutes"])];

    public override void Open() => Host.Show(Screen, Describe());

    public override void Input(KnobAppInput input)
    {
        switch (input.Kind)
        {
            case InputKind.Back:
                Host.Close();
                return;
            case InputKind.Rotate:
                lock (_lock)
                {
                    if (_endsAt != null) return;
                    _minutes = Math.Clamp(_minutes + input.Delta * Steps[Host.Setting(StepSetting)], 1, 90);
                }
                break;
            case InputKind.Press:
                lock (_lock)
                {
                    if (_endsAt == null)
                    {
                        _endsAt = DateTime.UtcNow.AddMinutes(_minutes);
                        _tick = new Timer(_ => Tick(), null, 1000, 1000);
                    }
                    else StopTimer();
                }
                break;
            default:
                return;
        }
        Host.Update(Screen, Describe());
    }

    public override void Stop()
    {
        lock (_lock) StopTimer();
    }

    private void Tick()
    {
        try
        {
            bool done;
            lock (_lock)
            {
                done = _endsAt != null && DateTime.UtcNow >= _endsAt;
                if (done) StopTimer();
            }
            if (done) Host.Toast("Time's up");
            Host.Update(Screen, Describe());
        }
        catch (Exception ex)
        {
            Host.Log("The timer failed: " + ex.Message);
        }
    }

    private void StopTimer()
    {
        _tick?.Dispose();
        _tick = null;
        _endsAt = null;
    }

    private RingScreen Describe()
    {
        lock (_lock)
        {
            var total = TimeSpan.FromMinutes(_minutes);
            var left = _endsAt is { } end ? end - DateTime.UtcNow : total;
            int seconds = Math.Max(0, (int)Math.Ceiling(left.TotalSeconds));
            return new RingScreen
            {
                Text = $"{seconds / 60}:{seconds % 60:00}",
                Value = seconds * 100 / (int)total.TotalSeconds,
                Color = Accent,
                Label = _endsAt != null ? "Press to stop" : "Press to start",
            };
        }
    }
}
```

```json
{"id":"kitchentimer","name":"Kitchen Timer","subtitle":"Turn to set","description":"A countdown timer: turn to set the minutes, press to start","icon":"timer","color":"#F59E0B","version":"1.0.0","author":"Your name","assembly":"KitchenTimer.KnobApp.dll","type":"KitchenTimer.KnobApp.TimerApp"}
```

More examples: `hub/Plugins/Counter` (smallest), `hub/Plugins/Displays` (cards, polling, Win32 interop, slow work),
`hub/Plugins/AudioDesk` (several screens, tiles, controls, embedded PNG icons, a setting, an external program),
`hub/Plugins/Screen` (a press that toggles, a busy spinner until Windows confirms, a Windows callback on another thread).

## 9. Build, verify, install, publish

1. **Build:** `dotnet build -c Release` in the app folder → `bin\Release\<Name>.knobapp`. Check the zip has
   `app.json`, `<Assembly>.dll`, `<Assembly>.deps.json` and dependency DLLs at its root, and **no** `KnobHub.Sdk.dll`
   is required (it's ignored if present).
2. **Verify logic without Knob Hub:** a console project referencing `KnobHub.Sdk.csproj` and the app project, with a
   fake `IKnobHost` that prints `Show`/`Update`/`Close`/`Toast`, calling `Attach`, `Start`, `Open`, then
   `Input(new KnobAppInput(screen, kind, item, delta))` for each action, then `Stop`. Full code:
   [Testing and debugging](Testing-and-debugging#trying-your-logic-without-knob-hub). Serialize with
   `JsonNamingPolicy.SnakeCaseLower` and `JsonIgnoreCondition.WhenWritingNull` to see the exact data the knob gets.
3. **Install (a person does this, or you if you're allowed to drive the UI):** Knob Hub → Apps → Add apps →
   Install from file... → the `.knobapp` → Yes. Reinstalling replaces it live. Knob Hub itself comes from the MSI in
   https://github.com/Shyam-Sangeeth/KnobHub/releases/latest (installed to `C:\Program Files\Knob Hub`); the clone is
   only for the SDK. Building Knob Hub from source instead needs PlatformIO and MinGW (see its README).
4. **Check the log:** `%LOCALAPPDATA%\KnobHub\knobhub.log` (exceptions with stack traces, missing icons, `Host.Log`).
5. **Publish** (only when asked): one GitHub release per app in a public repository, tagged with the app's `id`,
   not draft, not pre-release. Each version is two assets in it: `<id>-<version>.knobapp` and `<id>-<version>.app.json`
   (copy of `app.json`; `<version>` equal to its `version`). Add apps lists the newest version of each app. Users add
   the repository in Add apps' **From GitHub** box. First version:
   `gh release create myapp myapp-1.0.0.knobapp myapp-1.0.0.app.json --repo owner/repo --title "My App" --notes "<description>"`;
   later versions: `gh release upload myapp myapp-1.1.0.knobapp myapp-1.1.0.app.json --repo owner/repo` (keep the old
   versions' assets).
   The main list (Shyam-Sangeeth/KnobHub-Apps) takes suggestions as issues.

Don't test actions with real side effects (system settings, messages, deletions, purchases) on the user's real data
without asking.

## 10. Checklist

- [ ] `app.json`: all required keys; `assembly` = DLL name; `type` = full class name; unique, permanent `id`.
- [ ] `Open` shows a screen with current state; every screen handles `Back`.
- [ ] Nothing slow on the UI thread; every background callback wrapped in `try`/`catch`; shared state locked.
- [ ] `Stop` stops all timers, threads, connections and subscriptions; `Closed` stops per-visit work (polling).
- [ ] The unavailable case (target not running, no network, no device) shows an explanation on the knob.
- [ ] Updates only when something changed; no log line per tick; pictures only when changed.
- [ ] Icon names prefixed with the id; titles and dial/controls labels in capitals; short Latin text; bright colours.
- [ ] Builds without warnings; the pretend-knob run shows the expected screens for each input.

## 11. Common mistakes

| Mistake | Result |
|---|---|
| Not handling `Back` | The user is stuck in the app |
| `Host.Show` in `Start` | Ignored (the app isn't open) |
| `Update` with a different screen name than the one shown | Ignored |
| Blocking I/O in `Input` | Knob Hub's window and all apps freeze |
| Unhandled exception in a `Timer` callback | Knob Hub terminates |
| Timer still running after `Stop` | Old version keeps running after an update |
| `type` without the namespace | "Couldn't start: Could not load type" |
| Dependency DLL not packed | "Couldn't start: Could not load file or assembly" |
| Icon name without a prefix | Clashes with another app's icon |
| Non-Latin text in labels | Boxes on the knob |
| Writing files next to the DLL | Lost on update; `Assembly.Location` is empty anyway |
