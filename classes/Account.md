**CLASS**

# `Account`

```swift
public class Account: Decodable
```

> Normal Nimiq account object returned by the server.

## Properties
### `id`

```swift
public var id: String
```

> Hex-encoded 20 byte address.

### `address`

```swift
public var address: String
```

> User friendly address (NQ-address).

### `balance`

```swift
public var balance: Int
```

> Balance of the account (in smallest unit).

### `type`

```swift
public var type: AccountType
```

> The account type associated with the account.
