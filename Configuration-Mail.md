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

- [X] : Chaque employé possède son adresse mail
- [X] : L’adresse contact@<domaine du groupe> existe
- [X] : Les boîtes mail liées à ces adresses sont consultables depuis le serveur (fichier mailbox)
- [X] : Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis l’entreprise
- [X] : Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis n’importe où
- [X] : Il est possible d'envoyer des mails entre personnes de l’entreprise
- [X] : Il est possible d’envoyer des mails depuis n’importe quelle adresse vers une adresse de l’entreprise
- [X] : Il est possible d'envoyer un mail depuis une adresse de l’entreprise vers l’extérieur
 