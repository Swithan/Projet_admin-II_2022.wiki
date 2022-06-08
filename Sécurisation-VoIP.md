# Risques

- **Phishing (ou Vishing)** : Utilisation d'appels pour soutirer des informations personnelles en se faisant passé pour une entreprise. 
- **DoS** : Attaques visant à rendre un service indisponible. DDoS en particulier regroupe les attaques faites depuis une multitude de sources.
- **Call Tampering** : Attaques sur la communication téléphonique, que ce soit par l'injection de bruit ou le blocage du transfert de paquets.
- **SPIT** : Spamming over Internet Telephony. Type de Phishing à l'aide de l'envoi de message dans la boite vocale.
- **Man-in-the-Middle** : Interception d'une communication SIP et se faire passer pour le destinataire afin d'écouter une conversation.

## Liste des contre-mesures


Sécurité générale de VoIP : 

- Sécurité des mots de passes
- Vérification de l'état du service
- Cryptage des données
- Utiliser les versions les plus récentes des outils
- Désactiver les outils non utilisés de Asterisk
- Former les employés à la sécurité (notamment le Fishing/Vishing) 

**Vishing**, **Call Tampering** et **SPIT**

- Ajouter le serveur au registre National pour éviter un certain nombre d'appels marketing et de pirates informatiques
- Ne pas suivre les indications reçues dans ces appels
- Ne pas partager d'informations sans être certain de savoir a qui vous avez affaire

**DoS**

- Bloquer les IP faisant des requêtes erronées trop récurrentes 
- Limiter les adresses IP autorisées (permit= et deny= dans sip.conf)
- Limiter le pool de ports pour les communications RTP (rtp.conf)
- Limiter les appels vers certaines destinations (internationaux, services publics, ...)

**MitM**

- TLS : sécurité de la couche de transport

## Choix des contre-mesures

### Fail2Ban

Fail2Ban permet le bannissement d'adresses IP depuis laquelle des échecs de connexions récurent ont eu lieu. 

_**Mise en place**_

1. Installation 
```
sudo apt-get install fail2ban
```
2. Modifier les fichiers de configuration

Répertoire : /etc/fail2ban/

Fichier : jail.conf

Ce fichier contient tous les filtres de Fail2Ban. Il faut y ajouter le filtre pour asterisk : 

```
[asterisk-iptables]
enabled = true                                           # activé/désactivé
filter  = asterisk                                       # renvoie vers le fichier décrivant le filtre
port    = 5060                                           # défini le port filtré
maxretry= 3                                              # défini le nombre d'essais avant d'être ban
bantime = 1h                                             # défini la durée du ban
action = iptables-allports[name=ASTERISK, protocol=all]  # défini la création d'une iptable
```

Ensuite, il faut définir le filtre (avec le nom du fichier choisi si-dessus). Les filtres se trouvent dans le dossier /filter.d.

```
# /etc/fail2ban/filter.d/asterisk.conf

failregex = NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – Wrong password
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – No matching peer found
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – No matching peer found
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – Username/auth name mismatch
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – Device does not match ACL
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – Peer is not supposed to register
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – ACL error (permit/deny)
NOTICE.* .*: Registration from ‘.*’ failed for ‘:.*’ – Device does not match ACL
NOTICE.* .*: Registration from ‘\ ».*\ ».*’ failed for ‘:.*’ – No matching peer found
NOTICE.* .*: Registration from ‘\ ».*\ ».*’ failed for ‘:.*’ – Wrong password
NOTICE.* <HOST> failed to authenticate as ‘.*’$
NOTICE.* .*: No registration for peer ‘.*’ \(from \)
NOTICE.* .*: Host <HOST> failed MD5 authentication for ‘.*’ (.*)
NOTICE.* .*: Failed to authenticate user .*@.*
NOTICE.* .*: <HOST> failed to authenticate as ‘.*’
NOTICE.* .*: <HOST> tried to authenticate with nonexistent user ‘.*’
VERBOSE.*SIP/-.*Received incoming SIP connection from unknown peer
SECURITY.* SecurityEvent= »FailedACL ».*RemoteAddress= ».+?/.+?//.+? ».*
SECURITY.* SecurityEvent= »InvalidAccountID ».*RemoteAddress= ».+?/.+?//.+? ».*
SECURITY.* SecurityEvent= »ChallengeResponseFailed ».*RemoteAddress= ».+?/.+?//.+? ».*
SECURITY.* SecurityEvent= »InvalidPassword ».*RemoteAddress= ».+?/.+?//.+? ».*
```
3. (Re)Démarrer Fail2Ban

