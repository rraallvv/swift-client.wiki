**CLASS**

# `NimiqClient`

```swift
public class NimiqClient
```

> Nimiq JSONRPC Client

## Properties
### `id`

```swift
public var id: Int = 0
```

> Number in the sequence for the next request.

## Methods
### `init(config:)`

```swift
public convenience init(config: Config? = nil)
```

> Client initialization from a Config structure using shared URLSession.
> When no parameter is given, it uses de default configuration in the server (`http://:@127.0.0.1:8648`).
> - Parameter config: Options used for the configuration.

#### Parameters

| Name | Description |
| ---- | ----------- |
| config | Options used for the configuration. |

### `init(scheme:user:password:host:port:session:)`

```swift
public init(scheme: String = "http", user: String = "", password: String = "", host: String = "127.0.0.1", port: Int = 8648, session: URLSession? = nil)
```

> Client initialization.
> - Parameter scheme: Protocol squeme, `"http"` or `"https"`.
> - Parameter user: Authorized user.
> - Parameter password: Password for the authorized user.
> - Parameter host: Host IP address.
> - Parameter port: Host port.
> - Parameter session: Used to make all requests. If ommited the shared URLSession is used.

#### Parameters

| Name | Description |
| ---- | ----------- |
| scheme | Protocol squeme, `"http"` or `"https"`. |
| user | Authorized user. |
| password | Password for the authorized user. |
| host | Host IP address. |
| port | Host port. |
| session | Used to make all requests. If ommited the shared URLSession is used. |

### `accounts()`

```swift
public func accounts() throws -> [Any]?
```

> Returns a list of addresses owned by client.
> - Returns: Array of Accounts owned by the client.

### `blockNumber()`

```swift
public func blockNumber() throws -> Int?
```

> Returns the height of most recent block.
> - Returns: The current block height the client is on.

### `consensus()`

```swift
public func consensus() throws -> ConsensusState?
```

> Returns information on the current consensus state.
> - Returns: Consensus state. `established` is the value for a good state, other values indicate bad.

### `constant(_:value:)`

```swift
public func constant(_ constant: String, value: Int? = nil) throws -> Int?
```

> Returns or overrides a constant value.
> When no parameter is given, it returns the value of the constant. When giving a value as parameter,
> it sets the constant to the given value. To reset the constant use `resetConstant()` instead.
> - Parameter string: The class and name of the constant (format should be `Class.CONSTANT`).
> - Parameter value: The new value of the constant.
> - Returns: The value of the constant.

#### Parameters

| Name | Description |
| ---- | ----------- |
| string | The class and name of the constant (format should be `Class.CONSTANT`). |
| value | The new value of the constant. |

### `createAccount()`

```swift
public func createAccount() throws -> Wallet?
```

> Creates a new account and stores its private key in the client store.
> - Returns: Information on the wallet that was created using the command.

### `createRawTransaction(_:)`

```swift
public func createRawTransaction(_ transaction: OutgoingTransaction) throws -> String?
```

> Creates and signs a transaction without sending it. The transaction can then be send via `sendRawTransaction()` without accidentally replaying it.
> - Parameter transaction: The transaction object.
> - Returns: Hex-encoded transaction.

#### Parameters

| Name | Description |
| ---- | ----------- |
| transaction | The transaction object. |

### `getAccount(address:)`

```swift
public func getAccount(address: Address) throws -> Any?
```

> Returns details for the account of given address.
> - Parameter address: Address to get account details.
> - Returns: Details about the account. Returns the default empty basic account for non-existing accounts.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | Address to get account details. |

### `getBalance(address:)`

```swift
public func getBalance(address: Address) throws -> Int?
```

> Returns the balance of the account of given address.
> - Parameter address: Address to check for balance.
> - Returns: The current balance at the specified address (in smalest unit).

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | Address to check for balance. |

### `getBlockByHash(_:fullTransactions:)`

```swift
public func getBlockByHash(_ hash: Hash, fullTransactions: Bool? = nil) throws -> Block?
```

