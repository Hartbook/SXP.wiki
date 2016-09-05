
## Role

The **crypt** module provides all the cryptographic primitives used across the project.
* Encryption
* Signatures
* Hashing

The following asymmetric encryption schemes are implemented:
* El Gamal

The **crypt** is used by the **controller** in `controller.manager.CryptManagerDecorator` to enforce all cryptographic aspects.

## api

* `key.AsymKey` to manage keys and parameters for asymmetric encryption schemes.
* `hashs.Hashable` is implemented by objects to be hashed, via the method `getHashableData()` which returns a sequence of bytes that is passed to the hash function. `hashs.Hasher` is an interface to hash sequence of bytes or hashable objects.
* `encryption.Encryptable` is implemented by objects that can be encrypted. `encryption.Encrypter` is an interface to encrypt and decrypt encryptable objects. Encryption is done "in place", therefore an encryptable object can either be encrypted or non-encrypted.
* `signatures.ParamName` `signatures.Signature` `signatures.Signer` `signatures.Signable`

The `base` folder contains abstract implementations of this api with code common to all implementations.

## factory

* `AsymKeyFactory` allows to create `AsymKeys` for the implemented schemes (`<scheme>AsymKeyFactory` contains the code specific to `<scheme>`, such as `ElGamalAsymKeyFactory`).
* `HasherFactory` allows to create `Hasher` for the implemented schemes (`<scheme>Hasher` contains the code specific to `<scheme>`, such as `SHA256Hasher`).
* `EncrypterFactory` allows to create `Encrypter` for the implemented schemes (`<scheme>Encrypter` contains the code specific to `<scheme>`, such as `ElGamalEncrytper`).
* `SignerFactory`

## implementation

* As it has no logic inside, the implementation of `crypt.api.AsymKey` is located in `model.entity.ElGamalKey`.
* `SHA256Hasher` implements SHA256 hash function, using `java.security.MessageDigest`.
* `ElGamalEncrypter` implements El Gamal encryption scheme, using `org.bouncycastle.crypto.engines.ElGamalEngine`. `SerpentEncrypter` implements Serpent encryption scheme, using `Serpent.Serpent_BitSlice`.
* `ElGamalSignature` `ElGamalSigner`
