# Organisation des configurations

Tous nos fichiers de configurations se trouvent dans le dossier Mail, dont voici l'arborescence, une description plus détaillée de chaque fichier se trouve dans les sections ci-dessous.

![arborescence](https://user-images.githubusercontent.com/43784062/172140470-e1cb0199-7630-43f7-80aa-b4f1deb2ab36.png)


***
![Untitled-Page-2](https://user-images.githubusercontent.com/43784062/172132969-28151b06-8ca2-4bac-84b8-a65da2526713.png)

On retrouve dans ce dossier les fichiers de configuration du serveur POP/IMAP "DOVECOT"

* 10-auth.conf 

Indique qu'on utilise SSL/TLS pour les connexions à distance et où trouver les informations d'authentification.

* 10-mail.conf 

Indique où se trouve les boites mails des utilisateurs ainsi que le groupe utilisateur à utiliser pour apporter des modifications dans les répertoires des mails. On y définit également les différents répertoires des boîtes mails à savoir inbox, Drafts, Sent et Trash.

* 10-ssl.conf 

Indique qu'on utilise SSL/TLS et le chemin vers les certificats.

* 20-lmtp.conf 

Indique à Dovecot qu'on utilise le plugin "sieve", ce qui nous permet d'ajouter les répertoires Sent, Trash, etc.

* auth-sql.conf.ext 

Indique à Dovecot où trouver les informations permettant d'accéder aux boîtes mails dans la base de données SQL

* default.sieve 

Fichier de configuration du plugin "Sieve"

* dovecot-sql.conf.ext 

Indique à Dovecot toutes les informations nécessaires pour se connecter à la db ainsi que l'algorithme utilisé pour chiffrer les mots de passes à savoir : `SHA512` et la requête permettant de récupérer ceux-ci. 

* dovecot.conf

Fichier de configuration principale de Dovecot, il contient les liens vers les différents fichiers de configuration via des `include ... `

***

![Untitled-Page-2 (1)](https://user-images.githubusercontent.com/43784062/172133034-925e74cc-6220-4a3d-a9fd-10491bd67f8d.png)

* vmailbox

Ce fichier permet de définir les adresses mails virtuels ainsi que l'adresse des répertoires de celles-ci. Ce fichier ne nous sert plus comme nous utilisons une base de données SQL pour stocker toutes ces informations.

* generic

Permet de remplacer l'adresse mail `root@...` en `no-reply@l2-6.ephec-ti.be` lorsqu'on envoie un mail directement depuis le serveur. 

* main.cf

Fichier de configuration principale de Postfix. On y indique les informations tels que le nom du système de messagerie, le domaine, la taille limite d'un fichier dans une boîte mail mais aussi qu'on utilise une base de données pour stocker nos boîtes mails, comment Postfix doit communiquer avec Dovecot, les paramètres pour sécuriser les mails, comment postfix doit communiquer avec OpenDKIM, etc.

* master.cf

On indique à Postfix qu'on veut pouvoir envoyer des mails depuis l'extérieur et qu'on utilise SpamAssassin.
On indique aussi qu'il doit vérifier l'enregistrement SPF des mails entrants ( ce qui aide à détecter les mails falsifiés).

* mysql-virtual-mailbox-domains.cf

Fichier contenant les informations permettant de récupérer le nom de domaine virtuel sur la DB 

* mysql-virtual-mailbox-maps.cf

Fichier contenant les informations permettant de récupérer les mails stockés sur la DB.

***

![Untitled-Page-2 (2)](https://user-images.githubusercontent.com/43784062/172133052-6b30e648-b057-4f3b-bbef-8e3805f52070.png)

* local.cf

Définit le seuil à partir duquel un message est considéré comme spam.
 
* spamassassin

Contient les informations permettant le bon fonctionnement de SpamAssassin ainsi que le répertoire des logs.

![Untitled-Page-2 (3)](https://user-images.githubusercontent.com/43784062/172140960-a4dc9ffe-d825-49fd-a3ad-f52a846017c8.png)

* create-db.sql

Contient les informations permettant de créer la base de données

* create-users.sql

Contient le informations des utilisateurs ( Adresses mails ) pour le projet.

![Untitled-Page-2 (4)](https://user-images.githubusercontent.com/43784062/172140983-c8cda326-b77a-4eb5-abed-aed8960af157.png)

* opendkim.conf

Fichier de configuration principale de OpenDkim. Contient entre autres le liens vers les fichiers ci dessous : 

   * signing.table

      Indique la clé à utiliser pour signer les mails de notre domaine

   * key.table

      Indique l'emplacement de notre clé privée. Celle-ci se trouve dans le dossier `/etc/opendkim/keys/l2-6.ephec-ti.be/`

   * trusted.hosts

      Liste les domaines à signer

# Maintenance

Pour apporter des modifications, il faut se rendre dans le container docker du service Mail.
Il faut utiliser la commande suivante : 

`docker exec -it < container > bash`
---> il faut remplacer < container > par soit l'id du container Docker soit par son nom ( ici mail )

## Mise à jour

Pour mettre à jour un des services (Postfix, Dovecot, SpamAssassin, etc. ) il faut effectuer les commandes suivantes : 

* Stopper le service

```
service < nom du service > stop
```

* Télécharger les nouveaux packages 

```
apt-get update
```

* Mettre à jour le service en question

```
apt-get apt-get --only-upgrade install < nom du service >
```

* Relancer le service 

```
service < nom du service > start
```

## Ajouter une boite mail

Pour Ajouter une nouvelle adresse mail il faut effectuer les commandes suivantes : 

* Se connecter dans la base de données : 

`mysql -u mailUser -p maildb`

* Indiquer le mot de passe de l'utilisateur mailUser

`admin2-6`

* Ajouter l'adresse via le script sql 
Ne pas oubliez de remplacer < **utilisateur** > par le nom de l'utilisateur à ajouter

```
INSERT INTO `virtual_users`
(`domain_id`, `password` , `email`, `maildir`)
VALUES
('1', ENCRYPT('< utilisateur >', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), '< utilisateur >@l2-6.ephec-ti.be', 'l2-6.ephec-ti.be/< utilisateur >/');
```

Lorsque l'utilisateur va recevoir son premier mail, postfix va automatique créer le répertoire de l'utilisateur dans le dossier 

```
/var/mail/vhosts/l2-6.ephec-ti.be/
```

## Modifier une boite mail
Pour Ajouter une nouvelle adresse mail il faut effectuer les commandes suivantes : 

* Se connecter dans la base de données : 

`mysql -u mailUser -p maildb`

* Indiquer le mot de passe de l'utilisateur mailUser

`admin2-6`

* Modifier l'adresse mail d'un utilisateur via le script sql 

```
UPDATE `virtual_users` SET email='<nouveau nom de l'utilisateur>@l2-6.ephec-ti.be' WHERE email='<nom de l'utilisateur>@l2-6.ephec-ti.be';
```

* Modifier le répertoire de l'adresse mail d'un utilisateur via le script sql 

```
UPDATE `virtual_users` SET maildir='l2-6.ephec-ti.be/<nouveau nom de l'utilisateur>/' WHERE maildir='l2-6.ephec-ti.be/<nom de l'utilisateur>/';
```

## Supprimer une boite mail

Pour Supprimer une adresse mail il faut effectuer les commandes suivantes : 

* Se connecter dans la base de données : 

`mysql -u mailUser -p maildb`

* Indiquer le mot de passe de l'utilisateur mailUser

`admin2-6`

* Supprimer l'adresse mail d'un utilisateur dans la base de donnée

```
Delete FROM `virtual_users` WHERE email='<nom de l'utilisateur>@l2-6.ephec-ti.be';
```

* Il faudra ensuite supprimer le répertoire de l'utilisateur 

```
rm -r /var/mail/vhosts/l2-6.ephec-ti.be/<nom de l'utilisateur>/
```

## Modifier un des fichiers de configuration

* Stopper le service via la commande : 

```
service <nom du service > stop
```

* Modifier le fichier via la commande :

```
nano /< Chemin du Fichier >/< nom du Fichier >
```

* Relancer le service via la commande : 

```
service <nom du service > start
```

# Troubleshooting

## Vérifier les logs 
Les différents fichiers de logs se trouvent dans le dossier 
`
/var/log/
`

* Postfix/Dovecot/Etc.

```
cat /var/log/syslog
```

* SpamAssassin 
```
cat /var/log/spamassassin/spamd.log
```

## Vérifier le bon fonctionnement du service via : 

* des outils tels que [mxtoolbox.com](https://mxtoolbox.com/) ou [www.mail-tester.com](https://www.mail-tester.com/)

* un test du RR de type mx
```
dig mx l2-6.ephec-ti.be    
```

* un test du RR de type TXT SPFT
```
dig l2-6.ephec-ti.be txt    
```

* un test du RR de type TXT DKIM
```
dig default._domainkey.l2-6.ephec-ti.be txt   
```

* un test du RR de type TXT DMARC
```
dig _dmarc.l2-6.ephec-ti.be txt   
```

* un test du RR de type A
```
dig mail.l2-6.ephec-ti.be  
```

* un test du RR de type PTR
```
dig -x 82.165.248.136  
```

## Vérifier l'état de Postfix/Dovecot,spamassassin,etc
```
service --status-all
```


## Erreurs fréquentes

* Oublie de relancer le service aprés une modification d'un fichier de configuration

* Bien vérifier la syntaxe des fichiers de configuration

* Il ne faut pas oublier d'ouvrir les ports sur le VPS à savoir : 
   - 143, 465, 587 et 993.

