# Testing and debugging

- [The development loop](#the-development-loop)
- [Knob Hub's live preview](#knob-hubs-live-preview)
- [The simulator](#the-simulator)
- [Knob Hub's log](#knob-hubs-log)
- [Line numbers in errors](#line-numbers-in-errors)
- [Trying your logic without Knob Hub](#trying-your-logic-without-knob-hub)
- [The debugger](#the-debugger)
- [Checklist before you publish](#checklist-before-you-publish)

## The development loop

```mermaid
flowchart LR
    Edit["Edit the code"] --> Build["dotnet build"]
    Build --> Install["Knob Hub: Add apps,<br/>Install from file..."]
    Install --> Try["Try it in the preview<br/>or on the knob"]
    Try --> Log{"Works?"}
    Log -- "no: read knobhub.log" --> Edit
    Log -- "yes" --> Next["Next feature,<br/>or publish"]
```

Installing replaces the running app at once, so one loop takes a few seconds. You don't need to restart Knob Hub.

## Knob Hub's live preview

The **Knob** page in Knob Hub's window shows the knob's screen. With no knob connected, the preview **is** a knob: it
runs the real Knob OS, so your app behaves there exactly as on a knob. With a knob connected, it mirrors the knob,
and what you do in it happens on the knob.

| On the knob | In the preview |
|---|---|
| Turn | Scroll the mouse wheel |
| Press | Middle-click |
| Long press (back) | Hold the middle button for half a second |
| Tap, swipe | Click, drag (swipe right is back) |

The preview is always 480 px across, so `Host.ScreenSize` is 480 while no knob is connected. Screens look the same at
every size, just sharper, so a layout that fits in the preview fits on every knob.

## The simulator

The simulator is Knob OS in a window of its own. You rarely need it: the preview covers almost everything. Use it to
see your app as a particular board (a 1.28" or a 1.46" CrowPanel, or a knob with a motor), with its log of what the
LEDs and motors would do. It needs the SDL2 and MinGW setup described in the
[Knob Hub README](https://github.com/Shyam-Sangeeth/KnobHub#simulator). Then, in `KnobHub\knob-os`:

```powershell
pio run -e sim -t exec
```

Knob Hub connects to it by itself (within 2 seconds) and treats it as the knob. For another board, run
`program.exe --board crowpanel-1.46` from `%USERPROFILE%\.cache\knob-os\build\sim`.

## Knob Hub's log

Knob Hub writes to `%LOCALAPPDATA%\KnobHub\knobhub.log`. It has:

- apps opened, knobs connecting and disconnecting;
- every exception thrown from your app's `Open`, `Input` and `Closed`, with its stack trace;
- icons a screen asked for that nobody has (`No icon called "..."`);
- your own lines from `Host.Log("...")`, starting with your app's name.

Keep it open while you test:

```powershell
Get-Content "$env:LOCALAPPDATA\KnobHub\knobhub.log" -Wait -Tail 30
```

The log starts afresh when it passes 1 MB, so don't log on every tick of a timer.

## Line numbers in errors

Stack traces show file names and line numbers only if Knob Hub has your app's `.pdb`. Knob Hub loads it when it's
next to the DLL, so add it to the package while you develop. In the `PackKnobApp` target of your `.csproj`:

```xml
<KnobAppFiles Include="$(OutDir)app.json;$(OutDir)*.dll;$(OutDir)$(AssemblyName).deps.json;$(OutDir)$(AssemblyName).pdb" />
```

It's harmless to ship it too; it only makes the file a little bigger.

## Trying your logic without Knob Hub

A pretend knob is a small console program that creates your app, gives it a fake `IKnobHost` that prints whatever
the app shows, and sends it input. It's the fastest way to check your logic, and you can step through it in any
debugger.

Make a folder `KitchenTimer.Try` next to `KitchenTimer` with **`KitchenTimer.Try.csproj`**:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <!-- Runs the app with a pretend knob, to try its logic without Knob Hub. -->
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\KnobHub\hub\KnobHub.Sdk\KnobHub.Sdk.csproj" />
    <ProjectReference Include="..\KitchenTimer\KitchenTimer.KnobApp.csproj" />
  </ItemGroup>

</Project>
```

and **`Program.cs`**:

```csharp
using System.Text.Json;
using KnobHub.Sdk;
using KitchenTimer.KnobApp;

var app = new TimerApp();
var knob = new PretendKnob();
app.Attach(knob);
app.Start();
knob.IsOpen = true;
app.Open();

void Do(string kind, int delta = 0, string item = "")
{
    Console.WriteLine($"  > {kind} {item} {delta}");
    app.Input(new KnobAppInput(knob.Screen, kind, item, delta));
}

Do(InputKind.Rotate, +1);
Do(InputKind.Rotate, -2);
Do(InputKind.Press);
Thread.Sleep(2500);
Do(InputKind.Press);
Do(InputKind.Back);
app.Stop();

/// <summary>Prints what the app shows instead of sending it to a knob.</summary>
sealed class PretendKnob : IKnobHost
{
    private static readonly JsonSerializerOptions Json = new()
    {
        PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,
        DefaultIgnoreCondition = System.Text.Json.Serialization.JsonIgnoreCondition.WhenWritingNull,
    };

    public bool IsOpen { get; set; }
    public string Screen { get; private set; } = "";
    public Dictionary<string, int> Settings { get; } = [];
    public int ScreenSize => 240;

    public void Show(string screen, KnobScreen content)
    {
        Screen = screen;
        Console.WriteLine($"show {screen} ({content.Template}): {JsonSerializer.Serialize(content, content.GetType(), Json)}");
    }

    public void Update(string screen, object changes)
    {
        if (IsOpen && screen == Screen) Console.WriteLine($"update {screen}: {JsonSerializer.Serialize(changes, changes.GetType(), Json)}");
    }

    public void Close()
    {
        IsOpen = false;
        Console.WriteLine("close");
    }

    public void Toast(string text) => Console.WriteLine($"toast: {text}");
    public void Log(string message) => Console.WriteLine($"log: {message}");
    public int Setting(string id) => Settings.GetValueOrDefault(id);
}
```

`dotnet run` prints:

```
show timer (ring): {"template":"ring","text":"5:00","value":100,"color":"#F59E0B","label":"Press to start"}
  > rotate  1
update timer: {"template":"ring","text":"6:00","value":100,"color":"#F59E0B","label":"Press to start"}
  > rotate  -2
update timer: {"template":"ring","text":"4:00","value":100,"color":"#F59E0B","label":"Press to start"}
  > press  0
update timer: {"template":"ring","text":"4:00","value":100,"color":"#F59E0B","label":"Press to stop"}
update timer: {"template":"ring","text":"3:59","value":99,"color":"#F59E0B","label":"Press to stop"}
update timer: {"template":"ring","text":"3:58","value":99,"color":"#F59E0B","label":"Press to stop"}
  > press  0
update timer: {"template":"ring","text":"4:00","value":100,"color":"#F59E0B","label":"Press to start"}
  > back  0
close
```

The JSON is what Knob Hub sends to the knob. The pretend knob calls your app on the program's main thread, not on a UI
thread as Knob Hub does; that's fine for logic. It's also a good base for unit tests (xUnit, NUnit, MSTest).

## The debugger

You can attach Visual Studio's or Rider's debugger to the running `KnobHub.exe` (in Visual Studio: **Debug >
Attach to Process**, managed code) to stop when your app throws. For stepping through your code line by line, the
pretend knob above is simpler.

## Checklist before you publish

Go through these in the preview (and on a knob, if you have one):

- [ ] **Back works on every screen**: the first screen closes the app, deeper screens go one up.
- [ ] **Open, leave, open again**: the app shows fresh, correct state every time.
- [ ] **Turn fast** on every screen: nothing lags behind or jumps back.
- [ ] **Press twice quickly** where pressing starts something slow: it doesn't run twice.
- [ ] **Without what the app controls** (the program closed, no network, no device): the app says so on the knob
      (an empty list with a note, a toast) instead of failing silently or throwing.
- [ ] **Install the same file again while the app is open**, and **turn it off and on** on the Apps page: no errors in
      the log, nothing keeps running twice.
- [ ] **Restart Knob Hub** with the app installed: it starts and works.
- [ ] **The log is clean**: no exceptions, no missing icons, no line written many times a second.
- [ ] **Long texts** (a long device name, a long title) fit or scroll sensibly (a list scrolls only the highlighted row).
- [ ] **Your settings** (if any) change what they should, right away.
- [ ] **`version` in `app.json`** is higher than the last one you published.

Don't test on things that matter to you or to others: an app that changes system settings, sends messages or deletes
files should be tried on something harmless first.
