**STRUCT**

# `WorkInstructions`

```swift
public struct WorkInstructions : Decodable
```

> Work instructions receipt returned by the server.

## Properties
### `data`

```swift
public var data: String
```

> Hex-encoded block header. This is what should be passed through the hash function.
> The last 4 bytes describe the nonce, the 4 bytes before are the current timestamp.
> Most implementations allow the miner to arbitrarily choose the nonce and to update the timestamp without requesting new work instructions.

### `suffix`

```swift
public var suffix: String
```

> Hex-encoded block without the header. When passing a mining result to submitBlock, append the suffix to the data string with selected nonce.

### `target`

```swift
public var target: Int
```

> Compact form of the hash target to submit a block to this client.

### `algorithm`

```swift
public var algorithm: String
```

> Field to describe the algorithm used to mine the block. Always nimiq-argon2 for now.
