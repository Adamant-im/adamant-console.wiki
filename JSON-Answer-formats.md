All answers are in JSON format

It consists of required field `success` that states the result of operation, and could be either true or false. Another fields are different for different commands.

If there is an error, it's text representation will be available in error field:
```
{
    "success": false,
    "nodeTimestamp": 37489382,
    "error": "Account is already a delegate"
}
```


# Account commands
## new
Result of [[account new|Available-Commands#new]] command. 

It returns account field, with address/publicKey/privateKey/passPhrase parameters. 

**Important:** Do not share passphrase and privateKey with any one. Also you should backup this data to be available to access that account later. 
```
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

# send commands
## tokens
Result of [[send tokens|Available-Commands#tokens]] command. 

It returns transactionId field, with id of the transaction, to get more information about this transaction, you can use get transaction command. 
```
{
    "success": true,
    "nodeTimestamp": 37486967,
    "transactionId": "18412470054836757895"
}
``` 

# delegate commands
## new
Result of [[delegate new|Available-Commands#new-1]] command. 

It returns [[transaction|Transaction format]] object. Delegate data is available in asset field
```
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