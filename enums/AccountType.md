**ENUM**

# `AccountType`

```swift
public enum AccountType: Int, Decodable
```

> Type of a Nimiq account.

## Cases
### `basic`

```swift
case basic = 0
```

> Normal Nimiq account.

### `vesting`

```swift
case vesting = 1
```

> Vesting contract.

### `htlc`

```swift
case htlc = 2
```

> Hashed Timelock Contract.
