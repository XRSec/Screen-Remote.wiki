# ADB, USB, and Wireless

[中文](开发文档-专题-ADB-USB-与无线) · [Integration Guide](Subsystem-Integration-Guide)

This page defines the common model and transport-specific boundaries for TCP, USB, and mDNS connections. A connection-pool identity represents one ADB transport, not a globally unique physical device.

## Capability layers

- ADB provides authentication, transports, shell, files, forwarding, and device queries.
- Management features can work once ADB is available.
- Remote control additionally needs the scrcpy server, ordered sockets, metadata, decoders, rendering, and control.
- Therefore management availability does not prove that the remote path is complete, and a remote media failure does not automatically prove that the ADB transport failed.

## Transports and identity

`ConnectionTransport` currently has `TCP`, `USB`, `MDNS`, and `TAILSCALE`. `ConnectionCandidate.deviceIdentifier()` produces:

- `usb:<serial>`
- `tcp:<normalized-host>:<port>`
- `mdns:<canonical-device-serial>`
- `tailscale:<normalized-host>:<port>`

An mDNS session retains service information for resolution, but runtime identity is normalized to the device serial through `DeviceTransportSerial.mdnsDeviceSerial()`. A resolved `ip:port` is only the current endpoint and does not replace mDNS identity. Business code must not automatically merge USB, TCP, and mDNS into one physical-device identity.

## TCP and TLS

A TCP candidate consists of host and port. The connector builds a dadb runtime connection and verifies its serial. Whether it is TLS comes from the actual Dadb connection, not a fixed port or a speculative transport enum. An mDNS connect service ultimately resolves to a network endpoint while the connection pool retains the mDNS transport identity.

## USB Host

The USB path is: scan ADB interfaces → request permission → refresh the authorized `UsbDevice` → create a dadb USB transport → verify → register the `usb:<serial>` connection. Permission has an explicit timeout, and scan results include unauthorized candidates so the UI can present them.

Physical detach is a hard transport signal. `AdbConnectionManager` observes `ACTION_USB_DEVICE_DETACHED` and, after matching the active USB connection:

1. Marks the transport disconnected.
2. Removes and closes it in the registry.
3. Publishes `UsbDeviceDisconnected` and `ConnectionLost` with the device id.

Heartbeat is a fallback and must not override or delay detach cleanup. USB recovery must reacquire a valid system device object and permission state instead of applying network-endpoint assumptions.

## Wireless Debugging and mDNS

Wireless Debugging has separate pairing and connect phases. The mDNS monitor observes both TLS pairing and connect services and supplies presence and selection state for saved mDNS sessions. Monitoring starts for tracked sessions or interactive consumers and may pause during a connected game session to reduce unrelated work.

mDNS is not automatic pairing. A pairing service may trigger a pairing prompt; a connect service can create a TLS ADB connection only when trust material is valid. See [Device Pairing and Wireless Debugging](Device-Pairing-and-Wireless-Debugging).

On Android API 37+ (`targetSdk = 37`), silent background mDNS discovery in `MdnsSessionDiscoveryManager` is gated on `android.permission.ACCESS_LOCAL_NETWORK` (`shouldMonitorMdnsDiscovery`) so unpermitted screens (such as Settings) do not trigger spurious system "Choose a device to connect" dialogs; monitoring resumes automatically once the user grants local network access during an explicit scan.

## Built-in Tailscale and Concurrent Endpoint Racing

Screen Remote embeds a non-`VpnService` userspace Tailscale runtime (`app/libs/tsnet-android.aar`, 4-ABI 16 KB page-aligned via `Screen-Remote/tsnet-android/` with Android 11–16 SELinux `getifaddrs(3)` adaptation) so remote Tailscale connections never occupy the system VPN slot:

