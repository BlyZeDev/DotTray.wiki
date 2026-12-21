## Icon sources

The image of an icon comes from an `IconSource`. All sources are validated when you create them, so a missing file or broken data fails right there and not later on the icon thread.

```csharp
var fromFile   = IconSource.FromFile("app.ico");
var fromStream = IconSource.FromStream(stream);  // read to the end and copied, not disposed
var fromBytes  = IconSource.FromBytes(bytes);    // copied
var fromHandle = IconSource.FromHandle(hIcon);   // an existing HICON
```

| Source | Type | Notes |
| --- | --- | --- |
| `FromFile(path)` | `FileIconSource` | The file is read again every time the icon is applied, so it has to stay where it is. `FilePath` is the full path. |
| `FromStream(stream)` | `DataIconSource` | Reads the rest of the stream and keeps a copy. Good for embedded resources. |
| `FromBytes(data)` | `DataIconSource` | Keeps a copy of the bytes. `Data` returns them. |
| `FromHandle(hIcon)` | `HandleIconSource` | The handle is copied whenever the icon is applied and never destroyed. **You** own it and keep it valid while the source is used. |

File, stream and byte sources need `.ico` data and throw an `InvalidDataException` for anything else.

An icon embedded in your assembly:

```csharp
using var stream = typeof(Program).Assembly.GetManifestResourceStream("MyApp.app.ico")!;
var source = IconSource.FromStream(stream);
```

## Changing the icon

`SetIcon` changes the image at any time and from any thread. Sources can be reused, so create your status icons once and switch between them:

```csharp
var idle = IconSource.FromFile("idle.ico");
var busy = IconSource.FromFile("busy.ico");

icon.SetIcon(busy);
// ...
icon.SetIcon(idle);
```

The image is loaded on the calling thread, so loading errors are thrown by `SetIcon` itself. `icon.Icon` returns the current source.

## Icon sizes

Windows shows tray icons at 16 px at 100% display scaling and larger on scaled displays. DotTray picks the image of your `.ico` that fits best and loads it again when the scaling changes.

Use an `.ico` with **16, 20, 24 and 32 px** images in **32-bit color**. Add **40 and 48 px** if your users have displays at 250% or 300%.

A `HandleIconSource` only holds one image. If Windows loaded the handle from a resource as a shared icon (for example with `LoadIcon`), the best size is taken from that resource, otherwise the image is scaled. Prefer file, stream or byte sources for icons with several sizes.

## Icon identity

Windows remembers settings like *"Always show this icon"* per icon. To find them again on the next start, it needs to recognize your icon.

By default DotTray identifies an icon by the path of your executable and a number: the first icon of your process gets 1, the second 2, and so on. The lowest free number is reused. As long as you create your icons in the same order, the settings are kept across restarts. This is the right choice for almost every app.

If you need an identity that doesn't depend on the creation order, pass a fixed `Guid`:

```csharp
var id = new Guid("6f1f6d2a-3c41-4c5e-9a57-2b7f0d6c9e11");
using var icon = NotifyIcon.Create(source, handler, id);

Console.WriteLine(icon.Id is null ? "Windows refused the id" : $"Using {icon.Id}");
```

Windows binds a fixed id to the path of the executable that used it first and allows one icon per id at a time. If it refuses the id, for example for a second instance of your app or an executable that was moved, the icon is still shown with the default identity and `icon.Id` is `null`. `Guid.Empty` is not allowed.

## For extension libraries

`IconSource.CreateHandle(size)` creates an `HICON` of the image that fits `size` best. The caller owns the handle and destroys it with `DestroyIcon`. DotTray.Direct uses this to show the tray icon inside its menus.
