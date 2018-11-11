Sometimes ADAMANT console requires sensitive inputs such as passphrases.
This page describes the various options you have for passing sensitive inputs to ADAMANT console commands.

# Passphrases
## Using config files

There is passPhrase field in [[config file|Configuration File]]. If no other data is provided, commands will use data specified in configuration file. 


## Passing data through command option

You can use `--passPhrase` option to pass specific passphrase for command

### Example
```
adm send tokens U15531909278942872097 1ADM --passPhrase="shift credit run sea order flower tribe invest march govern blanket absorb"
```