# Risques et Vulnérabilités

* Spamming 

   * Attaque qui consiste qui consiste à envoyer en masse des emails non sollicités. Le spammeur peut soit envoyer des emails sur les adresses mails de notre serveur ou se servir de notre serveur pour attaquer d'autres adresses mails. Parmi les spammers, on peut distinguer plusieurs types tels que : les entreprises à des fins commerciales ou les auteurs de virus par exemple.

* Man-in-the-middle

   * Attaque qui consiste à écouter un mail et/ou le relayer modifié. Cette attaque se produit lorsque les mails ne sont pas chiffrés. 

* Phishing 

   * Attaque qui consiste à s'emparer de manière frauduleuse des informations confidentielles tels que mots de passe et autres codes pour se connecter sur les comptes bancaires par internet.


## Liste des contre-mesures

* Chiffrer les communications mail via l'utilisation de SSL/TLS
* Sécuriser la base de données SQL
* Utiliser les mécanismes SPF, DKIM, DMARC
* Activer des filtres anti-spam
* Relayer uniquement les mails issus de l'entreprise
* Utiliser un RR de type PTR afin de pouvoir effectuer un rDNS
* Sécuriser le VPS en utilisant un Pare-Feu, désactivé l'accès en root, etc.

## Mise en place des contre-mesures

* Chiffrement SSL

Nous avons utilisé openssl pour mettre en place le certificat SSL/TLS et ainsi chiffrer les communications.

   * le certificat ssl se trouve dans le fichier

     `/etc/ssl/certs/mailserver.pem`

   * la clé privée se trouve dans le fichier

     `/etc/ssl/private/mailserver.pem`

Dans la vidéo ci-dessous, nous pouvons voir que les communications sont chiffrées : 

https://user-images.githubusercontent.com/43784062/172404271-270d9dc1-4792-42fb-85bf-0d6bdb4dc943.mov


* Base de donnée SQL

Pour sécuriser notre base de données MariaDB, j'ai effectué deux étapes : 
   
   * Exécuter la commande suivante 'mysql_secure_installation'. 
     Celle-ci permet de définir le mot de passe pour 'root', mais aussi d'interdir la connexion root à distance.

   * Créer un utilisateur avec les permissions adéquates : 
     `GRANT ALL PRIVILEGES ON maildb.* to 'mailUser'@'localhost' identified by 'admin2-6'`

 
* Mécanismes SPF, DKIM, DMARC

   * SPF
     Permet de garantir que notre domaine envoie uniquement des e-mails à partir de notre serveur.
     Pour mettre en place SPF, il faut ajouter ce RR TXT dans notre fichier de zone DNS : 
     `"v=spf1 a mx ip4:82.165.248.136  ~all"`
     Vérification via un terminal 

     ![Screenshot 2022-06-07 at 16 44 39](https://user-images.githubusercontent.com/43784062/172409693-65919038-6811-416d-b7dc-2573e4d039d7.png)

   * DKIM
   ![Screenshot 2022-06-07 at 17 02 24](https://user-images.githubusercontent.com/43784062/172414049-d09578fe-b03d-4113-a3df-be8d026186f8.png)

   

   * DMARC
   
   
   ![Screenshot 2022-06-07 at 16 45 59](https://user-images.githubusercontent.com/43784062/172410082-b28e0fdf-45b7-48eb-8006-104443d7b66c.png)


# Sources 

[https://www.linuxtechi.com/install-mariadb-in-ubuntu/](https://www.linuxtechi.com/install-mariadb-in-ubuntu/) 