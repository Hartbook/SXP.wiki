
## Role

With SXP users can publish what they have to offer, and find what meets their demands. At some point a deal may be found, and formalized into a contract. Hence the need for contract signing protocols. These are not an easy matter. They are described in [this Wiki](http://secure-exchange-protocols.org/index.php?title=Secure_Contract_Signing_Protocol). Currently, this package contains an implementation of the two-party version of this protocol. 

## api

* `Contract` allows to create, edit, and sign contracts.
* `Establisher` and `EstablisherListener` have no implementation yet.

## implementation

* `contract.ElGamalContract` El Gamal based contracts.
* `sigma` implements sigma protocols. The main parts of the sigma protocol are located in `sigma.Sender` and `sigma.Receiver`.
