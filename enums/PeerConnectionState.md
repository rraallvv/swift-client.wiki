**ENUM**

# `PeerConnectionState`

```swift
public enum PeerConnectionState : Int, Decodable
```

> Peer connection state returned by the server.

## Cases
### `new`

```swift
case new = 1
```

> New connection.

### `connecting`

```swift
case connecting = 2
```

> Connecting.

### `connected`

```swift
case connected = 3
```

> Connected.

### `negotiating`

```swift
case negotiating = 4
```

> Negotiating connection.

### `established`

```swift
case established = 5
```

> Connection established.

### `closed`

```swift
case closed = 6
```

> Connection closed.
