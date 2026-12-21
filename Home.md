<div align="center">

<img src="https://raw.githubusercontent.com/BlyZeDev/DotTray/master/icon.png" alt="DotTray Icon" width="96" height="96" />

**Lightweight, NativeAOT-ready Windows tray icons for .NET 10**

</div>

Welcome to the DotTray documentation. The repository ships two packages that are released together with the same version number.

| Package | What it is | Start here |
| --- | --- | --- |
| **DotTray** | The tray icon itself: icons, tooltips, balloons, interactions and a native Windows menu. No dependencies. | [Getting Started](DotTray-Getting-Started) |
| **DotTray.Direct** | Custom popup menus drawn with Direct2D and DirectWrite: themes, gradients, images, animations and your own items. Builds on DotTray. | [Getting Started](Direct-Getting-Started) |

## Which one do I need?

Start with **DotTray**. Its native menu looks like every other tray menu, follows dark mode and is keyboard accessible, which is all most apps need.

Add **DotTray.Direct** when the native menu isn't enough, for example when you want:

- icons, radio items or shortcut hints in the menu
- your own colors, fonts, corners, shadows or animations
- items that aren't plain text, like a slider, a badge or a status panel
- menus that stay open while the user toggles things

DotTray.Direct only replaces the menu. Everything else (the icon, tooltips, balloons, interactions, lifetime) is DotTray, so the DotTray pages apply to both.

## DotTray

- [Getting Started](DotTray-Getting-Started): install, the first icon, tray-only apps and WPF or WinForms apps
- [Icons](DotTray-Icons): icon sources, changing the icon at runtime, icon sizes and icon identity
- [Native Menu](DotTray-Native-Menu): `DefaultPopupMenuHandler` and its items
- [Tooltips and Balloons](DotTray-Tooltips-and-Balloons)
- [Interactions](DotTray-Interactions): clicks, keyboard, balloon events and the icon's position
- [Lifetime, Threading and Errors](DotTray-Lifetime-Threading-and-Errors)
- [Custom Handlers](DotTray-Custom-Handlers): your own click behavior, flyouts and windows

## DotTray.Direct

- [Getting Started](Direct-Getting-Started): the handler, the popup thread and the first menu
- [Menus and Items](Direct-Menus-and-Items): building menus, submenus, check and radio items
- [Interaction](Direct-Interaction): clicks, keys, keeping the menu open and the order of events
- [Styling and Themes](Direct-Styling-and-Themes): `PopupStyle`, dark mode and high contrast
- [Brushes and Colors](Direct-Brushes-and-Colors): `Rgba`, solid colors and gradients
- [Text and Fonts](Direct-Text-and-Fonts): `TextInfo`, system and custom fonts
- [Images](Direct-Images): `DirectImage` and `IconItem`
- [Animations](Direct-Animations): built-in and custom animations
- [Custom Items](Direct-Custom-Items): your own items and menus
- [Drawing Reference](Direct-Drawing-Reference): the measuring and drawing contexts

## Upgrading

Coming from DotTray 3.x? See [Upgrading to 4.0](Upgrading-to-v4).

## Requirements

- .NET 10 or newer
- Windows
