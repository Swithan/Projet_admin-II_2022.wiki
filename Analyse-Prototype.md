# Modélisation du réseau

TODO : Schéma réseau


- Quel service sur quel VPS? Pourquoi ? Comment les subnets sont représentés? Quelles limitations existent au niveau du prototype? etc.
Nous avons choisi de répartir l'implémentation des services sur 3 VPS:
- VPS Arnaud: services internes et resolver DNS
- VPS Nathan: service VoIP et base de données mySQL
- VPS Charles: service mail et service web

## avantages:
Répartir les différents services sur plusieurs VPS assure une meilleure sécurité. ainsi le prototype est moins exposé aux pannes ou aux attaques DNS car le DNS interne n'est pas sur le même VPS que le serveur DNS externe. Cette architecture permet de limiter les risques de panne généralisée des services du réseau.

## inconvénients: 
Cette architecture implique plus de maintenance du fait que le réseau repose sur plusieurs VPS. Il y a besoin de firewall entre les différents VPS afin de protéger le trafic. Ce choix génère un coût plus élevé que car il y a trois VPS au lieu d'un. 

# Schéma du prototype

TODO : Schéma prototype

TODO : Explication du schéma