# Minimal reproduction for Capacitor Safe Area Bug

This repository contains a minimal reproduction for a bug where the `SystemBar` capabilities and the `@capacitor/splash-screen` plugin calculate incorrect CSS Safe Area variables on specific Android environments.

### Environment used for testing
- macOS / Linux (development)
- Ionic / Capacitor (this project)
- Android Emulator 12
- Android WebView version 140+

### Steps to reproduce
1. Install project dependencies:
```bash
pnpm install
```
2. Build and run the app on an Android 12 emulator/device:
```bash
pnpm build
```

- Crucial Step to Reproduce: Once the app opens via ADB, close/kill the app entirely from the multitasking view.
- Launch the app again directly from the Android App Drawer/Launcher (Cold Start).
- Wait 2 seconds for the artificial delay to hide the splash screen.

### Screen Capture

| Webview 149 | Webview 91 |
|---|---|
| <img src="screenshots/one.png" alt="Screenshot 1" width="300" /> | <img src="screenshots/two.png" alt="Screenshot 2" width="300" /> |
