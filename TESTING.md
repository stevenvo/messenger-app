# Testing Guide

## Quick Test

```bash
cd /Users/steven/dev/fb-msg/messenger-app
pnpm tauri dev
```

## What to Verify

### 1. App Opens ✓
- [ ] Window opens with correct size (1200x800)
- [ ] Title shows "Messenger"
- [ ] Window is resizable (min 400x500)

### 2. Messenger Loads ✓
- [ ] messenger.com loads in the webview
- [ ] No "browser not supported" messages
- [ ] Login page appears (if not logged in)

### 3. Login Works ✓
- [ ] Can enter email/password
- [ ] Login succeeds
- [ ] Messages load properly
- [ ] Can send/receive messages

### 4. Session Persistence ✓
- [ ] Close the app
- [ ] Reopen with `pnpm tauri dev`
- [ ] Should remain logged in (no login prompt)

### 5. Core Features ✓
- [ ] Can view conversations
- [ ] Can send messages
- [ ] Can receive messages (test with another device)
- [ ] Images/media display correctly
- [ ] Emojis work

### 6. Advanced Features (Nice to Have)
- [ ] Video calls work (WebRTC)
- [ ] Audio calls work
- [ ] File uploads work
- [ ] Notifications appear (browser notifications for now)

## Expected Issues

### First Launch
- Facebook may require email verification (normal security)
- May ask "new device" confirmation (expected)
- These are one-time security checks

### Login Blocked
If Facebook blocks the login:
1. Check User-Agent is set correctly in lib.rs
2. Try logging in via real browser first
3. Clear cookies and retry

### Session Not Persisting
Should work automatically, but if not:
- Check macOS keychain permissions
- Grant app permission to access keychain

## Production Build Test

After testing in dev mode:

```bash
# Build release version
pnpm tauri build

# Find the app
ls -lh src-tauri/target/release/bundle/macos/

# Should see Messenger.app (~3-5MB)
```

Test the built app:
1. Copy to Applications folder
2. Open normally (double-click)
3. Test all features again
4. Verify session persists across restarts

## Performance Check

Open Activity Monitor while app is running:
- **Memory**: Should be ~100-200MB (similar to Safari tab)
- **CPU**: Idle should be ~0-1%
- **Energy**: Low impact

Compare to opening messenger.com in Safari - should be similar.

## What Success Looks Like

✅ App opens instantly  
✅ Messenger loads without errors  
✅ Can send/receive messages normally  
✅ Login persists across restarts  
✅ App size is ~3-5MB  
✅ No browser "not supported" warnings  

## Troubleshooting

### "Cannot open Messenger.app"
```bash
# Give execute permissions
chmod +x src-tauri/target/release/bundle/macos/Messenger.app/Contents/MacOS/messenger-app

# Or rebuild
pnpm tauri build
```

### "Rust compiler errors"
```bash
# Update Rust
rustup update

# Clean and rebuild
cd src-tauri
cargo clean
cd ..
pnpm tauri build
```

### "Webview blank/white screen"
- Check internet connection
- Check messenger.com is accessible in Safari
- Look at console logs in dev mode

## Success Criteria

If you can:
1. Open the app
2. Login to Facebook Messenger
3. Send a message
4. Close and reopen while staying logged in

Then it's **WORKING** and ready to use.
