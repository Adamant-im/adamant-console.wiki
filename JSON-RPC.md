## Curl Examples Explained

The curl options below might return a response where the node complains about the content type, this is because the --data option sets the content type to application/x-www-form-urlencoded . If your node does complain, manually set the header by placing -H "Content-Type: application/json" at the start of the call.

The examples also do not include the URL/IP & port combination which must be the last argument given to curl e.x. 127.0.0.1:5080

## JSON-RPC methods

- [accountNew](#accountNew)
- [sendTokens](#sendTokens)

## JSON RPC API Reference

***

#### accountNew

It creates new ADAMANT account and provide account data.

##### Parameters
none

##### Returns

`address` - Generated wallet address
`passPhrase` - Generated wallet passphrase
`publicKey` - Generated wallet publicKey
`privateKey`- Generated wallet privateKey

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

#### sendTokens

It send tokens to specific ADAMANT address

##### Parameters
`address`: ADAMANT address to send tokens to
`amount`: Amount of tokens to send
`passphrase` (optional): passphrase of account to use, if not given the one from config is used.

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