# Structure base de données
## Objectifs
Description de la base de données de l'application Web Eventis. L'application devra gérer :

1. L'inscription et l'authentification de nouveaux membres
1. Un système de backoffice permettant de publier des news au sein du site
1. Gerer l'envoi de newsletter via le backoffice
1. Consulter les news au sein du site

## Tables
1. Utilisateurs : ID_Utilisateur / Etat Civil / Booléen admin / Mail / Infos de connexion
1. News : ID_News / Titre / Corps / ID_Categorie / Auteur (ID_Utilisateur)
1. Categorie : ID_Categorie / Nom categorie / Image

## Régénération des Entity via Doctrine
1. _Supprimer au préalable les Entity existantes_
1. cd /Users/Nairo/Documents/Projets/Eventis
1. php bin/console doctrine:mapping:import --force AppBundle
1. php bin/console doctrine:mapping:convert annotation ./src
1. _Générer getter/setter_ : php bin/console doctrine:generate:entities AppBundle/Entity/