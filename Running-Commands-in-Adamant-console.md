# Adamant-console modes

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
adm send tokens U15531909278942872097 1ADM --passPhrase="shift credit run sea order flower tribe invest march govern blanket absorb"
```

