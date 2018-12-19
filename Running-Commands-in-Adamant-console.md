To run commands in ADAMANT blockchain, [Adamant-console should be installed and configured](https://github.com/Adamant-im/adamant-console/wiki/Installation-and-configuration). If you want to work with mainnet, set the value of `network` parameter to `mainnet` in config-file.

There are two ways of interacting with ADAMANT blockchain. You can use *command-line interface (CLI)* or *JSON-RPC* on your choice.

# Adamant-console modes for CLI 

Commands can be run in interactive mode, or non-interactively. 

If you run Adamant-console with simple `adm` command, it will start interactive mode. 

```
adm #will run interactive mode
``` 

Then, to exit Adamant-console, press Ctrl+C twice.

If you run Adamant-console with parameters, it will make choosen action and exit.

```
adm account new #will create new ADAMANT account and exit
```

# Choosing ADAMANT account to interact with

If command needs an account to run, f. e. `send tokens`, the account can be set in two ways, by editing [config file](https://github.com/Adamant-im/adamant-console/wiki/Installation-and-configuration), or by placing `--passPhrase` command parameter.

Note, that `--passPhrase` command parameter has more priority, than `passPhrase` parameter in config.

Example:
```
adm send tokens U15531909278942872097 1ADM --passPhrase "shift credit run sea order flower tribe invest march govern blanket absorb"
```

# Running commands in CLI

You can run any command from bash, or use any programming languages to interact with Adamant-console, like PHP, Python, NodeJS. Here is an example of creating new ADAMANT account in PHP:

```
<?php

//If Adamant-console installed globally via NPM
$path_to_adamant_console='adm';

//If Adamant-console installed locally
//$path_to_adamant_console='node index.js';

//Creating new ADAMANT wallet
exec($path_to_adamant_console.' account new', $json_answer);

//Processing result 
$json_answer=implode('', $json_answer);
$answer=json_decode($json_answer);

if ($answer->success) {
    echo "\n\nNew ADAMANT wallet ".$answer->account->address." is created. Its passphrase: ".$answer->account->passPhrase."\n\n";
}
else {
    echo "\n\nWallet was not created.\n\n";
}
```

# Using JSON-RPC

If you prefer to use *JSON-RPC* instead of CLI, welcome. See [JSON-RPC configuration and usage](https://github.com/Adamant-im/adamant-console/wiki/JSON-RPC).


