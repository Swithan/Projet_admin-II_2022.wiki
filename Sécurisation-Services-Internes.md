# Risque

L’ARP poisoning ou empoisonnement ARP est un type de cyberattaque qui exploite les faiblesses du protocole ARP (Address Resolution Protocol) très largement utilisé, pour interrompre, rediriger ou espionner le trafic réseau.

L’empoisonnement ARP ou ARP poisoning consiste à exploiter les faiblesses de l’ARP pour corrompre les correspondances adresses IP-adresses MAC des autres appareils sur le réseau. Quand l’ARP a fait ses débuts en 1982, la sécurité ne faisait pas partie des préoccupations premières et les créateurs de ce protocole n’ont pas inclus de mécanismes d’authentification pour valider les messages ARP. Tout appareil sur le réseau peut répondre à une requête ARP, que le message d’origine lui soit destiné ou non. Par exemple, si l’ordinateur A « demande » l’adresse MAC de l’ordinateur B, un attaquant sur l’ordinateur C peut répondre et l’ordinateur A traitera cette réponse comme une réponse authentique. Cet oubli a ouvert la voie à une variété d’attaques. Grâce à des outils facilement accessibles, un acteur malveillant peut « empoisonner » le cache ARP des autres hôtes sur un réseau local, en remplissant le cache ARP d’entrées inexactes.

Les phases d’un empoisonnement ARP: 
- L’attaquant choisit une ou plusieurs machines victimes
- L’attaquant lance des outils et commence l’attaque
- L’attaquant utilise le trafic qu’il a détourné

Types d’empoisonnements ARP:
- Attaque de l’homme du milieu (man-in-the-middle)
- Attaque DoS (déni de service)
- Piratage de session



## Liste des contre-mesures

- Tables ARP statiques: Il est possible de mapper de manière statique toutes les adresses MAC d’un réseau à leur adresse IP correcte. Cette méthode est très efficace dans la prévention de ce type d’attaque, mais elle ajoute une charge importante de travail aux admin. Tout changement effectué sur le réseau devra être répercuté manuellement dans les tables ARP sur tous les hôtes. Cette technique n’est donc pas réalisable pour la plupart des grandes entreprises.

- Sécurité du commutateur: La plupart des commutateurs Ethernet gérés sont dotés de fonctionnalités conçues pour atténuer les attaques d’empoisonnement ARP. Généralement connues sous le nom de Dynamic ARP Inspection (DAI) ou inspection dynamique de l’ARP, ces fonctionnalités évaluent la validité de chaque message ARP et éliminent les paquets qui ont l’air suspects ou malveillants. La DAI peut aussi être configurée pour limiter le débit de transfert des messages ARP via le commutateur et ainsi empêcher efficacement les attaques DoS.

- Sécurité physique: Pour atténuer les attaques d’empoisonnement ARP, vous pouvez aussi contrôler l’accès physique des personnes aux locaux de votre entreprise. Les messages ARP ne sont pas redirigés hors du réseau local, les attaquants potentiels doivent donc se trouver à proximité du réseau ciblé ou avoir déjà accès à l’une des machines du réseau.

- Isolation du réseau: Comme nous l’avons déjà dit, les messages ARP ne voyagent pas au-delà du subnet local. Cela signifie qu’un réseau bien segmenté est potentiellement moins vulnérable à un empoisonnement du cache ARP. En effet, une attaque sur l’un des subnets ne pourrait pas se propager aux autres appareils. 

- Chiffrement: Bien que le chiffrement ne soit pas capable d’empêcher les attaques ARP, il peut atténuer les dégâts potentiels qu’elles causeraient. Les attaques de l’homme du milieu étaient souvent utilisées pour capturer des identifiants de connexion, qui étaient auparavant transmis en texte brut. Avec l’utilisation plus répandue du chiffrement SSL/TLS sur Internet, ce type d’attaque est devenu plus difficile à exécuter. L’acteur malveillant peut encore intercepter le trafic, mais il ne peut rien en faire sous sa forme chiffrée.




## Choix de contre-mesure

TODO : Expliquer le choix de contre-mesure

# Risques résiduels

TODO : Lister les risques non couverts

source: https://www.varonis.com/fr/blog/empoisonnement-arp?hsLang=fr#:~:text=Les%20attaques%20en%20interne%20sont,appareil%20connect%C3%A9%20au%20r%C3%A9seau%20local.
