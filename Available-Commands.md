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
- [Send](#send)
	- [tokens](#tokens)
		- [Description](#description-2)
		- [Command Format](#command-format-2)
		- [Example](#example-2)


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
## address
### Description

## block

## delegate
## transaction
## transactions
## state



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
