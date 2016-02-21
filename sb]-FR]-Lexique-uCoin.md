### Lexique en français

<br />

**un réseau :**
ensemble de noeuds reliés entre eux et communiquants selon un protocole défini.

**une toile de confiance :**
 	réseau de membres qui se sont certifiés entre eux. Ils forment une toile de confiance.

**un nœud :**
 	Un serveur pour lancer une instance du programme.

**Une adhésion :**
  C'est une adhésion à la communauté monétaire.

**une identité :**
 	Une personne enregistrée dans le réseau, à travers une clé publique.

**un membre :**
 	Une identité sur le réseau, certifiée par la communauté monétaire.

**un pair :**
 	Une identité dans le réseau, certifiée par la communauté monétaire, qui peut écrire des blocs dans la blockchain.

**un "publieur" :**
 	Celui qui publie / écrit un bloc dans la blockchain.

**un "certifieur" :**
 	Celui qui certifie une auto-certification.
 	
**une certification (document) :**
* Auto-Certification (doc.) : identité + méta-données + signature
* Auto-Révocation (doc.) : identité + méta-données + méta-données de révocation + signature
* Certification (doc.) : L'auto-certification d'une identité + la signature d'une autre identité sur cette auto-certification.

**une signature :**
 	L'empreinte d'un document signé par une clé privée.

**un "lookup" :**
  Un affichage informatif d'une identité.

**une clé publique :**
 	Représente et lie une identité à travers une empreinte publique. Permet de voir l'identité présente.

**une clé privée :**
 	Représente et lie une identité à travers une empreinte privée. Permet à l'identité d'authentifier des documents.

**Un sel/cryptoID :** C'est un paramètre d'entropie (format: chaîne de caractères) donné par l'utilisateur pour générer une graine / trousseau de clés ( publiques et privées ).

**Un "vapor wallet":** C'est un portefeuille temporaire pour envoyer des transactions.

**Un "brain wallet":** C'est un portefeuille temporaire pour envoyer des transactions. Cela semble similaire au "cold storage", c'est-à-dire, un User_ID et un mot de passe qui sont générés aléatoirement, et mémorisé par l'utilisateur. Un document à imprimer est également inclus permettant de retrouver le portefeuille par la suite.

**Un "Hard wallet":** C'est un portefeuille temporaire pour envoyer des transactions. Cela comprend un fichier contenant une clé privée.

**Un arbre de "Merkle" :**
 	Schéma / structure de données permettant de lier les documents les uns aux autres.

**une transaction :**
 	Des unités transférées d'une identité à un autre sur le réseau.

**un bloc :** Élément contenant un document ou plusieurs documents et leurs méta-données, le bloc est inscrit dans le réseau.

**Un "hardship" :** La puissance de calcul pour écrire un bloc concernant un nœud.

**Une chaîne de blocs ( "blockchain" ) :** Un ensemble de blocs formant le réseau.

--------------------

#### Abréviations :
* **ud :** un dividende universel
* **tx :** une transaction
* **Merkle :** un arbre de Merkle
* **pubkey :** une clé publique.
* **B.M.A. :** désigne l'API "Basic Merkled API"

--------------------

#### Technique :
* **A.P.I. :** Interface (logicielle) de programmation
* **Websocket :** https://fr.wikipedia.org/wiki/WebSocket
* **Node / server :** un ordinateur traitant les informations du réseau.
* **Get :** Une requête sur le protocole HTTP pour obtenir des informations sur un nœud/serveur spécifique.
* **Post :** Une requête sur le protocole HTTP  pour envoyer des informations sur le réseau, à travers un nœud/serveur spécifique.
* **Endpoint :** Une définition pour se connecter à un nœud du réseau, composée d'un nom de domaine : ``BASIC_MERKLED_API [DNS] [IPv4] [IPv6] [PORT]``
