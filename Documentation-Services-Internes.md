# SOA

## Organisation des configurations

- named.conf : Fichier de configuration générale de Bind

Dans ce fichier apparaissent toutes les options actives ou non dans la configuration DNS de Bind. Il contient également le chemin d'accès vers le/les fichier(s) de zones. 

- intranet.l2-6.ephec-ti.be : Fichier de zone du DNS 

Le fichier de zone sert à définir les records de toute la zone. Pour chaque service, des records doivent être définis pour la redirection. 

- reverse : Fichier de reverse DNS

Permet de rediriger les requêtes internes de l'entreprise immédiatement vers les services internes sans passer par l'extranet. 

## Mise à jour

1. Mettre a jour la version de Bind9 : 
```
sudo apt update 
sudo apt upgrade bind9
```

2. Ajouter des records DNS à la zone
```
NOM_DU_RECORD     IN     TYPE_DE_RECORD(A, AAAA, SRV,...)      ADRESSE_IP
```

## Troubleshooting

### Collecte d'information

Les logs de Bind9 sont désactivées par défaut. Une fois activés, ils apparaissent par défaut dans les logs système : /var/log/syslog

Depuis une machine du domaine, il est également possible d'utiliser les commandes `dig` et `netstat`.

### Erreurs fréquentes

Sur la plupart des serveurs, le port 53 est déjà utilisé par un autre processus. Ce service doit être arrêté afin de pouvoir exécuter Bind.

# Resolveur

## Organisation des configurations

- named.conf : Fichier de configuration générale de Bind

Dans ce fichier apparaissent toutes les options actives ou non dans la configuration du reverse DNS de Bind. Il contient également les règles de 'forwarding' des ressources.

## Mise à jour

1. Mettre a jour l'adressage des zones de redirections 
```
# /etc/bind/named.conf

allow-recursion { 
    172.17.0.0/28;
    172.17.1.0/24;
    172.17.2.0/24;
    172.17.3.0/24;
    172.17.4.0/24;
    ... (ajouter des sous-réseaux ici)
};
```

## Troubleshooting

### Collecte d'information

Les logs de Bind9 sont désactivées par défaut. Une fois activés, ils apparaissent par défaut dans les logs système : /var/log/syslog

Pour vérifier le fonctionnement du resolveur, les commandes suivantes doivent être exécutées depuis un périphérique interne à l'entreprise. 

`dig intranet.l2-6.ephec-ti.be`

### Erreurs fréquentes

Oublier de modifier le fichier `named.conf` afin que Bind écoute toutes les requêtes et non uniquement les requêtes du réseau local : 
```
// listen-on { localhost; }

listen-on { any; }
```

# Serveur de fichiers SAMBA

## Organisation des configurations [1]

- smb.conf : Fichier de configuration générale de Samba

Ce fichier contient les règles de partage de fichiers ainsi que les paramètres généraux et les paramètres de sécurité.

## Mise à jour

1. Mettre a jour la version de Samba
```
sudo apt update
sudo apt upgrade samba
```

2. Ajouter ou supprimer un compte pour un nouvel employé

Ajouter : `sudo smbpasswd -a <nom_du_user>`

Supprimer : `sudo smbpasswd -x <nom_du_user>`

## Troubleshooting

### Collecte d'information [2]

Les logs de Samba sont par défaut configurés pour apparaître dans le dossier : `/var/log/samba`.

Vérifier la liste des utilisateurs : `pdbedit -L`

### Erreurs fréquentes [3]

Les utilisateurs peuvent accéder au contenu des répertoires des autres utilisateurs. 

Pour éviter cela il suffit d'ajouter `only users = %S` dans les options `[ homes ]` du fichier `smb.conf`.

# Sources

[1] : DebuggingSamba, Documentation officielle Ubuntu, Dernière modification le 8 juillet 2010, https://wiki.ubuntu.com/DebuggingSamba, Consulté le 8 juin 2022

[2] : Oreilly.com,  O'Reilly & Associates, "Using Samba", Créé en 2001, https://www.oreilly.com/openbook/samba/book/ch09_01.html, Consulté le 17 aout 2022

[3] : Flylib, "14.5 Common errors", Modifications entre 2008 et 2017, https://flylib.com/books/en/3.297.1.105/1/, Consulté le 17 aout 2022