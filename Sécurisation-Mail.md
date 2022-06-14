# Risques et Vulnérabilités

* Spamming 

   * Attaque qui consiste à envoyer en masse des emails non sollicités. Le spammeur peut soit envoyer des emails sur les adresses mails de notre serveur ou se servir de notre serveur pour attaquer d'autres adresses mails. Parmi les spammeurs, on peut distinguer plusieurs types tels que : les entreprises à des fins commerciales ou les auteurs de virus par exemple.

* Man-in-the-middle

   * Attaque qui consiste à écouter un mail et/ou le relayer modifié. Cette attaque se produit lorsque les mails ne sont pas chiffrés. 

* Phishing 

   * Attaque qui consiste à s'emparer de manière frauduleuse des informations confidentielles tels que mots de passe et autres codes pour se connecter sur les comptes bancaires par internet.

* Risque que nos mails soient considérés comme des spams 

## Liste des contre-mesures

* Chiffrer les communications mail via l'utilisation de SSL/TLS
* Sécuriser la base de données SQL
* Utiliser les mécanismes SPF, DKIM, DMARC
* Activer des filtres anti-spam
* Relayer uniquement les mails issus de l'entreprise
* Utiliser un RR de type PTR afin de pouvoir effectuer un rDNS
* Sécuriser le VPS en utilisant un Pare-Feu, désactivé l'accès en root, etc.

## Mise en place des contre-mesures

### Chiffrement SSL/TLS ( Transport Layer Security )

