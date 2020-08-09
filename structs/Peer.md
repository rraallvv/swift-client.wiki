**STRUCT**

# `Peer`

```swift
public struct Peer : Decodable
```

> Peer information returned by the server.

## Properties
### `id`

```swift
public var id: String
```

> Peer id.

### `address`

```swift
public var address: String
```

> Peer address.

### `addressState`

```swift
public var addressState: PeerAddressState
```

> Peer address state.

### `connectionState`

```swift
public var connectionState: PeerConnectionState?
```

> Peer connection state.

### `version`

```swift
public var version: Int?
```

> Node version the peer is running.

### `timeOffset`

```swift
public var timeOffset: Int?
```

> Time offset with the peer (in miliseconds).

### `headHash`

```swift
public var headHash: Hash?
```

> Hash of the head block of the peer.

### `latency`

```swift
public var latency: Int?
```

> Latency to the peer.

### `rx`

```swift
public var rx: Int?
```

> Received bytes.

### `tx`

```swift
public var tx: Int?
```

> Sent bytes.