> Returns information about a block by hash.
> - Parameter hash: Hash of the block to gather information on.
> - Parameter fullTransactions: If `true` it returns the full transaction objects, if `false` only the hashes of the transactions.
> - Returns: A block object or `nil` when no block was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| hash | Hash of the block to gather information on. |
| fullTransactions | If `true` it returns the full transaction objects, if `false` only the hashes of the transactions. |

### `getBlockByNumber(height:fullTransactions:)`

```swift
public func getBlockByNumber(height: Int, fullTransactions: Bool? = nil) throws -> Block?
```

> Returns information about a block by block number.
> - Parameter height: The height of the block to gather information on.
> - Parameter fullTransactions: If `true` it returns the full transaction objects, if `false` only the hashes of the transactions.
> - Returns: A block object or `nil` when no block was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| height | The height of the block to gather information on. |
| fullTransactions | If `true` it returns the full transaction objects, if `false` only the hashes of the transactions. |

### `getBlockTemplate(address:extraData:)`

```swift
public func getBlockTemplate(address: Address? = nil, extraData: String = "") throws -> BlockTemplate?
```

> Returns a template to build the next block for mining. This will consider pool instructions when connected to a pool.
> If `address` and `extraData` are provided the values are overriden.
> - Parameter address: The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
> - Parameter extraData: Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool.
> - Returns: A block template object.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | The address to use as a miner for this block. This overrides the address provided during startup or from the pool. |
| extraData | Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool. |

### `getBlockTransactionCountByHash(_:)`

```swift
public func getBlockTransactionCountByHash(_ hash: Hash) throws -> Int?
```

> Returns the number of transactions in a block from a block matching the given block hash.
> - Parameter hash: Hash of the block.
> - Returns: Number of transactions in the block found, or `nil`, when no block was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| hash | Hash of the block. |

### `getBlockTransactionCountByNumber(height:)`

```swift
public func getBlockTransactionCountByNumber(height: Int) throws -> Int?
```

> Returns the number of transactions in a block matching the given block number.
> - Parameter height: Height of the block.
> - Returns: Number of transactions in the block found, or `nil`, when no block was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| height | Height of the block. |

### `getTransactionByBlockHashAndIndex(hash:index:)`

```swift
public func getTransactionByBlockHashAndIndex(hash: Hash, index: Int) throws -> Transaction?
```

> Returns information about a transaction by block hash and transaction index position.
> - Parameter hash: Hash of the block containing the transaction.
> - Parameter index: Index of the transaction in the block.
> - Returns: A transaction object or `nil` when no transaction was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| hash | Hash of the block containing the transaction. |
| index | Index of the transaction in the block. |

### `getTransactionByBlockNumberAndIndex(height:index:)`

```swift
public func getTransactionByBlockNumberAndIndex(height: Int, index: Int) throws -> Transaction?
```

> Returns information about a transaction by block number and transaction index position.
> - Parameter height: Height of the block containing the transaction.
> - Parameter index: Index of the transaction in the block.
> - Returns: A transaction object or `nil` when no transaction was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| height | Height of the block containing the transaction. |
| index | Index of the transaction in the block. |

### `getTransactionByHash(_:)`

```swift
public func getTransactionByHash(_ hash: Hash) throws -> Transaction?
```

> Returns the information about a transaction requested by transaction hash.
> - Parameter hash: Hash of a transaction.
> - Returns: A transaction object or `nil` when no transaction was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| hash | Hash of a transaction. |

### `getTransactionReceipt(hash:)`

```swift
public func getTransactionReceipt(hash: Hash) throws -> TransactionReceipt?
```

> Returns the receipt of a transaction by transaction hash.
> - Parameter hash: Hash of a transaction.
> - Returns: A transaction receipt object, or `nil` when no receipt was found.

#### Parameters

| Name | Description |
| ---- | ----------- |
| hash | Hash of a transaction. |

### `getTransactionsByAddress(_:numberOfTransactions:)`

