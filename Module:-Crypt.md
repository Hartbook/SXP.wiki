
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
* `encryption.Encrypter` `encryption.Encryptable`
* `signatures.ParamName` `signatures.Signature` `signatures.Signer` `signatures.Signable`

The `base` folder contains abstract implementations of this api with code common to all implementations.

## factory

* `AsymKeyFactory` allows to create keys for the implemented schemes (`<scheme>AsymKeyFactory` contains the code specific to `<scheme>`, such as `ElGamalAsymKeyFactory`).
* `HasherFactory` allows to create hasher for the implemented schemes (`<scheme>Hasher` contains the code specific to `<scheme>`, such as `SHA256Hasher`).
* `EncrypterFactory`
* `SignerFactory`

## implementation

* As it has no logic inside, the implementation of `crypt.api.AsymKey` is located in `model.entity.ElGamalKey`.
* `SHA256Hasher` implements SHA256 hash function, using `java.security.MessageDigest`.
* `ElGamalEncrypter` `SerpentEncrypter`
* `ElGamalSignature` `ElGamalSigner`
