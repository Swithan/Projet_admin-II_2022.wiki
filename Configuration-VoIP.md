# Etat de fonctionnement

## Date : 03/05

Fonctionne : 

- Asterisk est installé sur le serveur 176.96.231.189
- Fonctionne hors Docker pour le moment
- Un user est créé et il est possible de s'y connecter depuis un ordinateur en externe
- Fail2ban à une configuration de base permettant de limiter l'accès au service

Ne fonctionne pas :

- Pas encore d'adressage correct (utilisateurs Secrétaire, Directeur, ...)
- Pas encore de gestion de la boite vocale
- Problème d'installation d'asterisk dans une image Docker
Ce problème est lié à une requête dans l'installation d'asterisk, qui requiert qu'une timezone soit définie
  - Solution : ajouter une variable d'environnement définissant la timezone

https://hub.docker.com/r/linuxconfig/asterisk/dockerfile

https://blog.malandra.be/asterisk-configuration/

## 10 mai 2022

- Début d'adressage des postes

https://blog.malandra.be/asterisk-configuration/

https://www.voip-info.org/asterisk-config-extensionsconf/

## 2 juin

- adressage terminé
- mise en place des boîtes vocales
- mise en place des transfert d'appels adressés au directeur via la secrétaire
- Ajout de Fail2ban

https://wiki.asterisk.org/wiki/display/AST/Configuring+Voice+Mail+Boxes

https://www.networklab.fr/call-parking/#:~:text=Le%20fonctionnement%20recherché%20est%20le,propose%20de%20transférer%20l%27appel.&text=Durant%20un%20appel%2C%20un%20double,de%20faire%20un%20transfert%20aveugle.

## 8 juin 

- Ajout de TLS
- Mise en place de SRTP

## 24 août

- remis en ligne sur un nouveau serveur
- 100% fonctionnel et opérationnel 
- Branche 'VoIP' merge dans 'main'
- Wiki GitHub complété 