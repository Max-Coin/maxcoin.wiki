This page describes the various hashing conventions within MaxCoin. It is written for a technical audience and will likely only be useful for developers.

### MaxCoin Addresses

MaxCoin addresses are described in their own [page](MaxCoin Addresses).

### Peers Database

The checksums within the `CAddrDB` class, responsible for reading the peers database, `peers.dat`, use the [Keccak](Keccak Algorithm) algorithm.