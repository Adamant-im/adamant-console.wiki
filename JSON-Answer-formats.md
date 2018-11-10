All answers are in JSON format

It consists of required field `success` that states the result of operation, and could be either true or false. Another fields are different for different commands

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
