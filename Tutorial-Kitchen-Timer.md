# Tutorial: Kitchen Timer

This tutorial builds a complete app: a countdown timer. Turn the knob to set the minutes, press to start, press again
to stop. It keeps counting after you leave the app, and the knob shows **Time's up** when it's done.

<table>
  <tr>
    <td align="center"><img src="images/timer-home.png" width="180" /><br />On the Home ring</td>
    <td align="center"><img src="images/timer-set.png" width="180" /><br />Turn to set, press to start</td>
    <td align="center"><img src="images/timer-running.png" width="180" /><br />Counting down</td>
    <td align="center"><img src="images/timer-done.png" width="180" /><br />Time's up</td>
  </tr>
</table>

Along the way you'll use:

- a [ring screen](Screens#ring), and changing it with `Host.Update`;
- turning and pressing, and long press for back;
- a timer on another thread, done safely;
- a message (`Host.Toast`) that shows even when the app isn't open;
- a setting on Knob Hub's Apps page;
- cleaning up when Knob Hub turns the app off.

Do [Getting started](Getting-started) first: you need Knob Hub running and know how to install an app.

## 1. Create the project

Make a folder `KitchenTimer` next to your `KnobHub` folder. Copy `HelloKnob.KnobApp.csproj` from
[Getting started](Getting-started#3-create-your-apps-project) into it as `KitchenTimer.KnobApp.csproj` and replace
every `HelloKnob` in it with `KitchenTimer`.

Add `app.json`:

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

`timer` is one of Knob Hub's [built-in icons](Icons-and-pictures#built-in-icons), and `#F59E0B` is amber. The
name, subtitle, icon and colour are what the app's page on the Home ring shows.

## 2. Show the timer

Create `TimerApp.cs`. The first version only shows the time it's set to.

```csharp
using KnobHub.Sdk;

namespace KitchenTimer.KnobApp;

public sealed class TimerApp : KnobHub.Sdk.KnobApp
{
    private const string Screen = "timer";
    private const string Accent = "#F59E0B";

    private int _minutes = 5;

    public override void Open() => Host.Show(Screen, Describe());

    public override void Input(KnobAppInput input)
    {
        if (input.Kind == InputKind.Back) Host.Close();
    }

    private RingScreen Describe() => new()
    {
        Text = $"{_minutes}:00",
        Value = 100,
        Color = Accent,
        Label = "Press to start",
    };
}
```

Three ideas to notice:

- **`Open` shows the first screen.** Knob Hub calls it when you open the app on the knob. Until it calls `Host.Show`,
  the knob shows "Opening...".
- **`"timer"` is your own name for the screen.** It comes back with every input (`input.Screen`) and is how
  `Host.Update` finds the screen later.
- **One method describes the screen** (`Describe`). Both `Show` and `Update` can use it, so the screen always matches
  the app's state.

Build (`dotnet build -c Release`), install `bin\Release\KitchenTimer.knobapp`, and open it: the ring says **5:00**.
Long press to go back.

## 3. Turn to set the minutes

Turning the knob on a ring screen reports `InputKind.Rotate` with `Delta` +1 for each click to the right and -1 to
the left. Change `Input`:

```csharp
public override void Input(KnobAppInput input)
{
    switch (input.Kind)
    {
        case InputKind.Back:
            Host.Close();
            break;
        case InputKind.Rotate:
            _minutes = Math.Clamp(_minutes + input.Delta, 1, 90);
            Host.Update(Screen, Describe());
            break;
    }
}
```

`Host.Update` changes the screen on show without rebuilding it. You can pass only the fields that changed
(`new { text = "6:00" }`, names in snake_case) or the whole screen again, as here.

## 4. Press to start and stop

Now the timer has to run, which means code on another thread. Knob Hub calls `Open` and `Input` on its UI thread,
and a `System.Threading.Timer` calls its callback on a thread-pool thread, so the app's state is shared between
threads: guard it with a lock.

Add these fields:

```csharp
private readonly object _lock = new();  // Input runs on Knob Hub's UI thread, Tick on a timer thread
private DateTime? _endsAt;  // set while the timer runs
private Timer? _tick;       // once a second while it runs
```

Handle the press in `Input`:

```csharp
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
    Host.Update(Screen, Describe());
    break;
```

And the timer itself:

```csharp
private void Tick()
{
    // This runs on a timer thread, where an exception would end Knob Hub: catch everything.
    try
    {
        bool done;
        lock (_lock)
        {
            done = _endsAt != null && DateTime.UtcNow >= _endsAt;
            if (done) StopTimer();
        }
        if (done) Host.Toast("Time's up");
        Host.Update(Screen, Describe());  // ignored while the app isn't open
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
```

Important points:

- **Catch exceptions on your own threads.** Knob Hub catches exceptions thrown from `Open`, `Input` and `Closed`
  (it logs them and the knob says the app "ran into a problem"). It can't catch them on a thread you started, a
  timer callback or an `async void` method, and an uncaught exception there closes Knob Hub.
- **`Host` can be called from any thread.** Knob Hub passes the call to its UI thread in order.
- **Updates are ignored while the app isn't open**, so the timer can keep calling `Update` after you leave the app.
- **`Host.Toast` shows whatever is on the knob**, even when your app isn't open, and wakes the screen.

## 5. Show the time left

`Describe` now has to show the time left while the timer runs, with the ring emptying as it goes:

```csharp
private RingScreen Describe()
{
    lock (_lock)
    {
        var total = TimeSpan.FromMinutes(_minutes);
        var left = _endsAt is { } end ? end - DateTime.UtcNow : total;
        int seconds = Math.Max(0, (int)Math.Ceiling(left.TotalSeconds));  // 4:00 at the start, not 3:59
        return new RingScreen
        {
            Text = $"{seconds / 60}:{seconds % 60:00}",
            Value = seconds * 100 / (int)total.TotalSeconds,  // the ring empties as the time runs out
            Color = Accent,
            Label = _endsAt != null ? "Press to stop" : "Press to start",
        };
    }
}
```

Also stop turning from changing the time while it runs: in the `Rotate` case, wrap the change in
`lock (_lock) { if (_endsAt != null) return; ... }`. The full code is at the end.

## 6. Clean up when Knob Hub turns the app off

Knob Hub calls `Stop` when the app is turned off on the Apps page, removed, updated to a new version, or when Knob
Hub exits. Nothing of your app may keep running after that: an update loads the new version beside the old one, and
a timer left running would keep the old copy alive and still calling `Host`.

```csharp
public override void Stop()
{
    lock (_lock) StopTimer();
}
```

Note what the app does **not** do: it doesn't stop the timer in `Closed`. `Closed` only means the app left the
knob's screen, and a kitchen timer should keep counting.

## 7. Add a setting

Some people want to set the time in steps of 5 minutes. Settings appear on the app's row on Knob Hub's Apps page as
drop-downs, and Knob Hub saves them.

```csharp
private const string StepSetting = "step";
private static readonly int[] Steps = [1, 5];  // minutes per click, as the setting's options say

public override IReadOnlyList<AppSetting> Settings { get; } =
    [new AppSetting(StepSetting, "Turn step", ["1 minute", "5 minutes"])];
```

`Host.Setting(StepSetting)` returns the index of the chosen option (0 until it's changed, the `Default`). Use it when
turning:

```csharp
_minutes = Math.Clamp(_minutes + input.Delta * Steps[Host.Setting(StepSetting)], 1, 90);
```

## The complete app

```csharp
using KnobHub.Sdk;

namespace KitchenTimer.KnobApp;

/// <summary>
/// A kitchen timer: turn the knob to set the minutes, press to start, press again to stop. It keeps counting when
/// you leave the app, and the knob shows "Time's up" when it's done.
/// </summary>
public sealed class TimerApp : KnobHub.Sdk.KnobApp
{
    private const string Screen = "timer";
    private const string Accent = "#F59E0B";
    private const string StepSetting = "step";
    private static readonly int[] Steps = [1, 5];  // minutes per click, as the setting's options say

    private readonly object _lock = new();  // Input runs on Knob Hub's UI thread, Tick on a timer thread
    private int _minutes = 5;
    private DateTime? _endsAt;  // set while the timer runs
    private Timer? _tick;       // once a second while it runs

    public override IReadOnlyList<AppSetting> Settings { get; } =
        [new AppSetting(StepSetting, "Turn step", ["1 minute", "5 minutes"])];

    public override void Open() => Host.Show(Screen, Describe());

    public override void Input(KnobAppInput input)
    {
        switch (input.Kind)
        {
            case InputKind.Back:
                Host.Close();  // back to Home; the timer keeps running
                return;
            case InputKind.Rotate:
                lock (_lock)
                {
                    if (_endsAt != null) return;  // not while it runs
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

    // Knob Hub is turning the app off or exiting: nothing may keep running.
    public override void Stop()
    {
        lock (_lock) StopTimer();
    }

    private void Tick()
    {
        // This runs on a timer thread, where an exception would end Knob Hub: catch everything.
        try
        {
            bool done;
            lock (_lock)
            {
                done = _endsAt != null && DateTime.UtcNow >= _endsAt;
                if (done) StopTimer();
            }
            if (done) Host.Toast("Time's up");
            Host.Update(Screen, Describe());  // ignored while the app isn't open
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
            int seconds = Math.Max(0, (int)Math.Ceiling(left.TotalSeconds));  // 4:00 at the start, not 3:59
            return new RingScreen
            {
                Text = $"{seconds / 60}:{seconds % 60:00}",
                Value = seconds * 100 / (int)total.TotalSeconds,  // the ring empties as the time runs out
                Color = Accent,
                Label = _endsAt != null ? "Press to stop" : "Press to start",
            };
        }
    }
}
```

## Try it

Build, install the new `.knobapp` (it replaces the old one), and open Kitchen Timer:

1. Turn: the minutes change. Press: it counts down and the ring empties.
2. Long press to go back to Home while it runs. Wait: **Time's up** appears over Home.
3. On Knob Hub's Apps page, set **Turn step** to 5 minutes, open the app again and turn.

## What's next

- Keep the knob's screen on while the timer runs: call `Host.KeepAwake(true)` when it starts and
  `Host.KeepAwake(false)` when it stops or finishes (see [The host](How-apps-work#the-host-talking-to-the-knob)). The Timer app in
  KnobHub-Apps does this.
- Show a list of presets with a [list screen](Screens#list), and move between two screens: see
  [Moving between screens](How-apps-work#moving-between-screens).
- Give the app its own icon: [Icons and pictures](Icons-and-pictures#your-own-icons).
- Share it: [Publishing](Publishing).
