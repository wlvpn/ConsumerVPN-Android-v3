# VPN SDK Changelog

## VPN SDK v2.9.4

### Improvements
- Updated Bouncy Castle (`org.bouncycastle:bcprov-jdk18on`) from 1.84 to 1.87, which fixes the
  known vulnerabilities reported for 1.84. The quantum resistant (ML-KEM) key exchange now uses
  the standard Bouncy Castle ML-KEM API, as the deprecated one it used was removed in 1.86. Its
  behavior is unchanged. SDK versions before this one fail the quantum resistant transition if the
  app forces Bouncy Castle 1.86 or newer.

### Breaking Changes
- Bouncy Castle 1.87 adds a `META-INF/LICENSE.md` file. If the app also bundles another library
  that ships this file, the build fails with `2 files found with path 'META-INF/LICENSE.md'`. To
  fix it, add the following to the app `build.gradle` under `android.packaging.resources`:

  ```kotlin
  android {
      packaging {
          resources {
              merges += "/META-INF/LICENSE.md"
          }
      }
  }
  ```

## VPN SDK v2.9.3

### Improvements
- Fixed WireGuard connections with `SplitTunnelDomainMode.AllowedDomains` failing with
  `PossiblePortBlockedFailure` shortly after connecting when a protected, partner or custom DNS is
  set. The connection now stays on WireGuard instead of falling back to another protocol.

## VPN SDK v2.9.2

### Improvements
- Added `FeatureCompatibility.enableLegacyIpGeoRequest`. With `IpGeoCompat.Enabled()` the
  geolocation is fetched from the legacy IPGeo service, which does not require a user session, so
  `fetchGeoLocation()` works before and during login. It also provides the geolocation used to pick
  the server for `Location.Nearest`. It is disabled by default, so the geolocation comes from the
  VPN API.
