## using npm directly

Command below will install adamant-console globally
```
npm install -g adamant-console
```
After you could use it as in command line as **adm**

``` 
adm 
```

## build from source
If you want to build it from source, clone this repository and install dependencies
```
git clone https://github.com/Adamant-im/adamant-console/ #fetching code from github
npm install #installing dependencies
chmod a+x index.js #making executable
link index.js /usr/local/bin/adm #create symlink
``` 

Then you can use it as **adm**, alternatively you can run it without making executable
```
node index.js

```