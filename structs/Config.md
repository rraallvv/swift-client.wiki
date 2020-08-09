**STRUCT**

# `Config`

```swift
public struct Config
```

> Used in convenience initializer in the NimiqClient class.

## Properties
### `scheme`

```swift
public var scheme: String
```

> Protocol squeme, `"http"` or `"https"`.

### `user`

```swift
public var user: String
```

> Authorized user.

### `password`

```swift
public var password: String
```

> Password for the authorized user.

### `host`

```swift
public var host: String
```

> Host IP address.

### `port`

```swift
public var port: Int
```

> Host port.

## Methods
### `init(scheme:user:password:host:port:)`

```swift
public init(scheme: String = "http", user: String = "", password: String = "", host: String = "127.0.0.1", port: Int = 8648)
```

> Config initialization.
> - Parameter scheme: Protocol squeme, `"http"` or `"https"`.
> - Parameter user: Authorized user.
> - Parameter password: Password for the authorized user.
> - Parameter host: Host IP address.
> - Parameter port: Host port.

#### Parameters

| Name | Description |
| ---- | ----------- |
| scheme | Protocol squeme, `"http"` or `"https"`. |
| user | Authorized user. |
| password | Password for the authorized user. |
| host | Host IP address. |
| port | Host port. |