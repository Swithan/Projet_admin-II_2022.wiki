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

2. Mettre a jour l'adressage 
```
# /etc/bind/named.conf

allow-recursion { 
    172.17.0.0/28;
    172.17.1.0/24;
    172.17.2.0/24;
    172.17.3.0/24;
    172.17.4.0/24;
};
```

# Resolveur

## Organisation des configurations

- named.conf : Fichier de configuration générale de Bind

Dans ce fichier apparaissent toutes les options actives ou non dans la configuration du reverse DNS de Bind. Il contient également les règles de 'forwarding' des ressources

# Serveur de fichiers SAMBA

## Organisation des configurations

- smb.conf : Fichier de configuration générale de Samba

Ce fichier contient les règles de partage de fichiers ainsi que les paramètres généraux et les paramètres de sécurité.



### Serveur de fichiers SAMBA

Mettre a jour Samba
```
sudo apt update
sudo apt upgrade samba
```

# Troubleshooting

## Collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

### DNS

Voir [Documentation DNS](https://github.com/Swithan/Projet_admin-II_2022/wiki/Documentation-DNS)

### SAMBA

Les logs de Samba sont par défaut configurés pour apparaître dans le dossier : /var/log/samba

### 

## Erreurs fréquentes

Voir [Documentation DNS](https://github.com/Swithan/Projet_admin-II_2022/wiki/Documentation-DNS)

# Sources

DebuggingSamba, Documentation officielle Ubuntu, https://wiki.ubuntu.com/DebuggingSamba, Dernière modification le 8 juillet 2010, Visité le 8 juin 2022