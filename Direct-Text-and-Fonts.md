## TextInfo

`TextInfo` describes how text is rendered. It is an immutable record, so change it with `with`:

```csharp
var bold = TextInfo.Default with { Weight = FontWeight.Bold };
var big = handler.Style.TextInfo with { Size = 16f };
```

| Property | Description |
| --- | --- |
| `Font` | A `SystemFont` or `UserFont` |
| `Size` | The size in DIPs, clamped to 1 to 1000 |
| `Weight` | `FontWeight.Normal` by default |
| `Style` | `Normal`, `Oblique` or `Italic` |
| `Stretch` | From `UltraCondensed` to `UltraExpanded` |
| `Align` | `Start`, `End` or `Center`. Start is left, or right in right-to-left menus. |
| `Language` | A `LanguageTag` for formatting and glyph selection, the UI language by default |

`TextInfo.Default` is the Windows menu font at startup. The themed `PopupStyle.TextInfo` follows the menu font when Windows changes it, so prefer deriving from the style's `TextInfo` when you want to stay close to it.

## Where text styles go

```csharp
handler.Style.TextInfo = handler.Style.TextInfo with { Size = 14f };  // all menus of the handler
menu.Style = new PopupStyle { TextInfo = TextInfo.Default with { Style = FontStyle.Italic } }; // one menu
item.TextInfo = TextInfo.Default with { Weight = FontWeight.SemiBold };  // one item
```

A header item, bold and not clickable:

```csharp
items.Add<MenuItem>(item =>
{
    item.Text = "Connections";
    item.IsDisabled = true;
    item.TextInfo = TextInfo.Default with { Weight = FontWeight.Bold };
});
```

## Fonts

### Installed fonts

```csharp
var consolas = new SystemFont("Consolas");  // throws FontNotFoundException if it isn't installed

if (SystemFont.TryCreate("Cascadia Code", out var cascadia))
{
    item.TextInfo = TextInfo.Default with { Font = cascadia };
}

bool installed = SystemFont.IsInstalled("Segoe UI Variable");
var ui = SystemFont.Default;  // Segoe UI, or Arial if it isn't installed
```

### Fonts from files

`UserFont` loads a font that isn't installed, for example one shipped with your app. Pass all files of one family, eg. regular and bold:

```csharp
var inter = new UserFont("Fonts/Inter-Regular.ttf", "Fonts/Inter-Bold.ttf");
var label = TextInfo.Default with { Font = inter, Weight = FontWeight.Bold };

if (UserFont.TryCreate("Fonts/Brand.otf", out var brand)) { /* ... */ }
bool valid = UserFont.IsValid("Fonts/Brand.otf");
```

## Weights

`FontWeight` has the usual named weights, from `Thin` (100) over `Normal` (400) and `SemiBold` (600) to `UltraBlack` (950), or any value from 1 to 999:

```csharp
var weight = new FontWeight(550);
int value = FontWeight.Bold; // 700
```

## Languages

The language decides things like which glyphs are used for characters shared between languages:

```csharp
var japanese = TextInfo.Default with { Language = new LanguageTag("ja-JP") };
```

`new LanguageTag()` is the current UI language, `default(LanguageTag)` the invariant one. An invalid tag throws an `ArgumentException`.

## Measuring text and font metrics

In [custom items](Direct-Custom-Items), the measuring and drawing contexts measure text and read the metrics of a font:

```csharp
DimF size = context.MeasureText("Hello", textInfo);
FontMetrics metrics = context.GetFontMetrics(textInfo);
```

`FontMetrics` has the `LineHeight`, `Baseline`, `CapHeight`, `XHeight` and more, in DIPs. Values a font doesn't provide are `null`, and the `...OrEstimate` properties estimate them. `BaselineIn(height)` and `CapCenterIn(height)` help to center things on a line of text, see [Drawing Reference](Direct-Drawing-Reference#text).
