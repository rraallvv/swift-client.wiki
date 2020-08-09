**ENUM**

# `Error`

```swift
public enum Error: Swift.Error, Equatable
```

> Thrown when something when wrong with the JSONRPC request.

## Cases
### `internalError(_:)`

```swift
case internalError(_ message: String)
```

> Internal error during a JSON RPC request.

### `remoteError(_:)`

```swift
case remoteError(_ message: String)
```

> Exception on the remote server.

### `connectionError(_:)`

```swift
case connectionError(_ message: String)
```

> Error with connection.
