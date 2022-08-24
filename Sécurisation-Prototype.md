# Analyse de sécurité

## Identification des risques

- **(D)DoS (Denial of Service)** : Attaques visant à rendre un service indisponible. DDoS en particulier regroupe les attaques faites depuis une multitude de sources.
- **MitM (Man in the Middle)** :  Interception d'une communication et se faire passer pour le destinataire afin d'écouter le trafique.

## Contre-mesures contrant les risques identifiés

- SSH

Utilisation de clés SSH pour se connecter à un serveur distant depuis un appareil authentifié à l'aide d'une paire de clés publique et privée. Cette solution permet également d'éviter la connexion par mot de passe. Cela empêche les attaques par brute force et les attaques de type MitM. En plus de SSH, il est important de désactiver la connexion pour le user `root`. Cela permet de réduire les risques d'attaques brute-force, celles-ci étant généralement réalisées sur l'utilisateur par défaut, `root`.

- Pare-feu

Configurer un pare-feu permet de filtrer les accès au réseau et ses services. 

- Fail2Ban

Permet d'éviter les attaques DoS en bloquant les IP tenant un nombre de requêtes trop élevées.

# Contre-mesures mises en place

## SSH

Avant de mettre en place SSH, il est important de créer un utilisateur.

1. Créer un utilisateur
`adduser <utilisateur>`

2. Créer son mot de passe sécurisé

Ensuite, a effectuer pour chaque appareil utilisé par l'utilisateur créé précédemment : 

1. Générer les clés SSH sur la machine hôte
```ssh-keygen -t rsa```

Lors de la création des clés, il faut définir la 'passphrase', le mot de passe qui sera utilisé pour s'authentifier.

2. Copier la clé publique sur le serveur
```ssh-copy-id -i ~/.ssh/id_rsa.pub <utilisateur>@<ip serveur>```

3. Se connecter sur le serveur
`ssh root@<ip serveur>`

4. Désactiver la connexion par mot de passe ainsi que la connexion par 'root'
```
#fichier /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
```

4. Relancer ssh sur le serveur
```sudo service sshd restart```


## Fail2Ban

1. Installation 

```
sudo apt-get install fail2ban
```
2. Démarrer le service fail2ban
```
sudo service fail2ban start
```

3. Créer une règle de ban

```
[asterisk-iptables]    # nom de la règle

enabled  = true        # Aciver/désactiver la règle
filter   = asterisk    # Référence au fichier définissant les règles de filtrage
action   = iptables-allports[name=ASTERISK, protocol=all]
           sendmail-whois[name=ASTERISK, dest=root, sender=fail2ban@example.org]     # Parties concernées dans les logs
logpath  = /var/log/asterisk/messages    # Emplacement des logs
maxretry = 5           # nombre d'essais autorisés avant de bloquer l'ip
bantime = 259200       # durée du ban de l'ip
```

4. Vérifier le statut des configurations

Liste des jail actifs : `fail2ban-client status`

État de la jail créé pour asterisk : `fail2ban-client status asterisk-iptables`

## Pare-feu UFW

1. Installation
```sudo apt install ufw```

2. Démarrer le service ufw
```sudo service ufw start```

3. Modifier les règles du pare-feu [1]

   i. Bloquer toutes les requêtes entrantes par défaut
   
   `ufw default deny incomming`
   

   ii. Autoriser toutes les requêtes sortantes par défaut

   `ufw default allow outgoing`


   iii. Autoriser les requêtes entrantes vers les différents services actifs sur le serveur

   SSH : `ufw allow ssh`

   SIP (udp) : `ufw allow 5060/udp`

   SIP (TLS) : `ufw allow 5061/tcp`

   RTP : `ufw allow 12468:12480/udp`

   (test HTTP : `ufw allow 80`)

4. Activer le pare-feu et vérifier l'état [1]

Activer/désactiver : `ufw enable`/`ufw disable`

Voir l'état du pare-feu : `ufw status verbose` ou `ufw status numbered`

# Protéger les données sensibles

Aucune donnée sensible (mot de passe, clé secrète,...) n'est publié sur le repository. 

# Sources

[1] : Brian Boucheron, DigitalOcean, "Comment mettre en place un pare-feu avec UFW sur Ubuntu 20.04
", 28 mai 2020, https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04-fr, consulté dernièrement le 21 août 2022