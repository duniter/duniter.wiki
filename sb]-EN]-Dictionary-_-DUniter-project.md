
**A network :** A set of nodes linked together and communicating according to defined protocol.

**A web of trust :**
   A network of members who are certified together. They form a web of trust.

**a node :**
  A server to distribute a list of JSON documents.
  
**an identity :**
   Someone registered in the network, through a public key.

**A membership :**
  An adhesion to the community.

**a member :**
  An identity in the network, certified by the community.

**a peer :**
  An identity in the network, certified by the community. The peer can write JSON documents in the blockchain.
 
**an issuer :**
   Someone who publishes or writes a specified JSON document in the blockchain.
 
**a certifier :**
   Someone who certifies a self-certification.
 	
**A certification (document) :**
 * Self-certification (document) : identity + meta-data + signature
 * Self-revocation (document) : identity + meta-data + meta-data_revocation + signature
 * Certification (document) : Self-certification_from_an_identity + signature_from_another_identity

**A signature:** 
The act to sign of a document with a private key.

**A lookup:**
  Information of an identity on the network.

**A currency:** A money

**A public key:** Represents and links an identity through a public fingerprint. Allows to see the presence in the network of this identity.

**A private key:** Represents and links an identity through a private fingerprint. Allows to the identity to sign and authenticate documents.

**A salt/cryptoID) :** Format : String. It is a entropy parameter given by the user to generate a seed of keys / keyring ( public and private ).

**A "vapor wallet":** It is a temporary wallet to send transactions.

**A "brain wallet":** It is a temporary wallet to send transactions. It seems similar to the "cold storage", that is to say, a User_ID and a password which are randomly generated, and memorized by the user. A document to print is also needed to save the wallet.

**A "hard wallet":** It is a temporary wallet to send transactions. It includes a file containing a private key.

**A "Merkle" tree :**
 	Scheme / structure of data allowing to link the documents together.

**A leaf :**
 A part of the Merkle tree (= a document).

**A transaction :** Transfered units from an identity to another one in the network.

**A block :** It contains one or many documents and their meta-data in the network.

**"hardship" :** The power of computation to write a block concerning a node.

**A "blockchain" :** A set of linked blocks forming the network.


--------------------

#### Abbreviations :
* **ud :** an Universal Dividend
* **tx :** a transaction
* **Merkle :** a Merkle tree
* **pubkey :** a public key
* **B.M.A. :** Basic Merkled API

--------------------

#### Technical :
* **A.P.I. :** Application Programming Interface
* **Websocket :** https://en.wikipedia.org/wiki/WebSocket
* **Node / server :** a computer computing the network information.
* **Get :** Request on the HTTP protocol to get information on the specified node / server.
* **Post :** Request on the HTTP protocol to send information on the specified node / server, to the network.
* **Endpoint :** A definition with the domain name to connect to a specific node : ``BASIC_MERKLED_API [DNS] [IPv4] [IPv6] [PORT]``