- **Android Sandbox Hardening & Build Version Stamping**: Before starting `tsnet`, `tsnet_bridge.go` prepares private `logs`, `cache`, and `tmp` subdirectories under `stateDir` and exports `TS_LOGS_DIR`, `XDG_CACHE_HOME`, `TMPDIR`, and fallback `HOME` to prevent Android sandbox `logpolicy.LogsDir` panics, guarded by top-level `recover()` fallback. `build_aar.sh` injects `shortStamp` / `longStamp` (e.g. `1.106.6-screenremote`) via `-ldflags` so Tailscale Admin Console no longer reports `-ERR-BuildInfo`.
- **Credential Storage, IO Offloading & Auto-Renewal**: OAuth client credentials and state are encrypted with Android Keystore AES-256-GCM (`TailscaleCrypto` / `TailscaleConfigStore`), supporting automatic OAuth key renewal and on-demand tunnel startup (`TailscaleRuntimeManager`) with blocking engine calls strictly dispatched on `Dispatchers.IO`.
- **Native Peer Listing & ADB Probing**: `tsnet_discovery.go` exports `ListPeersJSON()` (via `LocalClient().Status`, compatible with custom Headscale subnets without hard-coding `100.64.0.0/10`) and `ProbeAdb()` (dialing over `tsnet` to classify TCP/TLS ADB daemons directly).
- **Concurrent Connection Race & Latency Benchmarking**: A session may configure `TAILSCALE` directly as a primary or backup endpoint alongside USB, mDNS, and TCP. Connection attempts race all configured endpoints concurrently under a 280 ms decision window with deterministic priority `USB > MDNS > TCP > TAILSCALE`. `AdbLatencyBenchmark` also routes `ConnectionTransport.TAILSCALE` rounds through `TailscaleTunnelResolver.ensureForward()` and releases the `ForwardLease` in `finally`.
- **Tunnel Lease & Idle GC (`ForwardLease`)**: Each active Tailscale ADB socket binds a `ForwardLease` to its `AdbConnection` lifecycle (`TailscaleTunnelResolver`) and runs foreground/background idle garbage collection to close unused local forwarders cleanly.

## Nearby discovery

The Home scanner and session address editor share a single `NearbyAdbScanController` instance (reusing cached results and live progress without restarting scans unless manually refreshed). `NearbyAdbScanner` executes a T+0 ms five-channel concurrent pipeline:

- **Legacy & Wireless mDNS**: `_adb._tcp` advertised endpoints and `_adb-tls-connect._tcp` Wireless Debugging connect services.
- **Historical & Local Endpoints**: Saved session endpoints and local common/custom ADB ports probed immediately at T+0 ms.
- **Built-in `tsnet` & System Tailscale VPN Peers**: Online built-in `tsnet` peers probed via `ProbeAdb()` (prioritizing `5555` + saved custom ports with timeout pruning) and system VPN `100.64.0.0/10` `/30`–`/32` routes expanded via `NearbyAdbNetworkPlanner`.
- **Streaming LAN Liveness & Port Pipeline**: Single-wave 256-way host liveness probing (`host:5555` TCP/ADB fast-path + `ConnectException` fast-RST detection + `isReachable(150 ms)` fallback) immediately triggers common + custom port probing as each alive host responds.
- **Cross-Stage Deduplication & Dynamic Pruning**: Shared `foundHosts` skips already-discovered hosts from 35,536-port dynamic scanning; remaining fast-RST hosts filter non-Android hint ports concurrently and scan `32768..49999` first at 40 ms connect timeout / 128 workers.

In the session address editor, discovery lists are strictly filtered by transport: `TCP` shows only `NearbyAdbProtocol.TCP` endpoints, `mDNS` shows only mDNS connect services, and `Tailscale` shows built-in `tsnet` peers and `100.64.0.0/10` endpoints. Discovery requires local network permission on Android 14+ (and `ACCESS_LOCAL_NETWORK` on API 37+).

## Local ADB and Desired State Architecture

Screen Remote integrates `LocalAdbManager` to configure, verify, and maintain loopback ADB instances directly on the host Android device:

