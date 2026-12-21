DotTray 4.0 is released together with the first version of [DotTray.Direct](Direct-Getting-Started). Both packages now share one version number. This page lists what changes when you upgrade from DotTray 3.x.

## NotifyIcon is no longer generic

`NotifyIcon<THandler>` is now a plain `NotifyIcon`, and every handler method takes a `NotifyIcon`.

```csharp
// 3.x
NotifyIcon<DefaultPopupMenuHandler> icon = NotifyIcon.Create(source, handler);
icon.Handler.Items.Add(item);

// 4.0
NotifyIcon icon = NotifyIcon.Create(source, handler);
handler.Items.Add(item); // icon.Handler is an INotifyIconHandler now, keep your own reference
```

Custom handlers drop their type parameter:

```csharp
// 3.x
public void HandleInteraction<THandler>(NotifyIcon<THandler> owner, NotifyIconInteractedEventArgs args)
    where THandler : class, INotifyIconHandler

// 4.0
public void HandleInteraction(NotifyIcon owner, NotifyIconInteractedEventArgs args)
```

## Show and ShowContext know about the keyboard

`PopupMenuHandler.Show` and `ShowContext` got a `fromKeyboard` parameter and are no longer generic. `ShowToolTip` and `HideToolTip` are no longer generic either.

```csharp
// 3.x
protected override void Show<THandler>(NotifyIcon<THandler> owner, MousePosition mousePosition)

// 4.0
protected override void Show(NotifyIcon owner, MousePosition mousePosition, bool fromKeyboard)
```

`fromKeyboard` is `true` when the user opened the menu with the keyboard. The built-in menus select their first item then, so keyboard users can continue right away. See [Interactions](DotTray-Interactions#keyboard-users).

## Opening and closing the native menu

| 3.x | 4.0 |
| --- | --- |
| `OpenMenu(owner, position)`, blocked until the menu closed | `Open(owner, position, fromKeyboard)` from any thread, returns right away. Inside `Show` or `ShowContext` use the protected `RunMenu`, which still blocks. |
| `CloseMenu()` | `Close()` |

## Dispose no longer waits

In 3.x `Dispose()` waited until the icon thread had ended. In 4.0 it removes the icon at once and returns, so it's safe from any thread and every callback. To wait until everything is released, use the new `WaitForCompletion()` or `WaitForCompletionAsync()`:

```csharp
icon.Dispose();
await icon.WaitForCompletionAsync();
```

Tray-only apps can use `WaitForCompletion` to stay alive instead of waiting on their own token, see [Getting Started](DotTray-Getting-Started#tray-only-apps).

## Errors in callbacks

Exceptions thrown by callbacks now raise `NotifyIcon.UnhandledException`. Set `Handled` to keep the icon running. Without it the icon is removed and the exception ends the process. See [Lifetime, Threading and Errors](DotTray-Lifetime-Threading-and-Errors#errors-in-callbacks).

## New in 4.0

- `NotifyIcon.Icon`, the current `IconSource`
- `NotifyIcon.TryGetBounds` for the screen rectangle of the icon
- `NotifyIcon.ReturnFocus` to give the keyboard focus back after a menu
- `NotifyIconInteractedEventArgs.FromKeyboard`
- `IconInteractionType.RightButtonDoubleClick` and `MiddleButtonDoubleClick`
- `DefaultPopupMenuHandler.Open` and `Close`, usable from any thread
- `INotifyIconHandler.None` for icons without a menu
- `INotifyIconHandler.TryHandleException` for handlers with their own threads
- `IconSource.CreateHandle` for extension libraries

## Packaging

- DotTray.Direct references the exact same DotTray version. Don't reference a different DotTray version next to it.
- The package no longer adds an `icon.ico` to your project. If you used that file, add your own.
