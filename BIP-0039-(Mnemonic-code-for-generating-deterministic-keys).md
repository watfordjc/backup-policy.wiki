The first thing I needed to do was to work out how to implement BIP-0039.

This page contains quite a few bash one-liners as it allowed working through a problem logically (and linearly) and helped me break the steps in a protocol/specification down into something I could more easily follow.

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

## Calculating the Checksum

In this example, the input is 32 nibbles (128 bits). The checksum is therefore 128/32 = 4 bits. To get the first 4 bits of the hash of the input for the checksum, we need the SHA-256 hash of the binary representation of the input.

```echo "00000000000000000000000000000000" | xxd -r -p | sha256sum```

```374708fff7719dd5979ec875d56cd2286f6d3cf7ec317a3b25632aab28ec37bb -```

Note that the word list starts with word 0 (GitHub line numbers start at 1), and that we are taking the first 4 bits (1 nibble) of the hash (```3```). ```about``` (the mnemonic checksum) is on line 4 of the English wordlist.

So, we now have the hex representation of the mnemonic, ```000000000000000000000000000000003```.

## Creating a Mnemonic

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

## Calculating the Binary Seed

This requires doing things I am not sure are doable from the command line without extra tools.

> A user may decide to protect their mnemonic with a passphrase. If a passphrase is not present, an empty string "" is used instead.
>
> To create a binary seed from the mnemonic, we use the PBKDF2 function with a mnemonic sentence (in UTF-8 NFKD) used as the password and the string "mnemonic" + passphrase (again in UTF-8 NFKD) used as the salt. The iteration count is set to 2048 and HMAC-SHA512 is used as the pseudo-random function. The length of the derived key is 512 bits (= 64 bytes). 

### Prerequisites

1. uconv (icu-devtools) for UTF-8 normalisation to UTF-8 NFKD.
2. Something for PBKDF2.

### Password

```echo "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon" | uconv -x 'nfkd'```

### Salt

```echo "mnemonic$(echo "TREZOR" | uconv -x 'nfkd')"```

### Seed

I was unable to find anything lightweight or already installed that meets the requirements for BIP-0039 PBKDF2 whilst running from a Ubuntu 20.04.1 LTS Live DVD (couldn't run updates).

[LTO-Encryption-Manager](https://github.com/watfordjc/backup-policy/blob/main/README.md#lto-encryption-manager) has implemented the binary seed generation, as well as using that for SLIP-0021 master node and example child node generation.