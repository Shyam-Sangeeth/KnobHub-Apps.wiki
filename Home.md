# Making Knob Hub apps

This wiki explains how to make apps for the [Knob Hub](https://github.com/Shyam-Sangeeth/KnobHub) knob: what an app
is, how to build one step by step, every screen you can show, and how to share your app so people can install it from
Knob Hub's **Add apps** page.

<p>
  <img src="images/knob-home-app.png" width="150" alt="An app's page on the knob's Home ring" />
  <img src="images/timer-set.png" width="150" alt="The Kitchen Timer from the tutorial" />
  <img src="images/screen-cards.png" width="150" alt="A cards screen" />
  <img src="images/screen-list.png" width="150" alt="A list screen" />
</p>

> **Are you an AI agent, or giving this job to one?** Read [For AI agents](For-AI-agents): the whole API, the rules
> and a complete example on one page.

## What a Knob Hub app is

The knob is a round touch screen inside a ring you turn and press. It runs **Knob OS**, which only draws screens and
reports what you do. Apps don't run on the knob. They run on the PC inside **Knob Hub**, a tray app.

```mermaid
flowchart LR
    subgraph Knob["The knob (Knob OS)"]
        K["Draws the screen<br/>Reports what you did"]
    end
    subgraph PC["Your PC"]
        subgraph Hub["Knob Hub (tray app)"]
            A["Your app<br/>a .NET plugin"]
        end
        T["What your app controls<br/>Windows, another program,<br/>a web service..."]
    end
    A -- "a screen: template + data" --> K
    K -- "input: turn, press, tap, back" --> A
    A <--> T
```

- **An app is a C# class library** that Knob Hub loads. It derives from `KnobApp` in the `KnobHub.Sdk` library.
- **You don't draw anything.** You pick one of the knob's ready-made screens (a dial, a list, cards, a ring and so
  on), fill in its data, and Knob OS draws it at the right size for whichever knob is connected.
- **Input comes back as events:** turned, pressed, tapped, picked, or "back" (a long press).
- **Your app runs on the PC with Knob Hub's permissions.** It can do anything a .NET program can: call Windows
  APIs, talk to other programs, read the web.
- **No firmware update needed.** A new app, or a new version of one, works on every knob as long as it uses the
  screens Knob OS already has.
- **An app is shipped as a `.knobapp` file**: a zip with `app.json` (the app's name, icon, colour and so on) and
  the app's DLL.

## Read in this order

| Page | What's in it |
|---|---|
| [Getting started](Getting-started) | The tools you need, building Knob Hub, and your first app on the knob in about 15 minutes |
| [Tutorial: Kitchen Timer](Tutorial-Kitchen-Timer) | A complete, useful app step by step: turning, pressing, a background timer, a message and a setting |
| [How apps work](How-apps-work) | `app.json`, the app's life (start, open, input, close, stop), the host, input, moving between screens, threads, errors, settings |
| [Screens](Screens) | Every screen the knob can show, with pictures, all their fields, what they report and code |
| [Icons and pictures](Icons-and-pictures) | Built-in icons, adding your own, pictures such as album art, and text the knob can't draw |
| [Testing and debugging](Testing-and-debugging) | Knob Hub's live preview, the simulator, the log, testing your logic without a knob, a checklist |
| [Publishing](Publishing) | Versions, the `.knobapp` file, getting listed on Add apps, your own app list, updates |
| [Design guidelines](Design-guidelines) | How to make an app that feels like it belongs on the knob |
| [Troubleshooting](Troubleshooting) | Common problems and their fixes |
| [For AI agents](For-AI-agents) | Everything above, condensed for an AI agent to read in one go |

## Examples to learn from

All in the [Knob Hub repository](https://github.com/Shyam-Sangeeth/KnobHub/tree/main/hub/Plugins):

| App | Shows how to | Source |
|---|---|---|
| Counter | The smallest complete app: one ring screen, turning, back | [`hub/Plugins/Counter`](https://github.com/Shyam-Sangeeth/KnobHub/tree/main/hub/Plugins/Counter) |
| Displays | Cards, a timer that follows changes, slow work off the UI thread, Windows APIs | [`hub/Plugins/Displays`](https://github.com/Shyam-Sangeeth/KnobHub/tree/main/hub/Plugins/Displays) |
| AudioDesk | Several screens, tiles and controls, own icons from PNGs, a setting, talking to another program | [`hub/Plugins/AudioDesk`](https://github.com/Shyam-Sangeeth/KnobHub/tree/main/hub/Plugins/AudioDesk) |
| Screen | A press that toggles, a busy spinner until Windows confirms, news from Windows through a callback on its own thread | [`hub/Plugins/Screen`](https://github.com/Shyam-Sangeeth/KnobHub/tree/main/hub/Plugins/Screen) |
| Kitchen Timer | The tutorial's app: a background timer, a message, a setting | [Tutorial: Kitchen Timer](Tutorial-Kitchen-Timer) |

## Quick reference

```csharp
using KnobHub.Sdk;

namespace MyApp.KnobApp;

public sealed class MyApp : KnobHub.Sdk.KnobApp
{
    public override void Open() =>                       // opened on the knob: show the first screen
        Host.Show("main", new DialScreen { Label = "VOLUME", Value = 40, Color = "#4CC2FF" });

    public override void Input(KnobAppInput input)       // something was done on the screen
    {
        if (input.Kind == InputKind.Back) Host.Close();  // long press on the first screen: back to Home
        else if (input.Kind == InputKind.Rotate) Host.Update("main", new { value = 42 });
    }
}
```

| You want to | Use |
|---|---|
| Show a screen | `Host.Show(name, screen)` |
| Change part of the screen on show | `Host.Update(name, new { value = 40 })` |
| Go back to Home | `Host.Close()` |
| Show a short message | `Host.Toast("Saved")` |
| Write to Knob Hub's log | `Host.Log("...")` |
| Read a setting | `Host.Setting("id")` |
| Know if your app is on the knob | `Host.IsOpen` |
| Size a picture you draw | `Host.ScreenSize` (240, 360 or 480 px) |
