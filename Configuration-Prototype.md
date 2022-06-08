TODO : https://github.com/vvandenschrieck/template-wiki-admin-II/wiki/Configuration

# Conventions et bonnes pratiques pour le repository

1. Conventions Commits : 
    - Utilisation d'une branche pour chaque service
    - Nom du commit : <Nom du service> <description du travail effectué>
    - Description du commit : ajouter le lien vers la page du Wiki GitHub

2. Pour chaque commit :
    - Compléter la page de configuration du service en suivant la structure
    - N'oubliez pas de noter la date de la modification

3. Conventions Docker :
    - Nom de l'image Docker : <lien dockerhub>:<Nom du service>
    - Commenter chaque ligne du Dockerfile

4. Convention Merge :
    - Gérer les conflits s'il y en a
    - Mettre à jour la page du prototpe : état d'avancement

# Workflow

![workflow](https://user-images.githubusercontent.com/56077782/157456509-552f1935-99da-4bd1-abc6-04f32676b5c9.png)

1. Creation/modification du/des fichier(s) en local
2. Création/modification du Dockerfile
3. Commit les modifications dans le repo GitHub (voir conventions ci-dessus)
4. Mettre à jour le Wiki GitHub

SI le service est terminé : 

5. Merge la branche du service dans la branche Master (voir conventions ci-dessus)
6. Mettre à jour l'image du service dans le DockerHub
7. Déployer le service sur le VPS

SINON : Retour au point 1.

# Etat d'avancement

## DNS

Analyse : OK

Configuration : OK

Documentation : En validation

Sécurisation : En cours

## Web

Analyse : OK

Configuration : En cours

Documentation : En cours

Sécurisation : En cours

## Services Internes

Analyse : OK

Configuration : En cours

Documentation : En cours

Sécurisation : En cours

## Mail

Analyse : OK

Configuration : En cours

Documentation : En cours

Sécurisation : En cours

## VoIP

Analyse : OK

Configuration : Terminée (à valider)

Documentation : En cours

Sécurisation : En cours
