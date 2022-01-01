There isn't much agreement on the Internet for how to generate a fingerprint for a symmetric key because anyone that can verify such a fingerprint also have all the data needed to generate the fingerprint, making fingerprints rather useless in most use cases because non-repudiation is impossible.

[We have a symmetric key](https://github.com/watfordjc/backup-policy/wiki/LTO-Encryption-Keys#lto-aes256-gcm-derivation-path). We use the symmetric key to encrypt something using AES. We want to stick something with the encrypted data to identify the symmetric key used to encrypt it, but the generation of the validation data mustn't involve the symmetric key to mitigate against brute force attacks (i.e. being able to generate the validation data does not allow one to derive any useful information that can be used to decrypt the data, unless you already have the symmetric key).

BIP-0032 derives key fingerprints from public keys. SLIP-0021 is for symmetric keys. The only method I currently see for fingerprinting a SLIP-0021 node is to treat the node as a Bitcoin master node and using the fingerprinting method in BIP-0032. 

The reason I mention Bitcoin is because SLIP-0021 is based on BIP-0032, so as long as HMAC-SHA512(Key = "Bitcoin seed", Data = node's derivation key) results in a valid Bitcoin master key (or whatever HD wallets do to create multi-currency chains) it would just be a case of implementing some public key algorithm (such as that used by Bitcoin) to create a validation node and calculate the fingerprint of the public key. Implementing unnecessary algorithms isn't an ideal solution, especially given SLIP-0021's description.

I am thinking of creating some form of well-known (reserved) derivation path that is only used for creating validation fingerprints. The SLIP-0021 node at the end of this path will have a symmetric key and (to prevent derived nodes) an unusable (repurposed?) derivation key.

## SLIP-0021 Validation Derivation Path

The SLIP-0021 derivation path for key validation/fingerprinting of LTO tape symmetric keys shall be:

* ```dn/"uk.johncook.slip-0021.key-validation"/"0"```, where:
    * ```dn``` is any SLIP-0021 node in a compatible SLIP-0021 derivation path.
    * The label for ```dn``` does not start with ```uk.johncook.slip-0021.key-validation```.
    * ```dn``` or an ascendant node (e.g. a first level label) must follow the rules in this (or a subsequent) schema for all derived nodes below it whose node label starts ```uk.johncook.slip-0021.key-validation```.
    * ```"uk.johncook.slip-0021.key-validation"``` is the reverse hostname ```uk.johncook.slip-0021.key-validation```.
        * All first level labels beginning ```uk.johncook.slip-0021.key-validation``` are to be treated as reserved. 
        * All derivation paths where the first level label begins ```uk.johncook.slip-0021```, or where the definition of the first level label lists compatibility with this schema, shall not use a descendant node label that equals ```uk.johncook.slip-0021.key-validation```, except when using this schema to derive a key validation node.
    *  ```"0"``` is the **well-known global key rollover count** for the master node. It is an integer represented as a numeric ASCII string (characters ```0-9```).
    * If a schema compatible with this schema does not have a master node *well-known global key rollover count* label, or such a node is not directly below the first level label, such a schema shall define which node in the derivation path shall have its node label be treated as an alias for the *well-known global key rollover count*.

The idea is to create a fingerprint of a symmetric key (i.e. without the benefits of public key infrastructure) that is deterministic. A SLIP-0021 node has a left part (the derivation key) and a right part (the symmetric key), so if we're wanting to reach the validation node for a node with derivation path ```m/"uk.johncook.slip-0021.lto-aes256-gcm"/"0"/"0"/"0"/"LTO123L6"/"0"``` (where ```m``` is the master node), we use the node's derivation key to get to child node ```"uk.johncook.slip-0021.key-validation"``` and grandchild node ```"uk.johncook.slip-0021.key-validation"/"0"```. So, the validation node's full derivation path is ```m/"uk.johncook.slip-0021.lto-aes256-gcm"/"0"/"0"/"0"/"LTO123L6"/"0"/"uk.johncook.slip-0021.key-validation"/"0"```.

## LTO Key Associated Data (KAD)

The authenticated/unauthenticated key associated data (A-KAD/U-KAD) is written before every written block on a tape that has been encrypted. If the drive and encryption algorithm supports ```MAC_C``` (Message Authentication Code Capable), the A-KAD is included in the data used to generate the MAC... I can't find details of the MAC algorithm used, but I'm assuming it is GHASH with the A-KAD used as the authenticated data parameter.

In the case of an encrypted LTFS tape with encryption enabled before formatting, the first encrypted block (i.e. the first block with an A-KAD/U-KAD) would be block zero (i.e. the first block of the tape). The A-KAD/U-KAD's intended purpose is to be able to determine what key is needed to decrypt the data, and you need to load a tape to be able to see what the "next block encryption status" is.

As well as the encryption/decryption key all encryption-supporting LTO drives use to encrypt/decrypt data, some drives also allow the loading of additional decryption keys which presumably allows using multiple keys to encrypt to the same tape (e.g. for the data of different users) as well as allowing key rollovers without needing to format the tape. Since my current drive doesn't support additional decryption keys, I am not going to include support for them.

The A-KAD on LTO-4 is generally a maximum of 12 bytes. Although binary is an option, it isn't easily readable. In the case of A-KAD and U-KAD both being used, they are to be concatenated as ```AKAD + UKAD``` (without the spaces and plus symbol). LTO-5 and LTO-6 generally extend the A-KAD maximum length to 60 bytes.

My LTO-6 tape drive (without a cartridge loaded) reports a maximum U-KAD length of 32 bytes, although it doesn't state whether or not that applies for all LTO generations it supports (it reports a maximum A-KAD length of 60 bytes even though it supports LTO-4 and one of the drive manuals says the value for LTO-4 is ```0Ch``` bytes (```12``` in decimal). I am therefore going to work on the assumption that 12 KAD bytes is definitely available, with 92 KAD bytes likely available.

I have decided the concatenated A-KAD/U-KAD shall be in the following format:

* ```LTO123L6*00u*REF-SPEC1*0fx14 REF-SPEC2:urn:SPEC-3 #PseudoFragment e3b0c44298fc1c149afbf4c8996fb9 ```, where:
    * ```LTO123L6*``` is the [cartridge's barcode field](https://github.com/watfordjc/backup-policy/wiki/_new#cartridge-barcode-field), terminated with an asterisk ```*```.
    * ```01u*``` is the [keys rollover field](https://github.com/watfordjc/backup-policy/wiki/_new#key-rollover-fields), terminated with an asterisk ```*```:
        * ```0```: Global key rollover count, modulo 85. Encoded using the radix-85 Z85 alphabet (not Z85 encoding).
        * ```1```: Account key rollover count, modulo 85. Encoded using the radix-85 Z85 alphabet (not Z85 encoding).
        * ```u```: Tape key rollover count, modulo 85. Encoded using the radix-85 Z85 alphabet (not Z85 encoding).
    * ```REF-SPEC1*``` is the [key derivation schema/standard reference field](https://github.com/watfordjc/backup-policy/wiki/_new#key-derivation-schema-field), terminated with an asterisk ```*```.
    * ```0fx14 ``` is the [account identifier field](https://github.com/watfordjc/backup-policy/wiki/_new#account-identifier-field), terminated with an ASCII space (```0x32```) character.
    * ```REF-SPEC2*``` is the [key validation schema/standard reference field](https://github.com/watfordjc/backup-policy/wiki/_new#key-validation-schema-field), terminated with a colon ```:```.
    * ```urn:SPEC-3 #PseudoFragment ``` is the [hashing algorithm and parameters schema/standard reference field](https://github.com/watfordjc/backup-policy/wiki/_new#key-hashing-algorithm-and-parameters-field), terminated with an ASCII space (```0x32```) character.
    * ```e3b0c44298fc1c149afbf4c8996fb9 ``` is the [tape key validation fingerprint field](https://github.com/watfordjc/backup-policy/wiki/_new#output-hash-size), terminated with an ASCII space (```0x32```) character.

## Symmetric Key Fingerprints

What is needed is some form of one-way hash that is fairly expensive to compute (to make brute-forcing the validation data more painful than brute-forcing the symmetric key), and can take up to 512 bits of data (the validation node's keys) and an indeterminate length ASCII string (the global key rollover count). I am leaning towards Argon2 for part of this.

Argon2 is used key derivation function used to turn some data (such as a passphrase or key) into a symmetric key, and has options to make things more computationally expensive (like the number of rounds in PBKDF2, but with options such as number of threads and amount of memory to use). Argon2 also has a hash function that can output a hash between 1 byte and 2^32 bytes long, which uses Blake2b directly if the desired hash length is 64 or fewer bytes.

So, take the symmetric key, do a lot of math on it to create a key derived from it, and then generate a hash of that derived key. The question, however, is what needs storing on the tape (and where to store it) in order validate a key?

Given the derivation path for a tape's symmetric key node, the following knowledge is needed to be able to determine the correct node:

* ```m```, the master node.
* The node label for the SLIP-0021 derivation path specification, such as ```"uk.johncook.slip-0021.lto-aes256-gcm"```.
* The number of global key rollovers.
* The account identifier.
* The number of account key rollovers.
* The tape label.
* The number of tape key rollovers.

In addition, the following are needed to reach the descendant key validation node:
* The label identifying the derivation path extension used, such as "uk.johncook.slip-0021.key-validation".
* The number of global key rollovers (at the time of encryption).

The following are also needed to generate the key's validation data:
* The hash type (e.g. Argon2d).
* The password/message to hash.
* The salt.
* The number of threads.
* The output hash's length.
* The amount of memory.
* The number of iterations.
* The version.
* The key (if applicable).
* The associated data (if applicable).

The following are needed to create a variable sized hash:
* The message to be hashed.
* The output hash's length.

### Cartridge Barcode Field

A barcode, such as LTO123L6 consists of two parts, the 6 character volume identifier (LTO123) and the two character media identifier (L6 - a read-write LTO-6 cartridge). I'm not sure if 8 character volume identifiers are a thing (10 character barcodes) despite seeing some online printing shops listing the possibility for some newer LTO generations.

Given the possibility of volume identifier reuse (e.g. someone having a tape labelled LTO123L6 and another labelled LTO123L8), the first 9+ characters of the ASCII A-KAD/U-KAD shall be the full barcode followed by the Code 39 start/stop character (e.g. ```LTO123L6*```). Because the derivation path contains the tape's barcode, including the tape's barcode in the key associated data at the time of encryption permits the relabelling of tapes without the need to reformat them (assuming that is possible).

### Key Rollover Fields

The next character shall be the global key rollover count modulo 85 in radix-85 using the Z85 alphabet (but not Z85 encoding). The Z85 alphabet differs from the Ascii85 alphabet (the printable ASCII characters ```!``` (```0x21```) through ```u``` (```0x75```)) as it is modified to make its use in source code and the command line safer. Z85 uses the alphabet ```0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-:+=^!/*?&<>()[]{}@%\$#``` where ```0``` is ```0x00``` and ```#``` is ```0x54```.

The global key rollover count modulo 85 is followed by the account key rollover count modulo 85 in radix-85 using the Z85 alphabet, followed by the tape key rollover count modulo 85 in radix-85 using the Z85 alphabet.

So, if a ```game capture``` footage backup tape labelled ```LTO123L6``` was encrypted when there were ```0``` global key rollovers, ```0``` account key rollovers for the game capture account , and the tape has undergone ```200``` key rollovers (i.e. it is on its 201st encryption key), the A-KAD would now be ```LTO123L6*00u```. Because each rollover count is a single ASCII character, there is no field delimiter between the three rollover count fields.

An earlier draft of this specification used modulo 64 with the base64 alphabet for the key rollover characters. Given the space constraints of the A-KAD/U-KAD I had to start looking at further ways to reduce the number of characters used. The rollover characters were also the only characters in normal base64, with the [```crypt(1)```](https://en.wikipedia.org/wiki/Crypt_(C)) radix-64 encoding (i.e. the "encrypted password" field in Linux ```/etc/shadow``` files) being used in two places.

### Key Derivation Schema Field

The next part of the A-KAD/U-KAD shall be an asterisk followed by an identifier for the schema, followed by an asterisk. Given the character length of ```uk.johncook.slip-0021.lto-aes256-gcm``` I have decided to base the identifier on my ISRC first use prefix ```UKEQ5``` but ensuring it is an invalid ISRC code by including a letter after the year: ```*UKEQ521LTO1*``` (i.e. version 1 of an LTO thing created in 2021, or alternatively UKEQ5's 2021/SLIP-0021 LTO derivation path schema version 1).

> A previous draft of this specification used ```*UKEQ521LTOV1*```, however the ```V``` was dropped to reduce the length of this field by one character.

### Account Identifier Field

***Potential Errors Follow -*** The Z85 encoding examples have not been double-checked with an implementation of Z85 encoding, so the maths and results may contain errors.

This shall be followed by the CRC32 of the account identifier (without line termination) in Z85 encoding. For example, the primary account identifier ```0``` has a CRC32 of ```0xf4dbdf21```.

* ```0xf4dbdf21 / 0x55 / 0x55 / 0x55 / 0x55 % 0x55``` = ```0x4e```
* ```0xf4dbdf21 / 0x55 / 0x55 / 0x55 % 0x55``` = ```0x3b```
* ```0xf4dbdf21 / 0x55 / 0x55 % 0x55``` = ```0x17```
* ```0xf4dbdf21 / 0x55 % 0x55``` = ```0x16```
* ```0xf4dbdf21 % 0x55``` = ```0x27```
* ∴ ```0xf4dbdf21``` = ```radix-85(0x4e, 0x3b, 0x17, 0x16, 0x27)``` = ```radix-85(78, 59, 23, 22, 39)``` = ```]XnmD``` in Z85.

The account identifier ```100% real* cake``` has a CRC32 of  ```0x00903395```.

* ```0x00903395 / 0x55 / 0x55 / 0x55 / 0x55 % 0x55``` = ```0x00```
* ```0x00903395 / 0x55 / 0x55 / 0x55 % 0x55``` = ```0x0f```
* ```0x00903395 / 0x55 / 0x55 % 0x55``` = ```0x21```
* ```0x00903395 / 0x55 % 0x55``` = ```0x01```
* ```0x00903395 % 0x55``` = ```0x04```
* ∴ ```0x00903395``` = ```radix-85(0x00, 0x0f, 0x21, 0x01, 0x04)``` = ```radix-85(0, 15, 33, 1, 4)``` = ```0fx14``` in Z85.

> A previous draft version of this schema used CRC32 expressed as a lowercase hexadecimal string. Switching to Z85 reduces the number of characters needed.

CRC32 is not a cryptographically secure hashing algorithm, so collisions between accounts is potentially very likely. The decision to use CRC32 is fourfold:
1. Any potentially personally identifiable information in the account identifier has been somewhat anonymised.
2. The small address space means non-numeric and numeric account identifiers are all represented as 4 bytes, regardless the size/length of the account identifier. They can be stored in databases as a 32 bit integer, displayed as 5 character Ascii85 (or for our A-KAD/U-KAD case, 5 character Z85), etc.
3. CRC32 is pretty fast for small amounts of data.
4. In the event of total loss of all account information, loading and reading the A-KAD/U-KAD of all non-empty cartridges can potentially aid recovery. If the BIP-0039 seed phrase for the master node is available, and the account database wasn't backed up using the primary account identifier ```0```, as long as someone can remember the naming scheme used by the organisation for account identifiers, it shouldn't be that difficult to "crack" some of the account identifiers.

The hashed and encoded account identifier is not terminated by an asterisk because this field uses a modification of the ```/etc/shadow``` (Modular Crypt Format) method of storing passwords, with shadow files using colons to separate fields. MCF uses the dollar symbol as a separator in the "encrypted password" field. This specification follows MCF for the account identification hash value with the following differences:
1. The prefix for DES is ```$ ``` (```$<space>```). i.e. a shadow file "encrypted password" value of ```Kyq4bCxAXJkbg``` would become ```$ Kyq4bCxAXJkbg```.
2. The prefix for BSDi is ```$_```.
3. If there is no dollar symbol prefix, CRC32 has been used and it encoded as Z85. If there is a dollar symbol prefix then [```crypt(1)```](https://en.wikipedia.org/wiki/Crypt_(C)) radix-64 encoding with character set ```./0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz``` has been used (i.e. the same encoding used for the "encrypted password" field in shadow files).
4. The field is terminated by an ASCII space (```0x32```) character.

The account identification hash is followed by a space termination character because the character set used by the MCF "encrypted password" field does not include the space character. So, if a backup using the above parameters was created for the cake is a lie department, the concatenated A-KAD/U-KAD would now be ```LTO123L6*00u*UKEQ521LTO1*0fx14 ```. In the case of Z85-encoded CRC32 hashing, our A-KAD/U-KAD is now 31 characters long.

Let's use ```100% real* cake``` rather than ```game capture``` for our example, and stick with the 0-0-201 key rollovers.

The reason for using modulo 85 for the number of key rollovers (and CRC32 with Z85 encoding for the account identifier) is to condense the length of the A-KAD/U-KAD without using binary. If backup software is keeping track of the cartridges, it should know the real values.

### Key Identification and Recovery

If we have a combined A-KAD/U-KAD maximum length of 12 bytes, and the real values have been lost, the search space for the key rollover parameters is reduced by 98.8% and the cartridge's barcode (at time of encryption) is known. If we have a combined A-KAD/U-KAD maximum length of 32 bytes, the SLIP-0021 implementation is also known, and the account identifier is potentially crackable if not known. If the seed phrase for the master node is known (e.g. backed up to stamped steel stored securely) then it should just be a case of working out what the correct parameters are through trial and error.

The key associated data's purpose is to be able to identify the encryption key used to encrypt the data. The tape barcode and modulo 85 of the key rollovers should be sufficient for most use cases. However, since we are using key derivation to deterministically generate the keys, this schema goes further than key identification by using more bytes for more certainty:
1. The first 12 bytes identify a key (or a small list of potential keys) that are already known (e.g. stored in a key server).
2. The next 19 bytes add the other information needed to deterministically generate the key, or a small number of potential keys.
3. The next 59 bytes add key validation information so it can be determined if the key is correct without sending the key to the drive.

### Key Validation Schema Field

In order to mitigate the validation information being used to brute force the symmetric key, let's take a look at the extra work involved:
* The derivation key is the first 256 bits of an HMAC-SHA512 result, which is used to derive the key validation path ```"uk.johncook.slip-0021.key-validation"/"0"``` (assuming 0 global key rollovers). The second 256 bits are the symmetric key used for encryption/decryption. To test a symmetric key, you need to create another 256 bit key and perform two HMAC-SHA512 to get to the validation node. This is likely slower than sending the 256 bit symmetric key being tested to the drive unwrapped and asking for the next block's encryption status.
* At the validation node, you need to perform an Argon2id hashing of the validation node's second 256 bits, using some of the first 256 bits as other parameters (e.g. salt). This is potentially slower than sending the 256 bit symmetric key being tested to the drive wrapped and asking for the next block's encryption status.

I still have spare characters in the concatenated A-KAD/U-KAD (60 bytes in the case of LTO-6), and some form of plan for fingerprint generation. I am assigning ```UKEQ521SKV1``` (UKEQ5's 2021/SLIP-0021 Symmetric Key Validation schema Version 1) as a synonym of ```uk.johncook.slip-0021.key-validation```. After adding the key validation schema to what we've got in our example, and terminating it with a colon, we have ```LTO123L6*00u*UKEQ521LTO1*0fx14 UKEQ521SKV1:```.

> A previous draft of this specification used ```UKEQ521SKVV1```, however the version ```V``` was dropped to reduce the length of this field by one character.

Why a colon terminator? Because after deriving the validation node we're going to be using Argon2, and there are MCF algorithm IDs for it. Also, the reverse hostname version of the schema is a reverse hostname: you can't have colons in a hostname.

### Key Hashing Algorithm and Parameters Field

After losing a large edit to this comment, I am going to rearrange what I wrote. ```LTO123L6*00u*UKEQ521LTO1*0fx14 UKEQ521SKV1:``` is 43 characters long. MCF for Argon2id is too long to fit in the remaining characters. What is needed is some kind of shorthand so that the default for this schema (a) fits within 49 characters (we're using 43/92 characters), (b) can be identified, and (c) can be replaced by a different hashing algorithm that is also identifiable.

[RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) exists and contains two recommendations for Argon2 parameters. MCF is compatible with ```shadow``` files which use colons as field separators, and MCF uses the dollar symbol to start fields.

Another specification that uses colons as separators is the [URN specification](https://www.rfc-editor.org/rfc/rfc8141.html) (RFC 8141). For example, ```urn:ietf:rfc:9160``` is the URN for RFC 9160. All URNs start with ```urn:``` and the IANA maintain the [registry of URN namespaces](https://www.iana.org/assignments/urn-namespaces/urn-namespaces.xhtml).

The IETF number RFCs, and RFCs can contain recommendations. The IETF also number BCPs (Best Common Practices), as well as STDs (standards) and others. An IETF STD (Standard) shouldn't be referenced as the hashing algorithm used because it can be updated to point at a different RFC and is thus not static.

For these reasons, this specification adds the following truncation options for URNs:
1. ```urn:``` may be omitted.
2. ```urn:ietf:``` may be condensed to ```:```.
3. To reduce character length, a URN may be terminated with a space character, followed by some other ASCII shorthand to identify the page/section/paragraph/rule in the URN document.

For example, the ```First Recommendation``` in RFC 9160 could be referenced in the key validation field using any of the following:
* ```urn:ietf:rfc:9160 #section-4#Recommendation1```
* ```urn:ietf:rfc:9160 #name-parameter-choice#Recommendation1```
* ```ietf:rfc:9160 #section-4#Recommendation1```
* ```:rfc:9160 #section-4#Recommendation1```
* ```:rfc:9160 S4#R1```

Thus, the key validation field has the following rules:
1. If the key validation field starts with a ```$```, it is in MCF format.
2. If the key validation field starts with an alphanumeric character or a colon, it is a full or condensed URN.
3. If a URN is referenced:
    1. If the URN's format doesn't easily identify the algorithm or parameters being referenced, or the URN format is too long (e.g. using long English fragment names like #Section-8.3 rather than #8.3), the URN may be shortened, terminated with an ASCII space character, and followed by a shorthand reference (pseudo-fragment) to the part of the URN being referenced using the [URI rules for ```fragment```](https://www.rfc-editor.org/rfc/rfc3986#appendix-A) (RFC 3986, Appendix A).
    2. A URN with a space-separated pseudo-fragment may use the octothorpe ```#``` character to add additional levels of accuracy. For example, an EU regulation that contains articles and chapters could be referenced using a ```lex``` namespace URN pointing at the regulation, and a pseudo-fragment of ```A1#C7.4``` to point at Chapter 7.4 of Article 1. Pseudo fragments might not be as precise as a well-defined URN that allows sentence (or better) levels of reference - ```A1``` could mean Article 1 or Appendix 1 in this case (although appendices are usually lettered rather than numbered).
    3. If a URN is referenced, it shall be space-padded at the end so that the full reference contains two space characters. In these examples, ```<sp>``` represents a single ASCII space character.
        * If a URN is followed by a pseudo-fragment, the pseudo-fragment shall be terminated with one ASCII space:
          * ```<urn><sp><pseudo-fragment><sp>```
        * If a URN is not followed by a pseudo-fragment, the URN shall be terminated with two ASCII spaces:
          * ```<urn><sp><sp>```
    4. After the terminating ASCII space(s), if the first character is an ASCII space followed by a ```$``` the hash (and any other parameters) is in MCF format using ```crypt(1)``` radix-64 encoding.
    5. After the terminating ASCII space(s), if the first character is not an ASCII space, it is assumed that the URN reference in combination with the key validation schema reference gives sufficient information to perform the hashing operation. After the ASCII Space prefix is a hash that has been Z85 encoded.
    6. The key validation field is terminated with a space character. This allows the detection of a potentially truncated key validation field.

### Key Validation Parameters

In the case of MCF not being used, we now need to encode the missing parameters and the resultant verification hash. It needs to fit within 49 characters.

The following are needed to generate the key's validation data:
* The hash type (e.g. Argon2d).
* The password/message to hash.
* The salt.
* The number of threads.
* The output hash's length.
* The amount of memory.
* The number of iterations.
* The version.
* The key (if applicable).
* The associated data (if applicable).

The 16 characters in ```:rfc:9160 S4#R1 ``` point to the **First Recommendation** of RFC 9160. That is:
* Argon2id
* 1 iteration
* 4 lanes
* 2^(21) (2 GiB of RAM)
* 128-bit salt
* 256-bit tag size

RFC 9160 also makes version ```0x13``` a MUST.

That means the following parameters either need to be included in the A-KAD/U-KAD, or defined in this specification:
* The password/message to hash.
* The salt.
* The key (if applicable).
* The associated data (if applicable).

Argon2's primary purpose is to hash passwords. The password/message to hash shall be the right half of the validation node (i.e. the SLIP-0021 symmetric key for derivation path ```m/"uk.johncook.slip-0021.lto-aes256-gcm"/"0"/"100% real* cake"/"0"/"LTO123L6"/"200"/"uk.johncook.slip-0021.key-validation"/"0"```) in Z85 encoding.

RFC 9160 Recommendation 1 means the length of the salt is already defined as 16 bytes. These 16 bytes shall be the first 128 bits of the left half of the validation node (i.e. the first 128 bits of the derivation key for derivation path ```m/"uk.johncook.slip-0021.lto-aes256-gcm"/"0"/"100% real* cake"/"0"/"LTO123L6"/"200"/"uk.johncook.slip-0021.key-validation"/"0"```). By defining this, there is no need to store the salt.

> A previous draft of this specification said the first 128 bits of the left half of the validation node shall be used as the salt and converted to big endian if necessary. This is no longer the case: the 128 bits are to be treated as a regular byte array, with the left-most byte ```byte[0]``` being the first byte in the byte array.

There is no key, because the derivation paths to generate symmetric key nodes and key validation nodes mean the validation node (including the password/message being hashed) is already a keyed hash.

There is no associated data, for a similar reason to there being no key.

#### Output Hash Size

Despite using RFC 9160 Recommendation 1 to reduce the number of characters used in this field compared to using MCF, and reducing the derivation path schema aliases by one character each, there is a need to deviate from Recommendation 1 without switching to MCF (```$argon2id$``` and radix-64 would worsen the situation).

```:rfc:9160 S4#R1 ``` is 16 characters long, we have just 49 characters for this field, and Recommendation 1 of RFC 9160 specifies a 256-bit (32 byte) output. Argon2 requires the output hash length as an input because (unlike SHA2-256) it can produce variable length outputs. We only have 33 bytes left, we aren't using binary, and we need to reserve a byte for an ASCII space termination character to indicate the hash has not been truncated.

To follow Recommendation 1, and space-terminate the Z85-encoded output hash, we would need 41 bytes.

We are going to use Z85 encoding for the output hash, so the number of ASCII characters used by the hash has to be divisible by 5. Argon2 specifies the output length must be a multiple of 4 bytes, so while it would be possible to truncate 32 bits to fewer than 5 Z85 characters (and reduce the accuracy/increase collisions), I don't like that idea.

* To store 32 bytes (256 bits) using Z85 encoding we would need 40 ASCII bytes, which we don't have.
* For 35 Z85 characters, the output hash would be ```35 / 5 * 4``` = 28 bytes = 224 bits.
* For 30 characters, the output hash would be 192 bits.
* For 25 characters it would be 160 bits.
* For 20 characters it would be 128 bits.

Because of the A-KAD/U-KAD length limit, combined with Argon2 allowing variable length outputs, I am going to go with a 192 bit hash but not make that part of this schema. The terminating space character shall be used to determine the output length used to create an existing hash.

If Z85-encoded Argon2 hashes are used, and the terminating space character is missing due to truncation, the use of Argon2 & Z85-encoding reduces the search space. Assuming an output was 128-256 bits, and you know the other inputs, you're looking at up to 5 tries to find the non-truncated hash. With each attempt covering a 4 byte increase in output size, determining the output length in the range of 128-512 bits would take up to 13 tries.

If the output hash is correct and decryption doesn't work, the two most likely explanations are:
1. You've used the wrong hashing algorithm/parameters and ended up with a hash collision with the correct hash, or,
2. You are using the wrong key validation node (and therefore the wrong ```uk.johncook.slip-0021.lto-aes256-gcm``` derivation path) and ended up with a hash collision.