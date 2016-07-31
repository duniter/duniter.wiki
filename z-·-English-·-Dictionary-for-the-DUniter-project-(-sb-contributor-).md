

**A "blockchain" :** 
  - A distributed list of JSON documents which are linked by adresses ( = fingerprints ).

**A network :** A set of nodes or servers which are linked together by DFT (Distributed Fingerprints Tree/Table) ? and communicating according to the defined rules of the community, each node distributes the list relative to its community.

**A web of trust :**
   A network of trusted members who are certified together. They form a web of trust.

**A node :**
  A server to distribute JSON documents linked list, and computing new JSON document.

**An identity :**
   Someone registered in the network, identified with an unique public key.

**A membership :**
  An adhesion to a community.

**A member :**
  An identity in the network, certified by the community.
 
**An issuer :**
   Someone who publishes ( writes , computes ) a JSON document in the linked ( chained ) list.
 
**A certifier :**
   Someone who certifies a self-certification.

**Common difficulty :**
   Difficulty to write a JSON document in the linked ( chained ) list ( = to compute a JSON block in the blockchain ).


**A certification (JSON document) :**
 * Self-certification (JSON document) : identity + meta-data + signature
 * Self-revocation (JSON document) : identity + meta-data + meta-data_revocation + signature
 * Certification (JSON document) : Self-certification_from_an_identity + signature_from_another_identity

**A signature:** 
   The act to sign of a JSON document with its private key.

**A lookup:**
  Information of an identity, or identities on the network.

**A currency:** A money

**A public key:** Represents and links an identity through a public fingerprint. Allows to see the presence in the network of this identity.

**A private key:** Represents and links an identity through a private fingerprint. Allows to the identity to sign and authenticate documents.

**A cryptoID ( or salt ) :** Format : String. It is a entropy parameter given by the user to generate a seed of keys · keyring ( public and private ).


**A "Merkle" tree :**
 	Distributed structure of JSON documents with crypto-fingerprint as address.

**A leaf :**
 A part of the "Merkle" tree (= a distributed list or distributed chain).

**A transaction :** Transfered units from an identity to another one in the network.

**A block or JSON document :** 
It represents a JSON document composed of 
* Version of the protocol of the network of communities
* A fingerprint ( unique address of the JSON document and generated from the computing of the previously generated documents )
* The name of the community
* A nonce for the proof of work, it stabilizes the issuance of blocks (difficulty of computing , you can see the 'hash' term where the value beginning with some zero)
* powMin : Difficulty of computing for servers
* unitbase : ?
* The public key of the issuer, member, server of the JSON document
* A time relative to the blockchain
* a time
, etc , and relative information to the request ( certifiers , transactions ).

**"hardship" :** 
The power of computation to write a block concerning a node.


**A "vapor wallet":** It is a temporary wallet to send transactions.

**A "brain wallet":** It is a temporary wallet to send transactions. It seems similar to the "cold storage", that is to say, a User_ID and a password which are randomly generated, and memorized by the user. A document to print is also needed to save the wallet.

**A "hard wallet":** It is a temporary wallet to send transactions. It includes a file containing a private key.

--------------------

#### Abbreviations :
* **pubkey :** A public key

* **Merkle :** A Merkle tree

-------

* **B.M.A. :** A Basic Merkled API _ HTTP API

------

* **ud :** An Universal Dividend
* **tx :** A transaction


--------------------

#### Technical :
* **WebSocket :** [WebSocket](https://en.wikipedia.org/wiki/WebSocket)
* **Node · server :** A computer distributing a list of JSON documents.
* **A.P.I. :** Application Programming Interface
* **Endpoint :** A definition with the domain name to connect to a specific node : ``BASIC_MERKLED_API [DNS] [IPv4] [IPv6] [PORT]``

-------
-----------

* **Get :** Request on the HTTP protocol to get information on the specified node / server.
* **Post :** Request on the HTTP protocol to send information on the specified node / server, to the network.