- **Decoupled Debugging Controls**: The system `adb_wifi_enabled` setting is strictly decoupled from `ADB_ENABLED` (USB debugging). Enabling wireless debugging will never silently toggle USB debugging. Developer Options (`DEVELOPMENT_SETTINGS_ENABLED`) and USB debugging (`ADB_ENABLED`) are managed via independent switches.
- **Port Reflection and Loopback Probing**:
  - Probes system properties via reflection: `service.adb.tls.port` (TLS on Android 11+) and `service.adb.tcp.port`.
  - Verifies loopback reachability via socket connectivity (`127.0.0.1:port`) with timeout safeguards before declaring the port active.
- **Desired State Configuration**:
  - Settings switches (`localAdbDevSettingsEnabled`, `localAdbUsbDebugEnabled`, `localAdbWifiDebugEnabled`, `localAdbAutoConfigure`, `localAdbListenWifiState`) express declarative intent.
  - The self-healing loop runs during app launch (`ScreenRemoteApp` / `MainActivity`) and on dynamic Wi-Fi network transitions (via `ConnectivityManager.NetworkCallback`), realigning system settings to the declared state.
- **Fail-Fast and Rollback Protection**:
  - UI switch toggles run synchronous verification. If a required capability is missing (e.g., toggling accessibility auto-auth when `AdbAuthAccessibilityService` is disabled in system settings, or root commands fail), the switch immediately reverts to `false` and surfaces an actionable error.
- **Root Assistance & Silent Privileges**:
  - When root access is available and authorized by the user, `LocalAdbManager` fixes the listening port via atomic shell execution: `setprop service.adb.tcp.port <port> && stop adbd && start adbd`.
  - Bundles privileged setup grants: `pm grant <pkg> android.permission.WRITE_SECURE_SETTINGS`, `appops set <pkg> ACCESS_RESTRICTED_SETTINGS allow` (Android 13+), silent accessibility enablement (`settings put secure enabled_accessibility_services ...`), and permanent auth timeouts (`settings put global adb_allowed_connection_time 0`).
- **Accessibility Auto-Authorization (`AdbAuthAccessibilityService`)**:
  - Intercepts system USB/Wireless debugging authorization prompts.
  - Implements multi-OEM heuristic node recognition across AOSP, MIUI/HyperOS, ColorOS, OriginOS, EMUI/HarmonyOS, and OneUI to check "Always allow" and click "Allow/OK".
  - **Security Gate**: Protected by a time-limited lease token (`grantAuthPermit(durationMs)`). The service only acts during an active, explicit pairing or connection attempt initiated by the user; unpermitted dialogs are ignored.

## Troubleshooting split

| Symptom | Check first |
| --- | --- |
| USB absent or unauthorized | ADB-interface scan, permission receiver, post-permission device refresh |
| Still online after unplug | Detach matching, registry removal, disconnect events |
| Pairing failure | Pairing endpoint, code lifetime, Android version, dadb runtime |
| Pairing succeeds but connect fails | Connect service/port, TLS trust material, ADB verification |
| Management works but remote control fails | Server, socket order, metadata, and decoder |
| Both remote control and management fail | ADB registry, transport health, and reconstruction |

## Regression anchors

- `DeviceTransportSerialTest`, `ConnectionCandidatePolicyTest`, and `ConnectionCandidateTailscaleTest`: identity normalization and candidate policy.
- `SessionDataEndpointTest`, `SessionDialogStateConnectionCandidatesTest`, and `SessionDialogStateTailscaleSlotTest`: persistence and UI endpoint conversion.
- `MdnsSessionPresenceTest`, `MdnsServiceSelectionTest`, and `NearbyAdbScannerTest`: discovery source coverage, API 37 permission gating, and selection.
- `TailscaleConfigAndOAuthTest`, `TailscaleRuntimeAndTunnelTest`, `AdbLatencyBenchmarkTest`, and `AdbConnectionRaceAndClassifierTest`: Tailscale credential encryption/renewal, IO dispatching, benchmark tunnel lease cleanup, and 280 ms concurrent racing.
- `NearbyAdbScanner` and `NearbyAdbScannerTest`: LAN scan strategy, response classification, and protocol constants.
- USB permission and physical detach still require device acceptance testing.