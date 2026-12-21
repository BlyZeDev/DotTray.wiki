Every built-in item is a class you can derive from, and every part of it can be replaced. Pick the level that fits:

| I want... | Derive from |
| --- | --- |
| A normal item with something extra, like a badge or a second line | `MenuItem`, override `MeasureContent` and `DrawContent` |
| A different check mark or radio dot | `CheckItem` or `RadioItem`, override the indicator methods |
| Something that isn't a text item, like a slider or a status panel | `MenuItemBase`, implement `Measure` and `Draw` |
| A different menu background or border | `PopupMenu`, override `DrawBackground` or `DrawBorder` |

Add your items like the built-in ones, they need a parameterless constructor:

```csharp
items.Add<BadgeItem>(item =>
{
    item.Text = "Inbox";
    item.Count = 3;
});
```

## Rules

- Everything is in DIPs, one DIP is one pixel at 100% display scaling. `context.Scale` is the display scale if you need it.
- Measuring and drawing run on the popup thread. A context is only valid during the call it was passed to. Using it later or on another thread throws an `InvalidOperationException`.
- `Measure` returns the size the item needs. All items of a menu get the width of the widest one.
- Call `Update()` when the size can change, eg. a new text. Call the much cheaper `Invalidate()` when only the look changes, eg. a color. Both can be called from any thread.

```csharp
public int Count
{
    get;
    set
    {
        if (field == value) return;

        field = value;
        Update(); // the badge may get wider
    }
}
```

## Extending MenuItem

`MenuItem` lays out three columns: the leading column for icons and check marks, the content and the trailing column for `ShortcutText` or the submenu arrow. Override the parts you need:

| Method | Default |
| --- | --- |
| `MeasureContent(context)`, `DrawContent(context, bounds)` | The `Text`, with the access key underlined while shown |
| `MeasureLeadingColumn(context)`, `DrawLeadingColumn(context, bounds)` | Nothing. `CheckItem` and `IconItem` draw their indicator here. |
| `DrawBackground(context, bounds)` | A rounded rectangle with the current background brush |
| `OnInteraction(interaction)` | Nothing. Runs before `Interacted` and not while the item is disabled. |
| `CanOpenSubmenu` | `true` while the item is enabled |

Helpers for the current state: `IsFocused`, `GetCurrentBackground(style)`, `GetCurrentForeground(style)` and `GetTextInfo(style)`, which respect the item's own brushes and `TextInfo`.

### Example: a badge

A count in a red pill at the end of the item. A shared measure makes the badges of all items equally wide, so they line up:

```csharp
public sealed class BadgeItem : MenuItem
{
    private const int BadgePadding = 6;

    private static readonly SharedMeasure<int> BadgeWidth = SharedMeasure.Max<BadgeItem>(static (item, context) => item.MeasureBadge(context));

    public int Count
    {
        get;
        set
        {
            if (field == value) return;

            field = value;
            Update();
        }
    }

    protected override Dim MeasureContent(MeasuringContext context)
    {
        var text = base.MeasureContent(context);
        return new Dim(text.Width + context.Style.ColumnSpacing + context.GetShared(BadgeWidth), text.Height);
    }

    protected override void DrawContent(DrawingContext context, Rect bounds)
    {
        var badgeWidth = context.GetShared(BadgeWidth);
        var ltr = context.Mirror(bounds); // lay out left to right, mirror every rectangle on the way out

        var textBounds = new Rect(ltr.X, ltr.Y, Math.Max(0, ltr.Width - badgeWidth - context.Style.ColumnSpacing), ltr.Height);
        base.DrawContent(context, context.Mirror(textBounds));

        var info = BadgeInfo(context);
        var height = context.GetFontMetrics(info).LineHeight + 2f;
        var badge = context.Mirror(new RectF(ltr.Right - badgeWidth, ltr.Y + (ltr.Height - height) / 2f, badgeWidth, height));

        context.FillRoundedRect(badge, badge.Height / 2f, SolidColorBrush.Red);
        context.DrawText(badge, Count.ToString(), info with { Align = TextAlign.Center }, SolidColorBrush.White);
    }

    private int MeasureBadge(MeasuringContext context) => (int)MathF.Ceiling(context.MeasureText(Count.ToString(), BadgeInfo(context)).Width) + BadgePadding * 2;

    private TextInfo BadgeInfo(ContextBase context)
    {
        var info = GetTextInfo(context.Style);
        return info with { Size = info.Size * 0.8f };
    }
}
```

