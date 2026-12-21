## Tooltips

```csharp
icon.SetToolTip("Backup running, 42%");
icon.SetToolTip(null); // no tooltip
```

The text is truncated to `NotifyIcon.MaxToolTipLength` (127) characters. `icon.ToolTip` returns the current text.

Without a tooltip, Windows raises `PopupOpen` and `PopupClose` when the pointer rests on the icon, so you can show your own tooltip window instead. See [Custom Handlers](DotTray-Custom-Handlers#popupmenuhandler).

## Showing and hiding the icon

```csharp
icon.Hide();
icon.Show();
bool visible = icon.IsVisible;
```

A hidden icon keeps running and keeps its menu, tooltip and identity. It just isn't in the taskbar.

## Balloon notifications

```csharp
icon.ShowBalloon(new BalloonNotification
{
    Title = "Download finished",
    Message = "Your file is ready.",
    Icon = BalloonNotificationIcon.Info,
    NoSound = true
});
```

Windows 10 and 11 show balloons as toast notifications.

| Property | Description |
| --- | --- |
| `Title` | Required, truncated to `BalloonNotification.MaxTitleLength` (63) characters |
| `Message` | Required and not empty, truncated to `BalloonNotification.MaxMessageLength` (255) characters |
| `Icon` | `None` (default), `Info`, `Warning`, `Error` or `User`, which uses the image of your tray icon |
| `NoSound` | Don't play a sound |
| `RespectQuietTime` | Don't show the balloon while the user is in quiet time, eg. right after setting up Windows |
| `Realtime` | Discard the balloon if it can't be shown right away, eg. while a full-screen app is running |

A new balloon replaces one that wasn't shown yet.

### Reacting to balloons

Balloon events arrive through `Interacted` like every other interaction:

```csharp
icon.Interacted += args =>
{
    switch (args.Type)
    {
        case IconInteractionType.BalloonUserClick: OpenDownloads(); break;
        case IconInteractionType.BalloonTimeout: break; // timed out or closed by the user
    }
};
```

| Type | Raised when |
| --- | --- |
| `BalloonShow` | The balloon was shown |
| `BalloonUserClick` | The user clicked it |
| `BalloonTimeout` | It timed out or the user closed it |
| `BalloonHide` | It was hidden for another reason, eg. the icon was removed or another balloon replaced it |