```swift
public func getTransactionsByAddress(_ address: Address, numberOfTransactions: Int? = nil) throws -> [Transaction]?
```

> Returns the latest transactions successfully performed by or for an address.
> Note that this information might change when blocks are rewinded on the local state due to forks.
> - Parameter address: Address of which transactions should be gathered.
> - Parameter numberOfTransactions: Number of transactions that shall be returned.
> - Returns: Array of transactions linked to the requested address.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | Address of which transactions should be gathered. |
| numberOfTransactions | Number of transactions that shall be returned. |

### `getWork(address:extraData:)`

```swift
public func getWork(address: Address? = nil, extraData: String = "") throws -> WorkInstructions?
```

> Returns instructions to mine the next block. This will consider pool instructions when connected to a pool.
> - Parameter address: The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
> - Parameter extraData: Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool.
> - Returns: Mining work instructions.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | The address to use as a miner for this block. This overrides the address provided during startup or from the pool. |
| extraData | Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool. |

### `hashrate()`

```swift
public func hashrate() throws -> Float?
```

> Returns the number of hashes per second that the node is mining with.
> - Returns: Number of hashes per second.

### `log(tag:level:)`

```swift
public func log(tag: String, level: LogLevel) throws -> Bool?
```

> Sets the log level of the node.
> - Parameter tag: Tag: If `"*"` the log level is set globally, otherwise the log level is applied only on this tag.
> - Parameter level: Minimum log level to display.
> - Returns: `true` if the log level was changed, `false` otherwise.

#### Parameters

| Name | Description |
| ---- | ----------- |
| tag | Tag: If `"*"` the log level is set globally, otherwise the log level is applied only on this tag. |
| level | Minimum log level to display. |

### `mempool()`

```swift
public func mempool() throws -> MempoolInfo?
```

> Returns information on the current mempool situation. This will provide an overview of the number of transactions sorted into buckets based on their fee per byte (in smallest unit).
> - Returns: Mempool information.

### `mempoolContent(fullTransactions:)`

```swift
public func mempoolContent(fullTransactions: Bool? = nil) throws -> [Any]?
```

> Returns transactions that are currently in the mempool.
> - Parameter fullTransactions: If `true` includes full transactions, if `false` includes only transaction hashes.
> - Returns: Array of transactions (either represented by the transaction hash or a transaction object).

#### Parameters

| Name | Description |
| ---- | ----------- |
| fullTransactions | If `true` includes full transactions, if `false` includes only transaction hashes. |

### `minerAddress()`

```swift
public func minerAddress() throws -> String?
```

> Returns the miner address.
> - Returns: The miner address configured on the node.

### `minerThreads(_:)`

```swift
public func minerThreads(_ threads: Int? = nil) throws -> Int?
```

> Returns or sets the number of CPU threads for the miner.
> When no parameter is given, it returns the current number of miner threads.
> When a value is given as parameter, it sets the number of miner threads to that value.
> - Parameter threads: The number of threads to allocate for mining.
> - Returns: The number of threads allocated for mining.

#### Parameters

| Name | Description |
| ---- | ----------- |
| threads | The number of threads to allocate for mining. |

### `minFeePerByte(fee:)`

```swift
public func minFeePerByte(fee: Int? = nil) throws -> Int?
```

> Returns or sets the minimum fee per byte.
> When no parameter is given, it returns the current minimum fee per byte.
> When a value is given as parameter, it sets the minimum fee per byte to that value.
> - Parameter fee: The new minimum fee per byte.
> - Returns: The new minimum fee per byte.

#### Parameters

| Name | Description |
| ---- | ----------- |
| fee | The new minimum fee per byte. |

### `mining(state:)`

```swift
public func mining(state: Bool? = nil) throws -> Bool?
```

> Returns true if client is actively mining new blocks.
> When no parameter is given, it returns the current state.
> When a value is given as parameter, it sets the current state to that value.
> - Parameter state: The state to be set.
> - Returns: `true` if the client is mining, otherwise `false`.

#### Parameters

