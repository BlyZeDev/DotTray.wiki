## DirectImage

A `DirectImage` is a decoded image. It is decoded once and can be shared by any number of items and menus.

```csharp
var settings = DirectImage.FromFile("Assets/settings.png");
var fromBytes = DirectImage.FromBytes(bytes);
var fromStream = DirectImage.FromStream(stream);     // read to the end, not disposed
var trayIcon = DirectImage.FromIconSource(source);   // the image of a DotTray IconSource

if (DirectImage.TryFromFile("Assets/optional.png", out var optional)) { /* ... */ }
```

Every format Windows can decode works: PNG, JPEG, BMP, GIF (the first frame), TIFF, ICO and more. Broken data throws an `InvalidDataException`.

`Dimensions` is the size in pixels, the largest size for images with several sizes.

## Sharp at every scale

Images with several sizes, like ICO files, are drawn with the size that fits the display scaling, so a 16 px icon slot shows the 16 px image at 100% and the 32 px image at 200%.

`FromIconSource(source, size)` goes further: it reads the `IconSource` again for every size it is drawn with. `size` (32 px by default) is the size it is read with first, which is also its `Dimensions`.

## IconItem

`IconItem` is a `MenuItem` with an image in front of its text:

```csharp
items.Add<IconItem>(item =>
{
    item.Text = "Settings";
    item.Icon = settings;
});
```

| Property | Description |
| --- | --- |
| `Icon` | The image, or `null` to only reserve its space |
| `IconSize` | The size of the square icon box in DIPs, or `null` for `PopupStyle.IconSize` (16) |
| `IconOptions` | How the image is drawn, see below |

The image is fitted into the icon box and keeps its aspect ratio. While the item is disabled it is drawn faded.

The icon column is shared by all items of a menu, so texts line up whether an item has an icon or not, and a `CheckItem` puts its check mark in the same column.

## ImageOptions

```csharp
item.IconOptions = ImageOptions.Default with
{
    Opacity = 0.8f,
    Tint = new SolidColorBrush(new Rgba(0, 120, 212, 160)),
    InterpolationMode = InterpolationMode.NearestNeighbor
};
```

| Property | Description |
| --- | --- |
| `Opacity` | From 0 (invisible) to 1 (opaque, default) |
| `InterpolationMode` | How the image is scaled. `HighQualityCubic` by default, `NearestNeighbor` for pixel art. |
| `Tint` | A brush drawn over the image within its shape, eg. to color a monochrome icon in the theme's text color |
| `SourceBounds` | The part of the image to draw, in image pixels, eg. one icon of a sprite sheet |

A tint that follows the theme:

```csharp
item.IconOptions = ImageOptions.Default with { Tint = handler.Style.ItemForeground };
```

Note that this takes the brush once. To follow theme changes, set it inside `AdaptToSystemTheme`, see [Styling and Themes](Direct-Styling-and-Themes#your-own-colors-per-theme).

## Drawing images yourself

In custom items, `DrawingContext.DrawImage(image, bounds, options)` draws an image into any rectangle. It doesn't keep the aspect ratio, use `image.Dimensions` to compute fitting bounds. See [Drawing Reference](Direct-Drawing-Reference#images).
