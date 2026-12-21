Popups can be animated when they open and close. Animations run in the Windows compositor, not in your code: an animation describes the values once and the compositor plays them, so they stay smooth while the popup thread is busy.

Nothing is animated while the Windows animation effects are turned off (Settings > Accessibility > Visual effects).

## Choosing animations

```csharp
handler.Style.ShowAnimation = new Fade { Duration = TimeSpan.FromMilliseconds(150) };
handler.Style.HideAnimation = new Fade { Duration = TimeSpan.FromMilliseconds(100) };
```

| Property | Default | Description |
| --- | --- | --- |
| `PopupStyle.ShowAnimation` | `SystemMenuAnimation.Instance` | Played whenever a window opens, the root menu and every submenu |
| `PopupStyle.HideAnimation` | `NoAnimation.Instance` | Played when the whole popup closes. Submenus close at once, like native submenus. |

Changes apply from the next opening.

## Built-in animations

| Animation | Description |
| --- | --- |
| `SystemMenuAnimation.Instance` | Like native menus: fades in or slides out depending on the menu animation setting of Windows. Closing isn't animated. |
| `NoAnimation.Instance` | None, eg. to turn off an inherited one |
| `Fade` | Fades in when opening and out when closing |
| `Slide` | Slides out of its anchor when opening and back when closing |

```csharp
style.ShowAnimation = new Slide
{
    Duration = TimeSpan.FromMilliseconds(200),
    Easing = Easing.EaseOut,
    Distance = 24f,  // DIPs, null slides the full size of the menu
    Reveal = true    // hides the part behind the anchor edge, like native menus
};
```

`Fade` and `Slide` take a required `Duration` and an optional `Easing`, `Easing.Linear` by default. A root menu slides up or down from the cursor, a submenu left or right from its item.

## Easing

| Easing | |
| --- | --- |
| `Easing.Linear` | Constant speed |
| `Easing.EaseIn` | Starts slow and speeds up |
| `Easing.EaseOut` | Starts fast and slows down, like opening menus |
| `Easing.EaseInOut` | Slow, fast, slow |
| `Easing.CubicBezier(x1, y1, x2, y2)` | Like the CSS `cubic-bezier()` function |
| `Easing.Custom(function)` | Any function that maps the time progress from 0 to 1 to the value progress |

```csharp
var overshoot = Easing.CubicBezier(0.68f, -0.55f, 0.27f, 1.55f);
var steps = Easing.Custom(t => MathF.Floor(t * 4f) / 4f);
```

The compositor only knows cubic curves, so every easing except `Linear` is sampled into cubic segments when the animation starts. A custom function is called a few dozen times per animation, never per frame. `Evaluate(progress)` returns the value of an easing.

## Custom animations

Implement `IAnimation`. Its `Apply` method describes the animation with the tracks of a `PopupAnimationContext`. It is called on the popup thread whenever a window opens or closes.

A zoom from the cursor:

```csharp
public sealed class Zoom : IAnimation
{
    public TimeSpan Duration { get; init; } = TimeSpan.FromMilliseconds(180);

    public void Apply(PopupAnimationContext context)
    {
        var opening = context.Phase is PopupAnimationPhase.Open;
        var (from, to) = opening ? (0.9f, 1f) : (1f, 0.9f);

        context.ScaleOrigin = context.AnchorPoint;
        context.ScaleX.Animate(from, to, Duration, Easing.EaseOut);
        context.ScaleY.Animate(from, to, Duration, Easing.EaseOut);
        context.Opacity.Animate(opening ? 0f : 1f, opening ? 1f : 0f, Duration);
    }
}
```

### The context

| Member | Description |
| --- | --- |
| `Phase` | `Open` or `Close` |
| `IsSubmenu` | Whether the window is a submenu |
| `Size` | The size of the menu |
| `Direction` | Where the menu extends from its anchor: `Up` or `Down` for the root menu, `Left` or `Right` for a submenu |
| `AnchorPoint` | The point of the menu closest to its anchor: the cursor for the root menu, the item for a submenu |
| `Opacity` | Track, 1 by default |
| `OffsetX`, `OffsetY` | Tracks, 0 by default |
| `ScaleX`, `ScaleY` | Tracks, 1 by default, around `ScaleOrigin` |
| `ClipLeft`, `ClipTop`, `ClipRight`, `ClipBottom` | Tracks for the edges of the visible area, not clipped by default. The clip doesn't move with the offset, so both together reveal the window like a native sliding menu. |
| `ScaleOrigin` | The point the scale tracks scale around, `AnchorPoint` by default |

Positions and sizes are in DIPs, relative to the top left corner of the menu without its shadow. The values are relative to where the window really is: an offset of 0 and a scale of 1 is the final state. After opening every value goes back to its default, so a track only has to describe the way there.

### Tracks

| Method | Description |
| --- | --- |
| `Animate(from, to, duration, easing, delay)` | Animates the value. It stays at `from` during `delay` and at `to` afterwards. |
| `Set(value)` | Sets the value without animating it |
| `Clear()` | Removes the animation, the value stays at its default |

A track holds one animation, animating it again replaces the previous one. A wipe from the top left:

```csharp
public void Apply(PopupAnimationContext context)
{
    if (context.Phase is not PopupAnimationPhase.Open) return;

    var duration = TimeSpan.FromMilliseconds(250);

    context.ClipRight.Animate(0f, context.Size.Width, duration, Easing.EaseOut);
    context.ClipBottom.Animate(0f, context.Size.Height, duration, Easing.EaseOut, delay: TimeSpan.FromMilliseconds(40));
}
```
