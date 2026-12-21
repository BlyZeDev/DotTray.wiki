## Threading

Each icon runs on its own STA thread. That thread raises `Interacted`, calls the handler and runs the `Clicked` callbacks of the native menu. DotTray.Direct runs its menus on one more thread per handler, see [DotTray.Direct: Getting Started](Direct-Getting-Started#threads).

- All members of `NotifyIcon` can be called from any thread.
- Marshal to your UI thread before you touch WPF or WinForms windows, see [Getting Started](DotTray-Getting-Started#wpf-and-winforms-apps).
- Move long work to a `Task`. While a callback runs, the icon can't react to the next click.

## Lifetime

| | |
| --- | --- |
| `Dispose()` | Removes the icon at once. It never waits, so it's safe from any thread, also from callbacks like an "Exit" item. Its thread releases the rest in the background. |
| `WaitForCompletion()` / `WaitForCompletionAsync()` | Wait until the icon has stopped and released everything. Tray-only apps use this to stay alive. `WaitForCompletion` can't be called on the icon thread. |
| `CancellationToken` of `Create` | Cancels the creation. Once the icon is shown it has no effect. |
| Process exit | The icon is removed automatically, also without `Dispose()` and also when the process crashes. |

The icon thread is a background thread and doesn't keep your process alive. After the icon stopped, its methods throw an `ObjectDisposedException`.

The icon doesn't dispose its handler, so dispose both:

```csharp
using var handler = new DefaultPopupMenuHandler();
using var icon = NotifyIcon.Create(source, handler);
```

## Self-healing

The icon comes back on its own when

- Explorer restarts,
- the computer wakes up from sleep,
- your app started before the taskbar, eg. with Windows.

It also loads its image again when the display scaling changes.

## Errors in callbacks

When a callback throws, for example `Interacted`, a `Clicked` callback or a handler method, `NotifyIcon.UnhandledException` is raised on the thread that threw:

```csharp
icon.UnhandledException += args =>
{
    logger.LogError(args.Exception, "Tray callback failed");
    args.Handled = true; // keep the icon running
};
```

If no handler sets `Handled`, or a handler of this event throws itself, the icon is removed and the exception is thrown again on its thread. That ends the process like every unhandled exception. `WaitForCompletion` only waits and never throws the exception of a callback.

`UnhandledException` also covers threads of handlers that report to the icon, like the popup thread of DotTray.Direct. Your own handlers can report their exceptions as well, see [Custom Handlers](DotTray-Custom-Handlers#reporting-exceptions-from-your-own-threads).

## Creation errors

`Create` and `CreateAsync` throw if the icon can't be created:

| Exception | When |
| --- | --- |
| `OperationCanceledException` | The token was cancelled before the icon was shown |
| `InvalidOperationException` | Windows refused to add the icon |
| `ArgumentException` | `Guid.Empty` was passed as the id |
| `Win32Exception` | Another Windows error |
