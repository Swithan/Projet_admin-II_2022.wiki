# Modélisation du réseau

TODO : Schéma réseau

Nous avons choisi de répartir l'implémentation des services sur 3 VPS:
- VPS Arnaud: service mail et service web
- VPS Nathan: service VoIP et base de données mySQL
- VPS Charles: services internes et resolver DNS 

## avantages:
Répartir les différents services sur plusieurs VPS assure une meilleure sécurité. ainsi le prototype est moins exposé aux pannes ou aux attaques DNS car le DNS interne n'est pas sur le même VPS que le serveur DNS externe. Cette architecture permet de limiter les risques de panne généralisée des services du réseau.

## inconvénients: 
Cette architecture implique plus de maintenance du fait que le réseau repose sur plusieurs VPS. Il y a besoin de firewall entre les différents VPS afin de protéger le trafic. Ce choix génère un coût plus élevé que car il y a trois VPS au lieu d'un. 

# Subnets:

## Zone intranet ( 172.16.0.0/24)

172.16.0.2 : Resolveur

172.16.0.3 : SOA

172.16.0.4 : WEB ERP

172.16.0.5 : DB

## Zone DMZ ( 172.16.1.0/24)

172.16.1.2 : SOA

172.16.1.3 : WEB WWW

172.16.1.4 : WEB B2B

172.16.1.5 : VOIP

172.16.1.6 : MAIL

# Schéma du prototype

TODO : Schéma prototype

![admin projet](https://user-images.githubusercontent.com/65119804/159514690-33fd6b8b-0338-45c2-ad5a-87b727ffe677.png)


TODO : Explication du schéma