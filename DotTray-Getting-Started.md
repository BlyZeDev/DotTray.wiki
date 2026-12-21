DotTray puts an icon in the notification area of the Windows taskbar. It talks to the Win32 shell API directly: no WinForms, no WPF, no dependencies, and it works with NativeAOT and trimming.

## Installation

```shell
dotnet add package DotTray
```

DotTray is Windows-only and marked with `[SupportedOSPlatform("windows")]`. Target `net10.0-windows` so the compiler doesn't warn about it (CA1416):

```xml
<PropertyGroup>
  <TargetFramework>net10.0-windows</TargetFramework>
</PropertyGroup>
```

## The first icon

An icon needs an image (an `IconSource`) and a handler that decides what happens on a click. `DefaultPopupMenuHandler` shows a native Windows menu:

```csharp
using DotTray;
using DotTray.Items;

using var handler = new DefaultPopupMenuHandler();
using var icon = NotifyIcon.Create(IconSource.FromFile("app.ico"), handler);

icon.SetToolTip("My first tray icon");
handler.Items.Add(new MenuItem { Text = "E&xit", Clicked = _ => icon.Dispose() });

icon.WaitForCompletion(); // keeps a tray-only app alive until "Exit" is clicked
```

Left or right click the icon to open the menu. Keyboard users press Win+B to focus the notification area, move to the icon with the arrow keys and open the menu with Enter, Space or the Menu key.

`NotifyIcon.Create` blocks until the icon is shown. `NotifyIcon.CreateAsync` does the same without blocking:

```csharp
var icon = await NotifyIcon.CreateAsync(IconSource.FromFile("app.ico"), handler);
```

If no taskbar is running yet, for example when your app starts with Windows, the icon is created anyway and shows up as soon as the taskbar is there.

## Tray-only apps

The icon runs on a background thread, so it doesn't keep your process alive on its own. A console or tray-only app waits until the icon has stopped:

```csharp
icon.WaitForCompletion();          // blocks
await icon.WaitForCompletionAsync(); // or awaits
```

Both return once the icon was disposed, for example by an "Exit" item.

## WPF and WinForms apps

Apps with a UI framework already have a main loop, so they don't need `WaitForCompletion`. Create the icon at startup and dispose it on exit.

Menu callbacks run on the icon's own thread, not on your UI thread. Marshal to the UI thread before you touch a window:

```csharp
// WPF
handler.Items.Add(new MenuItem
{
    Text = "&Open",
    Clicked = _ => Application.Current.Dispatcher.BeginInvoke(ShowMainWindow)
});

// WinForms
handler.Items.Add(new MenuItem
{
    Text = "&Open",
    Clicked = _ => mainForm.BeginInvoke(ShowMainWindow)
});
```

Prefer `BeginInvoke` over `Invoke`, so the icon thread isn't blocked while your UI thread is busy. See [Lifetime, Threading and Errors](DotTray-Lifetime-Threading-and-Errors) for the details.

## What's next

- [Icons](DotTray-Icons): load icons from files, streams or handles and change them at runtime
- [Native Menu](DotTray-Native-Menu): check items, submenus, separators and live updates
- [Tooltips and Balloons](DotTray-Tooltips-and-Balloons)
- Want a menu with icons, colors or your own items? Have a look at [DotTray.Direct](Direct-Getting-Started).
