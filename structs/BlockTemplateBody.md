**STRUCT**

# `BlockTemplateBody`

```swift
public struct BlockTemplateBody : Decodable
```

> Block template body returned by the server.

## Properties
### `hash`

```swift
public var hash: Hash
```

> 32-byte hex-encoded hash of the block body.

### `minerAddr`

```swift
public var minerAddr: String
```

> 20-byte hex-encoded miner address.

### `extraData`

```swift
public var extraData: String
```

> Hex-encoded value of the extra data field.

### `transactions`

```swift
public var transactions: [String]
```

> Array of hex-encoded transactions for this block.

### `prunedAccounts`

```swift
public var prunedAccounts: [String]
```

> Array of hex-encoded pruned accounts for this block.

### `merkleHashes`

```swift
public var merkleHashes: [Hash]
```

> Array of hex-encoded hashes that verify the path of the miner address in the merkle tree.
> This can be used to change the miner address easily.
