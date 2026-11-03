# Icons and pictures

- [How icons work](#how-icons-work)
- [Built-in icons](#built-in-icons)
- [Your own icons](#your-own-icons)
- [Icons from PNG files](#icons-from-png-files)
- [Pictures](#pictures)
- [Text the knob can't draw](#text-the-knob-cant-draw)

## How icons work

Everywhere a screen or `app.json` takes an icon, you give a **name**. The knob doesn't have the icons itself: when it
needs one, it asks Knob Hub for that name at the size it shows it, and Knob Hub draws it and sends it back. The knob
keeps it, so it only asks once.

```mermaid
sequenceDiagram
    participant Knob as Knob (Knob OS)
    participant Hub as Knob Hub
    participant App as Your app
    Knob->>Hub: icon_request { name: "myapp.logo", size: 76 }
    Hub->>App: reads Icons["myapp.logo"]
    Note over Hub: not found in any app?<br/>then the built-in icons
    Hub->>Hub: draws it at 76 x 76
    Hub->>Knob: icon (its shape, as alpha)
    Knob->>Knob: keeps it, colours it like text
```

- **Icons are a shape, not a picture.** Knob Hub sends only the shape (alpha), and the knob colours it with the
  colour of the screen, tile or card. A colourful PNG comes out in one colour.
- **They're drawn at the exact size shown**, so they're sharp on every knob.
- **The knob keeps them across restarts**, with a fingerprint of how each is drawn. If an update of your app changes
  an icon, the knob notices and fetches it again.
- **Names are shared by all apps.** If two apps define the same name, the app earlier on the Home ring wins, and an
  app's icon wins over a built-in one with the same name. So **start your icon names with your app's id**:
  `kitchentimer.bell`, not `bell`.
- **A name nobody has** leaves the icon empty, and Knob Hub's log says `No icon called "..."`.

## Built-in icons

Any app can use these by name. They come from Windows' Segoe Fluent Icons font.

![Knob Hub's built-in icons](images/built-in-icons.png)

`music`, `media`, `play`, `pause`, `previous`, `next`, `game`, `headphones`, `speaker`, `volume`, `mute`, `mic`,
`equalizer`, `tv`, `monitor`, `video`, `camera`, `phone`, `mail`, `calendar`, `clock`, `timer`, `home`, `settings`,
`lights`, `sun`, `power`, `wifi`, `bluetooth`, `usb`, `globe`, `folder`, `search`, `star`, `heart`, `lock`, `info`,
`about`, `add`, `check`, `trash`, `restart`, `refresh`

## Your own icons

Override `Icons` and return a dictionary from name to icon. Make it a property with an initial value (as below), so
it's built once.

```csharp
public override IReadOnlyDictionary<string, KnobIcon> Icons { get; } = new Dictionary<string, KnobIcon>
{
    // A character of a font installed on the PC (Segoe Fluent Icons unless you name another font)
    ["kitchentimer.bell"] = KnobIcon.Glyph("\uEA8F"),
    // Text in any font: Counter's icon is "123"
    ["counter.icon"] = KnobIcon.Glyph("123", "Segoe UI Semibold"),
    // A vector shape in SVG / WPF path syntax, filled
    ["kitchentimer.egg"] = KnobIcon.Path("M12,2 C7,2 4,9 4,14 C4,19 7.5,22 12,22 C16.5,22 20,19 20,14 C20,9 17,2 12,2 Z"),
    // A PNG: its alpha (transparency) is the shape. Square, at least 64 x 64
    ["kitchentimer.pot"] = KnobIcon.Image(File.ReadAllBytes(...)),  // better: an embedded resource, see below
};
```

| Kind | Use it for | Notes |
|---|---|---|
| `KnobIcon.Glyph(text, font)` | Icons from an icon font, or a few letters | The font must be installed on the PC running Knob Hub. Segoe Fluent Icons comes with Windows 11 (on Windows 10 it may be missing), so a glyph from it is fine; for anything else prefer a path or a PNG. Character codes: [Segoe Fluent Icons](https://learn.microsoft.com/windows/apps/design/style/segoe-fluent-icons-font) |
| `KnobIcon.Path(data)` | Simple vector shapes | Exact on every PC. Copy the `d` attribute of a single-colour SVG icon (Material Symbols, Fluent UI System Icons, Lucide filled icons...), checking the icon's licence |
| `KnobIcon.Image(pngBytes)` | Logos and detailed shapes | Draw it white (any colour) on a transparent background. Square, 64 x 64 or bigger (128 x 128 is plenty) |

Icons are fitted to a square (keeping their proportions) and centred. Any empty space you leave round the shape
stays, so crop it tightly.

The app's own icon on the Home ring is just a name too: put one of your icon names (or a built-in one) in
`app.json`'s `icon`.

In C# source, write icon characters as `"\uE916"`. Some editors and tools turn escapes like that into the raw
character, which then looks like an empty box in the source; that still works, but `char.ConvertFromUtf32(0xE916)`
can't be mangled.

## Icons from PNG files

Ship PNGs inside your DLL as embedded resources: Knob Hub loads apps into memory, so there's no folder to read files
from at a known place. This is what the AudioDesk app does.

In the `.csproj`, with the PNGs in an `Icons` folder:

```xml
<ItemGroup>
  <EmbeddedResource Include="Icons\*.png" LogicalName="Icons.%(Filename).png" />
</ItemGroup>
```

In the app:

```csharp
public override IReadOnlyDictionary<string, KnobIcon> Icons { get; } = new Dictionary<string, KnobIcon>
{
    ["myapp.logo"] = KnobIcon.Image(Resource("logo")),  // Icons\logo.png
};

private static byte[] Resource(string name)
{
    using var stream = typeof(MyApp).Assembly.GetManifestResourceStream($"Icons.{name}.png")
                       ?? throw new InvalidOperationException($"The {name} icon is missing.");
    using var bytes = new MemoryStream();
    stream.CopyTo(bytes);
    return bytes.ToArray();
}
```

## Pictures

Only the [media screen](Screens#media) takes real pictures: the album art (`Art`), and text drawn as a picture
(`TitleImage`, `ArtistImage`). A picture is a `KnobImage`:

| | |
|---|---|
| `KnobImage.FromBgra32(pixels, width, height, stride)` | A colour picture from 32-bit BGRA pixels (WPF's `Bgra32` or `Pbgra32`, or `System.Drawing`'s `Format32bppArgb`). Converted to RGB565, the knob screen's format |
| `KnobImage.FromAlpha(alpha, width, height)` | A shape the knob colours, one byte per pixel (for drawn text) |
| `KnobImage.None` | No picture: the media screen goes back to its music icon, or to the plain text |

**Size pictures for the knob.** Screens are designed for a 240 px knob and scaled up on bigger ones, but a picture is
sent pixel for pixel. Draw it at its design size times `Host.ScreenSize / 240.0`: album art is 80 x 80 at design size,
so 80 px on a 240 px knob, 120 px on a 360 px knob. (If you get it wrong, the knob scales it; it's just less sharp.)

```csharp
int size = (int)Math.Round(80 * Host.ScreenSize / 240.0);
byte[] bgra = ResizeTo(albumArt, size, size);           // your own resizing, e.g. with WPF or System.Drawing
Host.Update("now", new MediaScreen { /* ... */ Art = KnobImage.FromBgra32(bgra, size, size, size * 4) });
```

Pictures are the biggest messages Knob Hub sends to the knob. Send one only when it changes, not with every update.

## Text the knob can't draw

The knob's font has the Latin alphabet: ASCII, accented letters for most European languages (Latin-1 and Latin
Extended-A), and common punctuation such as curly quotes, dashes, `…`, `€` and `™`. Knob Hub turns other characters
into their nearest drawable form where there is one (`ǎ` becomes `a`, `ﬁ` becomes `fi`, full-width letters become
ASCII). Characters with no such form (Malayalam, Hindi, Japanese, Chinese, Arabic, emoji...) draw as boxes.

So:

- **Write your own texts (labels, hints, messages) in plain Latin text.**
- **For text from elsewhere** (song titles, names) that may be in any script, only the media screen can show it, as a
  picture: draw it yourself with Windows' fonts and send it as `TitleImage` or `ArtistImage`. Knob Hub's own Media app
  does this. Drawing with WPF needs `<UseWPF>true</UseWPF>` in your project. A WPF project leaves `System.IO` out of
  its implicit usings, so add `using System.IO;` to files that use `File`, `Path` or `MemoryStream`.

```csharp
using System.Globalization;
using System.Windows;
using System.Windows.Media;
using System.Windows.Media.Imaging;

// One line of text as an alpha picture. size: the knob font's size in pixels: 16 for the title, 12 for the
// artist, times Host.ScreenSize / 240.0. Up to 1000 px wide; longer text ends in "…".
static KnobImage DrawText(string text, double size)
{
    var typeface = new Typeface(new FontFamily("Segoe UI, Nirmala UI, Yu Gothic UI, Microsoft YaHei UI, Segoe UI Emoji"),
                                FontStyles.Normal, FontWeights.Normal, FontStretches.Normal);
    var formatted = new FormattedText(text, CultureInfo.CurrentUICulture, FlowDirection.LeftToRight, typeface, size,
                                      Brushes.White, 1.0) { MaxTextWidth = 1000, MaxLineCount = 1, Trimming = TextTrimming.CharacterEllipsis };
    int width = Math.Clamp((int)Math.Ceiling(formatted.WidthIncludingTrailingWhitespace), 1, 1000);
    int height = Math.Max(1, (int)Math.Ceiling(formatted.Height));
    var visual = new DrawingVisual();
    using (var dc = visual.RenderOpen()) dc.DrawText(formatted, new Point(0, 0));
    var bitmap = new RenderTargetBitmap(width, height, 96, 96, PixelFormats.Pbgra32);
    bitmap.Render(visual);
    var bgra = new byte[width * height * 4];
    bitmap.CopyPixels(bgra, width * 4, 0);
    var alpha = new byte[width * height];
    for (int i = 0; i < alpha.Length; i++) alpha[i] = bgra[i * 4 + 3];
    return KnobImage.FromAlpha(alpha, width, height);
}
```

WPF objects must be used on one thread. Knob Hub's UI thread is a WPF thread, so call this from `Open` or `Input`,
or from a background thread through `Application.Current.Dispatcher.Invoke(...)`.
