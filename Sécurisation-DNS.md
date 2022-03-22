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

l'adresse IP source d'un paquet de réponses DNS peut être aisément falsifiée, ou usurpée, tel que le DNS a été originalement conçu, un résolveur ne peut détecter facilement une réponse falsifiée à l'une de ses requêtes. Un attaquant peut facilement se faire passer pour le serveur faisant autorité à qui le résolveur a envoyé la requête originale en usurpant une réponse semblant provenir de ce serveur faisant autorité. En d'autres termes, un attaquant peut rediriger un utilisateur vers un site potentiellement malveillant sans que l'utilisateur ne s'en aperçoive.

## Liste des contre-mesures

Les ingénieurs du Groupe de travail de génie Internet (IETF), l'organisation responsable des normes et protocoles du DNS, se sont depuis longtemps rendu compte que le manque d'authentification renforcée du DNS posait problème. Les travaux visant à trouver une solution ont débuté dans les années 1990, donnant lieu aux extensions de sécurité du système des noms de domaine (DNSSEC).

Les DNSSEC renforcent l'authentification du DNS en utilisant des signatures numériques basées sur la cryptographie à clé publique. Avec les DNSSEC, les requêtes DNS et les réponses ne sont pas elles-mêmes signées cryptographiquement, ce sont les données DNS qui sont signées par le propriétaire des données.

## Choix de contre-mesure

Nous avons choisi DNSSEC car l'authentification de l'origine des données permet au résolveur de vérifier cryptographiquement que les données qu'il a reçues proviennent bien de la zone qu'il pense être la source des données. Et la protection de l'intégrité des données permet au résolveur de savoir que les données n'ont pas été modifiées en transit puisqu'elles ont été signées à l'origine par le propriétaire de la zone avec la clé privée de la zone.

source: https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr#:~:text=Les%20DNSSEC%20renforcent%20l'authentification,par%20le%20propri%C3%A9taire%20des%20donn%C3%A9es.

# Risque
### DNS spoofing
Il comporte en particulier les risques suivants :
- le vol de données confidentielles, les attaques de Spear Phishing et de Pharming permettent de voler des données sensibles comme des mots de passe. Ces données sont souvent utilisées pour pénétrer dans des systèmes informatiques ou pour réaliser des escroqueries.
- l’infection du système par un malware : la victime est incitée à installer des programmes malveillants sur son système. Ces programmes ouvrent la porte à d’autres attaques et à un espionnage total par les hackers.
- la consultation d’un profil d’utilisateur complet : les données personnelles collectées dans ce cadre sont alors revendues ou utilisées pour des attaques de Spear Phishing.
- le danger d’une menace persistante, la communication est compromise dès lors qu’un serveur DNS malveillant est paramétré sur le système. Même les réponses DNS temporairement falsifiées demeurent dans le cache et peuvent causer des dommages sur la durée.

## liste des contre-mesures
- Utiliser un chiffrement du transport
- Chiffrer le trafic DNS
- Utiliser un réseau privé virtuel
- Utiliser un résolveur DNS public


## choix de contre-mesure

TODO : Expliquer le choix de contre-mesure

# Risques résiduels

TODO : Lister les risques non couverts

source : https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/#:~:text=Le%20DNS%20Spoofing%20comporte%20en,comme%20des%20mots%20de%20passe.