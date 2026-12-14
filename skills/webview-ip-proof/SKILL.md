# WebView IP Proof

Prove a WebView really changed country before naming a cause.

## Layers

Separate system VPN, per-app VPN scope, HTTP proxy, SSH tunnel, and the WebView itself. A failure in one layer is evidence about that layer only.

## Proof points

- Recent VPN handshake and growing transfer counters, not an "up" label alone
- AllowedIPs covering the expected traffic, such as `0.0.0.0/0` for all IPv4
- Per-app scope includes the app holding the WebView
- IP check run inside the same WebView, after closing and reopening it
- Observed IP and country compared with the expected tunnel endpoint

## Rules

- With a system VPN active, a proxy override of direct is correct; the VPN works below the WebView.
- A proxy refusing CONNECT means that proxy rejected that destination.
- An SSH tunnel must point at a port that actually serves SSH.
- Change one layer at a time and retest after each change.