```
sudo systemctl fail2ban restart 
```

4. Vérification de l'installation

```
sudo systemctl fail2ban status 
```

Autres commandes intéressantes : 

```sudo fail2ban-client status``` : permet de voir les jails créées

```sudo fail2ban-client status asterisk-iptables``` : permet de voir les informations de la 'jail' asterisk

```sudo iptables -nL fail2ban-ASTERISK``` : permet de voir la liste des IPs bannies 


### TLS 

TLS permet de sécuriser la communication SIP. 

_**Mise en place**_

1. Installation 

```sudo apt-get install srtp-utils openssl```

J'ai également du télécharger les fichiers de l'application asterisk pour accéder au fichier de création de clés de chiffrement

```
cd /usr/src/
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz
tar zxvf asterisk-16-current.tar.gz
rm -rf asterisk-16-current.tar.gz
cd asterisk-*/
```

2. Création des clés

```
mkdir /etc/asterisk/keys 

contrib/scripts/ast_tls_cert -C l2-6.ephec-ti.be -O "Woodytoys" -d /etc/asterisk/keys
```

Pour voir les clés créées : 

```
ls /etc/asterisk/keys
```

3. Activer tls dans la configuration SIP

Fichier : /etc/asterisk/sip.conf

```
...
tlsenable=yes
tlscertfile=/etc/asterisk/keys/asterisk.pem
transport=udp,tls # Ligne déjà existante
```

4. Connexion client

Pour le soft-phone MicroSIP, il suffit de modifier le protocole de 'UDP vers TLS

![tls](https://user-images.githubusercontent.com/56077782/172689043-d0ed645d-1b68-4f15-9c46-c0cc24b8912d.png)

### SRTP

1. Installer la librairie SRTP : ```sudo apt install libsrtp2-dev```
2. Ajouter la ligne ```encryption=yes``` pour les utilisateurs de users.conf
3. Reconstruire asterisk

Dans le dossier /usr/src/asterisk-XX (dépends de la version installée)

```
./configure
make
make install
```

# Sources

https://www.cloudtalk.io/blog/5-common-voip-security-risks-that-might-threaten-your-business/, 9 mai 2022

https://www.voipmechanic.com/securing-asterisk.htm, 9 mai 2022

https://www.ipcomms.net/asteriskblog/1-11-steps-to-secure-your-asterisk-pbx, 9 mai 2022

https://www.provya.net/?d=2019/05/14/15/14/04-asterisk-securiser-efficacement-et-simplement-son-serveur-avec-iptables-et-fail2ban, 9 mai 2022

https://www.mybreev.international/post/vishing-recognize-and-protect-yourself-effectively, 8 juin 2022

https://wiki.asterisk.org/wiki/display/AST/Secure+Calling+Tutorial#:~:text=Setting%20up%20TLS%20between%20Asterisk,connect%20to%20Asterisk%20over%20TLS., 8 juin 2022

https://blog.malandra.be/comment-configurer-fail2ban-pour-votre-serveur-asterisk/, 8 juin 2022

https://hotkey404.com/asterisk-security-using-self-signed-ssl-certificate-for-tls-registration/, 8 juin 2022