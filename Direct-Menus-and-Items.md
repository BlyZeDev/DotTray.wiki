## Adding items

Items are created by the collection they go into. `Add<TItem>` creates the item, passes it to your callback to set it up, adds it and returns it:

```csharp
var items = handler.Menu.Items;

var status = items.Add<MenuItem>(item =>
{
    item.Text = "Status: Idle";
    item.IsDisabled = true;
});

// later, from any thread
status.Text = "Status: Working...";
```

`MenuItemCollection` is thread-safe and can be changed while the menu is open. The open window lays itself out again.

| Member | Description |
| --- | --- |
| `Add<TItem>(configure)` | Creates an item and adds it to the end |
| `Insert<TItem>(index, configure)` | Creates an item and inserts it |
| `Move(oldIndex, newIndex)` | Moves an item |
| `Remove(item)`, `RemoveAt(index)`, `RemoveAll(predicate)`, `Clear()` | Remove items |
| `Count`, `IsEmpty`, indexer, `IndexOf(item)` | Read the collection |
| `GetAs<TItem>(index)` | The item at `index` as `TItem` |

An empty menu shows no window.

## Built-in items

| Item | Description |
| --- | --- |
| `MenuItem` | Text with an optional shortcut hint, access key and submenu |
| `IconItem` | A `MenuItem` with an image in front of the text, see [Images](Direct-Images) |
| `CheckItem` | A `MenuItem` with a check mark that toggles on activation |
| `RadioItem` | A `CheckItem` of which only one per `RadioItemGroup` is checked |
| `SeparatorItem` | A horizontal line |

Icons, check marks and radio dots share one column at the start of the items, so all texts of a menu line up whether an item has an indicator or not.

### MenuItem

| Property | Description |
| --- | --- |
| `Text` | The text |
| `ShortcutText` | A hint like `Ctrl+S` at the end of the item. Only shown, the shortcut itself is up to your app. Hidden while the item has a submenu. |
| `AccessKey` | The key that activates the item while the menu is open, eg. `'S'`. Its first occurrence in `Text` is underlined while access keys are shown. It also works if the text doesn't contain it. |
| `IsDisabled` | A disabled item is drawn grayed out, can't be focused or activated and doesn't open its submenu |
| `Interacted` | Called for every interaction, see [Interaction](Direct-Interaction) |
| `Submenu` | The submenu, see below |
| `TextInfo` | The font of this item, or `null` for the menu's, see [Text and Fonts](Direct-Text-and-Fonts) |
| `Background`, `Foreground` and their `Hover` and `Disabled` variants | Brushes of this item, or `null` for the menu's, see [Brushes and Colors](Direct-Brushes-and-Colors) |

```csharp
items.Add<MenuItem>(item =>
{
    item.Text = "Delete";
    item.ShortcutText = "Del";
    item.Foreground = new SolidColorBrush(Rgba.FromHex("#C42B1C"));
    item.ForegroundHover = item.Foreground;
});
```

### CheckItem

```csharp
items.Add<CheckItem>(item =>
{
    item.Text = "Start with Windows";
    item.IsChecked = settings.AutoStart;
    item.Interacted = interaction => interaction.OnActivated(_ => settings.AutoStart = item.IsChecked);
});
```

`IsChecked` is toggled before `OnActivated` runs.

### RadioItem

Radio items belong to a `RadioItemGroup`. Checking one unchecks the others. A group can span several menus.

```csharp
var quality = new RadioItemGroup();
quality.SelectionChanged += selected => Console.WriteLine($"Quality: {selected?.Text ?? "none"}");

foreach (var name in (string[])["Low", "Medium", "High"])
{
    items.Add<RadioItem>(item =>
    {
        item.Text = name;
        item.Group = quality;
        item.IsChecked = name == "Medium";
    });
}
```

| Member | Description |
| --- | --- |
| `RadioItem.Group` | The group. Setting it removes the item from its previous group. |
| `RadioItemGroup.SelectedItem` | The checked item, or `null` |
| `RadioItemGroup.Items` | A snapshot of the items |
| `RadioItemGroup.Add(item)`, `Remove(item)` | The same as setting `Group` |
| `RadioItemGroup.ClearSelection()` | Unchecks the checked item |
| `RadioItemGroup.SelectionChanged` | Raised with the checked item or `null`, on the thread that changed the selection |

Activating the checked item does nothing, use `ClearSelection` to uncheck it.

### SeparatorItem

```csharp
items.Add<SeparatorItem>();
items.Add<SeparatorItem>(separator =>
{
    separator.Thickness = 2;    // DIPs, at least 1
    separator.Spacing = 8;      // above and below
    separator.Brush = LinearGradientBrush.Horizontal(Rgba.Red, Rgba.Blue);
    separator.IsRounded = false;
});
```

Unset values come from the menu's style.

## Submenus

Every `MenuItem` has a `Submenu`. It opens when the item has items:

```csharp
var more = items.Add<MenuItem>(item => item.Text = "More");
more.Submenu.Items.Add<MenuItem>(item => item.Text = "About");
more.Submenu.Items.Add<MenuItem>(item => item.Text = "Help");
```

A submenu opens when its item is hovered or activated or the right arrow key is pressed. An empty submenu shows no arrow and doesn't open, so the item behaves like a normal item.

`SetSubmenu<TMenu>(configure)` replaces the submenu with a menu of your own type, see [Custom Items](Direct-Custom-Items#custom-menus). A menu can only belong to one item or handler.

## Building menus on opening

`PopupMenu.Opening` is raised whenever a menu is about to open, `Closed` exactly once afterwards. Opening is the place to create or refresh items, for example a list of recent files:

```csharp
var recent = items.Add<MenuItem>(item => item.Text = "Recent files");

handler.Menu.Opening += _ =>
{
    recent.Submenu.Items.Clear();

    foreach (var file in RecentFiles.Load())
    {
        recent.Submenu.Items.Add<MenuItem>(item =>
        {
            item.Text = Path.GetFileName(file);
            item.Interacted = interaction => interaction.OnActivated(_ => Open(file));
        });
    }
};
```

Fill submenus in the `Opening` of their parent, like above. Submenus are measured together with their parent, so an item has to know whether its submenu is empty before the parent opens.

If the menu is still empty after `Opening`, no window is shown, but `Closed` is still raised. Both events run on the popup thread.

## Styles of a menu

Every menu has a `Style`. `null` uses the style of the parent menu, and the root menu falls back to `handler.Style`. See [Styling and Themes](Direct-Styling-and-Themes#style-inheritance).
