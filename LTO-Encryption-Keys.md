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

## AES Key Derivation Method

AES keys for LTO tapes shall be generated using BIP-0039 (Mnemonic code for generating deterministic keys) in combination with SLIP-0021 (Hierarchical derivation of symmetric keys).

As tapes have IDs, and those IDs can be encoded as barcodes that follow the Code 39 barcode standard, LTO tape IDs tend to be in the character set ```A-Z``` ```0-9``` ```[space]-$%./+``` with one special character: ```*``` is the start/stop character.

The LTO barcode standard and the LTFS standard specify that the character set used for LTO tape barcodes must be ```A-Z``` ```0-9```. The first 6 characters are configurable, but the last two characters are the media identifier and determined by the cartridge type (e.g. L6 for LTO-6 R/W, LZ for LTO-9 WORM).

An LTO-6 tape with the label ```LTO000L6```, for example, will have a Code 39 barcode that encodes ```*LTO000L6*``` which decodes to ```LTO000L6```. The RF chip in the tape will also contain the ID ```LTO000L6```. The Code 39 character set is therefore also a subset of the ASCII character set, all LTO tape IDs are therefore ASCII characters, and SLIP-0021 uses ASCII strings for derivation paths.

SLIP-0021 uses BIP-0032 and SLIP-0010 to create a master node ```m``` using the key ```b"Symmetric key seed"``` (i.e. the byte string ```Symmetric key seed```) and a master secret (e.g. a BIP-0039 binary seed). This ensures domain separation from ```m``` and elliptic curve keys.

BIP-0039 turns a seed phrase (or entropy bytes) into a binary seed using some maths, and a step that uses PBKDF2 with 2,048 rounds of HMAC-SHA512 for key stretching. The key stretching step is designed so that the effective entropy (i.e. time taken to brute force) is approximately the same for any seed phrase and passphrase combination, and so that a resultant binary seed is 512 bits and vastly different for different passphrases.

The PBKDF2 step in BIP-0039 may or may not have originally been intended to slow down an attacker that knows a seed phrase (seed phrase + password guess attempt -> maths -> key stretching -> binary seed -> wallet derivation -> check blockchains for transactions matching public keys), but 2,048 rounds is hardcoded in the BIP-0039 proposal, and as of 2021 OWASP recommended 120,000 rounds for HMAC-SHA512.

Child nodes are then derived from ```m``` and a mandatory descriptive ASCII label that describes the usage, such as ```SLIP-0032```. Grandchildren nodes of ```m``` are derived from their parent (child of ```m```) node data and its own label.

SLIP-0021 is designed in such a way that each node's data is 512 bits (64 bytes) long, with the first 32 bytes used for creating child nodes and the last 32 bytes a 256 bit key, so all keys are like hardened keys described in BIP-0032 (i.e. you cannot derive child keys from a node's asymmetric key).

What this means is that it is actually quite easy to do key rollovers of LTO tape labels without having to relabel them.

Let's take the tape ID ```LTO123L6``` as an example. The node derivation path could be ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"``` and if that fails to be the correct symmetric key the next key could be tried, ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"1"```, and then ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"2"```, etc. If the key for ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"``` is known, the key ```m/"SLIP-0021"/"LTO AES256-GCM"/"LTO123L6"/"1"``` cannot be calculated from it. Also, only the first 32 bytes of ```m/"SLIP-0021"/"LTO AES256-GCM"``` would be needed to derive child nodes.

That does raise the issue of having to rotate ```m/"SLIP-0021"/"LTO AES256-GCM"``` if it is compromised, which is possible given how often it would be used. ```m/"SLIP-0021"/"LTO AES256-GCM"/"0"/"LTO123L6"``` would make rollovers (and other use cases) more logical, but after a lot of tweaking I decided to add a reverse hostname as the first level label, an account identifier, and a rollover node below the first level label and account identifier nodes.

The next section has been added to specify what the derivation path I have decided upon is. The schema differs somewhat from my original thoughts, but is based upon the possible options for derivation paths I considered.

## LTO AES256-GCM Derivation Path

The SLIP-0021 derivation path for deterministic AES256-GCM symmetric keys for LTO tapes shall be:
* ```m/"uk.johncook.slip-0021.lto-aes256-gcm"/"0"/"0"/"0"/"LTO123L6"/"0"```, where:
    * ```m``` is the master node.
    * ```"uk.johncook.slip-0021.lto-aes256-gcm"``` is the reverse hostname ```uk.johncook.slip-0021.lto-aes256-gcm``` (i.e. the first finalised version of this schema).
    *  ```"0"``` is for global key rollovers. It is an integer represented as a numeric ASCII string (characters ```0-9```). An organisation's master node's current global key rollover count should be well-known because it is also used in the SLIP-0021 Validation Derivation Path schema by descendant nodes to determine if a derivation key is based on the master node's current rollover key.
    * ```"0"``` is the primary account ID. This node has been added to the schema so that an organisation can allocate different derivation keys to different users. For example, an IT department might manage backups (and be delegated the derivation keys) for many departments, but the legal department might manage their own backups. An organisation that backs up client data to tape might use a separate account ID for each client and securely share the derivation key (or the account rollover derivation key) with the client as part of contingency planning.
    * ```"0"``` is for account key rollovers. It is an integer represented as a numeric ASCII string (characters ```0-9```).
    * ```"LTO123L6"``` is the tape label. This node's label must follow the Full ASCII version of the Code 39 barcode standard and must not contain the ```*``` start/stop character. Valid characters for this node's label are ```A-Z``` ```0-9``` ```[space]-$%./+```, where ```[space]``` is the ASCII space character (```0x32```). See the section below on Tape Volume Node Label.
    * ```"0"``` is for tape label key rollovers. It is an integer represented as a numeric ASCII string (characters ```0-9```). This allows a tape to switch to a new symmetric key without the need for relabelling or key rollover of an ancestor node.

