**STRUCT**

# `OutgoingTransaction`

```swift
public struct OutgoingTransaction
```

> Used to pass the data to send transaccions.

## Properties
### `from`

```swift
public var from: Address
```

> The address the transaction is send from.

### `fromType`

```swift
public var fromType: AccountType? = .basic
```

> The account type at the given address.

### `to`

```swift
public var to: Address
```

> The address the transaction is directed to.

### `toType`

```swift
public var toType: AccountType? = .basic
```

> The account type at the given address.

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

## Methods
### `init(from:fromType:to:toType:value:fee:data:)`

```swift
public init(from: Address, fromType: AccountType? = .basic, to: Address, toType: AccountType? = .basic, value: Int, fee: Int, data: String? = nil)
```

> OutgoingTransaction initialization.
> - Parameter from: The address the transaction is send from.
> - Parameter fromType: The account type at the given address.
> - Parameter to: The address the transaction is directed to.
> - Parameter toType: The account type at the given address.
> - Parameter value: Integer of the value (in smallest unit) sent with this transaction.
> - Parameter fee: Integer of the fee (in smallest unit) for this transaction.
> - Parameter data: Hex-encoded contract parameters or a message.

#### Parameters

| Name | Description |
| ---- | ----------- |
| from | The address the transaction is send from. |
| fromType | The account type at the given address. |
| to | The address the transaction is directed to. |
| toType | The account type at the given address. |
| value | Integer of the value (in smallest unit) sent with this transaction. |
| fee | Integer of the fee (in smallest unit) for this transaction. |
| data | Hex-encoded contract parameters or a message. |