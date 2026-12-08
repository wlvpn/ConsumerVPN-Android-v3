# SDK Usage

1. [Kotlin's Flow and threading](#kotlins-flow-and-threading)
2. [Response sealed classes](#response-sealed-classes)
3. [Updating servers list and cache](#updating-servers-list-and-cache)
4. [Connectivity Flows and background VPN Service lifecycle](#connectivity-flows-and-background-vpn-service-lifecycle)
5. [Usage samples](#usage-samples)
    1. [Login](#login)
    2. [Find servers/cities/countries](#find-serverscitiescountries)
        1. [All servers](#all-servers)
        2. [Find the US country](#find-the-us-country)
        3. [Find the Dallas city](#find-the-dallas-city)
        4. [All Cities in the US](#all-cities-in-the-us)
        5. [All servers in Dallas](#all-servers-in-dallas)
    3. [Vpn connection](#vpn-connection)
        1. [Ask for VPN permissions](#ask-for-vpn-permissions)
        2. [Create the VpnProtocolSettings object](#create-the-vpnprotocolsettings-object)
        3. [Establish a connection](#establish-a-connection)
    4. [Listen to VPN state changes](#listen-to-vpn-state-changes)
    5. [Partner DNS Settings](#partner-dns-settings) 
    6. [Token based authentication](#token-based-authentication)
    7. [Multihop connection](#multihop-connection)
    8. [Quantum Resistant](#quantum-resistant)
6. [Default Geolocation settings](#default-geolocation-settings)

## Kotlin's Flow and threading

---

All of the SDK's methods return a Kotlin's Flow object, with no dispatchers set to let the client
decide when to use them upon collecting the flow.

Additionaly, almost all methods only emit one status (some exceptions include `lisetToVpnState()`), 
is recommended to use `.first()` or `.firstOrNull()` to ensure the
Flow is stopped after the first emission is finished.

```
vpnAccount.logout().first()...
```

As mentioned, the SDK doesn't handle any kind of threading (no dispatchers) on the flows returned;
because of that, you need to ensure to collect them using a proper Dispatcher for your
views/architecture:

```kotlin
class MyViewModel(
    private val vpnAccount: VpnAccount
) : ViewModel() {

    init {
        // Using an IO dispatcher
        viewModelScope.launch(Dispatchers.IO) {
            vpnAccount.getAccountInfo().first()
            //...
        }
    }
}
```

## Response sealed classes

The Response classes are a convinient way to provide insightful information about the method
execution.

Whe collecting the value from the flow is recommended to use a `when` to evaluate all of the
Response children:

```kotlin

val response = vpnAccount.logout()
    .catch {
        // Handle error
    }
    .first()

when (response) {
    LogoutResponse.Success -> {
        // Success logout
    }

    is LogoutResponse.UnableToLogout -> {
        // something happened and the logout faialed, 
        // more information can be found on the return throwable
        val failure = response.throwable
        // Handle the failure
    }

}

```

Each method have a Response class related, so Login has a LoginResponse, disconnect has a
DisconnectResponse and so on.

```kotlin
    fun login(userCredentials: UserCredentials): Flow<LoginResponse>

sealed class LoginResponse {
    object Success : LoginResponse()

    object EmptyPassword : LoginResponse()
    object EmptyUsername : LoginResponse()
    object NotConnected : LoginResponse()
    object InvalidCredentials : LoginResponse()
    object InvalidVpnSdkApiConfig : LoginResponse()
    object TooManyAttempts : LoginResponse()
    data class UnableToLogin(val throwable: Throwable) : LoginResponse()
    data class ServiceError(val code: Int, val reason: String?) : LoginResponse()
}

//....

fun getAccountInfo(): Flow<GetUserAccountResponse>

sealed class GetUserAccountResponse {

    data class Success(val accountInfo: UserAccount) : GetUserAccountResponse()
    object NotLoggedIn : GetUserAccountResponse()
    data class UnableToGetUserAccount(val throwable: Throwable) : GetUserAccountResponse()
}
```

## Updating servers list and cache

With a fresh install, the library doesn't auto fetch the server list.

Is recommended that you call `updateServers()`right after a successful
login and after that every 12hours to have up to date server information
(or with a pull down to refresh too), these calls are important in order to start a
VPN connection.

After calling the update methods, the server list is locally cached and
when you call any of `.findServers(), findCities(), findCountries()` is just a request to the
database.

See more here [SERVERS UPDATE](SERVERS_UPDATE.md)

## Connectivity Flows and background VPN Service lifecycle

The `connectToVpn(...)` and `disconnect()` returned flow are not bound to the background
VPN service and they just trigger an action to start or stop the service.

This means that if you call `connectToVpn(...)` and cancel the Flow's job it will not stop the VPN.

The background VPN service will live as long an active VPN connection is in progress, other wise
the service is not running.

## Usage samples

---

### Login

```kotlin
class LoginViewModel(
    private val vpnAccount: VpnAccount
) : ViewModel() {

    private val state = MutableLiveData<LoginEvent>()

    fun loginUser(username: String, pass: String) {
        // Creating the UserCredentials object
        val userCredential = UserCredentials(
            username = username,
            password = pass
        )

        // Calling login in a IO dispatcher
        viewModelScope.launch(Dispatchers.IO) {
            // Executing login...
            vpnAccount.login(userCredential)
                .map { response ->
                    // Map the LoginResponse to a LoginState
                    when (response) {
                        // Successful login, moving to main screen
                        LoginResponse.Success ->
                            LoginEvent.MoveToMainScreenEvent

                        // Error login in, handle them
                        LoginEvent.EmptyPassword ->
                            LoginEvent.EmptyPasswordEvent

                        LoginEvent.EmptyUsername ->
                            LoginEvent.EmptyUserNameEvent

                        LoginEvent.InvalidCredentials ->
                            LoginEvent.InvalidCredentialsEvent

                        LoginEvent.NotConnected ->
                            LoginEvent.NetworkErrorEvent

                        is LoginEvent.ServiceError,
                        is LoginEvent.UnableToLogin,
                        LoginEvent.TooManyAttempts,
                        LoginEvent.InvalidVpnSdkApiConfig ->
                            LoginEvent.ServiceErrorEvent

                    }.run {
                        state.postValue(this)
                    }
                }
        }
    }
}

```

### Find servers/cities/countries

You can retrieve the server list, the city list and country list with
`findServers()`, `findCities()` and `findCountries()`.

With no arguments, will retrieve the full list, you can filter the returned list with
`FindOpions` class, to find a single item, or multiple.

Bellow you can find some samples using these `findX` functions.

#### All servers

```kotlin
val allServers: List<Location.Server> = vpnConnection.findServers()
    .map { response ->
        when (response) {
            is FindServersResponse.Success -> response.servers

            else -> emptyList()
        }
    }.first()
```

#### Find the US country

```kotlin

val findOptions = FindCountriesOptions.ByCountryCode("us") // ISO country code

val usCountry: Location.Country? =
    vpnConnection.findCountries(findOptions)
        .map { response ->
            when (response) {
                // Take the first one of the list
                is FindCountriesResponse.Success ->
                    response.countries.first()

                else -> null
            }
        }.first()
```

#### Find the Dallas city

```kotlin

val findOptions = FindCityOptions.ByName(
    countryCode = "us", // ISO country code
    // city names are not standart, you can do this but is recommended to fetch the city with 
    // findCities() function
    name = "dallas"
)

val us: Location.City? =
    vpnConnection.findCities(findOptions)
        .map { response ->
            when (response) {
                // Take the first one of the list
                is FindCitiesResponse.Success ->
                    response.cities.first()

                else -> null
            }
        }.first()
```

#### All Cities in the US

```kotlin
val country: Location.Country = // ... fetch the country with findCountries(...)

val findOptions = FindCityOptions.ByCountry(country)

val citiesInUs: List<Location.City> =
    vpnConnection.findCities(findOptions)
        .map { response ->
            when (response) {
                is FindServersResponse.Success -> response.servers

                else -> emptyList()
            }
        }.first()
```

#### All servers in Dallas

```kotlin
val dallas: Location.City = // Find cityt with `findCities()`

val findServerOptions = FindCityOptions.ByCity(city)

val serversInDallas: List<Location.Server> =
    vpnConnection.findServers(findServerOptions).map { response ->
        when (response) {
            is FindServersResponse.Success -> response.servers

            else -> emptyList()
        }
    }.first()
```

### Vpn connection

#### Ask for VPN permissions

```kotlin
 VpnService.prepare(context)?.let { intent ->
    // Launch the activity for result with the given intent
}
```

#### Create the VpnProtocolSettings object

```kotlin

// Wireguard settings
val wireGuardSettings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default,
    authMode = WireGuardAuthMode.BearerToken
)

// IKEv2 settings
val ikev2Settings = VpnProtocolSettings.IKEv2(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default
)

// OpenVpn Settings
val openVpnSettings = VpnProtocolSettings.OpenVpn(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default,
    port = 443,
    internetProtocol = InternetProtocol.UDP,
    overrideMtu = false,
    reconnectOnDisconnect = true,
    isScrambleOn = false,
    configurationAttachments = emptyList()
)

```

#### Establish a connection

To select the desired location to connect to, the [LocationRequest] class has a simple way to find
the location by city name, server name, country code, or an existing [Location] object:


```kotlin
class ConnectionViewModel(
    val vpnConnection: VpnConnection,
) : ViewModel() {

    val vpnProtocolSettings = //... see how to create one in the sample above

    fun connectToServer(serverName: String) {
        connect(
            LocationRequest.ByServerName(servername)
        )
    }

    fun connectToNearest() {
        connect(
            LocationRequest.ByLocation(Location.Nearest)
        )
    }

    fun connectNearestInCountry(countryCode: String) {
        connect(
            LocationRequest.ByCountryCode(countryCode)
        )
    }

    fun connectNearestInCity(cityName: String, countryCode: String ) {
        connect(
            LocationRequest.ByCityName(cityName, countryCode)
        )
    }

    private fun connect(locationRequest: LocationRequest) {
        viewModelScope.launch(Disposables.IO) {
            vpnConnection.connectToVpn(
                locationRequest = locationRequest,
                vpnProtocolSettings = vpnProtocolSettings
            ).map { response ->
                when (response) {
                    ConnectToVpnResponse.Success -> // Change the ui

                    else -> // The connecion failed, alert the user
                }
            }.first()
        }
    }
}
```

The input strings are **not** case sensitive so, calling `LocationRequest.ByCountryCode("US")`
is the same as `LocationRequest.ByCountryCode("us")`.

### Listen to VPN state changes

```kotlin

class ConnectionViewModel(
    val vpnConnection: VpnConnection,
) : ViewModel() {

//...

    init {
        viewModelScope.launch(Dispatchers.IO) {
            vpnConnection.listenVpnState().collectLatest { response ->
                is ListenVpnStateResponse.Success ->
                when (response.vpnState) {

                    is VpnState.Connected ->
                    // Update connectes UI

                    is VpnState.Connecting ->
                    // Update connecting UI

                    is VpnState.Disconnected ->
                    // Update disconnected UI

                    is VpnState.DisconnectedError ->
                    // Update connection error UI

                }

                else -> // Listen state failed, update UI
            }
        }
    }
}

```

### Partner DNS Settings

The partner DNS can be selected upon creating a connection:

```kotlin
val wireGuardSettings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Partner,   //  -> Partner DNS
    authMode = WireGuardAuthMode.BearerToken
)
```

With this setting enabled the connection will use the provided Partner DNS.

>**NOTE**: If the partner DNS is not available for your account the `DsnSettings.Default`
will be used instead

### Token based authentication

To login a user using access/refresh tokens instead of credentials, use `LoginRequest.WithToken`
when calling `VpnAccount.login(...)`:


```kotlin

// Create the login request
val loginRequest = LoginRequest.WithToken(
    accessToken = "<valid_access_token>",
    refreshToekn = "<valid_refresh_token>"
)

// Call login
val loginResponse = vpnAccount.login(loginRequest).firstOrNull()

// Evaluate the response
when(loginResponse){
    
    LoginResponse.Success -> // Successfully logged in with tokens
    
    EmptyAccessToken -> // Access token string is blank
    
    EmptyRefreshToken -> // Refresh token string is blank
    
    InvalidAccessToken -> // The access token is not valid
    
    InvalidRefreshToken -> // The refresh token is not valid
    
    // other responses
    // ...
}
```

That's it, no other considerations is needed.

## Multihop Connection

The multihop feature enhances the anonymity and security of VPN connections by introducing an entry
and exit point, thereby adding an extra layer of protection to user data

The user's connection will entry through one server and exit through another one.

```mermaid
flowchart LR
    A((User's connection)) <--> B(Entry Server)
    B <--> C(Exit Server)
    C <--> D(((The web)))

```

To set up a Multihop connection, the entry and exit are set up separately;

> 1. Set the entry location in `vpnConnection.connectToVpn`  location argument
> 2. Set the exit location in the `VpnProtocolSettings` through the multihop settings :
>  ```
> VpnProtocolSettings.WireGuard(
>    ...
>    multihopConnection = MultihopConnection.Enabled(
>        exitCityRequest = theExitCity
>    )
> )
> ```

With only these changes the connection will be configured as Multihop.

Here is a sample of how to perform a simple connection:

```kotlin
val exitCityRequest = LocationRequest.ByCityName(
    name = "Dallas",
    countryCode = "US"
)

// Multihop is available in OpenVPN and WireGuard only
val wireguardSettings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default,  
    authMode = WireGuardAuthMode.BearerToken,
    multihopConnection = MultihopConnection.Enabled(
        exitCityRequest = exitCityRequest
    )
)

// Entry location could be any (nearest, country, server or city) in the end, the best city will
// be selected
val entryLocation = LocationRequest.ByCityName(
    name = "Tokyo",
    countryCode = "JP"
)

vpnConnection.connectToVpn(
    location =  entryLocation,
    vpnProtocolSettings = wireguardSettings
)
```

this will start a connection starting in Tokyo, Japan and exiting through Dallas, US.

You can check what servers are used for Multihop calling `VpnConnection.getConnectionInfo`

```kotlin
val connectionInfo = vpnConnection.getConnectionInfo().firstOrNull()

when(connectionInfo){
    is CurrentMultihopConnection -> {
        val entryServer = connectionInfo.entryServer
        val exitServer = connectionInfo.exitServer
        
        println("Entry server: ${entryServer.name} Exit server: ${exitServer.name}")
    }
   // ...
}
```

### Multihop notes

1. This feature is only supported by OpenVPN and WireGuard.
2. The OpenVPN port and scramble settings are ignored when Multihop is enabled.
3. When using Nearest or Country as entry location, the best/nearest city will be used, for Server
location, its city will be used.

### Quantum Resistant

Quantum Resistant adds a post-quantum pre-shared key to a WireGuard connection using MLKEM
key exchange, making the tunnel resistant to future quantum attacks. It is configured via the
`quantumResistantMode` field on `VpnProtocolSettings.WireGuard` (and its Multihop variant). The
field defaults to `QuantumResistantMode.Disabled`.

There are two modes:

| Mode | Behaviour |
|---|---|
| `QuantumResistantMode.Enabled` | Traffic is blocked, the quantum resistant key exchange is attempted, and traffic is released once it succeeds. If it fails, the VPN is disconnected, unless the service disabled quantum resistance remotely (see [Remote disable (405)](#remote-disable-405)). |
| `QuantumResistantMode.Disabled` | Quantum resistant key exchange is skipped entirely and traffic is never blocked. |

#### Traffic blocking during the transition

The key exchange runs over the tunnel after it is connected, which means there is a window in
which the tunnel is up but its handshake is still classical. For as long as that window lasts,
`Enabled` restricts the connection to the internal range that holds the WireGuard peer API and
the DNS servers everything the exchange needs and nothing else and drops all other traffic.
It is released only once the pre-shared key is in place.

Because traffic is blocked for the whole transition, a failure can never fall back to the
classical tunnel: releasing traffic at that point is exactly what the blocking exists to
prevent. Any failure therefore disconnects the VPN and emits
`ConnectToVpnResponse.UnableToMakeConnectionQuantumResistant`. The one exception is a remote
disable by the service, described below, which is not a failure.

#### Remote disable (405)

Quantum resistance can be disabled remotely when the quantum resistant service has an issue. The
service then answers the first key exchange request with HTTP **405**. The transition stops, the
traffic blocked for it is restored, and the connection stays up on its classical handshake.
There are no server retries, and `connectToVpn` emits `ConnectToVpnResponse.Success`, so a
`Success` does not guarantee a quantum resistant connection while the service is disabled. Only if
restoring the traffic fails is the VPN disconnected, without any server retry either. That case
emits `ConnectToVpnResponse.ConnectToWireGuardFailure`, whose throwable message carries the reason
and the server tag, e.g. `[City Dallas][Attempt 1/3]: Unable to restore allowed IPs after a
remote disable`.

#### Retrying on another server

When the transition fails, the SDK first retries on another server before it reports the
failure. It makes up to **3 server attempts** in total, counting the first one:

- **Single-hop:** the failed server is dropped from the load balancer pool for the rest of the
  connect request, and a different server in the **same city** is picked. A fresh WireGuard
  connection is opened to it. If no other server is left in that city, the retries stop. Server
  features only narrow the retry when a city was requested, the same as for the first pick.
- **Multihop:** the backend picks the entry and exit servers, so the SDK asks it again for the
  same cities. The backend may return the same servers; the SDK can't exclude the failed ones.
- **Specific server:** when a single-hop connect request names a server
  (`LocationRequest.ByServerName`, or a `Location.Server`), that choice is honoured and only one
  attempt is made. Multihop always retries: its setup only keeps the city of a picked entry
  server and the backend chooses the servers, so there is no picked server to honour.

Each step of the key exchange keeps its own internal retries; those run inside every server
attempt. A disconnect requested while retrying stops the retries and the request ends with
`ConnectToVpnResponse.Success`, as with any aborted connection. The retries also stop when the
VPN does not report the failed tunnel as down within a few seconds.

Between two attempts, `listenVpnState()` reports `VpnState.Disconnected`, because the failed
tunnel is torn down, and then `VpnState.Connecting` again for the next attempt. A `Disconnected`
state during a connect request is therefore not final: wait for the `connectToVpn` result before
treating the connection as over.

The request always ends with the result of the last attempt. When the retries stop, that is its
quantum resistant failure. A retry can also fail for another reason, for example fetching the
WireGuard configuration of the new server; the request then ends with that failure instead.
Whether to fail or fall back to another protocol at that point is up to the client.

#### Tracking every failed attempt

Each failed transition is also emitted on the same `connectToVpn` flow as
`ConnectToVpnResponse.QuantumResistantAttemptFailed`, before the retry or the final result. It
carries the `cityName` and `serverName` of the attempt (the exit's for multi-hop), the `attempt`
number, `maxAttempts` and the same `reason` and `throwable` the final failure would carry. It is
emitted for every failed attempt, including the last one and a server the user picked, so a
request that fails three times emits it three times and then
`UnableToMakeConnectionQuantumResistant` (or the failure that stopped the retries). A request that
fails once and then connects emits it once and then `Success`.

It is never the last response of a request, so don't treat it as the result: keep collecting until
the flow completes, and don't map every non-`Success` response to a failure.

```kotlin
// Block traffic, attempt the quantum resistant key exchange, disconnect on failure
val settings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default,
    authMode = WireGuardAuthMode.BearerToken,
    multihopConnection = MultihopConnection.Disabled,
    quantumResistantMode = QuantumResistantMode.Enabled
)

// Disabled (default) — skip quantum resistant key exchange entirely
val noQrSettings = VpnProtocolSettings.WireGuard(
    allowLan = true,
    splitTunnelMode = SplitTunnelMode.Disabled,
    splitTunnelDomainMode = SplitTunnelDomainMode.Disabled,
    dns = DnsSettings.Default,
    authMode = WireGuardAuthMode.BearerToken,
    multihopConnection = MultihopConnection.Disabled,
    quantumResistantMode = QuantumResistantMode.Disabled  // default, can be omitted
)
```

Handle the failure response when using `Enabled`:

```kotlin
vpnConnection.connectToVpn(
    locationRequest = locationRequest,
    vpnProtocolSettings = settings
).map { response ->
    when (response) {
        ConnectToVpnResponse.Success -> // connected, tunnel is quantum resistant

        is ConnectToVpnResponse.QuantumResistantAttemptFailed -> {
            // One server attempt failed; not the result, the SDK retries or reports it next
            val attempt = "${response.attempt}/${response.maxAttempts} on ${response.cityName}"
        }

        is ConnectToVpnResponse.UnableToMakeConnectionQuantumResistant -> {
            // Quantum resistant key exchange failed — VPN was disconnected automatically
            val cause = response.throwable
            // `reason` is a diagnostic string for logs/telemetry (not a localized
            // user-facing message). It is prefixed with the server city tag and the server
            // attempt that failed, e.g. "[City Amsterdam][Attempt 3/3]: <message>"
            // (single-hop) or "[Entry: Amsterdam Exit: New York][Attempt 3/3]: <message>"
            // (multi-hop).
            val diagnostics = response.reason
        }

        else -> // other failures
    }
}.first()
```

> **NOTE**: Quantum Resistant is only available for WireGuard connections (single-hop and
> Multihop). It has no effect on OpenVPN or IKEv2.

### WireGuard MTU

On TV devices, WireGuard connections (single-hop and Multihop) size the tunnel MTU from the
network the device is using instead of the fixed 1280. A device counts as a TV when it runs in the
television UI mode or declares the Leanback feature, which covers Android TV, Google TV and Fire
TV. Every other device, phones and tablets included, keeps the fixed 1280. There is nothing to
configure.

| Case | Tunnel MTU |
|---|---|
| Not a TV device | 1280 |
| The network reports its MTU | network MTU − 80, kept between 1280 and 1420 |
| MTU not reported, Wi-Fi | 1420 |
| MTU not reported, mobile data | 1280 |
| MTU not reported, any other network, or it can't be read | 1420 |
| The app does not declare `ACCESS_NETWORK_STATE` | 1280 |

- **80** is the WireGuard overhead over IPv6 (IPv6 header 40, UDP 8, WireGuard 32).
- **1280** is the IPv6 minimum MTU, so IPv6 keeps working inside the tunnel.
- **1420** is a standard 1500 network minus that overhead, which is also WireGuard's own default.
  It caps networks with a larger MTU, such as jumbo frame LANs, whose path to the server is
  unlikely to carry more.
- On mobile data, only an MTU reported by the carrier is used. The modem interface usually reports
  a nominal 1500 that says nothing about the carrier's path, so it is ignored.

The MTU is picked once, when the connection starts. A later network change, for example from
Wi-Fi to mobile data, keeps that MTU until the next connection. A link narrower than the one the
device is connected to, such as a PPPoE modem (1492) behind Wi-Fi, is only taken into account when
the device reports that smaller MTU itself.

The network is read with the `ACCESS_NETWORK_STATE` permission, which is already a requirement in
the README. Apps that do not declare it keep the fixed 1280.

# Default Geolocation settings

You can now setup a custom Geo location object which will be used when the IPGeo service faces
a failure.

This new settings is part of the `VpnSdk.setup` object, it has a a US location by default; you
can change it as follows:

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

# Legacy IPGeo request

By default the geolocation is fetched from the VPN API, which requires a logged in user. When
there is no user session, `fetchGeoLocation()` cannot reach the service.

If you need the geolocation without a session (for example, before or while the user logs in),
you can enable the legacy IPGeo request, which does not require authentication. Once enabled,
every geolocation request goes to the legacy IPGeo service, including the one used to pick the
nearest server when connecting.

```kotlin
VpnSdk.setup(
    ... //configuration,
    featureCompatibility = FeatureCompatibility(
        enableLegacyIpGeoRequest = IpGeoCompat.Enabled()
    )
)
```

`IpGeoCompat.Enabled()` uses the default IPGeo host; pass an `IpGeoApi` to `IpGeoCompat.Enabled`
only if you need a different one. Leave the setting out (or use `IpGeoCompat.Disabled`) to keep
using the VPN API.
