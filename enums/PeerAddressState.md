**ENUM**

# `PeerAddressState`

```swift
public enum PeerAddressState : Int, Decodable
```

> Peer address state returned by the server.

## Cases
### `new`

```swift
case new = 1
```

> New peer.

### `established`

```swift
case established = 2
```

> Established peer.

### `tried`

```swift
case tried = 3
```

> Already tried peer.

### `failed`

```swift
case failed = 4
```

> Peer failed.

### `banned`

```swift
case banned = 5
```

> Balled peer.
