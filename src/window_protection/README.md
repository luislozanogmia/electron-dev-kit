# Electron Window Protection

> ⚠️ Experimental macOS window management — use at your own risk. Requires Accessibility permissions.

Electron apps on macOS can’t easily reserve screen space (e.g. for docks or sidebars). This package ensures your app’s UI stays visible by automatically moving overlapping windows out of the way.

Perfect for sidebar applications, floating panels, docks, and any Electron app that needs to maintain a dedicated screen area.

---

## Features

- **Configurable Protection Areas** – Define any rectangular screen region to protect
- **Smart Window Management** – Automatically moves and resizes overlapping windows
- **App Exclusion Lists** – Specify which applications to ignore
- **Real-time Monitoring** – Continuous background protection with configurable intervals
- **React UI Component** – Ready-to-use TypeScript React component with status indicators
- **Cross-platform Roadmap** – macOS today, Windows/Linux planned
- **Simple Integration** – Minimal API and preload helpers

---

## Installation

```bash
npm install electron-window-protection
```

Peer dependencies (if not already present):

```bash
npm install react @types/react
```

---

## Quick Start

### 1. Main Process (main.js)

```js
import { app } from "electron";
import { ProtectionManager } from "electron-window-protection";

const protection = new ProtectionManager({
  area: { x: 0, y: 0, width: 320, height: 1080 },
  excludeApps: ["MyApp", "SystemUIServer", "Dock"],
});

app.whenReady().then(() => {
  protection.init();
});

app.on("before-quit", () => {
  protection.shutdown();
});
```

### 2. Renderer (React)

```tsx
import { ProtectionControl } from "electron-window-protection";

export default function App() {
  return (
    <div>
      <h1>My Electron App</h1>
      <ProtectionControl 
        showConfiguration
        onStatusChange={(status) => console.log(status)}
      />
    </div>
  );
}
```

### 3. Preload (preload.js)

```js
import { contextBridge, ipcRenderer } from "electron";

contextBridge.exposeInMainWorld("electronAPI", {
  protectionStatus: () => ipcRenderer.invoke("protection-status"),
  protectionToggle: (enabled) => ipcRenderer.invoke("protection-toggle", enabled),
  protectionConfig: (config) => ipcRenderer.invoke("protection-config", config),
  protectionScreenInfo: () => ipcRenderer.invoke("protection-screen-info"),
});
```

---

## Configuration

### Manager Options

```js
new ProtectionManager({
  area: { x: 0, y: 0, width: 320, height: 1080 },
  excludeApps: ["MyApp", "SystemUIServer", "Dock", "Finder"],
  scriptPath: "./protect_area.applescript", // auto-detected if local
  autoStart: true,
  checkInterval: 500,
  enabled: true,
  debug: false,
});
```

### React Props

```ts
interface ProtectionControlProps {
  className?: string;
  showConfiguration?: boolean;
  compactMode?: boolean;
  onStatusChange?: (status: ProtectionStatus) => void;
  onError?: (error: string) => void;
  theme?: "light" | "dark" | "auto";
}
```

---

## API

### ProtectionManager
- `init()` – Initialize and register IPC handlers
- `start()` / `stop()` / `toggle()` – Control protection
- `getStatus()` – Get current status
- `updateConfig(config)` – Update config
- `shutdown()` – Clean shutdown on app quit

### IPC (Renderer)
- `protection-status`
- `protection-toggle`
- `protection-config`
- `protection-screen-info`

---

## Platform Support

- **macOS 10.14+** – Requires Accessibility permissions
- **Windows/Linux** – Planned (Win32 API / X11 & Wayland)

---

## Accessibility Permissions (macOS)

Your Electron app must be granted Accessibility permissions:

1. Go to **System Preferences → Security & Privacy → Privacy**
2. Select **Accessibility**
3. Add your Electron app
4. Enable the checkbox

---

## Examples

### Sidebar

```js
new ProtectionManager({
  area: { x: 0, y: 0, width: 320, height: 1080 }
});
```

### Top Menu Bar

```js
new ProtectionManager({
  area: { x: 0, y: 0, width: 1920, height: 60 }
});
```

### Floating Panel

```js
new ProtectionManager({
  area: { x: 100, y: 100, width: 400, height: 300 }
});
```

---

## Troubleshooting

- **Not working?** Check Accessibility permissions, script path, or exclude list.
- **Windows not moving?** Some apps (system dialogs) resist manipulation.
- **Performance issues?** Increase `checkInterval` (default 500ms).
- **Debug mode**: enable with `debug: true`.

---

## Contributing

- Fork the repository
- Create a branch: `git checkout -b feature-name`
- Make your changes
- Test on macOS
- Submit a PR

---

## Roadmap

- ✅ macOS (AppleScript)
- ⏳ Windows (Win32 API)
- ⏳ Linux (X11/Wayland)

*Looking for contributors to help extend platform support.*

---

## License

MIT — see LICENSE file.

