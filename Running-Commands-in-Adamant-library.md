You can use Adamant-console as a library for NodeJS, but the **preferred** way to interact with Adamant via JavaScript is [adamant-api-jsclient](https://github.com/Adamant-im/adamant-api-jsclient).

## Getting started

To begin with, you need to install and configure adamant-console (see [wiki](https://github.com/Adamant-im/adamant-console/wiki/Installation-and-configuration) for details). Then import the module into your code:

```js
const adamantApi = require('adamant-console');
```

Example of using:

```js
const adamantApi = require('adamant-console');

adamantApi.getNodeVersion()
  .then((res) => {
    console.log(res);
    process.exit();
  })
  .catch((err) => console.error(err));
```

### Account

#### createAccount: () => Object

Creates a new Adamant account

Example:

```js
const res = adamantApi.createAccount();

console.log(res);
```

### Delegate

#### createDelegate: (username: String, passPhrase?: String) => Promise<Object>

Registers user account as delegate

Parameters:

- `username` - Delegate name you want to register with. It must be unique in ADAMANT blockchain. It should not be similar to ADAMANT address. Delegate name can only contain alphanumeric characters and symbols !@$&_.
- `passPhrase` - (optional, if set in the config) account pass phrase

Example:

```js
adamantApi.createDelegate('username')
  .then((res) => console.log(res));
```

### Get

#### getAddress: (address: String) => Promise<Object>

Gets actual account's information in ADAMANT blockchain

Parameters:

- `address` - ADAMANT address starting with `U`, string

Example:

```js
adamantApi.getAddress('U777355171330060015')
  .then((res) => console.log(res));
```

#### getBlock: (id: String) => Promise<Object>

Gets full information about special block of ADAMANT chain

Parameters:

- `id` - block's id

Example:

```js
adamantApi.getBlock('11114690216332606721')
  .then((res) => console.log(res));
```

#### getBlocks: (...queries: [String]) => Promise<Object>

Gets list of blocks in ADAMANT chain

Parameters:

- `...queries` - parameters for getting request in the format `limit=1`. See (Transactions Query Language)[https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language]

Example:

```js
adamantApi.getBlocks('limit=5', 'offset=12')
  .then((res) => console.log(res));
```

#### getDelegate: (username: String) => Promise<Object>

Gets delegate

Parameters:

- `username` - delegate's username

Example:

```js
adamantApi.getDelegate('lynx')
  .then((res) => console.log(res));
```

#### getMessage: (id: String) => Promise<Object>

Gets information about specific transaction's **asset** with transaction `id` as a parameter.

Parameters:

- `id` - transaction id

Example:

```js
adamantApi.getMessage('12154642911137703318')
  .then((res) => console.log(res));
```

#### getTransaction: (id: String) => Promise<Object>

Gets information about specific transaction with transaction `id` as a parameter.

Parameters:

- `id` - transaction id

Example:

```js
adamantApi.getTransaction('12154642911137703318')
  .then((res) => console.log(res));
```

#### getTransactions: (...queries) => Promise<Object>

Gets information about the transactions.

Parameters:

- `...queries` - parameters for getting request in the format `limit=1`. See (Transactions Query Language)[https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language]

Example:

```js
adamantApi.getTransactions('limit=1')
  .then((res) => console.log(res));
```

#### getTransactionsInBlockById: (blockId: String) => Promise<Object>

Gets information about the transactions in the specified block by id.

Parameters:


- `blockId` - block's id

Example:

```js
adamantApi.getTransactionsInBlockById('12154642911137703318')
  .then((res) => console.log(res));
```

#### getTransactionsInBlockByHeight: (height: String) => Promise<Object>

Gets information about the transactions in the specified block by height.

Parameters:

- `height` - block's height

Example:

```js
adamantApi.getTransactionsInBlockByHeight('12154642911137703318')
  .then((res) => console.log(res));
```

#### getTransactionsReceivedByAddress: (address: String) => Promise<Object>

Gets information about the received transactions by address.

Parameters:

- `address` - block's address

Example:

```js
adamantApi.getTransactionsReceivedByAddress('12154642911137703318')
  .then((res) => console.log(res));
```

### Node

#### getNodeHeight: () => Promise<Object>

Gets the current node height

Example:

```js
adamantApi.getNodeHeight()
  .then((res) => console.log(res));
```

#### getNodeVersion: () => Promise<Object>

Gets the current node version

Example:

```js
adamantApi.getNodeVersion()
  .then((res) => console.log(res));
```

### Send

#### sendTokens: (address: String, amountString: String, passPhrase?: String) => Promise<Object>

Creates Token Transfer transaction, signs it, and broadcasts to ADAMANT network. See https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-0-token-transfer-transaction

Example:

```js
adamantApi.sendTokens(
  'U6386412615727665758',
  '10000ADM',
  'only ladder great same figure click organ metal main tide expand protect',
)
  .then((res) => console.log(res));
```

#### sendMessage: (address: String, message: String, amountString?: String, passPhrase?: String) => Promise<Object>

Encrypts a message, creates Message transaction, signs it, and broadcasts to ADAMANT network.

Example:

```js
adamantApi.sendMessage(
  'U6386412615727665758',
  {/* message object */},
  '10000ADM',
  'only ladder great same figure click organ metal main tide expand protect',
)
  .then((res) => console.log(res));
```

#### sendRich: (address: String, json: String, passPhrase?: String) => Promise<Object>

Encrypts a rich message, creates Message transaction, signs it, and broadcasts to ADAMANT network.

Example:

```js
adamantApi.sendRich(
  'U6386412615727665758',
  {/* rich message object */},
  'only ladder great same figure click organ metal main tide expand protect',
)
  .then((res) => console.log(res));
```

#### sendSignal: (address: String, json: String, passPhrase?: String) => Promise<Object>

Encrypts a signal message, creates Message transaction, signs it, and broadcasts to ADAMANT network.

Example:

```js
adamantApi.sendSignal(
  'U6386412615727665758',
  {/* signal message object */},
  'only ladder great same figure click organ metal main tide expand protect',
)
  .then((res) => console.log(res));
```

### Vote

#### voteFor(delegates: String[], passPhrase?: String)

Creates Vote For Delegate transactions, signs it, and broadcasts to ADAMANT network.

Parameters:

- `delegates` - PublicKeys, ADM addresses and delegate names for upvote and downvote. Downvote vote should contain `-` in first place. It would be more efficient to pass publicKey, otherwise the api will make additional queries
- `passPhrase` - (optional, if set in the config) account pass phrase

Example:

```js
adamantApi.voteFor(
  [
  'lynx',
  '+U777355171330060015',
  '-a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34'
  ],
  'only ladder great same figure click organ metal main tide expand protect',
)
  .then((res) => console.log(res));
```
