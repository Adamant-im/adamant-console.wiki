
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

# Send
## tokens
### Description
To send tokens you can use *send tokens* command
**Important: ** You need to [[provide account data|Providing sensitive data]]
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
