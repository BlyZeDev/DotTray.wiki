## Colors

`Rgba` is a color with alpha. Every component is a `byte`, 255 is opaque.

```csharp
var accent = new Rgba(0, 120, 212);         // opaque
var glass = new Rgba(255, 255, 255, 40);    // mostly transparent
var fromHex = Rgba.FromHex("#0078D4");      // RRGGBB or RRGGBBAA, the # is optional
var faded = accent with { A = 128 };
```

Presets: `Rgba.Transparent`, `Black`, `White`, `Red`, `Green`, `Blue`.

### Color helpers

These are available on every `Rgba`. Amounts and opacities are clamped to 0 to 1, colors are mixed in sRGB like in CSS.

| Member | Description |
| --- | --- |
| `Lighten(amount)`, `Darken(amount)` | Mix with white or black |
| `Lerp(target, amount)` | Mix with another color |
| `WithOpacity(opacity)` | Multiply the alpha |
| `Invert()`, `Grayscale()` | |
| `Luminance` | The relative luminance as defined by WCAG, 0 to 1 |
| `IsDark` | Whether white text is more readable on this color than black |
| `ContrastColor()` | White or black, whichever is more readable on this color |
| `ToHex()` | `#RRGGBB`, or `#RRGGBBAA` if not opaque |
| `Rgba.Random(includeAlpha)` | A random color |

```csharp
var hover = accent.Lighten(0.2f);
var text = accent.ContrastColor();
```

## Brushes

Everything that is painted takes an `IDirectBrush`:

| Brush | Description |
| --- | --- |
| `SolidColorBrush` | One color. Presets: `SolidColorBrush.Transparent`, `Black`, `White`, `Red`, `Green`, `Blue`. |
| `LinearGradientBrush` | A gradient along a line |
| `RadialGradientBrush` | A gradient from a center outwards |

Brushes are immutable descriptions and can be shared freely. A brush is created for the area it paints, so one gradient fits every item it is used on.

```csharp
style.ItemBackgroundHover = new SolidColorBrush(Rgba.FromHex("#0078D4"));
```

### Linear gradients

```csharp
var vertical = LinearGradientBrush.Vertical(Rgba.FromHex("#FFC83C"), Rgba.FromHex("#DC285A"));
var horizontal = LinearGradientBrush.Horizontal(Rgba.Red, Rgba.Blue);

var diagonal = LinearGradientBrush.FromAngle(
[
    new GradientStop(Rgba.Red, 0f),
    new GradientStop(Rgba.Green, 0.5f),
    new GradientStop(Rgba.Blue, 1f)
], degrees: 45f);
```

`FromAngle` works like CSS: 0° runs from bottom to top, 90° from left to right, 180° from top to bottom.

The constructor takes the stops, a start and an end point and how the gradient continues outside of them. The points are relative to the painted area, from `(0, 0)` at the top left to `(1, 1)` at the bottom right:

```csharp
GradientStop[] stops = [new GradientStop(Rgba.Red, 0f), new GradientStop(Rgba.Blue, 1f)];

var stripes = new LinearGradientBrush(stops, start: new PosF(0f, 0f), end: new PosF(0.2f, 0.2f), GradientExtendMode.Mirror);
```

| `GradientExtendMode` | Outside of the stops |
| --- | --- |
| `Clamp` | Extends the first and last color (default) |
| `Wrap` | Repeats the gradient |
| `Mirror` | Repeats the gradient mirrored |

A `GradientStop` has a `Color` and an `Offset` from 0 to 1.

### Radial gradients

```csharp
var glow = new RadialGradientBrush(stops);  // from the middle to the edges

var spotlight = new RadialGradientBrush(
    stops,
    center: new PosF(0.5f, 0.5f),        // relative to the painted area
    radius: new PosF(0.5f, 0.5f),        // relative to its width and height
    originOffset: new PosF(0.25f, -0.25f)); // moves the origin of the gradient
```

## Your own brushes

`IDirectBrush` has one method that creates the real Direct2D brush for an area. Implement it for brushes the built-in ones can't describe, with your own Direct2D interop:

```csharp
public sealed class MyBrush : IDirectBrush
{
    public DirectBrush Create(DirectBrushContext context, RectF bounds)
    {
        nint nativeBrush = CreateMyNativeBrush(context.NativeContext, bounds); // an ID2D1Brush*
        return DirectBrush.FromNative(nativeBrush);
    }

    public bool Equals(IDirectBrush? other) => ReferenceEquals(this, other);
}
```

- `context.NativeContext` is the `ID2D1DeviceContext*` the brush is used with. It is borrowed: don't release it or keep it.
- `DirectBrush.FromNative` takes over one reference of the native brush and releases it when the brush is disposed after drawing.
- `bounds` is the painted area in DIPs.
- Implement `Equals` properly: menus only redraw when a brush changes, and equal brushes count as unchanged.
