# Organisation des configurations

/

# Maintenance

## Mise à jour

### SOA + Résolveur interne

Mettre a jour la version de Bind9 : 
```
sudo apt update 
sudo apt upgrade bind9
```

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