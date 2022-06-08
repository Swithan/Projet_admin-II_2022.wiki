Pas validé, service web non fonctionnel
***

# Risques et Vulnérabilités
* Attaques DOS ou DDOS
  * Attaque qui consiste à envoyer de multiples requêtes à une ressource Web dans le but de bloquer son fonctionnement

* SQL Injections 
  * Elle permet d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système et pouvant en compromettre la sécurité du service web

* Communication non sécurisé entre le client et le service web, une tierce personne pourrait usurper l'identité du client

* Cross Site Request Forgery 
  * Force le navigateur de l'utilisateur à envoyer des requêtes modifiées au site cible ce qui permet de changer des éléments du site avec les permissions de l'utilisateur

# Contre-mesures possibles

* Mise en place D'HTTPS pour les sites web
* Mise à jour régulière du serveur web
* Mise en place de redondance
* Crypter les données importantes ( crédentials,.. ) 
* Utiliser un certificat SSL/TLS pour l'établissement d'une liaison cryptée
* Utiliser un système de double authentification

# Contre-mesures à mettre en place et justifications

## Au niveau du VPS
* Mise à jour du vps
* Utilisation de Fail2Ban
* Utilisation de private Key et public Key via une connection ssh
* Utilisation d'un fireWall 
* Utilisation de fail2ban 

## Au niveau du container Docker serveur web 

* ### Sécurité au niveau du serveur

  * Nginx est installé automatiquement avec un grand nombre de modules, il est donc recommandé de désactiver les modules non utilisés. 
 
  * Cacher le numéro de version de Nginx dans le header http, Pour ce faire il faut modifier la ligne `server_tokens` par `server_tokens off;` dans le fichier `/etc/nginx/nginx.conf`
  
  * il est possible de tromper une personne mal intentionnée en changeant le nom du server web. On peut indiquer qu'il s'agit d'un serveur Apache par exemple. Pour ce faire il faut modifier la ligne `  more_set_headers 'Server: apache';` dans le fichier de configuration `/etc/nginx/nginx.conf`

  * Pour prévenir d'éventuelles attaques par déni de service il est possible de limiter la taille des mémoires tampons en modifiant les lignes suivantes dans le fichier `/etc/nginx/nginx.conf` la valeur par défaut est de 8K ou 16K mais il est préférable de la mettre à 1k : 

    * `client_body_buffer_size 1k`
    * `client_header_buffer_size 1k`
    * `client_max_body_size 1k`
    * `large_client_header_buffers 2 1k `

  * Ajouter des headers http supplémentaires : 

    *  Prévenir les attaques de détournement de clic ( clickjacking ) <br>
       `add_header X-Frame-Options "SAMEORIGIN" always;`
    *  Ajoutez un en-tête HSTS <br>
       `add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; always";`
    *  Protection contre les scripts intersites <br> 
       `add_header X-XSS-Protection "1; mode=block"; ` 
       `default-src 'self' https: data: 'unsafe-inline' 'unsafe-eval';`
    *  Prévention des attaques basées sur la confusion MIME <br>
       ` add_header X-Content-Type-Options "nosniff" always;`
    *  Masquer l'en-tête X-Powered-By <br>
      `proxy_hide_header X-Powered-By;` 
      `more_clear_headers 'X-Powered-By';`
    * Politique de parrainage <br>
      `add_header Referrer-Policy "origin-when-cross-origin" always;`
  * Il est aussi recommandé de n'autoriser que les dernières version du protocoles TLS pour ce faire il faut modifier les lignes suivantes dans le fichier  `/etc/nginx/nginx.conf` : 
    `ssl_protocols TLSv1.2 TLSv1.3;` 
    `ssl_prefer_server_ciphers on;`
La dernière ligne permet que ca soit le serveur et non le client qui décide de la version TLS à utiliser.
    

* ### HTTPS
Utilisation de certbot ou openssl pour fournir un certificat ssl aux sites web.
Ces certificats ssl permettent que l’écoute des échanges serveur-client soit impossible afin que les données interceptées ne puissent pas être utilisées par des tiers.

Le HTTPS à été mis en place sur server web Nginx contenant une simple page index.html via Certbot/Letsencrypt.

