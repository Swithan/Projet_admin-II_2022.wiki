# Organisation des configurations

- named.conf : Fichier de configuration générale de Bind

Dans ce fichier apparaissent toutes les options actives ou non dans la configuration DNS de Bind. Il contient également le chemin d'accès vers le/les fichier(s) de zones. 

- l2-6.ephec-ti.be : Fichier de zone du DNS 

Le fichier de zone sert à définir les records de toute la zone. Pour chaque service, des records doivent être définis pour la redirection. 

- Dockerfile : Fichier de configuration Docker

Ce fichier comprends toutes les commandes exécutées pour créer l'image Docker. Si un changement est apporté aux fichiers ci-dessus, une nouvelle image doit être créée sur base de ce fichier. 

# Maintenance

## Mise à jour



TODO : Liste des commandes avec explication de chaque étape

## Autres changements potentiels

TODO : Liste des commandes avec explication de chaque étape

# Troubleshooting

## Collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

TODO : Liste des endroit ou trouver les informations (fichiers de log, procédure de test, ...)

## Erreurs fréquentes

TODO : Liste des erreurs faites