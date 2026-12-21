`DefaultPopupMenuHandler` shows a native Windows menu built from its `Items`. It follows the Windows theme (light, dark and high contrast) and works with the keyboard like every other menu.

## Items

| Item | Description |
| --- | --- |
| `MenuItem` | A clickable entry |
| `CheckItem` | An entry with a check mark. `IsChecked` is toggled automatically before `Clicked` runs. |
| `SubmenuItem` | Opens a nested menu from its own `Items`. Shown disabled while it is empty. |
| `SeparatorItem.Instance` | A separator line |

`MenuItem`, `CheckItem` and `SubmenuItem` have `Text` and `IsDisabled`. `MenuItem` and `CheckItem` also have `Clicked`, an `Action` that receives the clicked item.

```csharp
using DotTray;
using DotTray.Items;

using var handler = new DefaultPopupMenuHandler();

var status = new MenuItem { Text = "Status: Idle", IsDisabled = true };
var autoStart = new CheckItem { Text = "&Start with Windows", Clicked = item => SaveAutoStart(item.IsChecked) };
var more = new SubmenuItem
{
    Text = "&More",
    Items =
    {
        new MenuItem { Text = "&About", Clicked = _ => ShowAbout() },
        SeparatorItem.Instance,
        new MenuItem { Text = "&Help", Clicked = _ => ShowHelp() }
    }
};

handler.Items.AddRange([status, autoStart, SeparatorItem.Instance, more, new MenuItem { Text = "E&xit", Clicked = _ => Exit() }]);
```

A submenu can't contain itself, adding it to its own items, directly or through other submenus, throws an `InvalidOperationException`.

## Access keys

An `&` in `Text` marks the next character as the access key: with `"&Open"` the user presses O while the menu is open. Write `&&` for a plain `&`, or escape text you don't control:

```csharp
var item = new MenuItem { Text = MenuItemBase.EscapeMnemonics(fileName) };
```

## Live updates

`Items` is a thread-safe `MenuItemCollection`. Change it, or the items in it, from any thread, also while the menu is open:

```csharp
status.Text = "Status: Working...";   // an open menu updates in place
autoStart.IsChecked = true;
more.Items.RemoveAt(0);
handler.Items.Move(0, handler.Items.Count - 1);
```

Checked and disabled states are updated in place. Other changes to a menu that is shown reopen it with the new items. Enumerating the collection uses a snapshot, so you can change it inside a `foreach`.

| Member | Description |
| --- | --- |
| `Add`, `AddRange` | Add items to the end. `AddRange` rebuilds an open menu only once. |
| `Insert`, `Move` | Insert an item or move it to another index |
| `Remove`, `RemoveAt`, `Clear` | Remove items |
| `Contains`, `IndexOf`, `Count`, indexer | Read the collection |

## Opening and closing from code

```csharp
handler.Open(icon);                              // at the cursor
handler.Open(icon, new MousePosition(100, 100)); // at a screen position, in pixels
handler.Open(icon, fromKeyboard: true);          // selects the first item, eg. for a hotkey

handler.Close();
bool open = handler.IsOpen;
```

`Open` and `Close` can be called from any thread and return right away. `Open` does nothing while the menu is already open.

Like every native menu, the menu needs permission from Windows to take the focus. Windows grants it when the call follows user input, like a click on the icon or a global hotkey. Without it no menu is shown, because it couldn't be closed again.

## Sharing and disposing

`Dispose()` closes an open menu and stops watching `Items`. The icon doesn't dispose its handler, so dispose both:

```csharp
using var handler = new DefaultPopupMenuHandler();
using var icon = NotifyIcon.Create(source, handler);
```

## Changing the click behavior

By default both a left and a right click open the menu. To change that, derive from `DefaultPopupMenuHandler`, see [Custom Handlers](DotTray-Custom-Handlers#changing-the-native-menus-click-behavior).

## Need more?

The native menu can only show text, check marks, submenus and separators. For icons, radio items, shortcut hints, your own colors or completely custom items, use [DotTray.Direct](Direct-Getting-Started).
