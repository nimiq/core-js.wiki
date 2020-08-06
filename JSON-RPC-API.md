> **This documentation is not yet completed**. You can check the [JSON-RPC server implementation](https://github.com/nimiq-network/core/blob/master/clients/nodejs/modules/JsonRpcServer.js) for details on non-documented methods. 

**Contents**

- [JSON RPC API](#json-rpc-api)
  - [remote.js Client](#remotejs-client)
  - [JSON RPC API Reference](#json-rpc-api-reference)
    - [Common data types](#common-data-types)
      - [Simple types](#simple-types)
      - [Complex data types](#complex-data-types)
    - [Methods](#methods)
      - [accounts](#accounts)
      - [blockNumber](#blocknumber)
      - [consensus](#consensus)
      - [constant](#constant)
      - [createAccount](#createaccount)
      - [createRawTransaction](#createrawtransaction)
      - [getAccount](#getaccount)
      - [getBalance](#getbalance)
      - [getBlockByHash](#getblockbyhash)
      - [getBlockByNumber](#getblockbynumber)
      - [getBlockTemplate](#getblocktemplate)
      - [getBlockTransactionCountByHash](#getblocktransactioncountbyhash)
      - [getBlockTransactionCountByNumber](#getblocktransactioncountbynumber)
      - [getTransactionByBlockHashAndIndex](#gettransactionbyblockhashandindex)
      - [getTransactionByBlockNumberAndIndex](#gettransactionbyblocknumberandindex)
      - [getTransactionByHash](#gettransactionbyhash)
      - [getTransactionReceipt](#gettransactionreceipt)
      - [getTransactionsByAddress](#gettransactionsbyaddress)
      - [getWork](#getwork)
      - [hashrate](#hashrate)
      - [log](#log)
      - [mempool](#mempool)
      - [mempoolContent](#mempoolcontent)
      - [minerAddress](#mineraddress)
      - [minerThreads](#minerthreads)
      - [minFeePerByte](#minfeeperbyte)
      - [mining](#mining)
      - [peerCount](#peercount)
      - [peerList](#peerlist)
      - [peerState](#peerstate)
      - [pool](#pool)
      - [poolConfirmedBalance](#poolconfirmedbalance)
      - [poolConnectionState](#poolconnectionstate)
      - [sendRawTransaction](#sendrawtransaction)
      - [sendTransaction](#sendtransaction)
      - [submitBlock](#submitblock)
      - [syncing](#syncing)

# JSON-RPC API

[JSON](http://json.org/) is a lightweight data-interchange format.

[JSON-RPC](http://www.jsonrpc.org/specification) is a stateless, light-weight remote procedure call (RPC) protocol. Primarily this specification defines several data structures and the rules around their processing. It is transport agnostic in that the concepts can be used within the same process, over sockets, over HTTP, or in many various message passing environments. It uses JSON ([RFC 4627](http://www.ietf.org/rfc/rfc4627.txt)) as data format.

### remote.js Client

Note that the [remote.js](https://github.com/nimiq-network/core/blob/master/doc/json-rpc-client.md) client is only intended for **direct user interaction** and thus requires all inputs to be made in **NIM** instead of the smallest unit.
The docs below only apply to the underlying API that can be programatically used by any program.

## JSON-RPC API Reference

### Common data types

The Nimiq JSON-RPC API makes use of several simple and complex data types, that are described here.

#### Simple types

- `Integer` - A JSON integer of up to 64 bits. Integers are unsigned if not specified otherwise.
- `Float` - A JSON 64-bit floating point number, either as a decimal or using scientific notation.
- `String` - A JSON string of arbitrary length, if not specified otherwise
- `Hash`: `String` - A 32-byte hash, using Base64- or Hex-encoding
- `Address`: `String` - A Nimiq account address, represented in user-friendly address format (NQ-address) or by its underlying 20 bytes, using Base64- or Hex-encoding

#### Complex data types

Complex data types are structured as a JSON-object with varioues fields.

##### `Account`
Details on an account.
- `id`: [`String`](#simple-types) - Hex-encoded 20 byte address.
- `address`: [`String`](#simple-types) - User friendly address (NQ-address).
- `balance`: [`Integer`](#simple-types) - Balance of the account (in smallest unit).
- `type`: [`Integer`](#simple-types) - The account type associated with the account (BASIC: 0, VESTING: 1, HTLC: 2).

Additional fields for vesting contracts (`type` = `1`)
- `owner`: [`String`](#simple-types) - Hex-encoded 20 byte address of the owner of the vesting contract.
- `ownerAddress`: [`String`](#simple-types) - User friendly address (NQ-address) of the owner of the vesting contract.
- `vestingStart`: [`Integer`](#simple-types) - The block that the vesting contracted commenced.
- `vestingStepBlocks`: [`Integer`](#simple-types) - The number of blocks after which some part of the vested funds is released.
- `vestingStepAmount`: [`Integer`](#simple-types) - The amount (in smallest unit) released every `vestingStepBlocks` blocks.
- `vestingTotalAmount`: [`Integer`](#simple-types) - The total amount (in smallest unit) that was provided at the contract creation.

Additional fields for Hashed Time-Locked Contracts (`type` = `2`)
- `sender`: [`String`](#simple-types) - Hex-encoded 20 byte address of the sender of the HTLC.
- `senderAddress`: [`String`](#simple-types) - User friendly address (NQ-address) of the sender of the HTLC.
- `recipient`: [`String`](#simple-types) - Hex-encoded 20 byte address of the recipient of the HTLC.
- `recipientAddress`: [`String`](#simple-types) - User friendly address (NQ-address) of the recipient of the HTLC.
- `hashRoot`: [`String`](#simple-types) - Hex-encoded 32 byte hash root.
- `hashCount`: [`Integer`](#simple-types) - Number of hashes this HTLC is split into
- `timeout`: [`Integer`](#simple-types) - Block after which the contract can only be used by the original sender to recover funds.
- `totalAmount`: [`Integer`](#simple-types) - The total amount (in smallest unit) that was provided at the contract creation.

##### `AddressObject`
Representation of a Nimiq address in two formats.
- `id`: [`String`](#simple-types) - Hex-encoded 20 byte address.
- `address`: [`String`](#simple-types) - User friendly address (NQ-address).

##### `Block`
Details on a block.
- `number`: [`Integer`](#simple-types) - Height of the block.
- `hash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the block.
- `pow`: [`String`](#simple-types) - Hex-encoded 32-byte Proof-of-Work hash of the block.
- `parentHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the predecessor block.
- `nonce`: [`Integer`](#simple-types) - The nonce of the block used to fulfill the Proof-of-Work.
- `bodyHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the block body Merkle root.
- `accountsHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the accounts tree root.
- `miner`: [`String`](#simple-types) - Hex-encoded 20 byte address of the miner of the block.
- `minerAddress`: [`String`](#simple-types) - User friendly address (NQ-address) of the miner of the block.
- `difficulty`: [`String`](#simple-types) - Block difficulty, encoded as decimal number in string. (`TODO`)
- `extraData`: [`String`](#simple-types) - Hex-encoded value of the extra data field, maximum of 255 bytes.
- `size`: [`Integer`](#simple-types) - Block size in byte.
- `timestamp`: [`Integer`](#simple-types) - UNIX timestamp of the block
- `transactions`: `Array` - Array of transactions. Either represented by the transaction hash or a [`Transaction`](#transaction) object.
- `confirmations`: [`Integer`](#simple-types) (optional, default: `0`) - Number of confirmations on the block.

##### `Transaction`
Details on a transaction.
- `hash`: [`String`](#simple-types) - Hex-encoded hash of the transaction.
- `blockHash`: [`String`](#simple-types) (optional) - Hex-encoded hash of the block containing the transaction.
- `blockNumber`: [`Integer`](#simple-types) (optional) - Height of the block containing the transaction.
- `timestamp`: [`Integer`](#simple-types) (optional) - UNIX timestamp of the block containing the transaction.
- `confirmations`: [`Integer`](#simple-types) (optional, default: `0`) - Number of confirmations of the block containing the transaction.
- `transactionIndex`: [`Integer`](#simple-types) (optional) - Index of the transaction in the block.
- `from`: [`String`](#simple-types) - Hex-encoded address of the sending account.
- `fromAddress`: [`String`](#simple-types) - Nimiq user friendly address (NQ-address) of the sending account.
- `to`: [`String`](#simple-types) - Hex-encoded address of the recipient account.
- `toAddress`: [`String`](#simple-types) - Nimiq user friendly address (NQ-address) of the recipient account.
- `value`: [`Integer`](#simple-types)  - Integer of the value (in smallest unit) sent with this transaction.
- `fee`: [`Integer`](#simple-types) - Integer of the fee (in smallest unit) for this transaction.
- `data`: [`String`](#simple-types) - (optional, default: `null`) Hex-encoded contract parameters or a message.
- `flags`: [`Integer`](#simple-types) - Bit-encoded transaction flags.

##### `OutgoingTransaction`
Details on a transaction that is not yet sent.
- `from`: [`Address`](#simple-types) - The address the transaction is send from.
- `fromType`: [`Integer`](#simple-types) - (optional, default: 0, `Account.Type.BASIC`) The account type at the given address (BASIC: 0, VESTING: 1, HTLC: 2).
- `to`: [`Address`](#simple-types) - The address the transaction is directed to.
- `toType`: [`Integer`](#simple-types) - (optional, default: 0, `Account.Type.BASIC`) The account type at the given address (BASIC: 0, VESTING: 1, HTLC: 2).
- `value`: [`Integer`](#simple-types)  - Integer of the value (in smallest unit) sent with this transaction.
- `fee`: [`Integer`](#simple-types) - Integer of the fee (in smallest unit) for this transaction.
- `data`: [`String`](#simple-types) - (optional, default: `null`) Hex-encoded contract parameters or a message.

##### `Wallet`
Details on a wallet.
- `id`: [`String`](#simple-types) - Hex-encoded 20 byte address.
- `address`: [`String`](#simple-types) - User friendly address (NQ-address).
- `publicKey`: [`String`](#simple-types) - Hex-encoded 32 byte Ed25519 public key.
- `privateKey`: [`String`](#simple-types) (optional) - Hex-encoded 32 byte Ed25519 private key.

##### `Peer`
Details on a peer.
- `id`: [`String`](#simple-types) - peer id.
- `address`: [`String`](#simple-types) - peer address.
- `addressState`: [`Integer`](#simple-types) - peer address state (NEW: 1, ESTABLISHED: 2, TRIED: 3, FAILED: 4, BANNED: 5).
- `connectionState`: [`Integer`](#simple-types) (optional) - peer connection state (NEW: 1, CONNECTING: 2, CONNECTED: 3, NEGOTIATING: 4, ESTABLISHED: 5, CLOSED: 6).
- `version`: [`Integer`](#simple-types) (optional) - node version the peer is running.
- `timeOffset`: [`Integer`](#simple-types) (optional) - time offset with the peer (in miliseconds).
- `headHash`: [`String`](#simple-types) (optional) - hash of the head block of the peer.
- `latency`: [`Integer`](#simple-types) (optional) - latency to the peer.
- `rx`: [`Integer`](#simple-types) (optional) - received bytes.
- `tx`: [`Integer`](#simple-types) (optional) - sent bytes.

### Methods

#### accounts

Returns a list of addresses owned by client.


##### Parameters
none

##### Returns

[`Account`](#account)`[]`, array of accounts owned by the client.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"accounts","params":[],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    {
      "id": "ad25610feb43d75307763d3f010822a757027429",
      "address": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
      "balance": 1200000,  // 12 NIM
      "type": 0 // Basic
    }, {
      "id": "824aa01033c89595479bab9d8deb3fc3a3e65e2d",
      "address": "NQ44 G95A 041K R2AR AHUT MEEQ TSRY QEHX CPHD",
      "balance": 2400000, // 24 NIM
      "type": 0 // Basic
    }
  ]
}
```

***

#### blockNumber

Returns the height of most recent block.

##### Parameters
none

##### Returns

[`Integer`](#simple-types) - The current block height the client is on.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"blockNumber","params":[],"id":83}'

// Result
{
  "id":83,
  "jsonrpc": "2.0",
  "result": 1207
}
```

***

#### consensus

Returns information on the current consensus state.

##### Parameters
none

##### Returns

[`String`](#simple-types) - String describing the consensus state. `"established"` is the value for a good state, other values indicate bad state.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"consensus","params":[],"id":83}'

// Result
{
  "id":83,
  "jsonrpc": "2.0",
  "result": "established"
}
```

***

#### constant

Returns or overrides a constant value. 

When no parameter is given, it returns the value of the constant. When giving a value as parameter, it sets the constant to the given value. To reset the constant to the default value, the parameter `"reset"` should be used.

##### Parameters

1. [`String`](#simple-types) - The class and name of the constant (format should be `Class.CONSTANT`).
1. [`Integer`](#simple-types) (optional) - The new value of the constant or `"reset"`.

##### Returns

[`Integer`](#simple-types)- The value of the constant.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"constant","params":["BaseConsensus.MAX_ATTEMPTS_TO_FETCH", 10],"id":83}'

// Result
{
  "id":83,
  "jsonrpc": "2.0",
  "result": 10
}
```

***

#### createAccount

Creates a new account and stores its private key in the client store.

##### Parameters
none

##### Returns

[`Wallet`](#wallet) - Information on the wallet that was created using the command.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"createAccount","params":[],"id":83}'

// Result
{
  "id":83,
  "jsonrpc": "2.0",
  "result": {
    "id": "c2260ff07885654f8111e71f72967d397ec8c3c0",
    "address": "NQ30 Q8K0 YU3Q GMJL Y08H UUFP 55KV 75YC HGX0",
    "publicKey": "b7de7c978a6616d887fd16c62193402ba96c99005034833fbec0c0fe766fdf8b"
  }
}
```

***

#### createRawTransaction

Creates and signs a transaction without sending it. The transaction can then be send via `sendRawTransaction` without accidentally replaying it.

##### Parameters

1. [`OutgoingTransaction`](#outgoingtransaction) - The transaction object

```js
params: [{
  "from": "NQ94 VESA PKTA 9YQ0 XKGC HVH0 Q9DF VSFU STSP",
  "to": "NQ16 61ET MB3M 2JG6 TBLK BR0D B6EA X6XQ L91U",
  "value": 100000, // 1 NIM
  "fee": 0 // 0 NIM
}]
```

##### Returns

`String` - the Hex-encoded transaction.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"createRawTransaction","params":[{see above}],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "010000...abcdef"
}
```

***

#### getAccount

Returns details for the account of given address.

##### Parameters

1. `Address` - Address to get account details.

```js
params: [
   'ad25610feb43d75307763d3f010822a757027429'
]
```

##### Returns

[`Account`](#account) - Details about the account. Returns the default empty basic account for non-existing accounts.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getAccount","params":["ad25610feb43d75307763d3f010822a757027429"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": {
    "id": "ad25610feb43d75307763d3f010822a757027429",
    "address": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
    "balance": 1200000,  // 12 NIM
    "type": 0 // Basic
  }
}
```

***

#### getBalance

Returns the balance of the account of given address.

##### Parameters

1. [`Address`](#simple-types) - Address to check for balance.

```js
params: [
   'ad25610feb43d75307763d3f010822a757027429'
]
```

##### Returns

[`Integer`](#simple-types) - The current balance at the specified address (in smalest unit).


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBalance","params":["ad25610feb43d75307763d3f010822a757027429"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": 1200000 // 12 NIM
}
```

***

#### getBlockByHash

Returns information about a block by hash.

##### Parameters

1. [`Hash`](#simple-types) - Hash of the block to gather information on.
2. `Boolean` (optional, default `false`) - If `true` it returns the full transaction objects, if `false` only the hashes of the transactions.

```js
params: [
  "14c91f6d6f3a0b62271e546bb09461231ab7e4d1ddc2c3e1b93de52d48a1da87",
  false
]
```

##### Returns

[`Block`](#block) - A block object or `null` when no block was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockByHash","params":["14c91f6d6f3a0b62271e546bb09461231ab7e4d1ddc2c3e1b93de52d48a1da87", false],"id":1}'

// Result
{
  "jsonrpc": "2.0",
  "result": {
    "number": 20,
    "hash": "14c91f6d6f3a0b62271e546bb09461231ab7e4d1ddc2c3e1b93de52d48a1da87",
    "pow": "000008df8cfee0a3b1dde716aec59df53fd3d984ae2220565b90d0aae5fa3153",
    "parentHash": "1a7306ecd1d1dff4d921c985e5cbc084275bfa6a8bed68549c3275d1c38614f6",
    "nonce": 67426,
    "bodyHash": "9c29ffd4da6ce51e1618cd0eb70731ff8e63c14ec2092424ac6e25f2983dd42f",
    "accountsHash": "27aa836a72b9eea1b5d890a0e20a9dfa5ada50d3a00e9788836144c0e85627d8",
    "miner": "0000000000000000000000000000000000000000",
    "minerAddress": "NQ07 0000 0000 0000 0000 0000 0000 0000 0000",
    "difficulty": "1.1886029345",
    "extraData": "4d696e65642077697468206c6f76652062792053696d6f6e",
    "size": 230,
    "timestamp": 1523727013,
    "transactions": []
  },
  "id": 1
}
```

***

#### getBlockByNumber
Returns information about a block by block number.

##### Parameters

1. [`Integer`](#simple-types) - The height of the block to gather information on.
2. `Boolean` (optional, default `false`) - If `true` it returns the full transaction objects, if `false` only the hashes of the transactions.

```js
params: [
  76415,
  false
]
```

##### Returns

[`Block`](#block) - A block object or `null` when no block was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockByNumber","params":[20, false],"id":1}'

// Result
{
  "jsonrpc": "2.0",
  "result": {
    "number": 20,
    "hash": "14c91f6d6f3a0b62271e546bb09461231ab7e4d1ddc2c3e1b93de52d48a1da87",
    "pow": "000008df8cfee0a3b1dde716aec59df53fd3d984ae2220565b90d0aae5fa3153",
    "parentHash": "1a7306ecd1d1dff4d921c985e5cbc084275bfa6a8bed68549c3275d1c38614f6",
    "nonce": 67426,
    "bodyHash": "9c29ffd4da6ce51e1618cd0eb70731ff8e63c14ec2092424ac6e25f2983dd42f",
    "accountsHash": "27aa836a72b9eea1b5d890a0e20a9dfa5ada50d3a00e9788836144c0e85627d8",
    "miner": "0000000000000000000000000000000000000000",
    "minerAddress": "NQ07 0000 0000 0000 0000 0000 0000 0000 0000",
    "difficulty": "1.1886029345",
    "extraData": "4d696e65642077697468206c6f76652062792053696d6f6e",
    "size": 230,
    "timestamp": 1523727013,
    "transactions": []
  },
  "id": 1
}
```

***

#### getBlockTemplate

Returns a template to build the next block for mining. This will consider pool instructions when connected to a pool.

##### Parameters

1. [`Address`](#simple-types) - The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
2. [`String`](#simple-types) - Hex-encoded value for the extra data field. This overrides the address provided during startup or from the pool.

##### Returns

`Object` - A block template object.
- `header`: `Object`
  - `version`: [`Integer`](#simple-types) - Version in block header.
  - `prevHash`: [`String`](#simple-types) - 32-byte hex-encoded hash of the previous block.
  - `interlinkHash`: [`String`](#simple-types) - 32-byte hex-encoded hash of the interlink.
  - `accountsHash`: [`String`](#simple-types) - 32-byte hex-encoded hash of the accounts tree.
  - `nBits`: [`Integer`](#simple-types) - Compact form of the hash target for this block.
  - `height`: [`Integer`](#simple-types) - Height of the block in the block chain (also known as block number).
- `interlink`: [`String`](#simple-types) - Hex-encoded interlink
- `body`: `Object`
  - `hash`: [`String`](#simple-types) - 32-byte hex-encoded hash of the block body.
  - `minerAddr`: [`String`](#simple-types) - 20-byte hex-encoded miner address.
  - `extraData`: [`String`](#simple-types) - Hex-encoded value of the extra data field.
  - `transactions`: [`String`](#simple-types)`[]` - Array of hex-encoded transactions for this block.
  - `prunedAccounts`: [`String`](#simple-types)`[]` - Array of hex-encoded pruned accounts for this block.
  - `merkleHashes`: [`String`](#simple-types)`[]` - Array of hex-encoded hashes that verify the path of the miner address in the merkle tree. This can be used to change the miner address easily.
- `target`: [`Integer`](#simple-types) - Compact form of the hash target to submit a block to this client.

***

#### getBlockTransactionCountByHash

Returns the number of transactions in a block from a block matching the given block hash.

##### Parameters

1. [`Hash`](#simple-types) - Hash of the block.

```js
params: [
  "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f"
]
```

##### Returns

[`Integer`](#simple-types) - Number of transactions in the block found, or `null`, when no block was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockTransactionCountByHash","params":["dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": 46
}
```

***

#### getBlockTransactionCountByNumber

Returns the number of transactions in a block matching the given block number.

##### Parameters

1. [`Integer`](#simple-types) - Height of the block.

```js
params: [
  76415
]
```

##### Returns

[`Integer`](#simple-types) - Number of transactions in the block found, or `null`, when no block was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockTransactionCountByNumber","params":[76415],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": 46
}
```

***

#### getTransactionByBlockHashAndIndex

Returns information about a transaction by block hash and transaction index position.

##### Parameters

1. [`Hash`](#simple-types) - Hash of the block containing the transaction
2. [`Integer`](#simple-types) - Index of the transaction in the block

```js
params: [
  "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f",
  20
]
```

##### Returns

[`Transaction`](#transaction) - A transaction object or `null` when no transaction was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionByBlockHashAndIndex","params":["dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f", 20],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": {
    "hash": "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554",
    "blockHash": "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f",
    "blockNumber": 76415,
    "timestamp": 1528297445,
    "confirmations": 151281,
    "transactionIndex": 20,
    "from": "ad25610feb43d75307763d3f010822a757027429",
    "fromAddress": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
    "to": "824aa01033c89595479bab9d8deb3fc3a3e65e2d",
    "toAddress": "NQ44 G95A 041K R2AR AHUT MEEQ TSRY QEHX CPHD",
    "value": 418585560,
    "fee": 138,
    "data": null,
    "flags": 0
  }
}
```

***

#### getTransactionByBlockNumberAndIndex

Returns information about a transaction by block number and transaction index position.

##### Parameters

1. [`Integer`](#simple-types) - Height of the block containing the transaction
2. [`Integer`](#simple-types) - Index of the transaction in the block

```js
params: [
  76415,
  20
]
```

##### Returns

[`Transaction`](#transaction) - A transaction object or `null` when no transaction was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionByBlockNumberAndIndex","params":[76415,20],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": {
    "hash": "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554",
    "blockHash": "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f",
    "blockNumber": 76415,
    "timestamp": 1528297445,
    "confirmations": 151281,
    "transactionIndex": 20,
    "from": "ad25610feb43d75307763d3f010822a757027429",
    "fromAddress": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
    "to": "824aa01033c89595479bab9d8deb3fc3a3e65e2d",
    "toAddress": "NQ44 G95A 041K R2AR AHUT MEEQ TSRY QEHX CPHD",
    "value": 418585560,
    "fee": 138,
    "data": null,
    "flags": 0
  }
}
```

***

#### getTransactionByHash

Returns the information about a transaction requested by transaction hash.

##### Parameters

1. [`Hash`](#simple-types) - Hash of a transaction

```js
params: [
  "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"
]
```

##### Returns

[`Transaction`](#transaction) - A transaction object or `null` when no transaction was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionByHash","params":["465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": {
    "hash": "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554",
    "blockHash": "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f",
    "blockNumber": 76415,
    "timestamp": 1528297445,
    "confirmations": 151281,
    "transactionIndex": 20,
    "from": "ad25610feb43d75307763d3f010822a757027429",
    "fromAddress": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
    "to": "824aa01033c89595479bab9d8deb3fc3a3e65e2d",
    "toAddress": "NQ44 G95A 041K R2AR AHUT MEEQ TSRY QEHX CPHD",
    "value": 418585560,
    "fee": 138,
    "data": null,
    "flags": 0
  }
}
```

***

#### getTransactionReceipt

Returns the receipt of a transaction by transaction hash.

**Note** That the receipt is not available for pending transactions.

##### Parameters

1. [`Hash`](#simple-types) - Hash of a transaction

```js
params: [
  "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"
]
```

##### Returns

`Object` - A transaction receipt object, or `null` when no receipt was found:

  - `transactionHash `: [`String`](#simple-types) - Hex-encoded hash of the transaction.
  - `transactionIndex`: [`Integer`](#simple-types) - Integer of the transactions index position in the block.
  - `blockHash`: [`String`](#simple-types) - Hex-encoded hash of the block where this transaction was in.
  - `blockNumber`: [`Integer`](#simple-types) - Block number where this transaction was in.
  - `confirmations`: [`Integer`](#simple-types) - Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).
  - `timestamp`: [`Integer`](#simple-types) - Timestamp of the block where this transaction was in.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionReceipt","params":["465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc":"2.0",
  "result": {
    transactionHash: '465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554',
    transactionIndex:  1,
    blockNumber: 11,
    blockHash: 'c6ef2fc5426d6ad6fd9e2a26abeab0aa2411b7ab17f30a99d3cb96aed1d1055b',
    confirmations: 5,
    timestamp: 1529327401
  }
}
```

***

#### getTransactionsByAddress

Returns the latest transactions successfully performed by or for an address.

**Note** That this information might change when blocks are rewinded on the local state due to forks.

##### Parameters 

1. [`Address`](#simple-types) - Address of which transactions should be gathered.
2. [`Integer`](#simple-types) (optional, default `1000`) - Number of transactions that shall be returned.

```js
params: [
  "NQ69 9A4A MB83 HXDQ 4J46 BH5R 4JFF QMA9 C3GN"
]
```

##### Returns

[`Transaction`](#transaction)`[]` - Array of transactions linked to the requested address. 

**Note** The array will not contain more than the requested amount of transactions, but might contain less, even when more transactions happened. Any interpretation of the length of this array might result in wrong assumptions.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionsByAddress","params":["NQ69 9A4A MB83 HXDQ 4J46 BH5R 4JFF QMA9 C3GN"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc":"2.0",
  "result": [
    {
      "hash": "745e19018e785cd8f05219578cceb6620d32f9c500ea1e4e9c0e416216984fe7",
      "blockHash": "119657593bf6ac9e2b2a46ce28cd36a016ee0277f585235297c6a1e01b918a24",
      "blockNumber": 79569,
      "timestamp": 1528487555,
      "confirmations": 156156,
      "transactionIndex": 0,
      "from": "4a88aaad038f9b8248865c4b9249efc554960e16",
      "fromAddress": "NQ69 9A4A MB83 HXDQ 4J46 BH5R 4JFF QMA9 C3GN",
      "to": "ad25610feb43d75307763d3f010822a757027429",
      "toAddress": "NQ15 MLJN 23YB 8FBM 61TN 7LYG 2212 LVBG 4V19",
      "value": 8000000000000,
      "fee": 0,
      "data": null,
      "flags": 0
    },
    {...},
    {...},
    {...}
  ]
}
```

***

#### getWork


Returns instructions to mine the next block. This will consider pool instructions when connected to a pool.

##### Parameters

1. [`Address`](#simple-types) - The address to use as a miner for this block. This overrides the address provided during startup or from the pool.
2. [`String`](#simple-types) - Hex-encoded value for the extra data field. This overrides the address provided during startup or from the pool.

##### Returns

`Object` - Mining work instructions

- `data`: [`String`](#simple-types) - Hex-encoded block header. This is what should be passed through the hash function. The last 4 bytes describe the nonce, the 4 bytes before are the current timestamp. Most implementations allow the miner to arbitrarily choose the nonce and to update the timestamp without requesting new work instructions.
- `suffix`: [`String`](#simple-types) - Hex-encoded block without the header. When passing a mining result to [`submitBlock`](#submitblock), append the suffix to the `data` string with selected nonce.
- `target`: [`Integer`](#simple-types) - Compact form of the hash target to submit a block to this client.
- `algorithm` [`String`](#simple-types) - Field to describe the algorithm used to mine the block. Always `nimiq-argon2` for now.

***

#### hashrate

Returns the number of hashes per second that the node is mining with.

##### Parameters
none

##### Returns

`Float` - number of hashes per second.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"hashrate","params":[],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": 52982.2731
}

```

***

#### log

Sets the log level of the node.

##### Parameters

1. [`String`](#simple-types) - Tag: If '*' the log level is set globally, otherwise the log level is applied only on this tag.
2. [`String`](#simple-types) - Minimum log level to display. (Valid options: `trace`, `verbose`, `debug`, `info`, `warn`, `error`, `assert`)

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"log","params":["BaseConsensus", "debug"],"id":1}'

// Result
{
  "jsonrpc": "2.0",
  "result": true,
  "id": "1"
}
```

***

#### mempool

Returns information on the current mempool situation. This will provide an overview of the number of transactions sorted into buckets based on their fee per byte (in smallest unit).

##### Parameters
none

##### Returns

`Object` - Mempool information

- `total`: [`Integer`](#simple-types) - Total number of pending transactions in mempool.
- `buckets` [`Integer`](#simple-types)`[]` - Array containing a subset of fee per byte buckets from `[10000, 5000, 2000, 1000, 500, 200, 100, 50, 20, 10, 5, 2, 1, 0]` that currently have more than one transaction.
- any of the numbers present in `buckets`: [`Integer`](#simple-types) - Number of transaction in the bucket. A transaction is assigned to the highest bucket of a value lower than its fee per byte value.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"mempool","params":[],"id":1}'

// Result
{
  "jsonrpc": "2.0",
  "result": {
    "0": 2,
    "2": 1,
    "total": 3,
    "buckets": [
      2,
      0
    ]
  },
  "id": "1"
}
```

***

#### mempoolContent

Returns transactions that are currently in the mempool.

##### Parameters

1. `Boolean` (optional, default is `false`) - if `true` includes full transactions, if `false` includes only transaction hashes

##### Returns

[`Transaction`](#transaction)`[]` or [`String`](#simple-types)`[]` - Array of transactions (either represented by the transaction hash or a transaction object). 

##### Example (default, hashes only)
```js
// Request 
curl -X POST --data '{"jsonrpc":"2.0","method":"mempoolContent","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": [
        "5bb722c2afe25c18ba33d453b3ac2c90ac278c595cc92f6188c8b699e8fb006a",
        "9cd9c1d0ffcaebfcfe86bc2ae73b4e82a488de99c8e3faef92b05432bb94519c"
    ],
    "id": 1
}
```
##### Example (with full transactions)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"mempoolContent","params":[true],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": [
        {
            "hash": "5bb722c2afe25c18ba33d453b3ac2c90ac278c595cc92f6188c8b699e8fb006a",
            "from": "f3a2a520967fb046deee40af0c68c3dc43ef3238",
            "fromAddress": "NQ04 XEHA A84N FXQ4 DPPE 82PG QS63 TH1X XCHQ",
            "to": "ca9e687c4e760e5d6dd4a789c577cefe1338ad2c",
            "toAddress": "NQ77 RAF6 GY2E EQ75 STEL LX4U AVXE YQ9K HB9C",
            "value": 9286543536,
            "fee": 1380,
            "data": null,
            "flags": 0
        },
        {
            "hash": "9cd9c1d0ffcaebfcfe86bc2ae73b4e82a488de99c8e3faef92b05432bb94519c",
            "from": "f3a2a520967fb046deee40af0c68c3dc43ef3238",
            "fromAddress": "NQ04 XEHA A84N FXQ4 DPPE 82PG QS63 TH1X XCHQ",
            "to": "d497b15fe0857394f3e485c87e00fa44270fcd4d",
            "toAddress": "NQ60 SJBT 2PY0 GMRR 9UY4 GP47 U07S 8GKG YKAD",
            "value": 1038143325,
            "fee": 1380,
            "data": null,
            "flags": 0
        }
    ],
    "id": 1
}
```

***

#### minerAddress

Returns the miner address.

##### Parameters
none

##### Returns

[`String`](#simple-types) - The miner address configured on the node.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"minerAddress","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": "NQ39 NY67 X0F0 UTQE 0YER 4JEU B67L UPP8 G0FM",
    "id": 1
}
```

***

#### minerThreads

Returns or sets the number of CPU threads for the miner.

When no parameter is given, it returns the current number of miner threads. When a value is given as parameter, it sets the number of miner threads to that value.

##### Parameters

1. [`Integer`](#simple-types) (optional) - The number of threads to allocate for mining.

##### Returns

[`Integer`](#simple-types) - The current number of miner threads.

##### Example (getting the current number of threads)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"minerThreads","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 1,
    "id": 1
}
```

##### Example (setting a new number of threads)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"minerThreads","params":[2],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 2,
    "id": 1
}
```

***

#### minFeePerByte

Returns or sets the minimum fee per byte.

When no parameter is given, it returns the current minimum fee per byte. When a value is given as parameter, it sets the minimum fee per byte to that value.

##### Parameters

1. [`Integer`](#simple-types) (optional) - The new minimum fee per byte.

##### Returns

[`Integer`](#simple-types) - The current minimum fee per byte.

##### Example (getting the current minimum fee per byte)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"minFeePerByte","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 0,
    "id": 1
}
```

##### Example (setting a new minimum fee per byte)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"minFeePerByte","params":[1],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 1,
    "id": 1
}
```

***

#### mining

Returns `true` if client is actively mining new blocks.

##### Parameters
none

##### Returns

`Boolean` - returns `true` of the client is mining, otherwise `false`.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"mining","params":[],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": true
}

```

***

#### peerCount

Returns number of peers currently connected to the client.

##### Parameters
none

##### Returns

`Number` - integer of the number of connected peers.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"peerCount","params":[],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": 12
}
```

***

#### peerList

Returns list of peers known to the client.

##### Parameters
none

##### Returns

[`Peer`](#peer)`[]` - The list of peers.

##### Example

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"peerList","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": [
        {
            "id": "b99034c552e9c0fd34eb95c1cdf17f5e",
            "address": "wss://seed1.nimiq-testnet.com:8080/b99034c552e9c0fd34eb95c1cdf17f5e",
            "addressState": 2,
            "connectionState": 5,
            "version": 2,
            "timeOffset": -188,
            "headHash": "59da8ba57c1f0ffd444201ca2d9f48cef7e661262781be7937bb6ef0bdbe0e4d",
            "latency": 532,
            "rx": 2122,
            "tx": 1265
        },
        {
            "id": "e37dca72802c972d45b37735e9595cf0",
            "address": "wss://seed4.nimiq-testnet.com:8080/e37dca72802c972d45b37735e9595cf0",
            "addressState": 4
        }
    ],
    "id": 1
}
```

***

#### peerState

#### peerState

Returns the state of the peer.

##### Parameters

1. [`String`](#simple-types) - The address of the peer

##### Returns

[`Peer`](#peer) - The current state of the peer.

##### Example

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"peerState","params":["wss://seed1.nimiq-testnet.com:8080/b99034c552e9c0fd34eb95c1cdf17f5e"],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": {
        "id": "b99034c552e9c0fd34eb95c1cdf17f5e",
        "address": "wss://seed1.nimiq-testnet.com:8080/b99034c552e9c0fd34eb95c1cdf17f5e",
        "addressState": 2,
        "connectionState": 5,
        "version": 2,
        "timeOffset": 186,
        "headHash": "910a78e761034e0655bf01b13336793c809f598194a1b841269600ef8b84fe18",
        "latency": 550,
        "rx": 3440,
        "tx": 2696
    },
    "id": 1
}
```

***

#### pool

Returns or sets the mining pool.

When no parameter is given, it returns the current mining pool. When a value is given as parameter, it sets the mining pool to that value.

##### Parameters

1. [`String`](#simple-types) or `Boolean` (optional) - The mining pool connection string (url:port) or boolean to enable/disable pool mining.

##### Returns

[`String`](#simple-types) or `null` - The mining pool connection string, or `null` if not enabled.

##### Example (getting the current mining pool)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"pool","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": "test-pool.nimiq.watch:8443",
    "id": 1
}
```

##### Example (setting a new mining pool)

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"pool","params":["us.sushipool.com:443"],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": "us.sushipool.com:443",
    "id": 1
}
```

***

#### poolConfirmedBalance

Returns the confirmed mining pool balance.

##### Parameters
none

##### Returns

[`Integer`](#simple-types) - The confirmed mining pool balance (in smallest unit).

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"poolConfirmedBalance","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 12000,
    "id": 1
}
```

***

#### poolConnectionState

Returns the connection state to mining pool.

##### Parameters
none

##### Returns

[`Integer`](#simple-types) - The mining pool connection state (CONNECTED: 0, CONNECTING: 1, CLOSED: 2).

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"poolConnectionState","params":[],"id":1}'

// Result
{
    "jsonrpc": "2.0",
    "result": 0,
    "id": 1
}
```

***

#### sendRawTransaction

Sends a signed message call transaction or a contract creation, if the data field contains code.

##### Parameters

1. [`String`](#simple-types) - The hex encoded signed transaction

```js
params: [
  "010000...abcdef"
]
```

##### Returns

`String` - the Hex-encoded transaction hash.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sendRawTransaction","params":[{see above}],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"
}
```

***

#### sendTransaction

Creates new message call transaction or a contract creation, if the data field contains code.

##### Parameters

1. [`OutgoingTransaction`](#outgoingtransaction) - The transaction object

```js
params: [{
  "from": "NQ94 VESA PKTA 9YQ0 XKGC HVH0 Q9DF VSFU STSP",
  "to": "NQ16 61ET MB3M 2JG6 TBLK BR0D B6EA X6XQ L91U",
  "value": 100000, // 1 NIM
  "fee": 0 // 0 NIM
}]
```

##### Returns

`String` - the Hex-encoded transaction hash.

Use [getTransactionReceipt](#getTransactionReceipt) to get the transaction receipt after the transaction was mined.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sendTransaction","params":[{see above}],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "465a63b73aa0b9b54b777be9a585ea00b367a17898ad520e1f22cb2c986ff554"
}
```

***

#### submitBlock

Submits a block to the node. When the block is valid, the node will forward it to other nodes in the network.

##### Parameters

[`String`](#simple-types) - Hex-encoded full block (including header, interlink and body). When submitting work from [`getWork`](#getwork), remember to include the `suffix`.

##### Returns

nothing

***

#### syncing

Returns an object with data about the sync status or `false`.

##### Parameters

none

##### Returns

`Object|Boolean`, An object with sync status data or `false`, when not syncing:
  - `startingBlock`: [`Integer`](#simple-types) - The block at which the import started (will only be reset, after the sync reached his head)
  - `currentBlock`: [`Integer`](#simple-types) - The current block, same as `blockNumber`
  - `highestBlock`: [`Integer`](#simple-types) - The estimated highest block

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"syncing","params":[],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": {
    "startingBlock": 1,
    "currentBlock": 12345,
    "highestBlock": 23456
  }
}
// Or when not syncing
{
  "id":1,
  "jsonrpc": "2.0",
  "result": false
}
```