**STRUCT**

# `BlockTemplate`

```swift
public struct BlockTemplate : Decodable
```

> Block template returned by the server.

## Properties
### `header`

```swift
public var header: BlockTemplateHeader
```

> Block template header returned by the server.

### `interlink`

```swift
public var interlink: String
```

> Hex-encoded interlink.

### `body`

```swift
public var body: BlockTemplateBody
```

> Block template body returned by the server.

### `target`

```swift
public var target: Int
```

> Compact form of the hash target to submit a block to this client.