| Name | Description |
| ---- | ----------- |
| state | The state to be set. |

### `peerCount()`

```swift
public func peerCount() throws -> Int?
```

> Returns number of peers currently connected to the client.
> - Returns: Number of connected peers.

### `peerList()`

```swift
public func peerList() throws -> [Peer]?
```

> Returns list of peers known to the client.
> - Returns: The list of peers.

### `peerState(address:command:)`

```swift
public func peerState(address: String, command: PeerStateCommand? = nil) throws -> Peer?
```

> Returns the state of the peer.
> When no command is given, it returns peer state.
> When a value is given for command, it sets the peer state to that value.
> - Parameter address: The address of the peer.
> - Parameter command: The command to send.
> - Returns: The current state of the peer.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | The address of the peer. |
| command | The command to send. |

### `pool(address:)`

```swift
public func pool(address: Any? = nil) throws -> String?
```

> Returns or sets the mining pool.
> When no parameter is given, it returns the current mining pool.
> When a value is given as parameter, it sets the mining pool to that value.
> - Parameter address: The mining pool connection string (`url:port`) or boolean to enable/disable pool mining.
> - Returns: The mining pool connection string, or `nil` if not enabled.

#### Parameters

| Name | Description |
| ---- | ----------- |
| address | The mining pool connection string (`url:port`) or boolean to enable/disable pool mining. |

### `poolConfirmedBalance()`

```swift
public func poolConfirmedBalance() throws -> Int?
```

> Returns the confirmed mining pool balance.
> - Returns: The confirmed mining pool balance (in smallest unit).

### `poolConnectionState()`

```swift
public func poolConnectionState() throws -> PoolConnectionState?
```

> Returns the connection state to mining pool.
> - Returns: The mining pool connection state.

### `sendRawTransaction(_:)`

```swift
public func sendRawTransaction(_ transaction: String) throws -> Hash?
```

> Sends a signed message call transaction or a contract creation, if the data field contains code.
> - Parameter transaction: The hex encoded signed transaction
> - Returns: The Hex-encoded transaction hash.

#### Parameters

| Name | Description |
| ---- | ----------- |
| transaction | The hex encoded signed transaction |

### `sendTransaction(_:)`

```swift
public func sendTransaction(_ transaction: OutgoingTransaction) throws -> Hash?
```

> Creates new message call transaction or a contract creation, if the data field contains code.
> - Parameter transaction: The hex encoded signed transaction
> - Returns: The Hex-encoded transaction hash.

#### Parameters

| Name | Description |
| ---- | ----------- |
| transaction | The hex encoded signed transaction |

### `submitBlock(_:)`

```swift
@discardableResult public func submitBlock(_ block: String) throws -> String?
```

> Submits a block to the node. When the block is valid, the node will forward it to other nodes in the network.
> - Parameter block: Hex-encoded full block (including header, interlink and body). When submitting work from getWork, remember to include the suffix.
> - Returns: Always `nil`.

#### Parameters

| Name | Description |
| ---- | ----------- |
| block | Hex-encoded full block (including header, interlink and body). When submitting work from getWork, remember to include the suffix. |

### `syncing()`

```swift
public func syncing() throws -> Any?
```

> Returns an object with data about the sync status or `false`.
> - Returns: An object with sync status data or `false`, when not syncing.

### `getRawTransactionInfo(transaction:)`

```swift
public func getRawTransactionInfo(transaction: String) throws -> Transaction?
```

> Deserializes hex-encoded transaction and returns a transaction object.
> - Parameter transaction: The hex encoded signed transaction.
> - Returns: The transaction object.

#### Parameters

| Name | Description |
| ---- | ----------- |
| transaction | The hex encoded signed transaction. |

### `resetConstant(_:)`

```swift
public func resetConstant(_ constant: String) throws -> Int?
```

> Resets the constant to default value.
> - Parameter constant: Name of the constant.
> - Returns: The new value of the constant.

#### Parameters

| Name | Description |
| ---- | ----------- |
| constant | Name of the constant. |