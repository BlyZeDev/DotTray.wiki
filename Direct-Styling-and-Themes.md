A `PopupStyle` describes how a menu and its items look. A new style looks like a Windows 11 menu in the current Windows theme. Styles can be shared by several menus and changed from any thread, open menus update right away.

## The handler's style

`handler.Style` is the base style of all menus of a handler. It follows the Windows theme, so the menus switch when the user switches between light, dark and high contrast. Change what you like:

```csharp
var style = handler.Style;

style.CornerStyle = PopupCornerStyle.Round;
style.ItemCornerRadius = 6f;
style.ItemBackgroundHover = new SolidColorBrush(Rgba.FromHex("#0078D4"));
style.ItemForegroundHover = SolidColorBrush.White;
```

Values you set yourself are kept when the theme changes. Everything else keeps following the theme.

## Following the Windows theme

| Member | Description |
| --- | --- |
| `AdaptToSystemTheme(configure)` | Applies the current theme now and again whenever Windows switches between light, dark and high contrast or changes the menu font |
| `StopAdaptingToSystemTheme()` | Keeps the current values |
| `IsAdaptingToSystemTheme` | Whether the style follows the theme |
| `ApplyTheme(theme)` | Applies the colors, shadow and font of `Light`, `Dark` or `HighContrast` once. Replaces every value that depends on the theme, also those you set before. Sizes, corners and animations are kept. |
| `PopupStyle.CurrentSystemTheme` | The current Windows theme |
| `Clone()` | A copy that doesn't follow the theme |

A new `PopupStyle` starts in the current theme but doesn't follow later changes until you call `AdaptToSystemTheme`. `handler.Style` does from the start.

### Your own colors per theme

Values set in the `configure` callback follow the theme instead of being kept, so this is where colors per theme go:

```csharp
handler.Style.AdaptToSystemTheme((style, theme) =>
{
    if (theme == SystemTheme.HighContrast) return; // keep the user's high contrast colors

    style.ItemBackgroundHover = new SolidColorBrush(theme == SystemTheme.Dark ? Rgba.FromHex("#005A9E") : Rgba.FromHex("#CCE4F7"));
});
```

The callback runs after each theme change, on any thread.

`SystemTheme.HighContrast` uses the colors of the active high contrast scheme and no shadow. Leave it alone unless you have a good reason, people rely on those colors.

## Style inheritance

Every `PopupMenu` has a `Style` property:

- `null` (the default) uses the style of the parent menu. The root menu's parent is `handler.Style`.
- A style of its own applies to that menu and to its submenus that have no style.

```csharp
var danger = items.Add<MenuItem>(item => item.Text = "Danger zone");
danger.Submenu.Style = new PopupStyle
{
    Background = new SolidColorBrush(Rgba.FromHex("#3B0D0D")),
    ItemForeground = SolidColorBrush.White,
    ItemForegroundHover = SolidColorBrush.White,
    Shadow = PopupShadow.None
};
```

On top of that, every `MenuItem` can override its brushes and `TextInfo`, see [Menus and Items](Direct-Menus-and-Items#menuitem).

## Properties

Sizes are in DIPs (pixels at 100% display scaling). Properties marked *theme* are replaced by the theme.

### Window

| Property | Default | Description |
| --- | --- | --- |
| `Background` | *theme* | The background brush |
| `BorderBrush` | *theme* | The brush of the border |
| `BorderThickness` | `1` | The border thickness, `0` for none |
| `CornerStyle` | `System` | `System` (rounded on Windows 11, square before), `Square`, `Round` or `RoundSmall` |
| `Padding` | `4` | The space between the edge and the items |
| `Shadow` | *theme* | A `PopupShadow`, or `PopupShadow.None` |
| `ShowAnimation` | `SystemMenuAnimation.Instance` | The animation when a window opens, see [Animations](Direct-Animations) |
| `HideAnimation` | `NoAnimation.Instance` | The animation when the popup closes |
| `FlowDirection` | The layout of the process | `LeftToRight` or `RightToLeft`, which mirrors the menu |

### Items

| Property | Default | Description |
| --- | --- | --- |
| `TextInfo` | *theme* | The font, the Windows menu font by default, see [Text and Fonts](Direct-Text-and-Fonts) |
| `ItemBackground`, `ItemForeground` | *theme* | The brushes of items |
| `ItemBackgroundHover`, `ItemForegroundHover` | *theme* | The brushes of the focused item |
| `ItemBackgroundDisabled`, `ItemForegroundDisabled` | *theme* | The brushes of disabled items |
| `ItemSecondaryForeground` | *theme* | Secondary text like `ShortcutText` |
| `ItemCornerRadius` | `4` | The corner radius of the item background, `0` for square |
| `ItemHorizontalPadding` | `12` | The space left and right of the content |
| `ItemVerticalPadding` | `7` | The space above and below the content |
| `IconSize` | `16` | The size of icons and the width of the column for icons and check marks |
| `ColumnSpacing` | `12` | The space between that column and the text, twice as wide before `ShortcutText` |

### Separators

| Property | Default | Description |
| --- | --- | --- |
| `SeparatorBrush` | *theme* | The brush of the line |
| `SeparatorThickness` | `1` | The thickness of the line |
| `SeparatorSpacing` | `4` | The space above and below the line |

## Shadows

```csharp
style.Shadow = new PopupShadow(new Rgba(0, 0, 0, 90), blurRadius: 24f, offset: new PosF(0f, 6f));
style.Shadow = PopupShadow.None;
```

The shadow is drawn outside of the menu and follows its corners. A click on the shadow counts as a click outside of the menu.

## Right-to-left

`FlowDirection.RightToLeft` mirrors the whole menu: the icon column moves to the right, submenus open to the left and Left and Right are swapped for keyboard navigation. It defaults to the layout of your process, so apps that set a right-to-left layout get it automatically.

```csharp
style.FlowDirection = FlowDirection.RightToLeft;
```

Custom items support both directions with `context.Mirror`, see [Custom Items](Direct-Custom-Items#right-to-left).
