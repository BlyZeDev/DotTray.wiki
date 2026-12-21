The handler decides what happens when the user interacts with the icon. DotTray has three levels:

```
INotifyIconHandler                 every raw interaction
  └── PopupMenuHandler             menus, flyouts and custom tooltips
        ├── DefaultPopupMenuHandler    the native Windows menu
        └── DirectPopupMenuHandler     DotTray.Direct
```

| I want... | Use |
| --- | --- |
| No menu, eg. an icon that only shows balloons | `INotifyIconHandler.None` |
| The native menu with a different click behavior | Derive from `DefaultPopupMenuHandler` |
| My own popup window, flyout or tooltip | Derive from `PopupMenuHandler` |
| Every raw interaction | Implement `INotifyIconHandler` |

Handler methods run on the icon thread, see [Lifetime, Threading and Errors](DotTray-Lifetime-Threading-and-Errors#threading).

## No handler

```csharp
using var icon = NotifyIcon.Create(source, INotifyIconHandler.None);
icon.Interacted += args => { /* react here if you like */ };
```

## Changing the native menu's click behavior

`PopupMenuHandler` calls `Show` for a left click or `KeySelect` and `ShowContext` for a right click, Shift+F10 or the Menu key. `DefaultPopupMenuHandler` opens the menu in both. Override one of them to do something else:

```csharp
// Left click opens the main window, right click still opens the menu
public sealed class MainWindowHandler(Action openMainWindow) : DefaultPopupMenuHandler
{
    protected override void Show(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard) => openMainWindow();
}
```

To open the menu yourself inside an override, call `RunMenu(owner, mousePosition, fromKeyboard)`. It blocks until the menu is closed and only works on the icon thread. From other threads use `Open`, see [Native Menu](DotTray-Native-Menu#opening-and-closing-from-code).

## PopupMenuHandler

Derive from `PopupMenuHandler` for your own popup window or flyout. Implement `Show` and `ShowContext`, and optionally `ShowToolTip` and `HideToolTip` for a custom tooltip:

```csharp
public sealed class FlyoutHandler(MyFlyout flyout) : PopupMenuHandler
{
    protected override void Show(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard)
    {
        var anchor = owner.TryGetBounds(out var bounds) ? new MousePosition(bounds.Left, bounds.Top) : mousePosition;
        flyout.Toggle(anchor, focusFirstElement: fromKeyboard);
    }

    protected override void ShowContext(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard) => Show(owner, mousePosition, fromKeyboard);

    protected override void ShowToolTip(NotifyIcon owner, MousePosition mousePosition) => flyout.ShowPreview(mousePosition);

    protected override void HideToolTip(NotifyIcon owner, MousePosition mousePosition) => flyout.HidePreview();
}
```

- `fromKeyboard` is `true` when the user opened the menu with the keyboard. Select the first element then, and call `owner.ReturnFocus()` after closing.
- `ShowToolTip` and `HideToolTip` are only called while the icon has no tooltip, so call `icon.SetToolTip(null)` when you use them.
- Like native menus, your window needs permission from Windows to take the focus. It has it right after a click on the icon, so show it inside `Show` and not later.
- `owner.NativeWindowHandle` is the window behind the icon. You can use it as the owner of your own windows.

Override `HandleInteraction` to react to more interactions. Call `base.HandleInteraction` to keep `Show`, `ShowContext` and the tooltip calls.

## INotifyIconHandler

One method, called for every interaction, right after `Interacted`:

```csharp
public sealed class QuickActionHandler : INotifyIconHandler
{
    public void HandleInteraction(NotifyIcon owner, NotifyIconInteractedEventArgs args)
    {
        switch (args.Type)
        {
            case IconInteractionType.LeftButtonDoubleClick:
                owner.ShowBalloon(new BalloonNotification { Title = "Hi", Message = "You double-clicked." });
                break;

            case IconInteractionType.MiddleButtonUp:
                owner.Dispose(); // allowed inside a callback
                break;
        }
    }
}
```

## Reporting exceptions from your own threads

Exceptions on the icon thread are reported to `NotifyIcon.UnhandledException` automatically. If your handler runs callbacks on a thread of its own, report them with the protected `INotifyIconHandler.TryHandleException` and throw them again if nobody handled them:

```csharp
public sealed class WorkerHandler : INotifyIconHandler
{
    public void HandleInteraction(NotifyIcon owner, NotifyIconInteractedEventArgs args)
    {
        if (args.Type is not IconInteractionType.Select) return;

        new Thread(() =>
        {
            try
            {
                DoWork();
            }
            catch (Exception ex)
            {
                if (!INotifyIconHandler.TryHandleException(owner, ex)) throw;
            }
        }).Start();
    }
}
```
