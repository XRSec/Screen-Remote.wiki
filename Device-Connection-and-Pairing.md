# Device Connection and Pairing

[中文](用户使用文档-连接设备与配对)

Screen Remote supports three ADB access types: USB, TCP, and Wireless Debugging/mDNS.

When creating or editing a session, select a device type first:

- `TCP`: enter a host and port, for example `192.168.5.13` and `5555`.
- `USB`: enter a USB serial, or select a scanned device.
- `mDNS`: enter a Wireless Debugging connect service, or select a nearby discovered device.

Do not enter `usb:`, `tcp:`, or `mdns:` prefixes manually. The connection layer creates the ADB transport serial.

## USB connection

Use USB for first connection, unstable networks, lower latency, or initial Wireless Debugging setup.

1. Connect the target through USB or OTG.
2. Create or edit a session.
3. Select `USB`.
4. Enter the USB serial or select a USB device.
5. Connect.
6. Grant permission in the system dialog.

The USB serial identifies the session. Device selection fills it automatically. A successful connection can enter remote control or ADB-only management.

## TCP connection

Use TCP when an ADB TCP endpoint is already reachable on the local network.

1. Select `TCP`.
2. Enter the host.
3. Enter the port, commonly `5555`.
4. Save and connect.

IPv6 address and port normalization is supported, including relevant `IPv6` and `[IPv6]:port` forms.

## Wireless Debugging pairing

Use this for Android 11+ devices and TLS Wireless Debugging.

QR pairing:

1. Select “QR Code” on the Screen Remote ADB pairing page.
2. On the controlled device, open Wireless debugging → Pair device with QR code.
3. Use the controlled device to scan the QR code shown by Screen Remote.
4. Screen Remote pairs automatically after discovering the temporary pairing service.

Pairing-code flow:

1. Open “Pair device with pairing code” on the controlled device.
2. Switch Screen Remote to “Pairing Code.”
3. Enter the host, pairing port, and six-digit code.
4. Complete pairing.

QR codes and pairing endpoints expire. If the local network blocks mDNS discovery, use the pairing-code flow. After trust is established, use the separate connection port or mDNS connect service for the actual connection.

## mDNS connect services

After pairing, the target normally advertises an `_adb-tls-connect._tcp` service. For an `mDNS` session, enter the service name or select it from the nearby-device discovery list.

The discovery dialog now merges:

- `_adb-tls-connect._tcp` connect services,
- legacy `_adb._tcp` services, and
- nearby scanned TCP endpoints reached on common or dynamic ADB ports.

- Discovery shows current state and can be refreshed manually.
- A connect service is a connection entry point; it does not enter a pairing code.
- Complete pairing first when the peer is not yet paired.

## Nearby ADB scan behavior

The nearby discovery can also be used before you save a final session to fill a `TCP` address directly from the scan result. Pairing services still require pairing flow first, but discovered TLS services and TCP endpoints can be copied to the session editor immediately.

## Connection states

- Remote control: ADB and the scrcpy video/control path are active.
- ADB connected: ADB is active, but remote video is not currently open.
- Connecting: a connection attempt is in progress.
- Disconnected: the session has no usable connection.

## Common errors

- Unauthorized device: approve the ADB authorization prompt on the target.
- Unreachable port: check host, port, and network reachability.
- Paired but cannot connect: do not reuse the pairing port as the connection port.
- IPv6 error: enter a standard address and let the session normalize it.