J'ai utilisé openssl pour mettre en place le certificat SSL/TLS et ainsi chiffrer les communications.

   * le certificat ssl se trouve dans le fichier

     `/etc/ssl/certs/mailserver.pem`

   * la clé privée se trouve dans le fichier

     `/etc/ssl/private/mailserver.pem`

     * Vérification via [checktls](www.checktls.com)
      
       ![Screenshot 2022-06-08 at 11 59 42](https://user-images.githubusercontent.com/43784062/172589662-3d12ea71-02bb-465b-b26f-b3ccfcb983ef.png)
        
       ![Screenshot 2022-06-08 at 12 00 06](https://user-images.githubusercontent.com/43784062/172589692-ba9ce8f3-3b24-4d8d-aeae-6588a4dd067b.png)



### Base de donnée SQL

Pour sécuriser notre base de données MariaDB, j'ai effectué deux étapes : 
   
   * Exécuter la commande suivante 'mysql_secure_installation'. 
     Celle-ci permet de définir le mot de passe pour 'root', mais aussi d'interdir la connexion root à distance.

   * Créer un utilisateur avec les permissions adéquates : 
     `GRANT ALL PRIVILEGES ON maildb.* to 'mailUser'@'localhost' identified by 'admin2-6'`

 
### Mécanismes SPF, DKIM, DMARC

   * SPF ( Sender Policy Framework )
     Permet de spécifier les hôtes qui peuvent envoyer des mails pour notre domaine. 

     * Pour mettre en place SPF pour les mails sortant, il faut ajouter ce RR TXT dans notre fichier de zone DNS : 
     `"v=spf1 a:mail.l2-6.ephec-ti.be  mx:mail.l2-6.ephec-ti.be  ip4:82.165.248.136  ~all"`

       Explication du champ TXT :
  
        * `v` : version du protocole
        * `a` : spécifie le nom du domaine
        * `mx` : spécifie le nom du domaine
        * `ip4` : Indique l'adresse IPv4 autorisée
        * `~all` : Autoriser uniquement le MX du domaine à envoyer des mails pour notre domaine

     * Vérification via un terminal 

     ![Screenshot 2022-06-07 at 16 44 39](https://user-images.githubusercontent.com/43784062/172409693-65919038-6811-416d-b7dc-2573e4d039d7.png)

     * Vérification via MxToolBox
      
     <img width="1246" alt="Screenshot 2022-06-08 at 11 54 49" src="https://user-images.githubusercontent.com/43784062/172588662-aedd90ee-5fba-4c9c-9f13-1cc0740d2e97.png">

     
     * J'ai aussi configuré Postfix afin qu'il vérifie l'enregistrement SPF des mails entrants, ce qui permet de détecter si le mail à été falsifié ou non.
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

       Les modifications ont été apportées dans le fichier suivant : `/etc/opendkim.conf`
     
     * Créer et configurer les fichiers suivant : 

        * `/etc/opendkim/signing.table` indique la clé à utiliser pour signer les mails de notre domaine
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


     * Connecter Postfix avec OpenDKIM

       Postfix communique avec OpenDKIM via un 'socket Unix', j'ai donc modifié ces deux fichiers : 

        * dans les fichiers `/etc/default/opendkim` et `/etc/opendkim.conf`, j'indique l'emplacement du socket à savoir ' /var/spool/postfix/opendkim/opendkim.sock' 

        * dans le fichiers de configuration de postfix`/etc/postfix/main.cf`, j'indique à Postfix comment il doit communiquer avec OpenDKIM via le protocol 'Milter'

     * Redémarrer Postfix 

       `service postfix restart`

     * Vérification via un terminal 

      ![Screenshot 2022-06-07 at 17 02 24](https://user-images.githubusercontent.com/43784062/172414049-d09578fe-b03d-4113-a3df-be8d026186f8.png)

     * Vérification via MxToolBox

       <img width="1253" alt="Screenshot 2022-06-08 at 11 26 23" src="https://user-images.githubusercontent.com/43784062/172588916-93d506b3-f7b1-4521-9c7b-185afd339f34.png">


   * DMARC
   
     Pour mettre en place le mécanisme DMARC j'ai effectué les étapes suivantes : 
 
     * Ajouter le RR TXT dans le fichier de zone

       `_dmarc           IN      TXT   "v=DMARC1; p=reject;pct=100;sp=reject;adkim=s;aspf=s;rua=mailto:a.leveau@students.ephec-ti.be;ruf=mailto:a.leveau@students.ephec-ti.be;"
`

       Explication du champ TXT :
  
        * `v` : version du protocole
        * `p` : Indique que le destinataire est invité à rejeter le mail s'il n'a pas réussi la vérification DMARC
        * `pct` : Indique le pourcentage d'e-mails à filtrer
        * `sp` : Indique que le destinataire est invité à rejeter le mail s'il n'a pas réussi la vérification DMARC
        * `adkim` : Indique que l'en-tête des mails doit correspondre exactement aux valeurs de la signature DKIM
        * `aspf` : Indique que l'en-tête des mails doit correspondre exactement aux valeurs de la signature SPF
        * `rua` : Adresse e-mail à laquelle les rapports d'état agrégés sont envoyés 
        * `ruf` : Adresse e-mail à laquelle les rapports d'erreurs sont envoyés

        ![Screenshot 2022-06-07 at 16 45 59](https://user-images.githubusercontent.com/43784062/172410082-b28e0fdf-45b7-48eb-8006-104443d7b66c.png)


     * Vérification via MxToolBox

       <img width="1245" alt="Screenshot 2022-06-08 at 11 26 37" src="https://user-images.githubusercontent.com/43784062/172589075-849a9ba6-5391-4302-abaa-ca002572ad03.png">

### filtres anti-spam

J'ai utilisé, SpamAssassin pour filtrer les mails.
Pour mettre en place SpamAssassin voici les étapes :  

   * Installer SpamAssassin
      
      `apt-get install -y spamassassin spamc`

   * Configurer l'utilisateur 
      
       `useradd -g spamd -s /bin/false -d /var/log/spamassassin spamd`

       Explication de la commande :
  
        * `-g` : groupe de l'utilisateur spamd
        * `-s` : désactive l'accès au shell
        * `-d` : définit le dossier des logs

   * Configurer SpamAssassin

       Il faut modifier deux fichiers à savoir : `/etc/default/spamassassin` & `/etc/spamassassin/local.cf`.
       
        * Dans le premier on active SpamAssassin et indique le répertoire des logs.

       ![Screenshot 2022-06-08 at 13 06 05](https://user-images.githubusercontent.com/43784062/172601674-410437a8-2dec-4746-9b82-169e0bc163c2.png)


       * Dans le deuxième on indique le niveau du filtre entre 1 et 4.
      
       ![Screenshot 2022-06-08 at 13 05 51](https://user-images.githubusercontent.com/43784062/172601641-762fb171-fc34-420e-aecc-96017dbda7fe.png)

   * Configurer Postfix
 
       Il faut modifier le fichier : `/etc/postfix/master.cf` en y ajoutant le bloc suivant qui indique à Postfix qu'on utilise 
       SpamAssassin.

       ![Screenshot 2022-06-08 at 13 08 21](https://user-images.githubusercontent.com/43784062/172602015-03791de3-2ad5-407f-beb4-707e3e493ab4.png)

   * Redémarrer Postfix et SpamAssassin pour activer les nouvelles configurations

### Relayer uniquement les mails de notre domaine

Dans le fichier de configuration de Postfix : 
    `/etc/postfix/main.cf` 
les lignes suivantes permettent de définir les règles de relais: 

   * `smtpd_relay_restrictions = < options >` , les options suivantes indique que Postfix accepte de relayer uniquement les mails provenant des réseaux de confiance, des clients qui se sont authentifiés avec SASL : 

       * `permit_mynetworks`
       * `permit_sasl_authenticated` 
       * `defer_unauth_destination`

   * `relay_domains = < vide >`,  indique que postfix ne relaie aucun mail venant de l'extérieur.

![Screenshot 2022-06-08 at 14 21 03](https://user-images.githubusercontent.com/43784062/172614861-31a7b4c3-2099-483f-8f22-2225dbc55a67.png)

   * Vérification via MxToolBox


<img width="1234" alt="Screenshot 2022-06-08 at 14 39 35" src="https://user-images.githubusercontent.com/43784062/172677891-d78a7bc0-7745-4604-a6d1-4606ae67ce9e.png">

    
### RR de type PTR  

Enregistrement DNS qui permet une recherche inversée, ceci permet de vérifier que l'IP du serveur de messagerie qui nous envoie un mail correspond bien à l'adresse IP qu'il prétend utiliser.

Pour mettre en place le RR Il faut  : 

   * Il faut indique le record au niveau du propriétaire de l'adresse ip du VPS( dans notre cas IONOS ) : 
   
     `136.248.165.82.in-addr.arpa. IN PTR mail.l2-6.ephec-ti.be`

   * Vérification via MxToolBox
     <img width="1246" alt="Screenshot 2022-06-08 at 14 32 12" src="https://user-images.githubusercontent.com/43784062/172616953-ba7e3552-2d91-479d-8d6c-03edf231658f.png">


# Sources 

[https://www.linuxtechi.com/install-mariadb-in-ubuntu/](https://www.linuxtechi.com/install-mariadb-in-ubuntu/) 
[https://www.ionos.com/help/domains/configuring-mail-servers-and-other-related-records/configuring-a-dmarc-record-for-a-domain/](https://www.ionos.com/help/domains/configuring-mail-servers-and-other-related-records/configuring-a-dmarc-record-for-a-domain/)
[https://dmarcian.com/spf-syntax-table/](https://dmarcian.com/spf-syntax-table/)
[https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html](https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html)
[https://www.ionos.com/digitalguide/hosting/technical-matters/ptr-record/](https://www.ionos.com/digitalguide/hosting/technical-matters/ptr-record/)