# Messenger for macOS

Native macOS wrapper for Facebook Messenger using Tauri.

## Why?

Facebook killed the native macOS Messenger app. This brings it back as a lightweight (~3-5MB) native app using Tauri.

## Features

- 🚀 **Lightweight**: ~3-5MB vs 100MB+ Electron apps
- 🔔 **Native notifications**: macOS notification center integration ready
- 💾 **Session persistence**: Stays logged in
- ⚡ **Fast**: Uses native macOS WKWebView (Safari engine)
- 🎨 **Native feel**: Proper macOS app experience

## Development

```bash
# Install dependencies
pnpm install

# Run in development mode
pnpm tauri dev

# Build for production
pnpm tauri build
```

## How It Works

This is a Tauri wrapper that loads messenger.com in a native webview. It:

1. Creates a native macOS window
2. Loads messenger.com with a proper User-Agent
3. Persists cookies/session automatically
4. Can forward web notifications to macOS (extendable)

## Technical Details

- **Framework**: Tauri v2
- **WebView**: macOS WKWebView (Safari engine)
- **Bundle Size**: ~3-5MB
- **User Agent**: Spoofs Chrome to avoid Facebook blocking

## Future Enhancements

- [ ] Menubar icon with unread count badge
- [ ] macOS notification forwarding
- [ ] Keyboard shortcuts
- [ ] Dark mode sync
- [ ] Auto-updates via Tauri updater
- [ ] Custom window frame

## License

MIT
