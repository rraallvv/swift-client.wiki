**CLASS**

# `HTLC`

```swift
public class HTLC : Account
```

> Hashed Timelock Contract object returned by the server.

## Properties
### `sender`

```swift
public var sender: String
```

> Hex-encoded 20 byte address of the sender of the HTLC.

### `senderAddress`

```swift
public var senderAddress: String
```

> User friendly address (NQ-address) of the sender of the HTLC.

### `recipient`

```swift
public var recipient: String
```

> Hex-encoded 20 byte address of the recipient of the HTLC.

### `recipientAddress`

```swift
public var recipientAddress: String
```

> User friendly address (NQ-address) of the recipient of the HTLC.

### `hashRoot`

```swift
public var hashRoot: String
```

> Hex-encoded 32 byte hash root.

### `hashAlgorithm`

```swift
public var hashAlgorithm: Int
```

> Hash algorithm.

### `hashCount`

```swift
public var hashCount: Int
```

> Number of hashes this HTLC is split into.

### `timeout`

```swift
public var timeout: Int
```

> Block after which the contract can only be used by the original sender to recover funds.

### `totalAmount`

```swift
public var totalAmount: Int
```

> The total amount (in smallest unit) that was provided at the contract creation.
