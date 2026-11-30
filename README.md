# xinseek

Unofficial DeepSeek macOS desktop client built with [MyGo](https://github.com/egoist/mygo) — the free DeepSeek web app wrapped in a native window with a full-window Liquid Glass interface.

## Features

- **Full-window Liquid Glass** — the page floats on macOS window glass; page backgrounds fade proportionally with an adjustable **glass strength** slider (0% = original solid look, 100% = full glass)
- **Theme follows the system** — light/dark switches live with macOS appearance
- **Native shell** — hidden title bar and traffic lights, rounded content window, vibrancy sidebar and settings window
- **Tray menu + glass popover** — recent sessions and quick actions
- **Session restore** — reopens the last conversation on launch
- Native settings: restore session, follow system theme, always on top, glass strength

## Build

Requires macOS, Go 1.27+ and [MyGo](https://github.com/egoist/mygo) (`go tool mygo`).

```sh
export https_proxy=...   # if Go module downloads need it
go tool mygo build       # produces build/darwin-arm64/DeepSeek.app and a DMG
```

Diagnostics: run with `MYGO_DEBUG_GLASS=1` to log glass-injection state.

## Disclaimer

Unofficial client: it reuses the free DeepSeek web app in a webview; it does not connect to any private model or paid API. Not affiliated with DeepSeek.
