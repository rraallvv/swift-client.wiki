**STRUCT**

# `TransactionReceipt`

```swift
public struct TransactionReceipt : Decodable
```

> Transaction receipt returned by the server.

## Properties
### `transactionHash`

```swift
public var transactionHash: Hash
```

> Hex-encoded hash of the transaction.

### `transactionIndex`

```swift
public var transactionIndex: Int
```

> Integer of the transactions index position in the block.

### `blockHash`

```swift
public var blockHash: Hash
```

> Hex-encoded hash of the block where this transaction was in.

### `blockNumber`

```swift
public var blockNumber: Int
```

> Block number where this transaction was in.

### `confirmations`

```swift
public var confirmations: Int
```

> Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).

### `timestamp`

```swift
public var timestamp: Int
```

> Timestamp of the block where this transaction was in.
