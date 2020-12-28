# LTO Encryption Keys

As covered in [[Home]], LTO uses AES-256 symmetric encryption in AES256-GCM mode. That means the key length used is 256 bits. There are several ways of handling keys, the most complex of which is key management. With key management, you need to keep your list of keys up to date, you need to keep the list secure, you need to store backups of the list securely&hellip; it is basically the thing that makes LTO encryption require extra software costs.

There is something else that manages keys so well there is an entire industry using it: cryptocurrencies. These days if you use any cryptocurrency software, you are almost certainly given the option of using/creating a wallet seed. That is because HD (hierarchical and deterministic) wallets take the issue of generating and storing keys out of the equation by using a seed (128-256 bits of random data) to create derivative key-pairs that are deterministic. Vectors (derivation paths) are used to support multiple uses/cryptocurrencies/accounts all from the same seed.

I intend to manage LTO encryption keys by (figuratively) borrowing from the Bitcoin world.

## BIPs/SLIPs

### BIP-0039

**Bitcoin Improvement Protocol 39 ([Mnemonic code for generating deterministic keys](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki))** describes the implementation of a mnemonic code or mnemonic sentence -- a group of easy to remember words -- for the generation of deterministic wallets.

This BIP can take 128-256 bits of entropy (divisible by 32 bits) and turn it into human-readable words using a predetermined dictionary. At present there are dictionaries for 10 different languages. I will initially only be supporting English.

### BIP-0032

**Bitcoin Improvement Protocol 32 ([Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki))** describes hierarchical deterministic wallets (or "HD Wallets"): wallets which can be shared partially or entirely with different systems, each with or without the ability to spend coins.

It uses elliptic curve cryptography and maths to create a hierarchy of deterministic keys.

### SLIP-0010

