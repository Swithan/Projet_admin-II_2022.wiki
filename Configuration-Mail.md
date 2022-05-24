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
 
# Le service mail est opérationnel

- [X] : Chaque employé possède son adresse mail
- [X] : L’adresse contact@<domaine du groupe> existe

![Screenshot 2022-05-24 at 10 53 10](https://user-images.githubusercontent.com/43784062/169991820-c96547de-547a-4b57-8282-11daed40a79a.png)


- [X] : Les boîtes mail liées à ces adresses sont consultables depuis le serveur (fichier mailbox)


https://user-images.githubusercontent.com/43784062/169990631-8b2c926f-fdd0-409b-8b09-5cf6fa1454a8.mp4



- [X] : Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis l’entreprise
- [X] : Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis n’importe où

![Screenshot 2022-05-24 at 11 05 11](https://user-images.githubusercontent.com/43784062/169994491-f78449d8-db26-4cf3-9812-57ed9f1b0db3.png)

https://user-images.githubusercontent.com/43784062/169985285-130db143-a528-4ba6-b0f9-0c4d9e746cd5.mp4

- [X] : Il est possible d'envoyer des mails entre personnes de l’entreprise

https://user-images.githubusercontent.com/43784062/169984461-e41bfb7a-b1e8-4a4f-a23f-2b757deba7de.mp4


- [X] : Il est possible d’envoyer des mails depuis n’importe quelle adresse vers une adresse de l’entreprise

https://user-images.githubusercontent.com/43784062/169984874-186b53c8-7a75-476b-8fbf-5c7647bcb01c.mp4



- [X] : Il est possible d'envoyer un mail depuis une adresse de l’entreprise vers l’extérieur

https://user-images.githubusercontent.com/43784062/169984110-039a9dd9-f571-4c50-be5c-b51c31a19e8e.mp4

- [X] : Vérifictation via Mxtoolbox

<img width="1344" alt="Screenshot 2022-05-24 at 09 55 58" src="https://user-images.githubusercontent.com/43784062/169998860-89053c8d-56c6-45b7-82ef-cf2e4171abf3.png">
<img width="1343" alt="Screenshot 2022-05-24 at 09 56 08" src="https://user-images.githubusercontent.com/43784062/169998917-9852de15-9ab5-4eaa-b5d7-26393e7b7b75.png">


 