Aprés avoir installer les différents packages : 
```
sudo apt-get install certbot
apt-get install python3-certbot-nginx 
```
On crée le certificat on remplace "domaine" par notre domaine "secu.l2-6.ephec-ti.be": 
``` 
sudo certbot --nginx -d domaine
```
Le certificat expire aprés 90 jours.

<img width="618" alt="Screenshot 2022-06-04 at 14 36 01" src="https://user-images.githubusercontent.com/43784062/171999176-703f8a50-1704-4521-9b6d-7880e4b40574.png">


Le certificat se trouve dans le dossier : `/etc/letsencrypt/live/secu.l2-6.ephec-ti.be/`


Vérification via MXTOOLBOX : 

<img width="1251" alt="Screenshot 2022-06-04 at 14 02 14" src="https://user-images.githubusercontent.com/43784062/171998768-99478b15-0f13-43b9-b633-ed738ce505c3.png">

Vérification via un navigateur web :

 
<img width="1078" alt="Screenshot 2022-06-04 at 14 03 21" src="https://user-images.githubusercontent.com/43784062/171998829-15ff61a2-0b3d-4464-9039-aa6f025cea1f.png">

<img width="1030" alt="Screenshot 2022-06-04 at 14 03 42" src="https://user-images.githubusercontent.com/43784062/171998831-7d2650c4-f323-4d0f-a3a8-d52390c3f00b.png">


## Au niveau du container Docker base de donnée
* ### Utilisateur
Pour apporter de la sécurité dans la base de donné, on peut y ajouter différents utilisateurs avec des droits appropriés ainsi que l'utilisation de mots de passe forts.
En effet il est préférable de ne pas utiliser l'utilisateur root pour accéder à la DB, car celui-ci possède un accès total à toute les DB et tables du serveur Mysql. Pour ce faire il faut : 

1) Modifier le mot de passe du compte root.
2) Créer un compte pour l'administrateur de la DB avec les permissions adéquates.
> Voici une configuration possible pour l'administrateur : 
On crée les utilisateurs.
```
CREATE USER 'woody_admin'@'localhost' IDENTIFIED BY 'admin';
CREATE USER 'woody_admin'@'ip du conteneur docker' IDENTIFIED BY 'admin';
CREATE USER 'woody_admin'@'ip du serveur' IDENTIFIED BY 'admin';
```
On ajoute les permissions
```
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'localhost';
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'ip du conteneur docker';
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'ip du serveur';
```

3) Créer un/ou plusieurs compte(s) en fonction des besoins avec les permissions adéquates.
> Voici une configuration possible pour un compte un utilisateur marketing: 
> Celui pourra lire, ajouter ou modifier des données de la table client.
On crée les utilisateurs.
```
CREATE USER 'woody_marketing'@'localhost' IDENTIFIED BY 'Passw0rd!';
CREATE USER 'woody_marketing'@'ip du conteneur docker' IDENTIFIED BY 'Passw0rd!';
CREATE USER 'woody_marketing'@'ip du serveur' IDENTIFIED BY 'Passw0rd!';
```
On ajoute les permissions
```
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'localhost';
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'ip du conteneur docker';
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'ip du serveur';
```

_**Le nom des tables et des utilisateurs est juste utilisé à titre d'exemple et ne correspond pas forcément avec la configuration de notre base de donnée**_

* ### SQL INJECTION
Une personne mal intentionnée peut utiliser les données saisies par l’utilisateur via un formulaire en utilisant des caractères utilisés en sql( les guillemets, point-virgule,...), ce qui lui permettrait d'altérer la base de donnée.

Pour se protéger d'une attaque de type SQL INJECTION, plusieurs solutions sont possibles : 

* Vérifier la saisie automatique des formulaires
  * en vérifiant si le type de données envoyés et bien le type de données attendu.
  * en remplaçant les caractères problématique par '\' via l'utilisation de `mysqli_real_escape_string()` en php

* Ne pas envoyer de message d'erreur qui indique la structure de notre base de donnée
* Supprimer les comptes utilisateurs inutiles
* Mettre à jour régulièrement le serveur SQL
* Enregistrer dans la DB les données sensibles ( tel que les credentials ) de manière chiffrée

