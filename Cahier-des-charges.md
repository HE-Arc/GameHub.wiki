# Introduction
Ce projet est réalisé dans le cadre du cours de 3éme année intitulé développement web de la Haute école ARC. Le but du projet est de développer une application web à l’aide de Laravel.

# But du projet
L’application que nous avons décidée de faire est un site internet où il sera possible de créer et de gérer des listes de jeux vidéo. Par exemple les jeux vidéo auxquels l’utilisateur désire jouer ou auxquels il a déjà joué. Des notifications relatives aux jeux seront envoyé à l’utilisateur, ainsi qu’un système d’abonnement pour suivre des autres utilisateurs sera mis en place. Le site internet se basera sur l’API Steam pour récupérer des informations sur les jeux ainsi que sur les informations des l'utilisateurs qui auront au préalable lié leur compte Steam au compte du site.

# Fonctionalités
## Listes de jeux
2 listes seront de base à la créations d’un compte :
* Liste de jeux auxquels l’utilisateur désire jouer
* Liste de jeux auxquels l’utilisateur a déjà jouer

L’utilisateur aura aussi la possibilité de créer ces propres listes qui seront soit publique ou privée.

## API Steam
Le site se basera sur l’API Steam pour récupérer des informations sur l’utilisateur ainsi que sur les jeux. Donc l’utilisateur devra se connecter à travers son compte Steam sur le site pour pouvoir récupérer des informations sur le joueur. Comme la bibliothèque de jeux, le temps passé sur les jeux, les succès, etc…

## Abonnements
Un système d’abonnements sera mis en place pour permettre aux utilisateurs de suivre l’activité d’autre utilisateurs. Il sera également possible de voir les listes des autres utilisateurs ainsi que leurs commentaires.

## Statistiques
Une page de statistiques sera disponible qui se basera sur la liste des jeux jouer.

# Objectifs
## Primaires
* Gestion de la connexion avec Steam et de l'API
* Gestion des listes

## Secondaires
* Gestion des abonnements
* Statistiques
