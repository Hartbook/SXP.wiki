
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

## factory

* `AsymKeyFactory` allows to create keys for the implemented schemes (`<scheme>AsymKeyFactory` contains the code specific to `<scheme>`).

## implementation

* As it has no logic inside, the implementation of `crypt.api.AsymKey` is located in `model.entity.ElGamalKey`.

# More