## Extending CheckItem

`CheckItem` draws its indicator in a box as tall as the capital letters, centered in the leading column. Override `DrawCheckedIndicator` and `DrawUncheckedIndicator` for another look:

```csharp
public sealed class DotToggleItem : CheckItem
{
    protected override void DrawCheckedIndicator(DrawingContext context, RectF box)
        => context.FillEllipse(box, GetCurrentForeground(context.Style));

    protected override void DrawUncheckedIndicator(DrawingContext context, RectF box)
        => context.DrawEllipse(box, GetCurrentForeground(context.Style), 1.5f);
}
```

`ShouldToggle(interaction)` decides which interactions toggle `IsChecked`, every `Activated` by default. Return `false` to set `IsChecked` yourself, eg. after asking for confirmation.

## Items from scratch

Derive from `MenuItemBase` for items that aren't text items. Implement `Measure` and `Draw`, and optionally `Prepare` and `Cleanup`:

| Member | Description |
| --- | --- |
| `Measure(context)` | Returns the size the item needs |
| `Draw(context)` | Draws the item into `context.ItemBounds` |
| `Prepare()` | Called when the item becomes part of an open menu, before it is measured. Items are reused whenever the menu opens, so reset state here. |
| `Cleanup()` | Called once after each `Prepare`, when the menu closes or the item is removed |

On its own such an item is only drawn: the pointer and keyboard ignore it, like a header or a picture. Implement interfaces to make it interactive:

| Interface | Makes the item... |
| --- | --- |
| `IInteractive` | focusable, with `OnInteraction(interaction)` for every interaction |
| `IMnemonicHost` | activatable with its `AccessKey` |
| `ISubmenuHost` | open its `Submenu`. Create the submenu in the item and don't replace it while the item is in a collection. `CanOpenSubmenu` decides whether it opens right now. |

### Interactive items

A slider that reacts to dragging, the mouse wheel and the arrow keys, and keeps the menu open:

```csharp
public sealed class SliderItem : MenuItemBase, IInteractive
{
    private const int Margin = 12;

    private bool focused;
    private int trackWidth = 1;

    public Action<int>? ValueChanged { get; set; }

    public int Value
    {
        get;
        set
        {
            value = Math.Clamp(value, 0, 100);
            if (field == value) return;

            field = value;
            Invalidate();
            ValueChanged?.Invoke(value);
        }
    } = 50;

    void IInteractive.OnInteraction(ItemInteraction interaction)
    {
        switch (interaction)
        {
            case FocusGained: focused = true; Invalidate(); break;
            case FocusLost: focused = false; Invalidate(); break;

            case MouseDown { Button: MouseButtons.Left } down: SetFromPosition(down.Position.X); break;
            case MouseMoved moved when moved.Buttons.HasFlag(MouseButtons.Left): SetFromPosition(moved.Position.X); break;
            case MouseWheel wheel: Value += Math.Sign(wheel.Delta) * 5; wheel.Handled = true; break;

            case KeyDown { Key: Key.Left } left: Value -= 5; left.Handled = true; break;
            case KeyDown { Key: Key.Right } right: Value += 5; right.Handled = true; break;

            case Activating activating: activating.Handled = true; break; // a click doesn't close the menu
        }
    }

    protected override void Prepare() => focused = false;

    protected override Dim Measure(MeasuringContext context) => new Dim(200, 30);

    protected override void Draw(DrawingContext context)
    {
        var bounds = context.ItemBounds;
        var style = context.Style;
        trackWidth = Math.Max(1, bounds.Width - Margin * 2);

        if (focused) context.FillRoundedRect(bounds, style.ItemCornerRadius, style.ItemBackgroundHover);

        var track = new RectF(bounds.X + Margin, bounds.Y + (bounds.Height - 4) / 2f, trackWidth, 4);
        context.FillRoundedRect(track, 2f, style.SeparatorBrush);
        context.FillRoundedRect(track with { Width = track.Width * Value / 100f }, 2f, style.ItemForeground);
    }

    private void SetFromPosition(float x) => Value = (int)MathF.Round((x - Margin) * 100f / trackWidth);
}
```

