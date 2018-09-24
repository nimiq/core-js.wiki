> **This documentation is not yet completed**. The Nimiq JSON-RPC interface is inspired by Ethereum, so some elements of [their documentation](https://github.com/ethereum/wiki/wiki/JSON-RPC) apply as well.

**Contents**

- [JSON RPC API](#json-rpc-api)
  - [remote.js Client](#remotejs-client)
  - [JSON RPC API Reference](#json-rpc-api-reference)
    - [Common data types](#common-data-types)
      - [Simple types](#simple-types)
      - [Complex data types](#complex-data-types)
    - [Methods](#methods)
      - [accounts](#accounts)
      - [blockNumber (TODO)](#blocknumber)
      - [consensus (TODO)](#consensus)
      - [constant (TODO)](#constant)
      - [createAccount (TODO)](#createaccount)
      - [createRawTransaction](#createrawtransaction)
      - [getAccount](#getaccount)
      - [getBalance](#getbalance)
      - [getBlockByHash (TODO)](#getblockbyhash)
      - [getBlockByNumber (TODO)](#getblockbynumber)
      - [getBlockTransactionCountByHash (TODO)](#getblocktransactioncountbyhash)
      - [getBlockTransactionCountByNumber (TODO)](#getblocktransactioncountbynumber)
      - [getTransactionByBlockHashAndIndex](#gettransactionbyblockhashandindex)
      - [getTransactionByBlockNumberAndIndex](#gettransactionbyblocknumberandindex)
      - [getTransactionByHash](#gettransactionbyhash)
      - [getTransactionReceipt](#gettransactionreceipt)
      - [getTransactionsByAddress (TODO)](#gettransactionsbyaddress)
      - [hashrate](#hashrate)
      - [log (TODO)](#log)
      - [mempool (TODO)](#mempool)
      - [mempoolContent (TODO)](#mempoolcontent)
      - [minerAddress (TODO)](#mineraddress)
      - [minerThreads (TODO)](#minerthreads)
      - [minFeePerByte (TODO)](#minfeeperbyte)
      - [mining](#mining)
      - [peerCount](#peercount)
      - [peerList (TODO)](#peerlist)
      - [peerState (TODO)](#peerstate)
      - [pool (TODO)](#pool)
      - [poolConfirmedBalance (TODO)](#poolconfirmedbalance)
      - [poolConnectionState (TODO)](#poolconnectionstate)
      - [sendRawTransaction](#sendrawtransaction)
      - [sendTransaction](#sendtransaction)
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
- `number`: [`String`](#simple-types) - Height of the block.
- `hash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the block.
- `pow`: [`String`](#simple-types) - Hex-encoded 32-byte Proof-of-Work hash of the block.
- `parentHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the predecessor block.
- `nonce`: [`Integer`](#simple-types) - The nonce of the block used to fulfill the Proof-of-Work.
- `bodyHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the block body merkel root.
- `accountHash`: [`String`](#simple-types) - Hex-encoded 32-byte hash of the accounts tree root.
- `miner`: [`String`](#simple-types) - Hex-encoded 20 byte address of the miner of the block.
- `minerAddress`: [`String`](#simple-types) - User friendly address (NQ-address) of the miner of the block.
- `difficulty`: [`String`](#simple-types) - Block difficulty, encoded as decimal number in string. (`TODO`)
- `extraData`: [`String`](#simple-types) - Hex-encoded value of the extra data field, maximum of 255 bytes.
- `size`: [`Integer`](#simple-types) - Block size in byte.
- `timestamp`: [`Integer`](#simple-types) - UNIX timestamp of the block
- `transactions`: `Array` - Array of transactions. Either represented by the transaction hash or a [`Transaction`](#transaction) object.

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
Details on a transaction that is not yet send.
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

(TODO)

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

1. `Address` - Address to check for balance.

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
curl -X POST --data '{"jsonrpc":"2.0","method":"getBalance","params":["ad25610feb43d75307763d3f010822a757027429"],"id":1}'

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

(TODO)

***

#### getBlockByNumber

(TODO)

***

#### getBlockTransactionCountByHash

(TODO)

***

#### getBlockTransactionCountByNumber

(TODO)

***

#### getTransactionByBlockHashAndIndex

Returns information about a transaction by block hash and transaction index position.

##### Parameters

1. [`Hash`](#simple-types) - Hash of the block containing the transaction
2. [`Integer`](#simple-types) - Index of the transaction in the block

```js
params: [{
  "dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f",
  20
}]
```

##### Returns

[`Transaction`](#transaction) - A transaction object or `null` when no transaction was found.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sendTransaction","params":["dfe7d166f2c86bd10fa4b1f29cd06c13228f893167ce9826137c85758645572f", 20],"id":1}'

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
curl -X POST --data '{"jsonrpc":"2.0","method":"sendTransaction","params":[76415,20],"id":1}'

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

1. [`String`](#simple-types) - Hex-encoded hash of a transaction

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

(TODO)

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

(TODO)

***

#### mempool

(TODO)

***

#### mempoolContent

(TODO)

***

#### minerAddress

(TODO)

***

#### minerThreads

(TODO)

***

#### minFeePerByte

(TODO)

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

(TODO)

***

#### peerState

(TODO)

***

#### pool

(TODO)

***

#### poolConfirmedBalance

(TODO)

***

#### poolConnectionState

(TODO)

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