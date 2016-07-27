### Lexique en français

<br />

**un réseau :**
        Un ensemble de nœuds reliés entre eux et communiquants selon un protocole défini.

**Une toile de confiance :**
 	Un réseau de membres qui se sont certifiés entre eux avec l'outil de confiance DUniter. Ces membres forment une communauté et la toile de confiance.

**un nœud :**
 	Un serveur DUniter pour écrire des documents JSON selon les règles communautaires et distribuer une liste chiffrée et "chaînée" de documents JSON.

**Une adhésion :**
  C'est une adhésion à une communauté initiée.

**Une identité :**
 	Une personne enregistrée dans le réseau, identifiée par une clé publique unique, l'identité peut émettre des documents JSON avec l'explorateur.

**Un membre :**
 	Une identité dans le réseau, certifiée par les membres de la communauté, qui peut écrire des documents JSON dans la (blockchain) liste de documents selon les règles communautaires.

**un pair :**
   Une personne au sein d'un réseau.

**un "publieur" :**
 	Celui qui publie ( écrit ) un document JSON dans la liste chiffrée de documents (alias blockchain).

**un "certifieur" :**
 	Celui qui certifie une auto-certification.
 	
**une certification (document) :**
* Auto-Certification (doc.) : identité + méta-données + signature
* Auto-Révocation (doc.) : identité + méta-données + méta-données de révocation + signature
* Certification (doc.) : L'auto-certification d'une identité + la signature d'une autre identité sur cette auto-certification.

**une signature :**
 	L'empreinte d'un document signé par une clé privée.

**un "lookup" :**
  Un affichage informatif d'une identité ou de plusieurs identités.

**une clé publique :**
 	Représente une série de chiffres et de lettres aléatoirement générés et elle lie une identité avec cette empreinte publique. Elle permet de voir l'identité existante sur un réseau.

**une clé privée :**
 	Représente une série de chiffres et de lettres aléatoirement générés et elle lie une identité avec cette empreinte privée. Elle permet à l'identité d'authentifier et de signer des documents.

**Un cryptoID·sel·phrase de protection·entropie :** C'est un paramètre d'entropie (format: chaîne de caractères) donné par l'utilisateur pour générer une "graine" · trousseau unique de clés uniques ( publiques et privées ).

**Une chaîne de blocs ( "blockchain" ) :** Un arbre ou liste distribué(e) de documents JSON reliés et adressés par des empreintes chiffrées.

**Un arbre de "Merkle" :**
 	Schéma / structure de données permettant de lier les documents les uns aux autres.

**Une transaction :**
 	Des unités transférées d'une identité à une autre sur le réseau.

**un document JSON ou un bloc JSON :** 
C'est un document [JSON](https://fr.wikipedia.org/wiki/JavaScript_Object_Notation), le document est généré (émis) par un explorateur ou un serveur et est alors inscrit dans le réseau selon les règles communautaires.

**Un "hardship" :** La puissance de calcul pour écrire un bloc concernant un nœud.

**Un "vapor wallet":** C'est un portefeuille temporaire pour envoyer des transactions.

**Un "brain wallet":** C'est un portefeuille temporaire pour envoyer des transactions. Cela semble similaire au "cold storage", c'est-à-dire, un User_ID et un mot de passe qui sont générés aléatoirement, et mémorisé par l'utilisateur. Un document à imprimer est également inclus permettant de retrouver le portefeuille par la suite.

**Un "Hard wallet":** C'est un portefeuille temporaire pour envoyer des transactions. Cela comprend un fichier contenant une clé privée.

--------------------

#### Abréviations :
* **pubkey :** Une **clé publique** unique, c'est un ensemble unique de chiffres et de lettres aléatoirement généré.
* **Merkle :** **Un arbre de "Merkle"** (nom de l'inventeur) est structuré par des empreintes chiffrées.
* **ud :** Un **dividende universel** émis périodiquement par le réseau distribué DUniter
* **tx :** Une **transaction** entre pairs
* **B.M.A. :** Ce terme désigne l'API **"Basic Merkled API"** ou HTTP API

--------------------

#### Partie technique :
* **A.P.I. :** Interface (logicielle) de programmation
* **WebSocket :** UDP communication , [WebSocket](https://fr.wikipedia.org/wiki/WebSocket)
* **Node / server :** Un ordinateur traitant, calculant et distribuant les informations émises par les pairs et leurs explorateurs.

--------------
------------

* **Endpoint :** Une définition pour se connecter à un nœud du réseau, composée d'un nom de domaine : ``BASIC_MERKLED_API [DNS] [IPv4] [IPv6] [PORT]``

-----------
----------

* **Get :** Une requête sur le protocole HTTP pour obtenir des informations sur un nœud/serveur spécifique.
* **Post :** Une requête sur le protocole HTTP  pour envoyer des informations sur le réseau, à travers un nœud/serveur spécifique.
