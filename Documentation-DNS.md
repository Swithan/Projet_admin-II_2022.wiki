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

### Ajouter ou supprimer des records pour l2-6.ephec-ti.be

Cloner le GitHub

    Git clone https://github.com/Swithan/Projet_admin-II_2022.git

Modifier le fichier l2-6.ephec-ti.be comme souhaité

Mettre a jour l'image Docker

    docker build -t "groupe7l2/admin2:dns_externe"
    docker push "groupe7l2/admin2:dns_externe"

Sur le serveur : 

Arrêter et supprimer les conteneurs qui utilisent l'image modifiée

    # récupérer l'ID du conteneur
    docker ps
    
    # Arrêter le conteneur
    docker stop <container_ID>

    # Supprimer le conteneur
    docker rm <container_ID>

Télécharger l'image sur le serveur

    docker pull groupe7l2/admin2:dns_externe

Créer un conteneur sur le serveur

    docker run groupe7l2/admin2:dns_externe



TODO : Liste des commandes avec explication de chaque étape

## Autres changements potentiels

TODO : Liste des commandes avec explication de chaque étape

# Troubleshooting

## Collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

- SOA

    dig -t SOA l2-6.ephec-ti.be

- Web

    dig www.l2-6.ephec-ti.be
    dig b2b.l2-6.ephec-ti.be

- Mail

    dig -t MX l2-6.ephec-ti.be

- VoIP

    dig -t SRV l2-6.ephec-ti.be

TODO : Liste des endroit ou trouver les informations (fichiers de log, procédure de test, ...)

## Erreurs fréquentes

TODO : Liste des erreurs faites