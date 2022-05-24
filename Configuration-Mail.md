# Etat de fonctionnement

### 10 mai 

- Postfix tourne en local dans un container docker, on sait envoyer et recevoir des mails en local.
- Utilisation de boîtes aux lettres virtuelles mais sans la base de données
- Dovecot est installé

- Problème lors de l'installation de la base de donnée MariaDB
- Problème avec le VPS, pas possible de pull l'image

### 17 mai
- Problème avec le VPS, pas possible de pull l'image
- Test sur un second VPS

### 20 mai 
- Pull de l'image Docker sur un Troisième VPS ( VPS perso hébergé chez IONOS )
- Envoi Email ok

### 21 mai
- Db fonctionne
- Postfix fonctionne
- Dovecot fonctionne 

### 23 mai
- Ajout de spamassassin
- Ajout de SSL/TLS
- AJout Plugin sieve dans dovecot
 
Le service mail est opérationnel

- [X] : 

#Sources
https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs, consulté le 20 mai 2022
[https://openclassrooms.com/fr/courses/2340511-maitrisez-vos-applications-et-reseaux-tcp-ip, consulté le 3 mai 2022 , date de la source : 12/01/2022, auteurs : ](https://openclassrooms.com/fr/courses/2340511-maitrisez-vos-applications-et-reseaux-tcp-ip)