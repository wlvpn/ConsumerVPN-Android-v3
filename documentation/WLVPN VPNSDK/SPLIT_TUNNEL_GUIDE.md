# Split Tunnel Guide

This document provides comprehensive guidance on using split tunnel functionality in the VPN SDK v2.

## Table of Contents

1. [Split Tunnel Overview](#split-tunnel-overview)
2. [Split Tunnel Modes](#split-tunnel-modes)
3. [Split Tunnel Configuration](#split-tunnel-configuration)
4. [Important Considerations](#important-considerations)

## Split Tunnel Overview

Split tunneling lets you control which apps and which domains/IPs are routed through the VPN.
The two are independent dimensions, each with its own mode:

- `SplitTunnelMode` controls apps — *exclude selected apps from the VPN* or
  *route only selected apps through the VPN*.
- `SplitTunnelDomainMode` controls domains and IPs — *exclude selected domains from the VPN* or
  *route only selected domains through the VPN*.

They can be combined, and traffic goes through the VPN only when both allow it. With
`AllowedApps` and `AllowedDomains` together, only the listed apps reach the listed domains through
the VPN. Android keeps a single route table for every app in the VPN, so there is no way to route
"these apps, plus these domains for every app".

### Supported Protocols

Both dimensions, in both directions, are available for all VPN protocols:

- **WireGuard**
- **OpenVPN**
- **IKEv2**

### Platform Requirements

Split tunneling support varies by Android version:

- **App-based split tunneling**: Requires Android 5.1+ (API level 22+)
- **`AllowedDomains`**: Supported on every Android version the SDK supports
- **`DisallowedDomains`**: Requires Android 13+ (API level 33+)

Below Android 13, `DisallowedDomains` has no effect: the excluded domains stay inside the tunnel
rather than leaving it.

### Migration from SDK v1

In VPN SDK v2, the split tunneling configuration has been simplified and integrated into the
protocol settings:

**SDK v1 (Legacy)**:
```kotlin
VpnConnectionConfiguration
  .Builder(credentials.username, credentials.password)
  .splitTunnelApps(splitTunnelWhitelist)
  .domains(domainsWhitelist)
  .build()
```

**SDK v2 (Current)**:
```kotlin
VpnProtocolSettings.WireGuard(
    splitTunnelMode = SplitTunnelMode.DisallowedApps(splitTunnelAppsList),
    splitTunnelDomainMode = SplitTunnelDomainMode.DisallowedDomains(splitTunnelDomainsList),
    // ... other settings
)
```

## Split Tunnel Modes

### App-based modes

App-based split tunneling is controlled by `SplitTunnelMode`, a sealed interface with three
states:

```kotlin
sealed interface SplitTunnelMode {

    data object Disabled : SplitTunnelMode

    data class DisallowedApps(val apps: List<String>) : SplitTunnelMode

    data class AllowedApps(val apps: List<String>) : SplitTunnelMode
}
```

| Mode | Behavior |
|---|---|
| `Disabled` | All app traffic routes through the VPN. |
| `DisallowedApps(apps)` | Listed apps bypass the VPN; everything else routes through the VPN. |
| `AllowedApps(apps)` | Only listed apps route through the VPN; everything else bypasses the VPN. |

**Empty-list behavior:**
- `DisallowedApps(emptyList())` is equivalent to `Disabled` — all traffic routes through the VPN.
  Prefer `Disabled` explicitly for clarity at the call site.
- `AllowedApps(emptyList())` keeps its literal meaning: no app traffic routes through the VPN
  (only the SDK host package, which is always tunneled).

### Domain-based modes

Domain-based split tunneling is controlled by `SplitTunnelDomainMode`, which mirrors the
app-based interface:

```kotlin
sealed interface SplitTunnelDomainMode {

    data object Disabled : SplitTunnelDomainMode

    data class DisallowedDomains(val domains: List<String>) : SplitTunnelDomainMode

    data class AllowedDomains(val domains: List<String>) : SplitTunnelDomainMode
}
```

| Mode | Behavior |
|---|---|
| `Disabled` | No domain-based split tunneling is applied. |
| `DisallowedDomains(domains)` | Listed domains bypass the VPN; everything else routes through the VPN. |
| `AllowedDomains(domains)` | Only listed domains route through the VPN; everything else bypasses the VPN. |

**Empty-list behavior:** `DisallowedDomains` or `AllowedDomains` with an empty or blank list is
rejected, and `connectToVpn` emits `ConnectToVpnResponse.EmptySplitTunnelDomains`. Use `Disabled`
instead.

**Supported Domain/IP Formats:**
- Domain names: `"example.com"`, `"www.google.com"`
- IPv4 addresses: `"192.168.1.1"`, `"10.0.0.1"`
- IPv6 addresses: `"2001:db8::1"`, `"fe80::1"`

## Split Tunnel Configuration

### WireGuard

```kotlin
val wireGuardSettings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.DisallowedApps(
        listOf(
            "com.google.android.youtube",
            "com.spotify.music",
            "com.netflix.mediaclient"
        )
    ),
    splitTunnelDomainMode = SplitTunnelDomainMode.DisallowedDomains(
        listOf(
            "www.netflix.com",
            "www.spotify.com",
            "api.local.company.com"
        )
    ),
    dns = DnsSettings.Default,
    authMode = WireGuardAuthMode.BearerToken,
    multihopConnection = MultihopConnection.Disabled
)
```

### OpenVPN — reverse mode on both dimensions

```kotlin
val openVpnSettings = VpnProtocolSettings.OpenVpn(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.AllowedApps(
        listOf(
            "com.banking.app",
            "com.work.email.client"
        )
    ),
    splitTunnelDomainMode = SplitTunnelDomainMode.AllowedDomains(
        listOf(
            "www.company.com",
            "internal.corporate.net"
        )
    ),
    dns = DnsSettings.Default,
    port = 443,
    internetProtocol = InternetProtocol.UDP,
    overrideMtu = false,
    reconnectOnDisconnect = true,
    isScrambleOn = false,
    configurationAttachments = emptyList(),
    useIpConnection = false,
    multihopConnection = MultihopConnection.Disabled
)
```

### IKEv2

```kotlin
val ikev2Settings = VpnProtocolSettings.IKEv2(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.DisallowedApps(
        listOf(
            "com.microsoft.teams",
            "com.zoom.videomeetings"
        )
    ),
    splitTunnelDomainMode = SplitTunnelDomainMode.DisallowedDomains(
        listOf(
            "www.teams.microsoft.com",
            "www.zoom.us",
            "meet.google.com"
        )
    ),
    dns = DnsSettings.Default,
    useIpConnection = false
)
```

## Important Considerations

### App-Based Split Tunneling

- Package names must be exact (case-sensitive)
- Apps must be installed on the device to take effect
- System apps may behave differently than user apps
- `AllowedApps` restricts the VPN to only the listed apps — make sure the list includes every
  app that should reach the internet through the VPN
- The SDK host package is always tunneled. The SDK reaches internal endpoints through the
  tunnel, so it is added to `AllowedApps` and removed from `DisallowedApps` automatically

### Domain-Based Split Tunneling

- Apart from rejecting an empty list, the SDK does not validate split tunnel inputs, so consider
  validating them client-side
- IP addresses (IPv4/IPv6) are supported alongside domain names
- Surrounding whitespace is trimmed from each entry
- Entries that are neither a valid IP nor a valid domain name are ignored
- Each entry covers only its exact hostname, not its subdomains

#### Resolution happens once

Domain names are resolved to IP addresses once, through the device's DNS before the tunnel is up,
and the resulting routes are fixed for the life of that connection. Android freezes a VPN's routes when
the interface is created, so they cannot be refreshed without rebuilding the tunnel.

A domain whose addresses change after connecting keeps the addresses captured at connect time
until the next connection. This matters most for CDN-backed domains, which rotate addresses
frequently, and for geo DNS domains, which can resolve differently through the VPN DNS. It
matters more in `AllowedDomains` than in `DisallowedDomains`: an address the SDK did not capture
is an address that stays *outside* the tunnel.

#### Reverse mode (AllowedDomains)

`AllowedDomains` restricts the VPN to the listed domains only. A few consequences are worth
planning for.

**The listed domains are looked up outside the tunnel.** The lookup goes through the device's DNS
before the tunnel exists, so unless the device uses Private DNS, the network's DNS provider can see
the very domains being protected.

**The connection fails when no domain resolves.** Entries that fail to resolve are skipped and the
rest still apply. When none of the hostnames resolve, which usually means DNS is down, the
connection ends in `VpnState.DisconnectedError` instead of reporting a connection that protects
none of the domains.

**Security caveat: the connection can succeed while protecting nothing.** The SDK adds its API host
to the route set, and it counts as one of the hostnames. If none of the listed domains resolve but
the API host does, the connection still reports `Connected`, and all of their traffic goes over the
physical network. Check client-side that the listed domains resolve.

**`fetchGeoLocation` reports the VPN IP.** The SDK's API host is added to the routes, so the
lookup goes through the tunnel.

**`allowLan` has no effect.** In this mode everything not listed already bypasses the VPN, the
LAN included, so the flag is ignored on all three protocols.

**Some entries are always routed.** A few endpoints are reached through the tunnel, so they're
added to the route set regardless of the configured list:

- The tunnel's DNS servers. Without them, name resolution breaks for the very domains being
  tunneled.

**IPv6 depends on the protocol.** WireGuard and OpenVPN route the domains' IPv6 addresses through
the VPN. Other IPv6 traffic bypasses the VPN when the tunnel has an IPv6 address or a domain
resolves to one, and is blocked otherwise. IKEv2 blocks IPv6 entirely, including the domains' own
IPv6 addresses.

### Platform Limitations

- Android 5.0 and below: No app-based split tunneling support
- Android 12 and below: No `DisallowedDomains` support.
  See [Platform Requirements](#platform-requirements)
- Always-on VPN with "Block connections without VPN" (lockdown) isn't supported with
  `AllowedDomains`. It blocks any traffic that has no route through the tunnel, so everything
  outside the list is dropped rather than sent over the physical network
