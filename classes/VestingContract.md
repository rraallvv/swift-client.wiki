**CLASS**

# `VestingContract`

```swift
public class VestingContract : Account
```

> Vesting contract object returned by the server.

## Properties
### `owner`

```swift
public var owner: String
```

> Hex-encoded 20 byte address of the owner of the vesting contract.

### `ownerAddress`

```swift
public var ownerAddress: String
```

> User friendly address (NQ-address) of the owner of the vesting contract.

### `vestingStart`

```swift
public var vestingStart: Int
```

> The block that the vesting contracted commenced.

### `vestingStepBlocks`

```swift
public var vestingStepBlocks: Int
```

> The number of blocks after which some part of the vested funds is released.

### `vestingStepAmount`

```swift
public var vestingStepAmount: Int
```

> The amount (in smallest unit) released every vestingStepBlocks blocks.

### `vestingTotalAmount`

```swift
public var vestingTotalAmount: Int
```

> The total amount (in smallest unit) that was provided at the contract creation.
