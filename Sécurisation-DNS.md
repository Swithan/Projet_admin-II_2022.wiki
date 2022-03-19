# Risque

- Attaque par déni de service(DOS): Une attaque par déni de service est une attaque informatique ayant pour but de rendre indisponible un service, d'empêcher les utilisateurs légitimes d'un service de l'utiliser. par exemple en innondant le serveur DNS de requêtes afin de le surcharger et perturber son fonctionnement. La technique du Spoofing permet au hacker de cacher son identité en faisant parvenir des paquets d'adresses ip différentes. Ce type d'attaques ne vise généralement pas à récupérer des données chez la cible mais plutôt à déstabiliser un réseau voire même le rendre temporairement inaccessible.
 


## Liste des contre-mesures

-Redondance: En mettant en place de la redondance, cela permettra de faire en sorte que si le service venait à tomber, il pourrait être remplacé par celui faisant la redondance le temps de le réparer ou de stopper l'attaque.

-Serveur tampon: ou "cleaning center", ce serveur tampon ferait en sorte de pouvoir filtrer le trafic et ne laisser entrer que ce qui est autorisé.

-Architecture: Mettre en place une architecture, où les différents services ne seraient pas regroupé tous ensemble permettrait que si un service se fait attaquer les autres n'en soufreraient pas.

## Choix des contre-mesures

TODO : Justification

## Risques résiduels

TODO : Lister les risques non couverts

(Faire la même chose pour chaque risque identifié)

# Risque

Transfert de Zone: Il faut empêcher qu'un autres serveur DNS puisse répondre aux requêtes et ainsi rediriger l'utilisateur vers un site qui serait frauduleux.

## Liste des contre-mesures

Mettre « allow-transfer { none;}; » dans le fichier named.conf.options

## Choix de contre-mesure

# Risque
DNS spoofing:...

## liste des contre-mesures

## choix de contre-mesure

TODO : Expliquer le choix de contre-mesure

# Risques résiduels

TODO : Lister les risques non couverts
