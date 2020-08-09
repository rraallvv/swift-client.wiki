**STRUCT**

# `SyncStatus`

```swift
public struct SyncStatus : Decodable
```

> Syncing status returned by the server.

## Properties
### `startingBlock`

```swift
public var startingBlock: Int
```

> The block at which the import started (will only be reset, after the sync reached his head).

### `currentBlock`

```swift
public var currentBlock: Int
```

> The current block, same as blockNumber.

### `highestBlock`

```swift
public var highestBlock: Int
```

> The estimated highest block.
