This page describes the various hashing conventions within MaxCoin. It is written for a technical audience and will likely only be useful for developers.

### Peers Database

The checksums within the `CAddrDB` class, responsible for reading the peers database, `peers.dat`, use the [Keccak](Keccak Algorithm) algorithm.