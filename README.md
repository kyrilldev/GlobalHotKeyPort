# GlobalHotKeyPort

System-wide hotkeys for WPF apps on .NET 8. A port of the .NET Framework library GlobalHotKey, so it can be used in modern .NET projects.

[![build](https://github.com/kyrilldev/GlobalHotKeyPort/actions/workflows/build.yml/badge.svg)](https://github.com/kyrilldev/GlobalHotKeyPort/actions/workflows/build.yml)

## What it does

- Registers a key combination with Windows, so your app reacts even when it isn't in focus
- Raises one `KeyPressed` event for every registered combination
- Unregisters everything when you dispose the manager

## Requirements

- Windows
- .NET 8 SDK or later

## Usage

```csharp
using System.Windows.Input;
using GlobalHotKeyPort;

var manager = new HotKeyManager();
manager.KeyPressed += (_, e) => Console.WriteLine($"{e.HotKey.Modifiers} + {e.HotKey.Key}");

// Ctrl + Alt + F5
var hotKey = manager.Register(Key.F5, ModifierKeys.Control | ModifierKeys.Alt);

// Later:
manager.Unregister(hotKey);
manager.Dispose();
```

Create the manager on the UI thread of your WPF app: it receives the hotkeys through a window message hook. `Register` throws a `Win32Exception` when another app already uses the combination.

## Add it to your project

```powershell
git clone https://github.com/kyrilldev/GlobalHotKeyPort.git
dotnet add <your-project>.csproj reference GlobalHotKeyPort/GlobalHotKeyPort.csproj
```

## How it works

| File | Role |
| --- | --- |
| `HotKeyManager.cs` | Registers and unregisters hotkeys, listens for `WM_HOTKEY` and raises `KeyPressed` |
| `HotKey.cs` | A key plus its modifiers, comparable by value |
| `Internal/WinApi.cs` | The calls into `user32.dll` |

## Credits

The original GlobalHotKey library for .NET Framework was written by Kirill Miroshnichenko. This repository moves it to an SDK-style project for .NET 8.
