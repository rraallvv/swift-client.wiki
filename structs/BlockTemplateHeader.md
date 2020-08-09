**STRUCT**

# `BlockTemplateHeader`

```swift
public struct BlockTemplateHeader : Decodable
```

> Block template header returned by the server.

## Properties
### `version`

```swift
public var version: Int
```

> Version in block header.

### `prevHash`

```swift
public var prevHash: Hash
```

> 32-byte hex-encoded hash of the previous block.

### `interlinkHash`

```swift
public var interlinkHash: Hash
```

> 32-byte hex-encoded hash of the interlink.

### `accountsHash`

```swift
public var accountsHash: Hash
```

> 32-byte hex-encoded hash of the accounts tree.

### `nBits`

```swift
public var nBits: Int
```

> Compact form of the hash target for this block.

### `height`

```swift
public var height: Int
```

> Height of the block in the block chain (also known as block number).
