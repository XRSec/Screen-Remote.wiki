# Session Management

[中文](用户使用文档-会话管理)

A session is the basic unit in Screen Remote. It describes one device connection, display parameters, and selected runtime options.

## Session contents

- Name.
- Device type: `TCP`, `USB`, `mDNS`, or `Tailscale`.
- Host, USB serial, or mDNS service name.
- Port, entered manually only for TCP.
- Resolution, bitrate, and frame rate.
- Audio, screen-off, stay-awake, and related options.
- Display settings such as full-screen mode.
- Optional Start App package and shell password for pre-launching an app when control starts (shell password is used only to support privileged start commands when needed).

## Common operations

- Create, edit, copy, or delete a session.
- **Card gestures**: short-tap a card to connect; **long-press** to open the action menu immediately (Connect / Manage / Edit / Copy / Copy URL / Delete), and **drag vertically while holding** to dismiss the menu and enter drag-reorder seamlessly (no separate drag handle); tap the bottom-right refresh button to reset a stale link and codec cache.
- **Swipe navigation**: swipe left on the idle Home session list to open [Settings](Settings), and swipe right on the Settings root page to return.
- Open remote control from a session.
- Open the management pages from a session.
- Copy a session deep-link URL for sharing.

## Session-list states

The list reflects the real state: USB or Wi-Fi transport, remote control active, ADB connected, connecting, or disconnected. Entering management and establishing ADB should show “ADB connected” even without remote video.

## Device types and input

- `TCP`: enter an IP/host and port, or pick from the **Discovered Devices** list (reuses the Home scanner cache & live progress without restarting scans; strictly filtered to TCP ADB endpoints).
- `USB`: enter a USB serial or select a scanned device.
- `mDNS`: enter an `_adb-tls-connect._tcp` service or select a nearby Wireless Debugging device (strictly mDNS services).
- `Tailscale`: selectable directly as a primary or backup address type (`<host/IP>:<port>`), with one-tap selection from scanned built-in `tsnet` peers or `100.64.0.0/10` nodes; connections race all configured endpoints concurrently (`USB > mDNS > TCP > Tailscale`) and latency benchmarking also routes through the built-in `tsnet` tunnel.

The app converts these values to `usb:<serial>`, `tcp:<host>:<port>`, `mdns:<service>`, or `ts:<host>:<port>` internally. Users do not add these prefixes. USB, TCP, and mDNS are separate transports and are not automatically assumed to represent the same physical device.

## Recommended organization

- Keep one base session per device.
- Copy sessions when different bitrates or display modes are useful.
- Keep USB and Wireless Debugging sessions separate for easier troubleshooting.
- Save USB, TCP, and mDNS as separate sessions even for the same physical device.

## Common options

- `turnScreenOff`: turns off the target display during remote control.
- Audio: enable only when needed.
- Full-screen mode: use for true full screen or stronger background retention.
- Start App: launch a package name automatically when the session starts. If the start command requires privileges, the optional shell password field can be used to retry with elevated execution.

## Game mode

Game mode uses constrained presets intended for responsive interaction. Video bitrate choices are `1M`, `2M`, `4M`, `8M`, `12M`, and `20M`; an empty or below-range value becomes `2M`. Size and frame rate are normalized to their game-mode presets as well, and full-screen mode is disabled.

The floating ball and **Show FPS & Network Rates** remain available in game mode. They are controlled independently by the session option and [Settings](Settings), respectively.

## About full-screen mode

Full-screen mode uses `TextureView` and may add slightly more latency than the normal `SurfaceView` mode.

## When to use management only

Use management without remote video to run ADB commands, inspect device information, or manage apps and files.