The item handles Left and Right itself, so the keys don't navigate the menu while it has the focus. See [Interaction](Direct-Interaction) for every interaction and its default action.

## Shared measures

A `SharedMeasure<T>` is a value combined over all items of a menu, computed once per layout. Use it to line things up across items, like the badges above. Store it in a `static readonly` field and read it with `context.GetShared` while measuring and drawing:

```csharp
private static readonly SharedMeasure<int> BadgeWidth = SharedMeasure.Max<BadgeItem>(static (item, context) => item.MeasureBadge(context));
```

| Helper | Result |
| --- | --- |
| `SharedMeasure.Max<TItem>`, `Min<TItem>`, `Sum<TItem>` | Over the items of type `TItem`, 0 without them |
| `SharedMeasure.Count<TItem>(predicate)` | The number of matching items |
| `SharedMeasure.Any<TItem>`, `All<TItem>` | Whether any or all items match |
| `SharedMeasure.Create<TItem, T>(measure, combine, empty)` | Your own combination |

`MenuItem.LeadingColumn` is the width of the icon column. Items from scratch read it to line up with the texts of `MenuItem`s:

```csharp
var leading = context.GetShared(MenuItem.LeadingColumn);
var textStart = bounds.X + context.Style.ItemHorizontalPadding + (leading > 0 ? leading + context.Style.ColumnSpacing : 0);
```

## Custom menus

Derive from `PopupMenu` to change the background or the border of a menu:

```csharp
public sealed class AccentMenu : PopupMenu
{
    private static readonly SolidColorBrush Accent = new SolidColorBrush(Rgba.FromHex("#0078D4"));

    protected override void DrawBackground(DrawingContext context, Rect bounds)
    {
        base.DrawBackground(context, bounds);

        var x = context.IsRightToLeft ? bounds.Right - 4 : bounds.X;
        context.FillRect(new RectF(x, bounds.Y, 4, bounds.Height), Accent);
    }
}
```

Menus are created by what shows them, a menu created with `new` is never shown:

```csharp
var root = handler.UseMenu<AccentMenu>(menu => menu.Items.Add<MenuItem>(item => item.Text = "Hello"));
var sub = someItem.SetSubmenu<AccentMenu>();
```

`UseMenu` replaces an open popup of the old menu right away at the same position. `SetSubmenu` discards the previous submenu and its items.

| Member | Description |
| --- | --- |
| `DrawBackground(context, bounds)` | `PopupStyle.Background` by default |
| `DrawBorder(context, bounds)` | Drawn on top of the items. A line of `BorderBrush` and `BorderThickness` following the corners by default. |
| `Prepare()`, `Cleanup()` | Called when the window is created (after `Opening`) and destroyed (before `Closed`) |
| `Update()`, `Invalidate()` | Lay out and redraw, or only redraw, this menu's window from any thread |
| `ForceUpdate()` | Public. Lays out and redraws every open window of the popup, for changes the menu can't see. |

## Right-to-left

In a right-to-left menu the leading column is on the right and text is right aligned. The simplest way to support both directions in an item: lay out from left to right and pass every rectangle through `context.Mirror` before you draw, like the badge above. `Mirror` flips a rectangle inside `ItemBounds`, so in a menu's `DrawBackground` or `DrawBorder` check `context.IsRightToLeft` instead, like the accent stripe.

The bounds passed to `DrawLeadingColumn` and `DrawContent` of a `MenuItem` are already mirrored.

## More

- [Drawing Reference](Direct-Drawing-Reference): everything the contexts can measure and draw
- [Interaction](Direct-Interaction): the interactions an item receives
