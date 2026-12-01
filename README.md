# xinseek

Unofficial DeepSeek **macOS** desktop client built with [MyGo](https://github.com/egoist/mygo) — the free DeepSeek web app wrapped in a native window with a full-window Liquid Glass interface.

> **Windows users:** the Windows version lives in its own repo — [lengfc09/xinseek-win](https://github.com/lengfc09/xinseek-win). This repository is macOS-only.

<p align="center">
  <img src="docs/screenshot-dark.png" width="48%" alt="Dark mode — full-window Liquid Glass">
  <img src="docs/screenshot-light.png" width="48%" alt="Light mode — full-window Liquid Glass">
</p>
<p align="center"><i>Full-window Liquid Glass, dark and light appearance — the desktop shows right through the page.</i></p>

## Features

- **Full-window Liquid Glass** — the page floats on macOS window glass; page backgrounds fade proportionally with an adjustable **glass strength** slider (0% = original solid look, 100% = full glass)
- **Theme follows the system** — light/dark switches live with macOS appearance
- **Native shell** — hidden title bar and traffic lights, rounded content window, vibrancy sidebar and settings window
- **Tray menu + glass popover** — recent sessions and quick actions; **double-click the menu bar icon to show/hide the main window**
- **Global hotkey** (optional, empty by default) — record a key combo in Settings to toggle the main window from anywhere
- **Session restore** — reopens the last conversation on launch
- Native settings: restore session, follow system theme, always on top, glass strength, global hotkey

## Build

Requires macOS, Go 1.27+ and [MyGo](https://github.com/egoist/mygo) (`go tool mygo`).

```sh
export https_proxy=...   # if Go module downloads need it
go tool mygo build       # produces build/darwin-arm64/DeepSeek.app and a DMG
```

Diagnostics: run with `MYGO_DEBUG_GLASS=1` to log glass-injection state.

## Disclaimer

Unofficial client: it reuses the free DeepSeek web app in a webview; it does not connect to any private model or paid API. Not affiliated with DeepSeek.
