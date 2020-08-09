**STRUCT**

# `Wallet`

```swift
public struct Wallet: Decodable
```

> Nimiq wallet returned by the server.

## Properties
### `id`

```swift
public var id: String
```

> Hex-encoded 20 byte address.

### `address`

```swift
public var address: String
```

> User friendly address (NQ-address).

### `publicKey`

```swift
public var publicKey: String
```

> Hex-encoded 32 byte Ed25519 public key.

### `privateKey`

```swift
public var privateKey: String?
```

> Hex-encoded 32 byte Ed25519 private key.
