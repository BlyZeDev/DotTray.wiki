Every item that can be focused gets one callback for everything that happens to it: the pointer entering, a click, a key press, the focus moving. `MenuItem.Interacted` receives these interactions on the popup thread.

## Reacting to clicks

Most items only care about being activated, by a left click, Enter, Space or the access key. `OnActivated` filters that:

```csharp
item.Interacted = interaction => interaction.OnActivated(_ => SaveDocument());
```

By default the menu closes first and your action runs afterwards, like a native menu sends its command after closing. Pass `keepOpen: true` to keep the menu open, for example for toggles:

```csharp
items.Add<CheckItem>(item =>
{
    item.Text = "Mute";
    item.Interacted = interaction => interaction.OnActivated(_ => audio.Muted = item.IsChecked, keepOpen: true);
});
```

| Shortcut | Description |
| --- | --- |
| `OnActivated(action, keepOpen)` | Calls `action` for an `Activated` interaction. A `CheckItem` is already toggled then. |
| `KeepOpen()` | Keeps the menu open when the item is activated |
| `On<TInteraction>(handler)` | Calls `handler` for interactions of that type |

Several shortcuts can be combined in one callback:

```csharp
item.Interacted = interaction =>
{
    interaction.KeepOpen();
    interaction.On<MouseWheel>(wheel => volume.Change(wheel.Delta / 120));
    interaction.OnActivated(_ => volume.ToggleMute());
};
```

## Interactions

All interactions derive from `ItemInteraction` and carry the `Modifiers` (Shift, Control, Alt, Windows) that were held down. Interactions with a default action have a `Handled` property to prevent it.

| Interaction | When | Setting `Handled` |
| --- | --- | --- |
| `FocusGained` | The focus is about to move to the item. `Source` is `Mouse`, `Keyboard` or `Mnemonic`. | Refuses the focus: keyboard navigation skips the item and it can't be activated |
| `FocusLost` | The focus moved away | |
| `MouseEntered` | The pointer entered the item. Opens the submenu after the system delay. | Keeps the submenu closed |
| `MouseExited` | The pointer left the item | |
| `MouseMoved` | The pointer moved inside the item | |
| `MouseDown` | A button was pressed. `Button` is the pressed button. | |
| `MouseUp` | A button was released. The left and right button raise `Activating` afterwards, like native tray menus. | Prevents `Activating` |
| `MouseWheel` | The wheel turned over the item. `Delta` is 120 per notch, `IsHorizontal` tells the direction. Scrolls a menu that is too tall for the screen. | Prevents scrolling |
| `KeyDown` | A key was pressed while the item has the focus. `Key` and `IsRepeat`. Navigates the menu, Enter and Space raise `Activating`. | Prevents the navigation |
| `KeyUp` | A key was released | |
| `Activating` | The item is about to be activated. `Source` is `Mouse`, `Enter`, `Space` or `Mnemonic`. Opens the submenu, otherwise closes the menu. | Keeps the menu open and the submenu closed, `Activated` follows right away |
| `Activated` | The item was activated, the place for its command. Not delivered if the activation opened the submenu. | |

Mouse interactions also have `Position` (relative to the item, in DIPs), `ScreenPosition` (in pixels) and `Buttons` (the buttons held down).

### The order of a click

1. `MouseDown`, then `MouseUp`
2. `Activating`
3. If `Activating` wasn't handled: the menu closes, `PopupMenu.Closed` is raised
4. `Activated`

With `Activating.Handled` set, `Activated` follows right after step 2 and the menu stays open.

## Examples

Count right clicks without closing the menu:

```csharp
var count = 0;
items.Add<MenuItem>(item =>
{
    item.Text = "Right click me: 0";
    item.Interacted = interaction =>
    {
        if (interaction is not MouseUp { Button: MouseButtons.Right } up) return;

        up.Handled = true;
        item.Text = $"Right click me: {++count}";
    };
});
```

Delete an entry with the Delete key:

```csharp
item.Interacted = interaction => interaction.On<KeyDown>(key =>
{
    if (key.Key != Key.Delete) return;

    key.Handled = true;
    items.Remove(item);
});
```

Log everything that happens to an item, every interaction has a readable `ToString()`:

```csharp
item.Interacted = interaction => Console.WriteLine(interaction);
```

## Keyboard

| Key | Default action |
| --- | --- |
| Up, Down, Home, End | Move the focus |
| Right | Opens the submenu |
| Left | Closes the current submenu |
| Escape | Closes the menu |
| Enter, Space | Raise `Activating` |
| A character | Activates the item with that `AccessKey`. With several matches the focus moves between them. |

Left and Right are swapped in right-to-left menus. `Key` names the common keys and can hold any virtual key code.

## Disabled items

A disabled `MenuItem` refuses the focus, can't be activated and doesn't open its submenu. Its `Interacted` isn't called. If it gets disabled while it has the focus, it keeps the focus until the focus moves on, drawn as disabled.

Disabling an item from its own action is fine:

```csharp
item.Interacted = interaction => interaction.OnActivated(_ => item.IsDisabled = true, keepOpen: true);
```

## In custom items

Derived items override `OnInteraction`, which runs before `Interacted` and isn't called while the item is disabled. Items derived directly from `MenuItemBase` implement `IInteractive`. See [Custom Items](Direct-Custom-Items#interactive-items).