The double quotes in the labels indicate they are strings, as per SLIP-0021. That is, if node ```m``` with derivation key ```byte[] key``` is used to derive a child node with label ```"uk.johncook.slip-0021.lto-aes256-gcm"```, the 512 bits of the child node is calculated as follows:

```csharp
using HMACSHA512 hmac = new(key); // key is the node's derivation key
byte[] childNode = hmac.ComputeHash(Encoding.ASCII.GetBytes('\0' + "uk.johncook.slip-0021.lto-aes256-gcm"));
```

### Tape Volume Node Label

This specification states the SLIP-0021 node label for the tape volume node must follow the Full ASCII Version of the Code 39 (USS-39) barcode standard and must not contain the start/stop character (```*```). It is assumed the LTO Consortium will continue limiting the length and character set of LTO tape barcodes and RFID-/MAM-embedded volume labels for the foreseeable future, as that is the accepted (and deployed) standard (cited below) for LTO tape identifiers.

Having said that, lasers and camera apps continue to advance and there are other barcode standards that require less physical space. If the standard gets amended to add support for another barcode format such as QR codes, there might still be length limitations on the volume label because of MAM storage capacity or MAM/XML attributes. For example, MAM attribute  ```0x0806``` (Barcode) is specified with the format ASCII.

This specification requires the tape volume node label to use the Full ASCII version of the Code 39 standard because the relevant MAM attributes specify they use the ASCII character set. In the event the barcode standard changes and the volume labels and barcodes continue to follow a subset of the ASCII code page, this requirement allows backwards compatibility with the current barcodes and clarifies how a read label containing lowercase characters (for example ```lto123L6```) should be translated to a node label (i.e. ```"+L+T+O123L6"```).

This specification is not compatible with barcodes and volume labels supporting a wider character set (UTF-8/Unicode/binary/etc.) because SLIP-0021 specifies that node labels use ASCII. In the unlikely event forwards compatibility with such character sets is needed, if a read barcode or volume label cannot be translated to Code 39 Full-ASCII because it contains characters outside of the ASCII character set, it shall instead be (1) translated to an [IRI ```isegment-nz```](https://datatracker.ietf.org/doc/html/rfc3987#section-2.2) (RFC 3987), (2) [mapped to a URI ```segment-nz```](https://datatracker.ietf.org/doc/html/rfc3987#section-3.1) (RFC 3987), and then (3) the [```segment-nz```](https://datatracker.ietf.org/doc/html/rfc3986#section-3.3) (RFC 3986) translated to Code 39 Full-ASCII.

As it is unlikely the LTO barcode specification is going to change, implementing the workarounds in the previous two paragraphs can be avoided by running regex validation on the read barcode. For example, if the barcode is blank present an error about the tape not having a barcode or the barcode being blank, and for any tape barcodes not matching the regex ```^([A-Z0-9]{1,8})$``` present an error about a corrupt or unsupported barcode. ```{1,8}``` (1-8 characters) might be too loose a match pattern, given ```{8}``` (exactly 8 characters) is what the current barcode specification states.
 
> ## Barcode Label Data
> The barcode data string shall consist of a start character, eight alphanumeric characters and the stop character. Quiet zones precede and follow the start/stop characters. The first six (6) characters may be any combination of upper case A-Z or 0-9 (e.g. ABC123) to identify the cartridge Volume Serial Number. The last two (2) characters are determined by the LTO cartridge Media Type (i.e. “L” for LTO and “1” for tape cartridge generation or drive manufacturer unique identifier).
> 
> No characters other than upper case alpha A-Z or numeric 0-9 are allowed.
> 
> Human readable characters are allowed provided there is no conflict or interference with the automation code. The format, colors and location of the human readable characters are at users specification.
> 
> If an RFID tag is embedded, identical “Volume Serial Number” and “Media Type” data, excluding start and stop characters, are to be recorded in the tag using ASCII stored in a hexadecimal format. After recording, the tag shall be locked so that it may not be altered.
>
> &mdash;IBM LTO Ultrium Cartridge Label Specification, Revision 6

### Master Node ```m```

The master node ```m``` is assumed to be derived from a BIP-0039 binary seed, and my software implementing this schema will be designed based on that assumption.

That isn't to say that the entropy used in the generation of the BIP-0039 binary seed isn't itself the 256-bit symmetric key generated from a child node of a completely different ```m``` (say, ```m/"SLIP-0021"/"backups"```), just that whatever the entropy is and however it is backed up or derived, the entropy will be converted to a BIP-0039 binary seed using BIP-0039 in my software and restoring ```m``` is assumed to be through the use of a BIP-0039 seed phrase and optional passphrase.

SLIP-0021 itself says that the the message ```S``` used in the HMAC-SHA512 function to generate ```m``` could be "such as" a SLIP-0039 (Shamir's Secret-Sharing for Mnemonic Codes) master secret or a BIP-0039 binary seed - ```m``` being a BIP-0039 binary seed is purely an implementation design choice.

The regeneration/restoration of ```m``` requires ```S``` to be exactly the same as it was when ```m``` was originally generated. For these reasons, my implementation will initially assume ```S``` is a BIP-0039 binary seed.

A BIP-0039 binary seed doesn't necessarily need to be restored using a seed phrase. The raw entropy used to create the seed phrase could be used. A QR code could potentially be used (I still need to look into the BIP/SLIP/etc. that standardises such things).

---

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