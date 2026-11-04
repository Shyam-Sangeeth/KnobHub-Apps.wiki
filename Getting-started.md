# Getting started

By the end of this page you'll have Knob Hub running on your PC and your own app on the knob, saying hello. You don't
need a knob: Knob Hub has a virtual one, the **live preview**.

## 1. Install the tools

| Tool | Why | Where to get it |
|---|---|---|
| Windows 10 or 11 | Knob Hub is a Windows app | |
| Knob Hub | Runs your app, with a virtual knob | The installer in [Knob Hub's latest release](https://github.com/Shyam-Sangeeth/KnobHub/releases/latest) |
| .NET 10 SDK | Builds your app | https://dotnet.microsoft.com/download |
| Git | Gets Knob Hub's source, for its SDK | https://git-scm.com |
| An editor | Writing C# | Visual Studio 2022, VS Code with the C# extension, or JetBrains Rider |

## 2. Install Knob Hub and get its SDK

Run `KnobHub-<version>-x64.msi` from [Knob Hub's latest release](https://github.com/Shyam-Sangeeth/KnobHub/releases/latest).
It installs Knob Hub and starts it. Then get Knob Hub's source, which has the SDK your app builds against:

```powershell
cd C:\Dev
git clone https://github.com/Shyam-Sangeeth/KnobHub.git
```

`C:\Dev` is only an example: any folder works, but keep your apps next to the `KnobHub` folder (the project file
below finds Knob Hub's SDK there). You don't need to build Knob Hub itself. If you want to (to change Knob Hub, or
try a version that isn't released yet), see [Building and running](https://github.com/Shyam-Sangeeth/KnobHub#building-and-running)
in its README: it also needs PlatformIO and MinGW, for the live preview.

Knob Hub opens in the tray (the icon near the clock). Open its window: the **Knob** page shows the live preview, a
virtual knob that runs the real Knob OS. Use it like a knob:

| On the knob | In the preview |
|---|---|
| Turn | Scroll the mouse wheel |
| Press | Middle-click |
| Long press (back) | Hold the middle button for half a second |
| Tap, swipe | Click, drag (swipe right goes back) |

Turn through the Home ring: Clock, the apps (Media is built in), Settings.

## 3. Create your app's project

Make a folder next to `KnobHub`, for example `C:\Dev\HelloKnob`, with three files.

**`HelloKnob.KnobApp.csproj`**: the project. Copy it as it is and change the names (`HelloKnob`) to yours.

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <!-- A Knob Hub app. Building it also makes bin\<config>\HelloKnob.knobapp, ready to install. -->
  <PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>HelloKnob.KnobApp</RootNamespace>
    <AssemblyName>HelloKnob.KnobApp</AssemblyName>
    <Version>1.0.0</Version>
    <!-- Knob Hub loads apps from their own folder, with their own dependencies. -->
    <EnableDynamicLoading>true</EnableDynamicLoading>
  </PropertyGroup>

  <ItemGroup>
    <!-- Knob Hub provides KnobHub.Sdk at run time, so the app doesn't carry its own copy. -->
    <ProjectReference Include="..\KnobHub\hub\KnobHub.Sdk\KnobHub.Sdk.csproj" Private="false" ExcludeAssets="runtime" />
  </ItemGroup>

  <ItemGroup>
    <None Include="app.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

  <!-- Zips app.json, the app's DLL and any DLLs it depends on into a .knobapp next to the build output. -->
  <Target Name="PackKnobApp" AfterTargets="Build">
    <PropertyGroup>
      <KnobAppStaging>$(IntermediateOutputPath)knobapp\</KnobAppStaging>
    </PropertyGroup>
    <ItemGroup>
      <KnobAppFiles Include="$(OutDir)app.json;$(OutDir)*.dll;$(OutDir)$(AssemblyName).deps.json" />
    </ItemGroup>
    <RemoveDir Directories="$(KnobAppStaging)" />
    <Copy SourceFiles="@(KnobAppFiles)" DestinationFolder="$(KnobAppStaging)" />
    <ZipDirectory SourceDirectory="$(KnobAppStaging)" DestinationFile="$(OutDir)..\HelloKnob.knobapp" Overwrite="true" />
  </Target>

</Project>
```

What the important lines do:

| Line | Why |
|---|---|
| `EnableDynamicLoading` | Copies the app's NuGet dependencies into the build output, so they get packed with it |
| `Private="false" ExcludeAssets="runtime"` | Knob Hub always uses its own `KnobHub.Sdk`, so the app doesn't need to carry a copy |
| `app.json` ... `PreserveNewest` | Copies `app.json` next to the DLL |
| `PackKnobApp` | After every build, zips everything into `bin\Release\HelloKnob.knobapp` (or `bin\Debug\...`) |

**`app.json`**: tells Knob Hub what the app is. `type` is the full name of your app's class, `assembly` the DLL's
file name.

```json
{
  "id": "helloknob",
  "name": "Hello Knob",
  "subtitle": "My first app",
  "description": "Says hello",
  "icon": "star",
  "color": "#A78BFA",
  "version": "1.0.0",
  "author": "Your name",
  "assembly": "HelloKnob.KnobApp.dll",
  "type": "HelloKnob.KnobApp.HelloApp"
}
```

Every field is explained in [How apps work](How-apps-work#appjson). `icon` is one of Knob Hub's
[built-in icons](Icons-and-pictures#built-in-icons).

**`HelloApp.cs`**: the app.

```csharp
using KnobHub.Sdk;

namespace HelloKnob.KnobApp;

/// <summary>Says hello on the knob, and counts the clicks as you turn it.</summary>
public sealed class HelloApp : KnobHub.Sdk.KnobApp
{
    private const string Screen = "hello";  // your own name for the screen
    private int _clicks;

    // The app was opened on the knob: show its first screen.
    public override void Open()
    {
        _clicks = 0;
        Host.Show(Screen, new RingScreen { Text = "Hello", Label = "Turn me", Color = "#A78BFA" });
    }

    // Something was done on the screen.
    public override void Input(KnobAppInput input)
    {
        switch (input.Kind)
        {
            case InputKind.Back:    // a long press: back to Home
                Host.Close();
                break;
            case InputKind.Rotate:  // a click of the knob: +1 to the right, -1 to the left
                _clicks += input.Delta;
                Host.Update(Screen, new { text = _clicks.ToString(), value = Math.Abs(_clicks) % 21 * 5 });
                break;
        }
    }
}
```

## 4. Build it

```powershell
cd C:\Dev\HelloKnob
dotnet build -c Release
```

The output ends with `Build succeeded`, and `bin\Release\HelloKnob.knobapp` is your app.

## 5. Install it in Knob Hub

1. In Knob Hub's window, open the **Apps** page and click **Add apps**.
2. Click **Install from file...** and pick `bin\Release\HelloKnob.knobapp`.
3. Knob Hub asks whether to install it (apps run with Knob Hub's permissions). Click **Yes**.

Hello Knob is now on the Apps page and on the knob's Home ring, just before Settings.

## 6. Try it

On the Knob page, scroll to the Hello Knob page and middle-click to open it. It says **Hello**. Scroll: the number
follows your clicks and the ring fills. Hold the middle button to go back to Home.

## 7. Change it and install again

Change something (the text, the colour), build again, and install the new `.knobapp` the same way. Knob Hub replaces
the old one at once, without a restart, and keeps the app's place on the Home ring and its settings.

## If something went wrong

| Problem | Fix |
|---|---|
| Building Knob Hub from source fails at `pio run -e preview` | PlatformIO or MinGW isn't where Knob Hub's README says. See [Troubleshooting](Troubleshooting#knob-hub-doesnt-build) |
| `The type or namespace name 'KnobHub' could not be found` | The `ProjectReference` path doesn't lead to `KnobHub\hub\KnobHub.Sdk\KnobHub.Sdk.csproj` |
| "app.json needs ..." when installing | A required field is missing: see [app.json](How-apps-work#appjson) |
| The Apps page says "Couldn't start: ..." | Usually `type` doesn't match your class's full name (namespace + class) |
| The app opens but stays on "Opening..." | `Open` didn't call `Host.Show` |
| Long press does nothing | `Input` doesn't call `Host.Close()` on `InputKind.Back` |

More in [Troubleshooting](Troubleshooting).

**Next:** build a real app in the [Kitchen Timer tutorial](Tutorial-Kitchen-Timer).