- Optimized WireGuard connections on TV devices: the tunnel now adapts to the network the device is
  using. No client changes are needed. [See WireGuard MTU](/documentation/USAGE.md#wireguard-mtu).

## VPN SDK v2.9.1

### Improvements
- Updated the WireGuard native library to upstream wireguard-android 1.0.20260315, with
  wireguard-go 0.0.20250522 and Go 1.24.3. This is an internal change, transparent for clients.
- Fixed WireGuard connections with `QuantumResistantMode.Enabled` that could stay connected but
  without internet access after the quantum resistant transition. The pre-shared key is now in
  place before the blocked traffic is released. A pre-shared key that fails to apply now fails the
  transition like any other quantum resistant failure, instead of the connection being reported as
  quantum resistant.
- Fixed a WireGuard tunnel that could stay up when the connection was disconnected while it was
  still being established. The tunnel is now taken down as soon as it is up, so `listenVpnState()`
  can briefly report `Connected` before `Disconnected`.

## VPN SDK v2.9.0

### New Items
- Traffic is now blocked while a WireGuard connection transitions to quantum resistant. The
  tunnel is restricted to the internal range holding the WireGuard peer API and the DNS servers
  for the duration of the MLKEM exchange, so no traffic is carried over a handshake that is still
  classical, and is released once the pre-shared key is in place.
- When the quantum resistant transition fails, the connection is now retried on another server
  before failing, up to 3 server attempts in total. Single-hop connections drop the failed server
  and pick a different one in the same city; Multihop connections ask the backend for the city pair
  again, and since the backend picks the servers it may return the same ones. A single-hop
  connection to a server the user picked is not retried. Between two attempts the VPN state goes
  through `Disconnected` before `Connecting` again, so a `Disconnected` state during a connect
  request is not final; wait for the `connectToVpn` result. The request ends with the result of
  the last attempt: once the attempts run out (or no other server is left), that is its quantum
  resistant failure, as before, and the failure's `reason` now carries the attempt, e.g.
  `[City Dallas][Attempt 3/3]: <message>`. A retry that fails for another reason, such as fetching
  the WireGuard configuration, ends the request with that failure instead.
- Quantum resistance can now be disabled remotely. When the quantum resistant service answers the
  first key exchange request with HTTP 405, the transition stops, the blocked traffic is restored
  and the connection stays up without quantum resistance. No server retry is made and
  `connectToVpn` reports `Success`.
- Added support for longer username and password for OpenVPN

### Breaking Changes
- `QuantumResistantMode.Enabled` now disconnects when the quantum resistant transition fails,
  instead of continuing over the classical tunnel. Since traffic is blocked for the whole
  transition, releasing it on failure would defeat the blocking. Use
  `QuantumResistantMode.Disabled` for a connection that never blocks traffic and never fails for
  quantum resistant reasons.
- `QuantumResistantMode.DisconnectOnFailure` has been removed. `Enabled` now has exactly the
  behaviour it described, so the two were indistinguishable; replace any use of it with
  `QuantumResistantMode.Enabled`.
- `connectToVpn` can now emit more than one response. Every failed quantum resistant transition is
  emitted as the new `ConnectToVpnResponse.QuantumResistantAttemptFailed` (city, server, attempt,
  max attempts, reason) before the retry or the final result. It is never the last response:
  clients that treat the first response, or any non-`Success` one, as the result must skip it and
  keep collecting until the flow completes.

### Known Issues
- While a quantum resistant transition is retried on another server, `listenVpnState()` briefly
  reports `Disconnected` for the failed tunnel before `Connecting` for the next attempt, so a
  client that reacts to every state change shows a short disconnect flicker. The `connectToVpn`
  result is not affected.

## VPN SDK v2.8.3

### New Items
- Added reverse split tunneling for domains. Domain-based split tunneling is now controlled by a
new `SplitTunnelDomainMode` sealed interface on every `VpnProtocolSettings` variant
(`WireGuard`, `OpenVpn`, `IKEv2`):
  - `SplitTunnelDomainMode.Disabled` — no domain-based split tunneling is applied.
  - `SplitTunnelDomainMode.DisallowedDomains(domains)` — listed domains bypass the VPN;
  everything else routes through the VPN. Equivalent to the previous `splitTunnelDomains`
  behavior.
  - `SplitTunnelDomainMode.AllowedDomains(domains)` — only listed domains route through the VPN;
  everything else bypasses the VPN. New reverse split tunneling mode.
- With `AllowedDomains`, the tunnel DNS servers are also routed through the VPN, plus the quantum
resistant API hosts on WireGuard when `QuantumResistantMode` is not `Disabled`. `allowLan`
has no effect in this mode, and the connection ends in `VpnState.DisconnectedError` when none of
the listed hostnames resolve. On WireGuard with quantum resistance on, the quantum resistant host
counts as one of them.

### Breaking Changes
- The `splitTunnelDomains: List<String>` field on `VpnProtocolSettings.WireGuard`,
`VpnProtocolSettings.OpenVpn`, and `VpnProtocolSettings.IKEv2` has been replaced by
`splitTunnelDomainMode: SplitTunnelDomainMode`. Migrate by wrapping existing lists with
`SplitTunnelDomainMode.DisallowedDomains(...)`, or pass `SplitTunnelDomainMode.Disabled` when no
domain split tunneling is desired. `DisallowedDomains` or `AllowedDomains` with an empty or blank
list is rejected with the new `ConnectToVpnResponse.EmptySplitTunnelDomains`, which a `when` over
`ConnectToVpnResponse` without an `else` branch must now handle.

  ```kotlin
  // Before
  splitTunnelDomains = listOf("example.com")

  // After
  splitTunnelDomainMode = SplitTunnelDomainMode.DisallowedDomains(listOf("example.com"))

  // Before
  splitTunnelDomains = emptyList()

  // After
  splitTunnelDomainMode = SplitTunnelDomainMode.Disabled
  ```

## VPN SDK v2.8.2
- New dedicated IP functionality [See dedicated IP](/documentation/DEDICATED_IP.md).

## VPN SDK v2.8.1

## Improvements
- Upgrades Android target SDK and compile SDK to 36

### New Items 
- Upgrades OpenVpn support version to 2.6, this is an internal change with transparent for clients.

## Improvements
- Fixes an edge case where the OpenVpn service could crash when the service automatically restarts
it.
- Improves PossiblePortBlocked validation, changed the port validation from TCP to UDP, changed
the timeout from 3 to 10 seconds.

## VPN SDK v2.8.0

### New Items
- Added reverse split tunneling. App-based split tunneling is now controlled by a new
`SplitTunnelMode` sealed class on every `VpnProtocolSettings` variant
(`WireGuard`, `OpenVpn`, `IKEv2`):
  - `SplitTunnelMode.Disabled` *(default)* — all app traffic routes through the VPN.
  - `SplitTunnelMode.DisallowedApps(apps)` — listed apps bypass the VPN; everything else
  routes through the VPN. Equivalent to the previous `splitTunnelApps` behavior.
  - `SplitTunnelMode.AllowedApps(apps)` — only listed apps route through the VPN; everything
  else bypasses the VPN. New reverse split tunneling mode.

### Breaking Changes
- The `splitTunnelApps: List<String>` field on `VpnProtocolSettings.WireGuard`,
`VpnProtocolSettings.OpenVpn`, and `VpnProtocolSettings.IKEv2` has been replaced by
`splitTunnelMode: SplitTunnelMode`. Migrate by wrapping existing lists with
`SplitTunnelMode.DisallowedApps(...)`, or pass `SplitTunnelMode.Disabled` when no app split
tunneling is desired. `DisallowedApps` with an empty list is equivalent to `Disabled`
(all traffic routes through the VPN). `AllowedApps` with an empty list keeps its literal
meaning: no app traffic routes through the VPN (only the SDK host package, which is always
tunneled).

  ```kotlin
  // Before
  splitTunnelApps = listOf("com.example.app")

  // After
  splitTunnelMode = SplitTunnelMode.DisallowedApps(listOf("com.example.app"))

  // Before
  splitTunnelApps = emptyList()

  // After
  splitTunnelMode = SplitTunnelMode.Disabled
  ```

## VPN SDK v2.7.2

### New Items
- Added `QuantumResistantMode` to `VpnProtocolSettings.WireGuard`, allowing clients to control
the quantum resistant behaviour per connection:
  - `QuantumResistantMode.Enabled` — quantum resistant is attempted; the connection
  proceeds without it if it fails.
  - `QuantumResistantMode.Disabled` *(default)* — quantum resistant is skipped entirely.
  - `QuantumResistantMode.DisconnectOnFailure` — quantum resistant is attempted; the VPN is
  disconnected and `ConnectToVpnResponse.UnableToQuantumEncryptConnectionFailure` is emitted on
  failure.

### Breaking Changes
- Clients must add the following exclusion to their app `build.gradle` under
  `android.packaging.resources` to avoid a build failure caused by Bouncy Castle's
  duplicate `OSGI-INF/MANIFEST.MF` (pulled in transitively by the quantum encryption
  dependency):

  ```kotlin
  android {
      packaging {
          resources {
              excludes += "/META-INF/versions/9/OSGI-INF/MANIFEST.MF"
          }
      }
  }
  ```

## VPN SDK v2.7.1

## Improvements
- Fixes 'VpnConnection.getConnectionInfo()' returning OpenVpn when connected to Double hop WireGuard

## VPN SDK v2.7.0

### New Items
-  Added a quantum resistance encryption for WireGuard connections, no actions needed for clients
to support it.
- Added 'ConnectToVpnResponse.UnableToQuantumEncryptConnection' response to the 
`VpnConnection.connectToVpn()` feature.

## VPN SDK v2.6.2

## Improvements

- Updated the OpenVPN connection response to align with other protocols. Previously, 
it returned a generic InvalidSession for token-related errors; it now returns the specific 
error (e.g., InvalidAccessToken, ExpiredAccessToken, ExpiredRefreshToken).
- Updated the OpenVPN protocol to automatically refresh the token if an authentication error 
occurs after a connection is established.

## VPN SDK v2.6.1

## Improvements
 - Adds 'VpnConnectionResponse.ServerUnhealthy(...)', responses to the 
'VpnConnection.connectToVpn()' feature; when trying to connect using WireGuard and 
the server is unhealthy/unavailable(not found) one of these responses will be sent throw the flow.
Additionally, the server will be removed from server list to let the load balancer to pick another
available server.
 - Upgrade WireGuard's GO to version '1.22.3'

## VPN SDK v2.6.0

### New Items

- Adds 'features' property to 'Location.Server', this is a set with the available features of the 
server (currently RamOnly is the only one supported)
- Adds 'isVirtual' property to 'Location.City', indicates if this city (and its servers) are virtual.
- Adds 'ByFeatures' and 'ByVirtual' classes to 'FindCityOptions'
- Adds 'features' property to 'ByName', 'ByCountry', 'ByCity' in 'FindServerOptions'
- Adds 'serverFeatures' argument to 'VpnConnection.connectToVpn(...)', this is used filter the server
candidates in the load balancer (currently, only available  to City locations).

## VPN SDK v2.5.0

## Improvements

- Adds 16KB Page Size support

## VPN SDK v2.4.1

### New Items
- Adds Api.mirrorDelay

## VPN SDK v2.4.0

## Improvements
- Upgrades Android target SDK and compile SDK to 35 
- Upgrades Gradle Wrapper from 8.0.1 to 8.14.3
- Upgrades Java compatibility to Java 17
- The after-connection health check now uses a built-in ping mechanism. The Android Inet ping has 
been deprecated on Android 35

### New Items
- Adds LoginRequest.WithAppUserId for VpnAccount.login
- Adds VpnAccount.updateDeferredAccount

### Breaking Changes
- The following responses in LoginResponse have been converted from object to data class:
  InvalidCredentials, TooManyAttempts, InvalidApiKey 

## VPN SDK v2.3.8

## Improvements
- Improves the restart VPN feature that mitigates notifications not dismissing after the app is
force closed (either by OS o memory)


## VPN SDK v2.3.7

### New Items

- VPN service now correctly restarts after the OS kills it due low memory or any other unexpected 
scenario.

### Breaking Changes

- `VpnConnection.alwaysOnTrigger(...)`  changed to `VpnConnection.onVpnRestartTrigger(...)`
- The lambda input for `VpnConnection.onVpnRestartTrigger(...)` is now a suspend lambda and
  is an extension of `VpnConnection` which, with this change is not needed to manage any threading
  inside the lambda.

## VPN SDK v2.3.6

### New Items
- Adds a new SDK configuration to allow client to set a fallback Geo location:
```kotlin
VpnSdk.setup(
    ... //configuration,
   geoLocationFallback = GeoLocationFallback(
     countryCode = "US",
     latitude = 39.8283,
     longitude = -98.5795,
   )
)
```

## VPN SDK v2.3.5

### New Items
- Adds `Detected API mirror failure` documentation

## VPN SDK v2.3.4

## Improvements
- Fixes an edge case with WireGuard not reporting correctly unexpected errors that could crash the app.
- Adds missing URL queries to the API mirrors.

## VPN SDK v2.3.3
- Proguard Rules for WireGuard:
    ```proguard
    -keep class com.wlvpn.wireguard.android.backend.GoBackend {
      public static void onNotifyHandshakeFailureCallback(int);
    }
    ```

### Improvements
- Pass allowlan parameter to Wireguard endpoint.
- Removes the forced background disconnect when a possible port block is detected.
- Fixes and edge case when notifying a handshake failure could generate a crash.
- Upgrades API version from v3.3 to v3.4.

### New Items
- Added a PotentialServiceDenial VPN state to reflect a repeated handshake failure scenarios. The implementer need to review its own VPN State mapping to match their intent on this new state, this state might be triggered also when the network connectivity is interrupted
- Added an option to skip the logout api call:
  ```kotlin
  vpnAccount.lougout(skipApiCall = true).collect{...}
  ```
- Added `X-API-Key:<API key>` to the servers API call.

## VPN SDK v2.3.2

### Improvements
- Improves always-on compatibility for OpenVPN, it'll also restart the VPN service if the application is restarted by the system.
- Fixes an issue where on refresh token expiration `ExpiredRefreshTokenFailure` wasn't being properly propagated.
- Fixed WireGuard crash when an invalid domain is used inside the split tunneling feature.
- Improved error consistency across all methods that interact with the WLVPN API.
- Fixes an edge case where the connection feature could return an empty flow.
- Improves refresh token management.

### New Items
- Introduces a new response for the `VpnConnection.connect` feature: 
  - `ConnectToVpnResponse.PossiblePortBlockedFailure`: Returned if the local network is possibly blocking the necessary ports to have a successful connection.(Only for WireGuard)

## VPN SDK v2.3.1

### New Items
- The VPN SDK is no longer obfuscated : The obfuscation needs to be done by the implementer. [See obfuscation rules](/documentation/PROGUARD.md).
- VPN disconnection after new VPN Connections the VPN SDK will disconnect of any active VPN connection before starting a new one.

### Improvements
- Mitigated ANRs thrown by IKEv2 protocol.
- All throwables included in error responses are no longer optional.

### Breaking Changes
- The VPN SDK is no longer obfuscated.

# VPN SDK Changelog

## VPN SDK v2.3.0

### New Items
- Optimize `VpnConnection.updateServers`: The method now uses API 3.3, which returns a smaller response.
- Updated `FeatureCompatibility`: Server list API selection used by `VpnConnection.updateServers` (previously called `oldScheduleMaintenance`). You can now select between versions.
- Proguard Rules for IKEv2:
    ```proguard
    -keep class org.strongswan.android.logic.CharonVpnService {
      private static java.lang.String getAndroidVersion();
      private static java.lang.String getDeviceString();
      private byte[][] getTrustedCertificates();
      public void updateStatus(int);
      public void updateImcState(int);
      public void addRemediationInstruction(java.lang.String);
      private byte[][] getTrustedCertificates();
      private byte[][] getUserCertificate();
      private java.security.PrivateKey getUserKey();
      native <methods>;
    }
    -keep class org.strongswan.android.logic.NetworkManager {
      <init>(android.content.Context);
      public void Register();
      public void Unregister();
    }
    -keep class org.strongswan.android.logic.CharonVpnService$BuilderAdapter {
      public synchronized <methods>;
    }
    ```
- Added `TooManyRequests` response to the `VpnConnection.connection` and `VpnConnection.fetchGeoLocation` features.

### Improvements
- Fixed incorrect Innactive account messages on VPN connections
- Improved API fallback mechanism 

### Breaking Changes
- None.

## VPN SDK v2.2.0

### New Items
- Multihop connection; this will allow the user's connection to enter through one city and exit through another.

### Breaking Changes
- None.

## VPN SDK v2.1.0

### New Items
- Added `getOpenVpnAvailablePorts()`: This method returns the available ports for the OpenVPN protocol, used to update the UI with the OpenVPN available ports or to create a connection request.
    ```kotlin
    val ports = getOpenVpnAvailablePorts()
                .map { if (it is Success) it.ports else emptyList() }
                .first()

    val scramblePorts = getOpenVpnAvailablePorts()
                       .map { if (it is Success) it.scramblePorts else emptyList() }
                       .first()
    ```
- Added `overrideIkev2RemoteId` option to the `PartnerConfiguration` settings. This should be left as default.
- Added `DnsSettings.Partner` to the DNS settings.
- Added metadata management methods in `VpnAccount`:
  - `getCollectionMetadata`
  - `putCollectionMetadata`
  - `clearCollectionMetadata`
- Added `LoginRequest.WithCredentials` and `LoginRequest.WithToken`, enabling token-based authentication.
- Added more relevant errors when the API key, access token, or refresh token are invalid/expired.

### Removed Items
- Removed the `updateProtocols()` method. No protocol update is required anymore.
- Removed `getOpenVpnInfo()`, `getIkev2Info()`, and `getWireGuardInfo()` methods. These methods only returned relevant data for OpenVPN. Replaced by `getOpenVpnAvailablePorts()`.
- Removed `forceWGServerSupport` and `manualIkev2RemoteId` options from `FeatureCompatibility`, these are now fully integrated into the common flow.

### Breaking Changes
- Removed fetch protocols endpoint call to reduce the initial setup complexity.
- Deprecated methods removed. Update implementations to use the new methods provided.

## VPN SDK v2.0

### Breaking Changes
- Initial version with major updates and changes that set the foundation for subsequent versions.
