# Installation of Adamant-console

## Requirements

- Ubuntu 18+ (didn't test others)
- NodeJS 16+

## Console—ADAMANT Node architecture

Install ADAMANT Console on the same machine where you make requests from. It’s not required to install an ADAMANT blockchain node, as you can request a public node, for example, lake.adamant.im.

All these three architectures are correct:

[[images/architecture.png]]

Still, you can install ADAMANT Console on another machine, if you run the Console in [[JSON RPC]] mode and set up a correspondent webserver configuration to forward requests.

## Install globally using npm

To install adamant-console globally:

```
npm install -g adamant-console
```

If NodeJS installed with nvm, you can run this command as non-sudo user. It will install Console to `~/.nvm/versions/node/$(node -v)/lib/node_modules/adamant-console/` and create symlink at `~/.nvm/versions/node/$(node -v)/bin/@adm`.

If NodeJS installed with a general package manager, you probably have to run this command with sudo permissions. This will install Console to `/usr/lib/node_modules/adamant-console/` directory and create symlink `/usr/bin/@adm` to `/usr/lib/node_modules/adamant-console/bin/adamant.js`.

If NodeJS installed with Homebrew (macOS), it will install Console to `/opt/homebrew/lib/node_modules/adamant-console/` and create symlink at `/opt/homebrew/bin/@adm`.

### Update using npm

For update, check currently installed adamant-console:

```
npm list -g adamant-console | grep adamant
```

Or using Console:

```
adm client version
```

Check latest available adamant-console in npm:

```
npm view adamant-console version
```

If newer version is available, update adamant-console:

```
npm update -g adamant-console
```

## Build Adamant-console from source

If you want to build it from source, clone the repository and install dependencies. You can do it as a non-sudo user.

```
git clone https://github.com/Adamant-im/adamant-console/ #fetching code from github
cd adamant-console
npm install #installing dependencies
npm link #creates a symlink `/usr/bin/@adm` to `./bin/adamant.js`. Sudo permissions needed.
```

Then you can use Adamant-console as `adm`. Alternatively you can run commands without making executable:

```
node ./bin/adamant.js client version
```

Or run Console in interactive mode:

```
node ./bin/adamant.js
```

## Configuration of Adamant-console

Config is in JSON format.

Adamant-console searches for custom config file in these locations (order priority): `~/.adm/config.jsonc`, `./config.jsonc`. If no config is found, `config.default.jsonc` taken. Console merges data in custom config with `config.default.jsonc`, so you don't need to define already defined values, if you don't want to override them.

Here is an example how to make custom config. Copy `config.default.json` to `~/.adm` and edit this file (or edit `config.default.json` directly).

If NodeJS installed with nvm:

``` bash
mkdir ~/.adm && cp ~/.nvm/versions/node/$(node -v)/lib/node_modules/adamant-console/config.default.jsonc ~/.adm/config.jsonc && nano ~/.adm/config.jsonc
```

If NodeJS installed with a general package manager:

``` bash
mkdir ~/.adm && cp /usr/lib/node_modules/adamant-console/config.default.jsonc ~/.adm/config.jsonc && nano ~/.adm/config.jsonc
```

If you've built Console from source:

```
mkdir ~/.adm && cp ~/adamant-console/config.default.jsonc ~/.adm/config.jsonc && nano ~/.adm/config.jsonc
```

If NodeJS installed with Homebrew (macOS):

``` bash
nano /opt/homebrew/lib/node_modules/adamant-console/config.default.jsonc
```

Config file name (`config.jsonc`) can be overwritten using `ADM_CONFIG_FILENAME` environment variable. Default config file name location (~/.adm) can be overwritten using `ADM_CONFIG_PATH` environment variable. Here is bash command example:

``` bash
ADM_CONFIG_PATH="/home/adamant/console" adm get address U15531909278942872097
```

### Setting network and nodes

By default, `network` parameter set to `testnet`. If you want to work with mainnet, set the value to `mainnet`.

Adamant-console connects to ADAMANT nodes on your choice, it can be any node, locally installed on your machine, or from other side of the Earth. As Console doesn’t transfer passphrases to nodes, it is safe to connect to any node. Node you connect should have [API enabled](https://medium.com/adamant-im/how-to-run-your-adamant-node-on-ubuntu-990e391e8fcc#fe7e).

So, you do not need ADAMANT node installed, while you still can do that to [support decentralization](https://github.com/Adamant-im/adamant/wiki/Best-Practices).

If you prefer to use [[JSON RPC]], you may set port for communication using `rpc` / `port` parameter. Default is 5080.

### Setting a passphrase

You can choose default ADAMANT account (wallet) to interact with (i. e., to send tokens from) by setting `passphrase` parameter in config, or specify `--passphrase` command parameter. See [[Running commands in Adamant-console]].

## Test Adamant-console installation

Try to run bash command:

```
adm client version
```

Expected:

```js
{
  "success": true,
  "version": "2.0.0"
}
```

If the command doesn't work, make sure you installed Node.js and adamant-console correctly.

Then run bash command:

```
adm get address U15531909278942872097
```

Expected result:

```js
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

If you get `"error": "Error: connect ECONNREFUSED 127.0.0.1:36667"` error, check if you configured Console correctly—it seems you want to interact with the mainnet, but `testnet` is set in the config file.
