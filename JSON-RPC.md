## Curl Examples Explained

The curl options below might return a response where the node complains about the content type, this is because the --data option sets the content type to application/x-www-form-urlencoded . If your node does complain, manually set the header by placing -H "Content-Type: application/json" at the start of the call.

The examples also do not include the URL/IP & port combination which must be the last argument given to curl e.x. 127.0.0.1:5080

## JSON-RPC methods

- [accountNew](#accountNew)
- [getAddress](#getAddress)
- [getBlock](#getBlock)
- [sendTokens](#sendTokens)

## JSON RPC API Reference

***

#### accountNew

It creates new ADAMANT account and provide account data.

##### Parameters
none

##### Returns

* `address` - Generated wallet address
* `passPhrase` - Generated wallet passphrase
* `publicKey` - Generated wallet publicKey
* `privateKey`- Generated wallet privateKey

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"accountNew","params":[],"id":64}'

// Result
{
	"jsonrpc": "2.0",
	"id": 64,
	"result": {
		"address": "U9258211749743252159",
		"passPhrase": "inherit subject velvet trick air naive tobacco slide voyage urge absurd wheat",
		"publicKey": "e980d3f88768c143ac78469c64cdea5637e2da7578a46e12d8aba64dbe3da4c5",
		"privateKey": "d4f8f839513bb20801c132e7993245bc67a564c28b300181bd3abc196cb827c6e980d3f88768c143ac78469c64cdea5637e2da7578a46e12d8aba64dbe3da4c5"
	}
}
```

***

#### getAddress

Returns information about specific ADAMANT address. 

Please note that if account hasn't made any receiving/sending transaction, it can throw not found error.

##### Parameters
`address`: ADAMANT address to fetch information for

##### Returns

* `address` - address name
* `unconfirmedBalance` - unconfirmed balance
* `balance` - confirmed balance
* `publicKey` - account publickey

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getAddress","params":["U7972131227889954319"],"id":66}'

// Result
{
	"jsonrpc": "2.0",
	"id": 66,
	"result": {
		"address": "U7972131227889954319",
		"unconfirmedBalance": "103730137053",
		"balance": "103730137053",
		"publicKey": "d2885bc8d4aa68f0f4c919077c1edcb9c9020a715f20cb6db7578cd6f68055bb",
		"unconfirmedSignature": 0,
		"secondSignature": 0,
		"secondPublicKey": null,
		"multisignatures": [],
		"u_multisignatures": []
	}
}
```

***

#### getBlock

Returns information about specific block


##### Parameters
`block`: block number

##### Returns

* `id` - Block number
* `timestamp` - Block timestamp
* `height` - block height
* `previousBlock` - Previous block number
* `numberOfTransactions` - number of transactions in block
* `totalAmount` - total amount of tokens in this block (fee + forged)
* `totalFee` - 
* `reward` - 
* `payloadLength` - 
* `payloadHash` - 
* `generatorPublicKey` - Public key of block forger
* `generatorId` - Address of block forger
* `blockSignature` - block signature
* `confirmations` - confirmations

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlock","params":["14889898444351917543"],"id":67}'

// Result
{
	"jsonrpc": "2.0",
	"id": 67,
	"result": {
		"id": "14889898444351917543",
		"version": 0,
		"timestamp": 39479845,
		"height": 6454608,
		"previousBlock": "11485783042671812125",
		"numberOfTransactions": 1,
		"totalAmount": 10000000,
		"totalFee": 50000000,
		"reward": 50000000,
		"payloadLength": 117,
		"payloadHash": "f031d178ea317c4a32c3e40f60f56cabd76498a3bc1b67738376f474b1d11c25",
		"generatorPublicKey": "2fb8345eb09b9fd231727ef5f094835abac6e8001222db08f1c60187a4ea5c4d",
		"generatorId": "U699797837045412092",
		"blockSignature": "074cbccee8588be79a2bafaab9393047ae4389633250388461a0c571ebe188464071b01c4c4fa1b577eab544560212c4b96c164cc0ff45bc9218c817baf29707",
		"confirmations": 54,
		"totalForged": "100000000"
	}
}
```



***

#### sendTokens

It send tokens to specific ADAMANT address

##### Parameters
* `address`: ADAMANT address to send tokens to
* `amount`: Amount of tokens to send
* `passphrase` (optional): passphrase of account to use, if not given the one from config is used.

##### Returns

`Number` - new transaction Id


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sendTokens","params":{"address":"U7972131227889954319", "amount":"10000000"},"id":65}'

// Result
{
	"jsonrpc": "2.0",
	"id": 65,
	"result": "4730418426961061259"
}
```