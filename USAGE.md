# Usage Guide

## Quick Start

### Development Mode
```bash
cd messenger-app
pnpm tauri dev
```

This opens the app with hot-reload. The app will load messenger.com directly.

### Build Production App
```bash
cd messenger-app
pnpm tauri build
```

The built app will be in:
- `src-tauri/target/release/bundle/macos/Messenger.app`

You can drag this to your Applications folder.

## What You Get

1. **Native macOS App**: Feels like a native app, not a browser window
2. **Session Persistence**: Login once, stays logged in
3. **Small Size**: ~3-5MB total (vs 100MB+ for Electron apps)
4. **Fast**: Uses Safari's WebKit engine (same as your browser)

## How It Works

The app is literally 23 lines of Rust code that:
1. Creates a macOS window
2. Loads messenger.com inside it
3. Sets a User-Agent so Facebook doesn't block it
4. Done!

## Testing

1. Run `pnpm tauri dev`
2. You should see messenger.com load
3. Login with your Facebook account
4. Close and reopen - you should stay logged in

## Known Limitations

- Facebook may require login verification on first use (normal)
- Video/audio calls should work (WebRTC) but untested
- Notifications go to browser notifications (not macOS native yet)

## Future Enhancements

To add later if needed:
- Menubar icon with unread badge
- macOS notification center integration
- Custom keyboard shortcuts
- Dark mode detection
- Auto-updater

All of these are supported by Tauri but not implemented in this MVP.

## Troubleshooting

### "Facebook blocked the login"
- Clear your browser cache
- Try incognito mode first
- Facebook sometimes blocks automated tools, but should work with our User-Agent

### "App won't build"
Make sure you have:
- Xcode Command Line Tools: `xcode-select --install`
- Rust: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

### "Session doesn't persist"
- This should work automatically via WKWebView
- If it doesn't, check macOS keychain permissions
