DotTray.Direct replaces the native menu of [DotTray](DotTray-Getting-Started) with popup menus drawn with Direct2D and DirectWrite. Out of the box they look like Windows 11 menus and follow light mode, dark mode and high contrast. From there you can change every color, font, corner, shadow and animation, or draw items of your own.

## Installation

```shell
dotnet add package DotTray.Direct
```

This brings in DotTray as well, at exactly the same version. Like DotTray, target `net10.0-windows`.

## The first menu

`DirectPopupMenuHandler` is a handler like `DefaultPopupMenuHandler`. Its `Menu` holds the items:

```csharp
using DotTray;
using DotTray.Direct;
using DotTray.Direct.Interaction;
using DotTray.Direct.Items;

using var handler = new DirectPopupMenuHandler();
using var icon = NotifyIcon.Create(IconSource.FromFile("app.ico"), handler);

var items = handler.Menu.Items;

items.Add<MenuItem>(item =>
{
    item.Text = "Open";
    item.AccessKey = 'O';
    item.ShortcutText = "Ctrl+O";
    item.Interacted = interaction => interaction.OnActivated(_ => OpenMainWindow());
});
items.Add<CheckItem>(item => item.Text = "Start with Windows");
items.Add<SeparatorItem>();
items.Add<MenuItem>(item =>
{
    item.Text = "Exit";
    item.Interacted = interaction => interaction.OnActivated(_ => icon.Dispose());
});

icon.WaitForCompletion();
```

A few things differ from the native menu:

- Items are created by the collection: `Add<TItem>(configure)` creates the item, lets you set it up and returns it.
- An item reacts through one `Interacted` callback that receives every interaction. `OnActivated` filters the one you usually want, a click or Enter. See [Interaction](Direct-Interaction).
- The access key is a property (`AccessKey = 'O'`), not an `&` in the text.

Left and right clicks both open the menu.

## Threads

DotTray.Direct uses two threads:

| Thread | Runs |
| --- | --- |
| Icon thread (DotTray) | `NotifyIcon.Interacted` and the handler's `Show` and `ShowContext` |
| Popup thread (one per handler) | All menu and item callbacks: `Interacted`, `PopupMenu.Opening` and `Closed`, measuring, drawing, animations |

- The popup thread starts with the first popup. The Direct2D device is created then and released again when no popup was open for a minute, so an idle app uses no GPU memory.
- Menus, items and styles can be changed from any thread, also while the menu is open. Open menus update.
- If a callback throws, the popup closes and `NotifyIcon.UnhandledException` of the icon the popup was open for is raised on the popup thread. If it isn't handled, the icon is removed, the handler stops and the exception ends the process. See [Errors in callbacks](DotTray-Lifetime-Threading-and-Errors#errors-in-callbacks).
- Without a usable GPU, Direct2D falls back to software rendering.

## The handler

| Member | Description |
| --- | --- |
| `Menu` | The root menu |
| `Style` | The base style of all menus of this handler, see [Styling and Themes](Direct-Styling-and-Themes) |
| `IsOpen` | Whether a popup is open |
| `Open(owner, position, fromKeyboard)` | Opens the menu from any thread, at the cursor if `position` is `null`. Replaces an open popup. |
| `Close()` | Closes the open popup from any thread |
| `UseMenu<TMenu>(configure)` | Replaces `Menu` with a new menu of your own type, see [Custom Items](Direct-Custom-Items#custom-menus) |
| `Dispose()` | Closes the popup and stops the popup thread. Never waits. |

Like native menus, a popup needs permission from Windows to take the focus. Windows grants it when `Open` follows user input, like a click or a global hotkey. Without it no popup is shown, because it couldn't be closed again.

One handler can be shared by several icons. Only one popup is open at a time.

The icon doesn't dispose its handler, so dispose both, as `using` does above.

## Changing the click behavior

`DirectPopupMenuHandler` derives from `PopupMenuHandler`, so you can override `Show` or `ShowContext` like with the native menu:

```csharp
// Left click opens the main window, right click opens the menu
public sealed class MainWindowHandler(Action openMainWindow) : DirectPopupMenuHandler
{
    protected override void Show(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard) => openMainWindow();

    protected override void ShowContext(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard) => base.Show(owner, mousePosition, fromKeyboard);
}
```

`ShowContext` calls `Show` by default, so it has to call `base.Show` here to still open the menu.

## Keyboard

Opened with the keyboard (Enter, Space, Shift+F10 or the Menu key on the icon), the popup selects its first item and underlines the access keys. The arrow keys, Home, End, Enter, Space, Escape and the access keys work like in native menus, mirrored in right-to-left menus.

## What's next

- [Menus and Items](Direct-Menus-and-Items): check and radio items, icons, submenus and menus built on opening
- [Interaction](Direct-Interaction): keep the menu open, react to keys and the mouse wheel
- [Styling and Themes](Direct-Styling-and-Themes): change the look
- [Custom Items](Direct-Custom-Items): draw your own items
