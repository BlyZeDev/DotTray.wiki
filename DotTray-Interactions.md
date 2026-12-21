Every interaction with the icon or its balloons raises `NotifyIcon.Interacted` and then goes to the handler.

```csharp
icon.Interacted += args =>
{
    if (args.Type is IconInteractionType.LeftButtonDoubleClick) OpenMainWindow();
};
```

`Interacted` runs on the icon thread, see [Lifetime, Threading and Errors](DotTray-Lifetime-Threading-and-Errors).

## The event arguments

| Property | Description |
| --- | --- |
| `Type` | What happened, see below |
| `MousePosition` | The screen position of the cursor, in pixels |
| `FromKeyboard` | Whether the interaction came from the keyboard: `KeySelect`, or a `ContextMenu` opened with Shift+F10 or the Menu key. `MousePosition` is the position of the icon then. |

## Interaction types

| Category | `IconInteractionType` values |
| --- | --- |
| Mouse | `MouseMove`, `LeftButtonDown`, `LeftButtonUp`, `LeftButtonDoubleClick`, `RightButtonDown`, `RightButtonUp`, `RightButtonDoubleClick`, `MiddleButtonDown`, `MiddleButtonUp`, `MiddleButtonDoubleClick` |
| Selection | `Select` (a left click or selecting the icon with the keyboard), `KeySelect` (Enter or Space on the focused icon), `ContextMenu` (a right click, Shift+F10 or the Menu key) |
| Balloons | `BalloonShow`, `BalloonHide`, `BalloonTimeout`, `BalloonUserClick`, see [Tooltips and Balloons](DotTray-Tooltips-and-Balloons#reacting-to-balloons) |
| Hover | `PopupOpen`, `PopupClose`, only while the icon has no tooltip |

For menus, react to `Select`, `KeySelect` and `ContextMenu` rather than to the raw button events. They cover the mouse and the keyboard, which is what `PopupMenuHandler` does.

## Keyboard users

Win+B focuses the notification area, the arrow keys move between icons, Enter or Space raises `KeySelect` and Shift+F10 or the Menu key raises `ContextMenu`. The built-in handlers open their menu with the first item selected then.

After closing your own menu or window that was opened with the keyboard, give the focus back to the icon, so the user can continue in the notification area:

```csharp
icon.ReturnFocus();
```

## The icon's position

`TryGetBounds` returns the screen rectangle of the icon, for example to place your own window next to it:

```csharp
if (icon.TryGetBounds(out var bounds))
{
    Console.WriteLine($"{bounds.Left}, {bounds.Top}, {bounds.Width} x {bounds.Height}");
}
```

It fails while the icon is hidden, sits in the closed overflow area, or the taskbar isn't running. The rectangle is in physical pixels on a per-monitor DPI aware thread like the icon thread. On other threads Windows scales it for that thread.
