This page describes the various hashing conventions within MaxCoin. It is written for a technical audience and will likely only be useful for developers.

### Message Format

The checksum used within the message format uses the [Keccak](Keccak Algorithm) algorithm. More detail about the message format can be found on the [MaxCoin Protocol Differences](MaxCoin Protocol Differences) page.

### MaxCoin Addresses

MaxCoin addresses are described in their own [page](MaxCoin Addresses).

### Peers Database

The checksums within the `CAddrDB` class, responsible for reading the peers database, `peers.dat`, use the [Keccak](Keccak Algorithm) algorithm.