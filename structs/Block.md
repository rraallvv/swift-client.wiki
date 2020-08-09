**STRUCT**

# `Block`

```swift
public struct Block : Decodable
```

> Block returned by the server.

## Properties
### `number`

```swift
public var number: Int
```

> Height of the block.

### `hash`

```swift
public var hash: Hash
```

> Hex-encoded 32-byte hash of the block.

### `pow`

```swift
public var pow: Hash
```

> Hex-encoded 32-byte Proof-of-Work hash of the block.

### `parentHash`

```swift
public var parentHash: Hash
```

> Hex-encoded 32-byte hash of the predecessor block.

### `nonce`

```swift
public var nonce: Int
```

> The nonce of the block used to fulfill the Proof-of-Work.

### `bodyHash`

```swift
public var bodyHash: Hash
```

> Hex-encoded 32-byte hash of the block body Merkle root.

### `accountsHash`

```swift
public var accountsHash: Hash
```

> Hex-encoded 32-byte hash of the accounts tree root.

### `difficulty`

```swift
public var difficulty: String
```

> Block difficulty, encoded as decimal number in string.

### `timestamp`

```swift
public var timestamp: Int
```

> UNIX timestamp of the block

### `confirmations`

```swift
public var confirmations: Int
```

> Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).

### `miner`

```swift
public var miner: String
```

> Hex-encoded 20 byte address of the miner of the block.

### `minerAddress`

```swift
public var minerAddress: Address
```

> User friendly address (NQ-address) of the miner of the block.

### `extraData`

```swift
public var extraData: String
```

> Hex-encoded value of the extra data field, maximum of 255 bytes.

### `size`

```swift
public var size: Int
```

> Block size in byte.

### `transactions`

```swift
public var transactions: [Any]
```

> Array of transactions. Either represented by the transaction hash or a Transaction object.

## Methods
### `init(from:)`

```swift
public init(from decoder: Decoder) throws
```

#### Parameters

| Name | Description |
| ---- | ----------- |
| decoder | The decoder to read data from. |