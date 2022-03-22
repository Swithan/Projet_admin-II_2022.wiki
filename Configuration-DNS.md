# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées mais le serveur DNS ne répond pas.. 

- [] : Les sites publiques (www et b2b) sont accessibles
- [] : Le service mail est accessible
- [] : Le service de VoIP est accessible

## Date

Fonctionne : 

Les différents fichiers de configuration sont configurés : 
- [x] : named.conf
- [x] : fichier de zone ( 2t-6.ephec-ti.be )
- [x] : dockerfile

Ne fonctionne pas : 

Lors qu'on test le service via des commandes dig, nous n'obtenons pas de réponse du serveur DNS.
![]()

TODO : Bugs/erreurs connu(e)s