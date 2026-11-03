# Publishing

There are three ways to get your app to people:

```mermaid
flowchart TD
    Build["dotnet build -c Release<br/>bin\Release\YourApp.knobapp"] --> File
    Build --> Own
    Build --> Main
    File["1. Share the file<br/>(a download, a chat, a USB stick)"] --> FromFile["They use Add apps,<br/>Install from file..."]
    Own["2. Your own app list:<br/>GitHub releases in your repository"] --> TypeRepo["They type your repository<br/>into Add apps' From GitHub box"]
    Main["3. The main app list:<br/>Shyam-Sangeeth/KnobHub-Apps"] --> Listed["Listed on Add apps<br/>for everyone"]
    TypeRepo --> Install["Install, and later Update"]
    Listed --> Install
```

## Before you publish

1. Go through the [checklist](Testing-and-debugging#checklist-before-you-publish).
2. Set `version` in `app.json`: `1.0.0` for the first release, higher for every release after it (`1.0.1` for a fix,
   `1.1.0` for a new feature, `2.0.0` for a big change). Knob Hub compares versions as numbers, so `1.10.0` is newer
   than `1.9.0`. Never publish the same version twice with different contents.
3. Check that `name`, `subtitle`, `description`, `icon`, `color` and `author` are what people should see.
4. Build: `dotnet build -c Release`. The app is `bin\Release\YourApp.knobapp`.

## 1. Share the file

Send the `.knobapp` file. People install it on Knob Hub's **Apps** page: **Add apps**, then **Install from file...**.
Knob Hub shows the app's name, version and author and asks before installing it. To update, they install the newer
file the same way.

## 2. Your own app list

Knob Hub's **Add apps** page lists apps from a GitHub repository's releases. It shows the main list by default, but
its **From GitHub** box takes any public repository (`owner/name`). So you can publish your apps in your own
repository and anyone can install and update them from Add apps.

![Add apps](images/hub-add-apps.png)

How Knob Hub reads a repository:

- **Each app has one release**, tagged with the app's `id` (for example `kitchentimer`) and named after the app.
  It holds every version of the app.
- **Each version is two files:** `<id>-<version>.knobapp` (the app) and `<id>-<version>.app.json` (a copy of its
  `app.json`, so the list can show the name, icon, colour and version without downloading the app), for example
  `kitchentimer-1.0.0.knobapp` and `kitchentimer-1.0.0.app.json`. The names must start with the app's `id` exactly
  and end with the same `version` as in `app.json`: that's how Knob Hub matches them up, and it refuses a download
  whose `app.json` has another id.
- **To publish a new version, add its two files to the app's release.** Keep the older versions' files there, so
  people can go back to one by downloading it and using **Install from file...**.
- **Drafts and pre-releases are left out.** Publish them as normal releases.
- **The newest version of each app is listed.** People who have an older one see **Update**; updating keeps the app's
  settings and its place on the Home ring.
- One repository can hold any number of apps, one release each.
- **GitHub marks one release "Latest"**, normally the newest, and it can't be turned off. With several apps, you can
  make a release that lists them (with no `.knobapp` in it, so Add apps ignores it), mark it Latest, and create
  your apps' releases with `gh release create ... --latest=false`. KnobHub-Apps does this with its **All apps** release.

(Knob Hub also reads the older layout, one release per version tagged `<id>-v<version>` with files `<id>.knobapp`
and `<id>.app.json`, so releases made that way keep working.)

With the [GitHub CLI](https://cli.github.com) (`gh`), logged in, the first version creates the app's release:

```powershell
cd C:\Dev\KitchenTimer
dotnet build -c Release
Copy-Item bin\Release\KitchenTimer.knobapp kitchentimer-1.0.0.knobapp
Copy-Item app.json kitchentimer-1.0.0.app.json
gh release create kitchentimer kitchentimer-1.0.0.knobapp kitchentimer-1.0.0.app.json `
    --repo yourname/knob-apps --title "Kitchen Timer" --notes "A countdown timer: turn to set the minutes, press to start"
Remove-Item kitchentimer-1.0.0.knobapp, kitchentimer-1.0.0.app.json
```

Every later version is added to it (here 1.1.0, after setting `version` to `1.1.0` in `app.json`):

```powershell
dotnet build -c Release
Copy-Item bin\Release\KitchenTimer.knobapp kitchentimer-1.1.0.knobapp
Copy-Item app.json kitchentimer-1.1.0.app.json
gh release upload kitchentimer kitchentimer-1.1.0.knobapp kitchentimer-1.1.0.app.json --repo yourname/knob-apps
Remove-Item kitchentimer-1.1.0.knobapp, kitchentimer-1.1.0.app.json
```

You can also do this on GitHub's website: create the release with **Releases > Draft a new release** (choose a new
tag named after the app's `id`, and don't leave it as a draft), and add a version later by editing the release and
attaching its two files.

Put a README in the repository with what each app does and a screenshot or two, so people know what they're
installing. Take screenshots of the knob with Knob Hub's preview, or the simulator.

## 3. The main app list

The main list is [Shyam-Sangeeth/KnobHub-Apps](https://github.com/Shyam-Sangeeth/KnobHub-Apps), the one Add apps
shows by default. To suggest your app for it, [open an issue there](https://github.com/Shyam-Sangeeth/KnobHub-Apps/issues)
with:

- what the app does, and screenshots;
- a link to its source code;
- its `.knobapp`, or a release of it in your own repository.

Apps run on people's PCs with Knob Hub's permissions, so apps in the main list are reviewed before they're released
there.

## Being a good app

- **Say what your app does with people's data.** If it talks to a service on the internet, say which, in its
  description and README.
- **Don't do more than the app is for.** No background work while it isn't needed, no hidden network calls.
- **Publish the source** if you can: it's how people can trust an app that runs with their permissions.
- **Keep the `id` forever.** Changing it makes a different app: people would have both, and lose their settings.

## For Knob Hub's own apps

Apps in the Knob Hub repository (`hub/Plugins`) are published with `hub/Plugins/pack-release.ps1`. It builds every
app there and adds each version that isn't released yet to its app's release in KnobHub-Apps, creating the release
for a new app (it needs `gh`, logged in).
Bump `version` in an app's `app.json` to publish an update, and update KnobHub-Apps' README and screenshots with it.
