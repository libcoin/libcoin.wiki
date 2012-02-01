libcoin consists of 5 core libraries:

* `coin`

* `coinChain`

* `coinHTTP`

* `coinWallet`

* `coinMine`

A minimal thin client can be build from `coin` alone, a minimal p2p client from `coin` and `coinChain`. If you want to use the Satoshi client style wallet include coinWallet and if you want JSON-RPC 2.0 include `coinHTTP`. Finally, if you want to mine use the `coinMine` library, where you can easily include you own optimized miner.

# coin
The `coin` library defines the basic classes [`Coin`](http://github.com/ceptacle/libcoin/wiki/What-is-a-Coin-%3F), `Transaction`, [`Address`](http://github.com/ceptacle/libcoin/wiki/Address-and-ChainAddress), `Asset`, and `Block`. As well as the classes inherited from the bitcoin project. coin only depends on OpenSSL and Boost, however, it is the goal to offer a building solution for ECDSA and BIGNUM to avoid the dependency on OpenSSL.

# coinChain
The `coinChain` library maintains the block chain through the peer-to-peer network. The abstract class `Chain` defines the parameters of the chain (most notably bitcoin) to be maintained. Important classes in `coinChain` are:

* `Node`: This is most likely the only interface you need to think about. From `Node` you can query the block chain, insert new transactions and blocks, and get notified on transaction and block events. `Node` keeps, through `PeerManager` a list of `Peer`s that are the abstraction of the peers in the p2p network (`Peer` has some similarities to the Satoshi client `CNode` class).

* `BlockChain`: The interface to the block chain. It is accessible from the `Node` class as `const` for querying the chain. And through the `Node::post` methods for transaction and block insertion. The `BlockChain` uses the same database and file setup as the Satoshi client.

* `Endpoint`: see [Address and Endpoint](http://github.com/ceptacle/libcoin/wiki/Address-and-Endpoint)

* `Filter`: The filter classes filters and processes the incoming network stream and are each responsible for e.g. `Transaction`s, `Block`s and `Endpoint`s.

# coinHTTP
The `coinHTTP` class support the JSON RPC 2.0 interface and can act both as web service (through POST) and as content server (through GET). This makes it easy to build a block explorer - examples pending... The most important class if you want to extend bitcoind functionality is:

* `Method` Inherit from this and register it in the `Server`. The `Method` class support automatic naming from the class name.

* `Server` is the HTTP daemon. It processes requests and supports HTTP Basic Auth as well as TLS/SSL secure connections.

# coinWallet
The wallet from the Satoshi client. This is left widely untouched and only adapted to support the post and subscription mechanisms from `Node`. 

# coinMine
The `Miner` class enables you to register a `Hasher` - the supplied `Hasher` is for demonstration purposes only. I hope someone will submit a GPU miner here.


