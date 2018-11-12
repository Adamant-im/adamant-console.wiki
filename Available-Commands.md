# Table of contents: 
- [Account](#account)
	- [new](#new)
		- [Description](#description)
		- [Command Format](#command-format)
		- [Example](#example)
- [Delegate](#delegate)
	- [new](#new-1)
		- [Description](#description-1)
		- [Command Format](#command-format-1)
		- [Example](#example-1)
- [Get](#get)
	- [address](#address)
		- [Description](#description-2)
		- [Command Format](#command-format-2)
		- [Example](#example-2)
	- [block](#block)
		- [Description](#description-3)
		- [Command Format](#command-format-3)
		- [Example](#example-3)
	- [delegate](#delegate-1)
		- [Description](#description-4)
		- [Command Format](#command-format-4)
		- [Example](#example-4)
	- [transaction](#transaction)
		- [Description](#description-5)
		- [Command Format](#command-format-5)
		- [Example](#example-5)
	- [transactions](#transactions)
		- [Description](#description-6)
		- [Command Format](#command-format-6)
		- [Example](#example-6)
- [Send](#send)
	- [tokens](#tokens)
		- [Description](#description-7)
		- [Command Format](#command-format-7)
		- [Example](#example-7)


# Account
Account commands list actions regarding accounts.

## new
### Description
Command can be executed as `account new`, it doesn't require any options.
It generates new ADAMANT account and provide account data in [[JSON format|JSON-Answer-formats#new]].
### Command Format
```account new```
No options or parameters are available

### Example
```
adm: account new
{
    "success": true,
    "account": {
        "address": "U17503614588421099901",
        "passPhrase": "shift credit run sea order flower tribe invest march govern blanket absorb",
        "publicKey": "d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b",
        "privateKey": "414006a9af3cc4d97c3cb329c0abaabc70a6c234f6c1145b92f924987d2dbd17d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b"
    }
}
```

# Delegate
Delegate relating commands

## new
### Description
To register user as delegate you can use `delegate new` command. 
It  registers new ADAMANT delegate, if user has enough tokens on account. Return data is in [[JSON format|JSON-Answer-formats#new-1]].

### Command Format
``` delegate new <name> ```
Name is delegate name you want to register with. It must be unique. It should not be similar to ADAMANT address. Delegate name can only contain alphanumeric characters with the exception of !@$&_.

Current fee for registering as delegate is 3000 ADM.

### Example
```
adm: delegate new "tkf"
{
    "success": true,
    "nodeTimestamp": 37489091,
    "transaction": {
        "type": 2,
        "amount": 0,
        "timestamp": 37489091,
        "asset": {
            "delegate": {
                "username": "tkf",
                "publicKey": "ae1cf99ade40ba4b94c8408ad440754e037b1837da256549d9b878629af23150"
            }
        },
        "senderPublicKey": "ae1cf99ade40ba4b94c8408ad440754e037b1837da256549d9b878629af23150",
        "senderId": "U2509016256839651561",
        "signature": "fe0b4747c698f9c01abd1680bb5087b8247719c20ec48522b16bc88ab54bf1f7871f2dc21cc5d8060fb10cc0ce520f43fa9e92bfc356449dbe9a9c7ca69ca604",
        "id": "6132068325824063462",
        "fee": 300000000000,
        "relays": 1,
        "receivedAt": "2018-11-10T14:38:11.224Z"
    }
}
```

# Get
get command provide easy ability to fetch data from the network, it has following subcommands, that target the type of content to receive: 

## address
### Description
This command returns information about ADAMANT network address, information returned consist of balance and publicKey. Return data is in [[JSON format|JSON-Answer-formats#address]].

### Command Format
``` get address <address> ```
Address must be an address in ADAMANT network.  

### Example
```
adm: get address U15531909278942872097
{
    "success": true,
    "nodeTimestamp": 37656647,
    "account": {
        "address": "U15531909278942872097",
        "unconfirmedBalance": "29869323848614",
        "balance": "29869323848614",
        "publicKey": "fb736e72b4df38d973f0f8dfccbece763ab0d9603897dfa8f1167fa50018a8e0",
        "unconfirmedSignature": 0,
        "secondSignature": 0,
        "secondPublicKey": null,
        "multisignatures": [],
        "u_multisignatures": []
    }
}
```
## block
### Description
Returns block informations, contains information about forget, timestamp, signatures, and other fields. See [[JSON format|JSON-Answer-formats#block]] description.

### Command Format

``` get block <block Id>  ```

Block id is block number in ADAMANT network.
### Example
```
adm: get block 7917597195203393333
{
    "success": true,
    "nodeTimestamp": 37657689,
    "block": {
        "id": "7917597195203393333",
        "version": 0,
        "timestamp": 37656350,
        "height": 6091604,
        "previousBlock": "10984697155127900754",
        "numberOfTransactions": 1,
        "totalAmount": 10000000,
        "totalFee": 50000000,
        "reward": 50000000,
        "payloadLength": 117,
        "payloadHash": "9d83644fb374c7b1b4b9ae9f8a6ad59ed9b86241052698719a7aea6438783acc",
        "generatorPublicKey": "d01cd1fe3e013fe669120ec0b00cac07e4c4b2fdb6153dbd56b38732b2e427fc",
        "generatorId": "U5142625607650218363",
        "blockSignature": "c227a41097d5d224e762299e26b88ca387d98dff73ebc3d0ef416958ef7edadccb472319d430fc1184d3a1b8c11a879763d07274ae3bedae9f8fd8beab6de008",
        "confirmations": 268,
        "totalForged": "100000000"
    }
}
```

## delegate
### Description
Returns information about delegate and it's productivity. Return data is in [[JSON format|JSON-Answer-formats#delegate]].
### Command Format

``` get delegate <delegate name> ```
Where delegate name, is registered delegate name in ADAMANT network.

### Example
```
adm: get delegate bash
{
    "success": true,
    "nodeTimestamp": 37657752,
    "delegate": {
        "username": "bash",
        "address": "U5142625607650218363",
        "publicKey": "d01cd1fe3e013fe669120ec0b00cac07e4c4b2fdb6153dbd56b38732b2e427fc",
        "vote": "20552540707898",
        "votesWeight": "2565213987104",
        "producedblocks": 10154,
        "missedblocks": 15,
        "rate": 68,
        "rank": 68,
        "approval": 0.03,
        "productivity": 99.85
    }
}
```
## transaction
### Description
Provide information about specific transaction. Return data is in [[JSON format|JSON-Answer-formats#transaction]].
### Command Format

``` get transaction <transaction id> ```
Where transaction id is unique number identifying transaction in ADAMANT network. 

### Example
```
adm: get transaction 12810335978558620573
{
    "success": true,
    "nodeTimestamp": 37658456,
    "transaction": {
        "id": "12810335978558620573",
        "height": 6091604,
        "blockId": "7917597195203393333",
        "type": 0,
        "timestamp": 37656340,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U18322695495053155871",
        "recipientPublicKey": "51a0ade2c0184d0049130c06911bbf30dc79de715ba29b7496ab443cf49ea5d7",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "1f615528f133cfaeb865b50954b5dcaaaf66d6a2746c0945d506dedb4e9b7de01317c205f832002efe5b50a7e6d5503c5b83b0eb5279caa90aea4c0cd499a00f",
        "signatures": [],
        "confirmations": 422,
        "asset": {}
    }
}
```
## transactions
### Description
Give ability to perform [[complex queries|Transactions Query Language]] to transactions store. Returns transaction array in [[JSON format|JSON-Answer-formats#transactions]].

### Command Format

``` get  transactions <query> ```
Query must be set of conditions and operators that are describing desired transactions. They must follow [[this rules|Transactions Query Language]]

### Example

```
get transactions "inId=U3496974446819433410, and:type=0"
{
    "success": true,
    "nodeTimestamp": 37658691,
    "transactions": [
        {
            "id": "12211195993237103215",
            "height": 119100,
            "blockId": "9881997101713554805",
            "type": 0,
            "timestamp": 7418761,
            "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
            "senderId": "U15423595369615486571",
            "recipientId": "U3496974446819433410",
            "recipientPublicKey": "7927b50d730eceba0b3d9cd2e19497bd738ac4db7f93e1a154362750cb47bf86",
            "amount": 49000000,
            "fee": 50000000,
            "signature": "9744ba01933d068d5a6f6ff37694ee9a67a0d9ef8e047fa856c02e49ab5a4c69405138dfde0a86eb2f01d82f79c36aba2f89663af0cdccdc721494abf397dc02",
            "signatures": [],
            "confirmations": 5972972,
            "asset": {}
        }
    ],
    "count": "1"
}
```


# Send
## tokens
### Description
To send tokens you can use *send tokens* command

***Important:*** You need to [[provide account data|Providing sensitive data]]
### Command Format

``` send tokens <address> <amount> ```

Address must be an address in ADAMANT network.  
Amount can be written in two ways. If you add ADM in amount, it will transfer needed amount of ADM tokens.
If you omit it, tool will expect you to provide it with integer amount of tokens to transfer (ADM * 100000000) 

### Example
```
adm: send tokens U15531909278942872097 1ADM
{
    "success": true,
    "nodeTimestamp": 37486967,
    "transactionId": "18412470054836757895"
}
```
