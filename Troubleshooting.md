# Troubleshooting

Start with Knob Hub's log, `%LOCALAPPDATA%\KnobHub\knobhub.log`: most problems are explained there. See
[Testing and debugging](Testing-and-debugging#knob-hubs-log).

- [Knob Hub doesn't build](#knob-hub-doesnt-build)
- [Your app doesn't build](#your-app-doesnt-build)
- [Knob Hub won't install the app](#knob-hub-wont-install-the-app)
- [The Apps page says "Couldn't start"](#the-apps-page-says-couldnt-start)
- [Problems on the knob](#problems-on-the-knob)
- [Knob Hub closes by itself](#knob-hub-closes-by-itself)
- [Updates and Add apps](#updates-and-add-apps)

## Knob Hub doesn't build

Only if you build Knob Hub from source; the installer in its [latest release](https://github.com/Shyam-Sangeeth/KnobHub/releases/latest) needs none of this.

| Message | Fix |
|---|---|
| An error from `pio.exe run -e preview`, or `pio.exe` not found | Building Knob Hub builds the knob's live preview with PlatformIO. Install PlatformIO Core so that `%USERPROFILE%\.platformio\penv\Scripts\pio.exe` exists |
| `gcc` not found, or a compiler error during `pio run -e preview` | Put 64-bit MinGW's `bin` folder at `%USERPROFILE%\.mingw64\bin` (`gcc.exe` must be in it) |
| `NETSDK1045: The current .NET SDK does not support targeting .NET 10.0` | Install the .NET 10 SDK |

You can also build the preview by itself to see its errors: `pio run -e preview` in `KnobHub\knob-os`.

## Your app doesn't build

| Message | Fix |
|---|---|
| `The type or namespace name 'KnobHub' could not be found` | The `ProjectReference` path doesn't lead to `KnobHub\hub\KnobHub.Sdk\KnobHub.Sdk.csproj`. It's relative to your `.csproj` |
| `'Timer' is a namespace but is used like a type` (or similar) | Your namespace has the same name as a .NET type you use. Name it `Something.KnobApp`, as in the examples |
| No `.knobapp` in `bin\Release` | The `PackKnobApp` target is missing from your `.csproj`, or the build failed before it ran |

## Knob Hub won't install the app

| Message | Fix |
|---|---|
| This isn't a Knob Hub app: app.json is missing. | `app.json` must be at the top of the zip, not in a folder. Build with the `PackKnobApp` target from [Getting started](Getting-started#3-create-your-apps-project) |
| app.json needs an id made of letters, digits, '-', '_' or '.'. | Fix `id` (no spaces, can't start with `.`, no `..`) |
| app.json needs a name. | Add `name` |
| app.json needs the app's assembly and type. | Add `assembly` and `type` |
| app.json's assembly must be a file name. | `assembly` is just the DLL's name, e.g. `MyApp.KnobApp.dll`, with no folder |
| "media" is already used by an app that comes with Knob Hub. | Pick another `id` (`media`, `clock` and `settings` are taken) |

## The Apps page says "Couldn't start"

The app is installed, but Knob Hub couldn't create or start it. The message after "Couldn't start:" says why:

| Message | Fix |
|---|---|
| Could not find file '...\\MyApp.KnobApp.dll' | `assembly` in `app.json` doesn't match your DLL's name (`<AssemblyName>` in the `.csproj`) |
| Could not load type 'X' from assembly 'Y' | `type` in `app.json` isn't your class's full name. It's the namespace plus the class: `KitchenTimer.KnobApp.TimerApp` |
| X isn't a KnobApp. | The class named in `type` doesn't derive from `KnobHub.Sdk.KnobApp` |
| Cannot dynamically create an instance of type 'X'. Reason: No parameterless constructor defined. | Give the class a public constructor with no parameters (or no constructor at all) |
| Could not load file or assembly 'SomeLibrary, ...' | A dependency isn't in the `.knobapp`. Use the `PackKnobApp` target from [Getting started](Getting-started#3-create-your-apps-project), which packs every DLL and the `.deps.json`, and keep `EnableDynamicLoading` in the `.csproj` |
| Any other message | Your constructor or `Start` threw it. Look at what they do: often a file, a connection or a setting that isn't there. Catch that and show it on the knob instead (see [When something's missing](Design-guidelines#when-somethings-missing)) |

## Problems on the knob

| What you see | Why, and the fix |
|---|---|
| The app isn't on the Home ring | It's turned off, or failed to start: look at its row on the Apps page |
| The knob stays on "Opening..." | `Open` didn't call `Host.Show`, or threw before it did (look in the log) |
| "*Your app* ran into a problem" with `MissingMethodException` in the log | Your app sets a screen property the installed Knob Hub's SDK doesn't have yet (e.g. `RingScreen.Colors` on Knob Hub 1.0.7). Update Knob Hub, or send that field as data with `Host.Update` (see [Fields newer than the user's Knob Hub](How-apps-work#showing-and-updating-screens)) |
| "*Your app* ran into a problem" | `Open`, `Input` or `Closed` threw. The log has the exception and its stack trace (add your `.pdb` for [line numbers](Testing-and-debugging#line-numbers-in-errors)) |
| "That app isn't available" | The app was opened on the knob but isn't running in Knob Hub (turned off, failed to start, or removed) |
| Long press does nothing | Your `Input` doesn't handle `InputKind.Back`. On the first screen call `Host.Close()`; on others show the screen above |
| `Host.Update` changes nothing | The screen name isn't the one on show (`Update` only changes the screen on show); a field name is misspelt (unknown fields are ignored); or a value has the wrong type (`"40"` instead of `40`) |
| `Host.Show` does nothing | The app isn't open (`Show`, `Update` and `Close` are ignored then). Show screens from `Open` and `Input`, not from `Start` |
| The list's highlight jumps after an update | An update that sends `items` moves the highlight to the selected row. Send `focus` with it |
| An icon is empty | No icon has that name. Check the spelling, and the log (`No icon called "..."`). A `Glyph` icon also needs its font installed on the PC |
| An icon looks like another app's | Two apps use the same icon name. Start yours with your app's id |
| Boxes instead of letters | The knob's font only has Latin letters. See [text the knob can't draw](Icons-and-pictures#text-the-knob-cant-draw) |
| "This knob can't show that screen yet" | The knob's Knob OS is older than the screen your app uses. Update Knob OS on the knob |
| The first turn after a while does nothing | The screen had turned off; the first input only wakes it. That's on purpose |
| A setting doesn't show on the Apps page | Override `Settings` (and give it options) |

## Knob Hub closes by itself

An exception was thrown on a thread Knob Hub doesn't control: a `Timer` callback, a thread or task you started and
never awaited, an `async void` method, or an event handler called by another library. Knob Hub catches exceptions in
`Open`, `Input` and `Closed`, but nothing can catch these, and .NET ends the program.

Wrap such code in `try`/`catch` and log the error:

```csharp
_timer = new Timer(_ =>
{
    try { Refresh(); }
    catch (Exception ex) { Host.Log("Refresh failed: " + ex.Message); }
}, null, 0, 2000);
```

Windows records the crash, with the exception and stack trace, in **Event Viewer > Windows Logs > Application**
(source ".NET Runtime").

## Updates and Add apps

| What you see | Why, and the fix |
|---|---|
| After installing a new version, the old one still seems to run (two timers, double updates) | The old version's `Stop` didn't stop everything. Stop timers, threads and connections, and unsubscribe from events, in `Stop` |
| The app lost its settings | Its `id` changed: that makes it a different app. Keep the `id` forever |
| Your app isn't on Add apps | Check the release: files `<id>-<version>.knobapp` and `<id>-<version>.app.json`, named after the app's `id` and `version`, and not a draft or pre-release. Then click Add apps' refresh button |
| "The download is "x", not the app the list shows ("y")." | The `.knobapp`'s `app.json` has a different `id` from the file name. Name the release files after the app's `id` |
| Add apps shows the old version | The new version's files aren't in the app's release, or the version in their names isn't higher than the last one. Versions are compared as numbers (`1.10.0` is newer than `1.9.0`) |