**SatoshiLabs Improvement Protocol 10 ([Universal private key derivation from master private key](https://github.com/satoshilabs/slips/blob/master/slip-0010.md))** describes how to derive private and public key pairs for curve types different from secp256k1.

### SLIP-0011

**SatoshiLabs Improvement Protocol 11 ([Symmetric encryption of key-value pairs using deterministic hierarchy](https://github.com/satoshilabs/slips/blob/master/slip-0011.md))** explains symmetric encryption on hardware devices, using deterministic hierarchy.

### SLIP-0021

**SatoshiLabs Improvement Protocol 21 ([Hierarchical derivation of symmetric keys](https://github.com/satoshilabs/slips/blob/master/slip-0021.md))** describes a method of deriving a hierarchy of symmetric keys from a master secret, such as the recovery seed used in cryptocurrency wallets.

It notes the following:
> The BIP-0032 and SLIP-0010 specifications define how to derive a hierarchy of private/public key pairs from a master seed for the elliptic curves secp256k1, NIST P-256 and ed25519. However, there does not exist any similar specification for the derivation of keys for symmetric-key algorithms, which are needed for example in password encryption or encryption of Bitcoin metadata.
>
> SLIP-0011 deals with this problem by first using BIP-0032 to derive a secp256k1 private key and then deriving the symmetric key from this private key.
>
> However, BIP-0032 was not designed to be used in this way and it also implies that an implementation of SLIP-0011 requires secp256k1 arithmetic, which should not be needed for symmetric key derivation.
>
> The purpose of this specification is to lay down a common framework for the deterministic derivation of a hierarchy of symmetric keys from a master seed.

## Proposed Method of AES Key Derivation

My current plan is to use BIP-0039 (Mnemonic code for generating deterministic keys) in combination with SLIP-0021 (Hierarchical derivation of symmetric keys) to generate AES keys for LTO tapes.

As tapes have IDs, and those IDs can be encoded as barcodes that follow the Code 39 barcode standard, LTO tape IDs tend to be in the character set ```A-Z``` ```0-9``` ```[space]-$%./+``` with one special character: ```*``` is the start/stop character.

An LTO-6 tape with the label ```LTO000L6```, for example, will have a Code 39 barcode that encodes ```*LTO000L6*``` which decodes to ```LTO000L6```. The RF chip in the tape will also contain the ID ```LTO000L6```. The Code 39 character set is therefore also a subset of the ASCII character set, all LTO tape IDs are therefore ASCII characters, and SLIP-0021 uses ASCII strings for derivation paths.

SLIP-0021 uses BIP-0032 and SLIP-0010 to create a master node ```m``` using the key ```b"Symmetric key seed"``` (i.e. the byte string ```Symmetric key seed```) and a master secret (e.g. a BIP-0039 binary seed). This ensures domain separation from ```m``` and elliptic curve keys.

Child nodes are then derived from ```m``` and a mandatory descriptive ASCII label that describes the usage, such as ```SLIP-0032```. Grandchildren nodes of ```m``` are derived from their parent (child of ```m```) node data and its own label.

SLIP-0021 is designed in such a way that each node's data is 512 bits (64 bytes) long, with the first 32 bytes used for creating child nodes and the last 32 bytes a 256 bit key, so all keys are like hardened keys described in BIP-0032 (i.e. you cannot derive child keys from a node's asymmetric key).

What this means is that it is actually quite easy to do key rollovers of LTO tape labels without having to relabel them.

Let's take the tape ID ```LTO123L6``` as an example. The node derivation path could be ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"``` and if that fails to be the correct symmetric key the next key could be tried, ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"1"```, and then ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"2"```, etc. If the key for ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"``` is known, the key ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"1"``` cannot be calculated from it. Also, only the first 32 bytes of ```m/"SLIP-0021"/"LTO AES256-GCM"``` would be needed to derive child nodes.

That does raise the issue of having to rotate ```m/"SLIP-0021"/"LTO AES256-GCM"``` if it is compromised, which is possible given how often it would be used, so this specification should probably take that into account. ```m/"SLIP-0021"/"LTO AES256-GCM"/"0"/"LTO123L6"``` would make rollovers (and other use cases) more logical.

## BIP-0039 (Mnemonic code for generating deterministic keys)

The first thing I need to do is work out how to implement BIP-0039.

This section contains quite a few bash one-liners as it allows working through a problem logically (and linearly) and helps me break the steps in a protocol/specification down into something I can more easily follow.

BIP-0039 points at Trezor's python-mnemonic repository's file [vectors.json](https://github.com/trezor/python-mnemonic/blob/master/vectors.json) in the Test Vectors section. This is a JSON file containing test data to test implementations.

```
[
    "00000000000000000000000000000000",
    "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "c55257c360c07c72029aebc1b53c05ed0362ada38ead3e3e9efa3708e53495531f09a6987599d18264c1e1c92f2cf141630c7a3c4ab7c81b2f001698e7463b04",
    "xprv9s21ZrQH143K3h3fDYiay8mocZ3afhfULfb5GX8kCBdno77K4HiA15Tg23wpbeF1pLfs1c5SPmYHrEpTuuRhxMwvKDwqdKiGJS9XFKzUsAF"
]
```

The fields in the test vectors are as follows:
1. input: The entropy data (in hexadecimal).
2. mnemonic: The BIP-0039 mnemonic representation of the entropy data (with checksum).
3. seed: The BIP-0039 binary seed (in hexadecimal) derived from the mnemonic and the passphrase (```TREZOR``` for these test vectors).
4. xprv: The derived BIP-0032 HD wallet private key.

### Calculating the Checksum

In this example, the input is 32 nibbles (128 bits). The checksum is therefore 128/32 = 4 bits. To get the first 4 bits of the hash of the input for the checksum, we need the SHA-256 hash of the binary representation of the input.

```echo "00000000000000000000000000000000" | xxd -r -p | sha256sum```

```374708fff7719dd5979ec875d56cd2286f6d3cf7ec317a3b25632aab28ec37bb -```

Note that the word list starts with word 0 (GitHub line numbers start at 1), and that we are taking the first 4 bits (1 nibble) of the hash (```3```). ```about``` (the mnemonic checksum) is on line 4 of the English wordlist.

So, we now have the hex representation of the mnemonic, ```000000000000000000000000000000003```.

### Creating a Mnemonic

In order to turn that back into a mnemonic, we need to split it at 11 bit boundaries.

The first thing we want is to convert any leading zeroes to binary:

```echo -n "000000000000000000000000000000003" | grep -oE "^0+" | sed 's/0/0000/g'```

```00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000```

Then convert anything after leading zeroes to binary:

```echo "ibase=16; obase=2; 000000000000000000000000000000003" | bc```

```11```

This will be a problem as the checksum is now 2 bits instead of 4 bits.

And then concatenate the results for the binary representation:

```0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000011```

And then fold the binary string every 11 binary digits:

```echo "0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000011" | fold -w11```

```
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
00000000000 = 0 = abandon
000000011   = 3 = about
```

The last word is 2 bits short because the checksum lost its leading zeros. Instead of ```11``` it should've been ```0011```. The checksum could be concatenated separately with leading zeroes added so it is the correct length, but that would've meant there was nothing after the leading zeroes to demonstrate - I probably should have used a different example vector for this example.

### Calculating the Binary Seed

This requires doing things I am not sure are doable from the command line without extra tools.

> A user may decide to protect their mnemonic with a passphrase. If a passphrase is not present, an empty string "" is used instead.
>
> To create a binary seed from the mnemonic, we use the PBKDF2 function with a mnemonic sentence (in UTF-8 NFKD) used as the password and the string "mnemonic" + passphrase (again in UTF-8 NFKD) used as the salt. The iteration count is set to 2048 and HMAC-SHA512 is used as the pseudo-random function. The length of the derived key is 512 bits (= 64 bytes). 

#### Prerequisites

1. uconv (icu-devtools) for UTF-8 normalisation to UTF-8 NFKD.
2. Something for PBKDF2.

#### Password

```echo "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon" | uconv -x 'nfkd'```

#### Salt

```echo "mnemonic$(echo "TREZOR" | uconv -x 'nfkd')"```

#### Seed

I was unable to find anything lightweight or already installed that meets the requirements for BIP-0039 PBKDF2 whilst running from a Ubuntu 20.04.1 LTS Live DVD (couldn't run updates).

[LTO-Encryption-Manager](https://github.com/watfordjc/backup-policy/blob/main/README.md#lto-encryption-manager) has implemented the binary seed generation, as well as using that for SLIP-0021 master node and example child node generation.