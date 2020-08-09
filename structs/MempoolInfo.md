**STRUCT**

# `MempoolInfo`

```swift
public struct MempoolInfo : Decodable
```

> Mempool information returned by the server.

## Properties
### `total`

```swift
public var total: Int
```

> Total number of pending transactions in mempool.

### `buckets`

```swift
public var buckets: [Int]
```

> Array containing a subset of fee per byte buckets from [10000, 5000, 2000, 1000, 500, 200, 100, 50, 20, 10, 5, 2, 1, 0] that currently have more than one transaction.

### `transactionsPerBucket`

```swift
public var transactionsPerBucket: [Int:Int]
```

> Number of transaction in the bucket. A transaction is assigned to the highest bucket of a value lower than its fee per byte value.

## Methods
### `init(from:)`

```swift
public init(from decoder: Decoder) throws
```

#### Parameters

| Name | Description |
| ---- | ----------- |
| decoder | The decoder to read data from. |