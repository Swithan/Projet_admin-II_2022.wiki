# Organisation des configurations

- named.conf : Fichier de configuration générale de Bind

Dans ce fichier apparaissent toutes les options actives ou non dans la configuration DNS de Bind. Il contient également le chemin d'accès vers le/les fichier(s) de zones. 

- l2-6.ephec-ti.be : Fichier de zone du DNS 

Le fichier de zone sert à définir les records de toute la zone. Pour chaque service, des records doivent être définis pour la redirection. 

- Dockerfile : Fichier de configuration Docker

Ce fichier comprends toutes les commandes exécutées pour créer l'image Docker. Si un changement est apporté aux fichiers ci-dessus, une nouvelle image doit être créée sur base de ce fichier. 

- docker-compose.yaml : Fichier Compose de Docker

Un fichier docker-compose permet de faciliter la construction d'une image Docker. Le fichier contient le nom, les références vers le Dockerfile et les autres fichiers nécessaires à la création de l'image Docker, les ports utilisés ou encore l'adresse interne attribuée au conteneur. 

# Maintenance

## Mise à jour

### Mettre à jour le serveur

```
sudo apt update  # récupère les mises à jour disponibles
sudo apt upgrade # installe les mises à jour récupérées ci-dessus
```

### Ajouter des records DNS à la zone l2-6.ephec-ti.be

Dans le fichier ls-6.ephec-ti.be : 

- Changer le name server (xxxxxx.l2-6.ephec-ti.be)

```
@       IN      SOA     xxxxxx.l2-6.ephec-ti.be. x.ephec-ti.be (
                        2022     ; Serial
                        3600     ; Refresh [1 h]
                        600      ; Retry [10 min]
                        86400    ; Expire [1 jour ]
                        600 )    ; Negative Cache TTL [1 h ]
;
; name servers - NS record
@           IN      NS      xxxxxx.l2-6.ephec-ti.be.

; name servers - A record
xxxxxx      IN      A       176.96.231.190

```

- Record pour un nouveau site web (xxxxxx.l2-6.ephec-ti.be) : 

```
  xxxxxx      IN      CNAME     serverWeb
```

- Records pour un nouveau serveur mail (example@xxxxxx.l2-6.ephec-ti.be) : 

```
  xxxxxx      IN      MX   10  newmail
  newmail     IN      A        176.96.231.190
  smtp        IN      CNAME    newmail
  pop3        IN      CNAME    newmail
  imap        IN      CNAME    newmail
```

- Records pour un nouveau service VoIP (contact@xxxxxx.l2-6.ephec-ti.be) : 

```
  sip2 		IN	    A	    176.96.231.190
  _sip._udp	SRV     0       0       5061        sip2
  _sip._tcp 	SRV     0       0       5061        sip2
```

Le port spécifié doit être différent du port utilisé par le service VoIP déjà existant.


## Création d'une nouvelle zone

Il faut tout d'abord ajouter les glue record au serveur autoritaire. 
```
ns.xxxxxx.ephec-ti.be   IN   A   176.96.231.190
xxxxxx.ephec-ti.be      IN   NS  ns.xxxxxx.ephec-ti.be
```

Ensuite, un nouveau fichier de zone doit être créé et référencé dans le fichier named.conf contenant toutes les options de configuration
```
# /etc/bind/named.conf

... 
zone "l2-6.ephec-ti.be" {
    type master;
    file "/etc/bind/l2-6.ephec-ti.be";
};

zone "xxxxxx.ephec-ti.be" {
    type master;
    file "/etc/bind/xxxxxx.ephec-ti.be";
};
```

Ensuite il faut expliciter les records comme expliqué ci-dessus

Pour que les modifications faites soient effectives sur le serveur, la commande suivant doit être effectuée : 

```sudo service bind9 reload```

# Troubleshooting

## Collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations sur le statut de chaque service:

- SOA

    dig -t SOA l2-6.ephec-ti.be

- Web

    dig www.l2-6.ephec-ti.be
    dig b2b.l2-6.ephec-ti.be

- Mail

    dig -t MX l2-6.ephec-ti.be

- VoIP

  - dig srv _sip._udp.l2-6.ephec-ti.be
  - dig srv _sip._tcp.l2-6.ephec-ti.be

  - dig srv sip.l2-6.ephec-ti.be

De plus amples informations sont disponibles dans les logs de bind9 : 

```
sudo cat /var/log/syslog
```

Pour s'assurer que les configurations de zones sont fonctionnelles, utilisez la commande suivante : 

```
named-checkconf -z
```

Pour s'assurer que la configuration d'une zone est fonctionnelle, utilisez la commande suivante : 

```
named-checkzone <nom du fichier de zone>
```

Une dernière méthode de vérification consiste à faire un test de connectivité sur le DNS à l'aide d'un ping.
```
ping xxx.l2-6.ephec-ti.be
```

# Erreurs fréquentes

1. Le Docker n'expose pas le port 53 en UDP et TCP

Il est nécessaire de désigner les ports et les protocoles utilisés soit lors du docker run avec le flag -p "53:53/udp" -p "53:53/tcp" ou avec docker compose : 
```
# docker-compose.yml
...
    ports:
      - "53:53/tcp"
      - "53:53/udp"
...
```

#TODO

update just bind

ajouter/modifier


logs dans syslog (modif config bind)


erreur frequentes


