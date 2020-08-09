**STRUCT**

# `Transaction`

```swift
public struct Transaction : Decodable
```

> Transaction returned by the server.

## Properties
### `hash`

```swift
public var hash: Hash
```

> Hex-encoded hash of the transaction.

### `blockHash`

```swift
public var blockHash: Hash?
```

> Hex-encoded hash of the block containing the transaction.

### `blockNumber`

```swift
public var blockNumber: Int?
```

> Height of the block containing the transaction.

### `timestamp`

```swift
public var timestamp: Int?
```

> UNIX timestamp of the block containing the transaction.

### `confirmations`

```swift
public var confirmations: Int? = 0
```

> Number of confirmations of the block containing the transaction.

### `transactionIndex`

```swift
public var transactionIndex: Int?
```

> Index of the transaction in the block.

### `from`

```swift
public var from: String
```

> Hex-encoded address of the sending account.

### `fromAddress`

```swift
public var fromAddress: Address
```

> Nimiq user friendly address (NQ-address) of the sending account.

### `to`

```swift
public var to: String
```

> Hex-encoded address of the recipient account.

### `toAddress`

```swift
public var toAddress: Address
```

> Nimiq user friendly address (NQ-address) of the recipient account.

### `value`

```swift
public var value: Int
```

> Integer of the value (in smallest unit) sent with this transaction.

### `fee`

```swift
public var fee: Int
```

> Integer of the fee (in smallest unit) for this transaction.

### `data`

```swift
public var data: String? = nil
```

> Hex-encoded contract parameters or a message.

### `flags`

```swift
public var flags: Int
```

> Bit-encoded transaction flags.
