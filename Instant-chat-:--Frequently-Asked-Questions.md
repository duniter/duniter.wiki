**Protocol**
--------------

----------- Document -------------
<br />
[source#1](http://transitiontechs.me/ucpproject/ucpjappix/?page=760)
<br />
**naivalf27:** Dans l'API, à /wot/certifiers-of/PUBLIC_KEY , pourquoi certaines certifications ont l'attribut "written" à "null" (http://metab.ucoin.io:9201/wot/certifiers-of/Hwe81ooDH23JGDifZ6ytBGrjhGWGnkcGSZnXFWaV9a9a). Par exemple Urodelus sachant qu'il est compté dans le requirements.
<br />
**inso:** Il me semble que ça signifie que la certification n'est pas encore dans la blockchain. 

<br />

----------- Transactions ---------
<br />
[source#1](http://transitiontechs.me/ucpproject/ucpjappix/?page=742&keyword=alculs%20re#20160125T15:26:14)
<br />
**naivalf27:** sur cette page (http://metab.ucoin.io:9201/tx/history/G2CBgZBPLe6FSFUgpx2Jf1Aqsgta6iib3vmDRA1yLiqU) une transaction (hash: "FB529A8BEDC911E90581050BF3B22AFCA2496A93") est dans le "received" alors que je pense qu'elle devrait être dans le "sent". Est-ce normal ?
<br />
**cgeek:** oui mais il y a du change, donc la clé G2C se retrouve à la fois dans les issuers et les outputs
donc la clé G2C a envoyé de la monnaie, et s'en est renvoyé une partie.


--------- Computing blocks ---------
<br />
[source#1](http://transitiontechs.me/ucpproject/ucpjappix/?page=742&keyword=alculs%20re#20160125T15:26:14) <br />
**Ğaluel:** Que signifie les 5 zéros au début d'un condensat ?
<br />
**urodelus:** C'est la difficulté en cours = 5 zéros
   info: Matched 3 zeros 0003C4E1FA64F8CE3BE936751D0D0787AB595DAE with Nonce = 57281 for block#49198
   ici mon noeud a trouvé un hash avec seulement 3 zéros donc il poursuit les calculs...
<br />
**Ğaluel:** Je croyais que la difficulté ne montait que sur les noeuds qui répétaient les solutions.
<br />
**inso:** Il y a une difficulté réseau + une difficulté personnalisée

<br />
[source#2](http://transitiontechs.me/ucpproject/ucpjappix/?page=742&keyword=alculs%20re#20160125T15:26:14) <br />
**Moul:** Y a t-il des cycles de difficulté puis de facilité à nombre de nœuds constant ? Si oui, pourquoi ? Ça serait pas mieux, que ça soit stable en fonction du nombre de nœuds générateurs et de leurs puissance de calculs respectives ? Tout ceci est fait pour que l’écriture des blocs ne se fasse ni trop vite ni trop lentement. C’est un peu fouilli ce que j’ai dit. La question, je pense, c’est pourquoi la difficulté ne descend pas alors qu’il y a du retard ?
<br />
**cgeek:** Parce que la difficulté n'est réévaluée que tous les 20 blocks (c'est un paramètre du protocole).

<br />

**Development**
----------------

-------- Cryptography ------------
<br />
[source#1](http://transitiontechs.me/ucpproject/ucpjappix/?page=769)
<br />
**sb:** Si une personne choisit le même cryptoID et le même mot de passe qu'une autre personne, ça donne la même clé publique , ou alors la crypto utilisée apporte de l'entropie ?
<br />
**Moul:** la même CrypotID/Salt et le même mot de passe donnent la même clée publique. Le nom d’utilisateur n’influe pas après avoir essayé.


-------- WebSocket ------------
<br />
[source#1](http://transitiontechs.me/ucpproject/ucpjappix/?page=744&keyword=?#20160127T12:21:12)
<br />
**kimamila:** Le changement pour les W.S. permet une plus grande compatibilité ?
<br />
**cgeek:** Oui c'est une implémentation basique sans fioritures, du websocket natif en quelque sorte, compatible avec la majorité des libs.