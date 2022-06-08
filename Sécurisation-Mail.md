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

* Chiffrement SSL/TLS ( Transport Layer Security )

Nous avons utilisé openssl pour mettre en place le certificat SSL/TLS et ainsi chiffrer les communications.

   * le certificat ssl se trouve dans le fichier

     `/etc/ssl/certs/mailserver.pem`

   * la clé privée se trouve dans le fichier

     `/etc/ssl/private/mailserver.pem`

Dans la vidéo ci-dessous, nous pouvons voir que les communications sont chiffrées : 

https://user-images.githubusercontent.com/43784062/172457287-219c2b85-bcb2-458a-80f2-690fdf55b4ba.mp4


* Base de donnée SQL

Pour sécuriser notre base de données MariaDB, j'ai effectué deux étapes : 
   
   * Exécuter la commande suivante 'mysql_secure_installation'. 
     Celle-ci permet de définir le mot de passe pour 'root', mais aussi d'interdir la connexion root à distance.

   * Créer un utilisateur avec les permissions adéquates : 
     `GRANT ALL PRIVILEGES ON maildb.* to 'mailUser'@'localhost' identified by 'admin2-6'`

 
* Mécanismes SPF, DKIM, DMARC

   * SPF ( Sender Policy Framework )
     Permet de spécifier les hôtes qui peuvent envoyer des mails pour notre domaine. 

     * Pour mettre en place SPF pour les mails sortant, il faut ajouter ce RR TXT dans notre fichier de zone DNS : 
     `"v=spf1 a mx ip4:82.165.248.136  ~all"`

     Vérification via un terminal 

     ![Screenshot 2022-06-07 at 16 44 39](https://user-images.githubusercontent.com/43784062/172409693-65919038-6811-416d-b7dc-2573e4d039d7.png)
     
     * J'ai aussi configurer Postfix afin qu'il vérifie l'enregistrement SPF des mails entrants, ce qui permet de détecter si le mail à été falsifié ou non.
     Il faut installer les packages suivant : `postfix-policyd-spf-python` et ensuite modifier le fichier `/etc/postfix/master.cf` et `/etc/postfix/main.cf`.

       Lorsqu'on va recevoir un mail, on peut voir le résultat de la vérification SPF dans l'en-tête de l'e-mail. Si l'expéditeur possède un enregistrement SPF valide on aura `Received-SPF: Pass (mailfrom) ...`

   * DKIM ( DomainKeys Identified Mail )
     
     Permet de signer les mails sortants mais aussi de vérifier les mails entrants, via l'utilisation d'une paire de clés privée / publique.
     La clé privée permet de signer les mails sortants tant dis que la clé publique permet aux destinataires de vérifier 
     l'authenticité de notre mail et par conséquence l'intégrité de son contenu, cette dernière se trouve dans notre fichier de zone.
     
     Pour mettre en place le mécanisme DKIM j'ai effectué les étapes suivantes : 

     * Installer OpenDKIM ( implémentation open-source du système d'authentification de l'expéditeur DKIM )
       
       `apt install opendkim opendkim-tools`

     * Accorder les permissions à Postfix
       
      `gpasswd -a postfix opendkim`
 
     * Configurer OpenDKIM : 

       Les modifications ont été apportée dans le fichier suivant : `/etc/opendkim.conf`
     
     * Créer et configurer les fichiers suivant : 

        * `/etc/opendkim/signing.table` indique qu'elle clé utiliser pour signer les mails de notre domaine
        * `/etc/opendkim/key.table` indique l'emplacement de la clé privé 
        * `/etc/opendkim/trusted.hosts` indique que si un mail est envoyé en local alors pas besoin d'effectuer une vérification DKIM sur le 
        mail

     * Générer la paire de clés privée/publique via opendkim-genkey

      `opendkim-genkey -b 2048 -d l2-6.ephec-ti.be -D /etc/opendkim/keys/l2-6.ephec-ti.be -s default -v 
       
       Explication de la commande :
  
        * `-b` : clés de 2048 bits
        * `-d` : notre domaine
        * `-D` : répertoire où sont stockées les clés
        * `-s` : le selecteur, nom de notre paire de clés

     * Ajouter la clé publique dans notre fichier de zone

      ![Screenshot 2022-06-07 at 17 02 24](https://user-images.githubusercontent.com/43784062/172414049-d09578fe-b03d-4113-a3df-be8d026186f8.png)

     * Connecter Postfix avec OpenDKIM

       Postfix communique avec OpenDKIM via un 'socket Unix', j'ai donc modifier deux fichiers : 

        * dans les fichiers `/etc/default/opendkim` et `/etc/opendkim.conf`, j'indique l'emplacement du socket à savoir ' /var/spool/postfix/opendkim/opendkim.sock' 

        * dans le fichiers de configuration de postfix`/etc/postfix/main.cf`, j'indique à Postfix comment il doit communiquer avec OpenDKIM via le protocol 'Milter'

     * Redémarrer Postfix 

       `service postfix restart`

   * DMARC
   
    ![Screenshot 2022-06-07 at 16 45 59](https://user-images.githubusercontent.com/43784062/172410082-b28e0fdf-45b7-48eb-8006-104443d7b66c.png)

# Vérification via Mxtoolbox et mail-tester

https://user-images.githubusercontent.com/43784062/172458380-add9a9ae-a0ab-4295-b38f-779e6ccee7e9.mov



# Sources 

[https://www.linuxtechi.com/install-mariadb-in-ubuntu/](https://www.linuxtechi.com/install-mariadb-in-ubuntu/) 