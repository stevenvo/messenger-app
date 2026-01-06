# Architecture

## Overview

```
┌─────────────────────────────────────┐
│     Messenger.app (Tauri)           │
│  ┌───────────────────────────────┐  │
│  │  Rust Core (23 lines)         │  │
│  │  - Window management          │  │
│  │  - User-Agent spoofing        │  │
│  │  - Session persistence        │  │
│  └───────────────────────────────┘  │
│                │                     │
│                ▼                     │
│  ┌───────────────────────────────┐  │
│  │  macOS WKWebView              │  │
│  │  (Safari Engine)              │  │
│  │                               │  │
│  │  Loads: messenger.com         │  │
│  │  - Full React app             │  │
│  │  - Messages, calls, etc.      │  │
│  │  - WebRTC for calls           │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

## Key Components

### 1. Tauri Core (Rust)
- **File**: `src-tauri/src/lib.rs` (23 lines)
- **Purpose**: Create native window, load webview
- **Config**: `src-tauri/tauri.conf.json`

### 2. WKWebView (macOS Native)
- **Engine**: WebKit (same as Safari)
- **Purpose**: Render messenger.com
- **Features**: 
  - Cookies persistence
  - Local storage
  - WebRTC support
  - Modern web APIs

### 3. Frontend (None!)
- We don't bundle any frontend
- The "frontend" IS messenger.com itself
- That's why the app is so small

## Data Flow

```
User opens app
     ↓
Tauri creates window
     ↓
WKWebView loads messenger.com
     ↓
Facebook serves their React app
     ↓
User interacts normally
     ↓
WKWebView persists cookies/session
     ↓
Next launch: auto-logged in
```

## Security

### User-Agent Spoofing
```rust
.user_agent("Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) ...")
```
- Facebook blocks generic webviews
- We pretend to be Chrome on macOS
- This is standard practice for webview wrappers

### Session Storage
- WKWebView handles this automatically
- Cookies stored in macOS keychain
- No different from Safari

### External Domain
```rust
tauri::WebviewUrl::External("https://www.messenger.com".parse().unwrap())
```
- Loads remote content
- All Facebook security applies normally
- We don't intercept or modify anything

## Comparison to Alternatives

### vs Electron
```
Electron:
- 100MB+ bundle size
- Chromium bundled
- Memory heavy

Tauri:
- ~3-5MB bundle size
- Uses system WebKit
- Memory efficient
```

### vs Native Swift App
```
Swift + WKWebView:
- More native features
- More code (100+ lines)
- Need to know Swift/SwiftUI

Tauri:
- Cross-platform ready
- 23 lines of Rust
- Same performance
```

## Why This Works

1. **Messenger is already a web app**: Facebook built messenger.com to work in browsers
2. **WKWebView is Safari**: Facebook fully supports Safari
3. **No custom logic needed**: We just load their page
4. **Session persistence is built-in**: WKWebView handles cookies automatically

## Future Architecture

If we add features:

```
Rust Core
  ├── Notification plugin (Tauri built-in)
  ├── Menubar plugin (Tauri built-in)  
  ├── Badge counter (JavaScript bridge)
  └── Keyboard shortcuts (Tauri global hotkeys)
```

All of these are optional. The core works without them.
