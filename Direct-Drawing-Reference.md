Custom items and menus are measured with a `MeasuringContext` and drawn with a `DrawingContext`. Both derive from `ContextBase`. See [Custom Items](Direct-Custom-Items) for how they are used.

All sizes and positions are in DIPs, one DIP is one pixel at 100% display scaling. A context is only valid during the call it was passed to and only on the popup thread.

## Primitives

| Type | Description |
| --- | --- |
| `Pos`, `PosF` | A point (`X`, `Y`) in `int` or `float` |
| `Dim`, `DimF` | A size (`Width`, `Height`) |
| `Rect`, `RectF` | A rectangle (`X`, `Y`, `Width`, `Height`) with `Left`, `Top`, `Right`, `Bottom`, `Position` and `Dimensions` |
| `Direction` | `Left`, `Up`, `Right`, `Down` |

The integer types convert to their float versions implicitly, and a DotTray `MousePosition` converts to `Pos`. All of them are records, so `rect with { Width = 10 }` works.

## ContextBase

Available while measuring and drawing:

| Member | Description |
| --- | --- |
| `Style` | The `PopupStyle` of the menu |
| `FlowDirection`, `IsRightToLeft` | The direction of the menu |
| `Scale` | The display scale of the monitor, 1 is 96 DPI. Rarely needed. |
| `MeasureText(text, textInfo)` | The size of a text as a `DimF` |
| `GetFontMetrics(textInfo)` | The `FontMetrics` of a font, see [Text](#text) |
| `GetShared(measure)` | The value of a `SharedMeasure` for this menu |
| `SnapToPixel(dips)`, `SnapToPixels(rect)` | Rounds to whole physical pixels, for crisp edges |
| `ToPixels(dips)` | Converts to physical pixels |
| `NativeContext` | The `ID2D1DeviceContext*` of the window, for your own Direct2D calls. Borrowed: don't release it or keep it. |

## DrawingContext

### Layout

| Member | Description |
| --- | --- |
| `ItemBounds` | The bounds of the item that is drawn, in window coordinates |
| `WindowSize` | The size of the window |
| `MnemonicsVisible` | Whether items underline their access key: once the keyboard is used in the menu, or always if Windows is set to always show them |
| `Mirror(rect)` | Mirrors a rectangle inside `ItemBounds` in right-to-left menus and returns it unchanged otherwise |
| `Clip(rect)` | Clips drawing to a rectangle until the returned `ClipScope` is disposed |

```csharp
using (context.Clip(new Rect(bounds.X, bounds.Y, bounds.Width / 2, bounds.Height)))
{
    context.FillEllipse(bounds, brush); // only the left half is drawn
}
```

Clips left open are removed after the item is drawn, so a forgotten `Dispose` can't break the next item.

### Shapes

Every method takes any `IDirectBrush`, see [Brushes and Colors](Direct-Brushes-and-Colors). Thicknesses are in DIPs.

| Method | |
| --- | --- |
| `FillRect(bounds, brush)`, `DrawRect(bounds, brush, thickness)` | Rectangles |
| `FillRoundedRect(bounds, radius, brush)`, `DrawRoundedRect(bounds, radius, brush, thickness)` | Rounded rectangles |
| `FillEllipse(bounds, brush)`, `DrawEllipse(bounds, brush, thickness)` | Ellipses fitted into `bounds` |
| `DrawLine(start, end, brush, thickness)` | A line |
| `DrawPolyline(points, brush, thickness)` | Connected lines |
| `DrawCheckmark(bounds, brush, thickness)` | A check mark. Looks best in bounds of about 4:3. A thickness of 0 picks one that fits. |
| `DrawChevron(bounds, brush, direction, thickness)` | An arrow head like the submenu arrow |

### Text

```csharp
context.DrawText(bounds, "Hello", textInfo, brush);
context.DrawText(bounds, "Save", textInfo, brush, underlineIndex: 0); // underlines the S
context.DrawText("Fills the item", textInfo, brush);                   // into ItemBounds
```

The text is centered vertically in `bounds` and aligned horizontally by `textInfo.Align`.

To place something on the same line as text, use the `FontMetrics`:

| Member | Description |
| --- | --- |
| `LineHeight`, `Baseline` | Always set |
| `Ascent`, `Descent`, `LineGap`, `CapHeight`, `XHeight`, `StrokeThickness`, `UnderlinePosition`, `StrikethroughPosition` | `null` if the font doesn't provide them. The `...OrEstimate` versions estimate them. |
| `BaselineIn(height)` | The distance from the top of a box of `height` to the baseline of a line centered in it |
| `CapCenterIn(height)`, `XCenterIn(height)` | The same for the center of capital or lowercase letters, eg. to center an icon on the text |

```csharp
var metrics = context.GetFontMetrics(textInfo);
var baseline = bounds.Y + metrics.BaselineIn(bounds.Height);
context.DrawLine(new PosF(bounds.Left, baseline), new PosF(bounds.Right, baseline), SolidColorBrush.Red);
```

### Images

```csharp
context.DrawImage(image, bounds, ImageOptions.Default with { Opacity = 0.5f });
```

The image is stretched to `bounds`. To keep its aspect ratio, compute the bounds from `image.Dimensions`. See [Images](Direct-Images#imageoptions) for the options.
