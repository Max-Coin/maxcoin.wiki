Addresses within MaxCoin are almost identical to those in Bitcoin. A MaxCoin address is a base58-encoded hash of a public key and a network identifier, or version. The address also contains a checksum in the final 4 bytes. The encoding can be outlined as follows:

    version = 110
    hash = RIPEMD160(SHA256(public key))
    versioned_hash = concatenate(version, hash)
    checksum = substr(SHA3(versioned_hash), -4)
    address = BASE58(concatenate(versioned_hash, checksum))

This is essentially the same as with Bitcoin except using a single round of Keccak instead of a double round of SHA256 when calculating the checksum.

Examples of how to generate MaxCoin addresses in a variety of languages can be found [here](https://github.com/Max-Coin/maxcoin-address-examples).