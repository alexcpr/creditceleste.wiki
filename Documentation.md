# Crédit Céleste - Documentation de l'application

Cette documentation fournit une vue d'ensemble du projet "Crédit Céleste", une application web de gestion des crédits automobiles

## Table des matières

- [Description](#description)
- [Spécifications fonctionnelles](#spécifications-fonctionnelles)
- [Spécifications techniques](#spécifications-techniques)
- [Installation et configuration](#installation-et-configuration)
- [Auteurs](#auteurs)

## Description

Ce projet vise à développer une application de gestion des crédits automobiles pour la société Crédit Céleste. L'application permettra aux garagistes/concessionnaires de proposer des crédits aux particuliers lors de l'achat d'un véhicule neuf, tout en facilitant le processus de vente et de reprise de l'ancienne voiture du client.

L'application offrira une interface conviviale et intuitive, permettant aux utilisateurs de renseigner les caractéristiques de leur ancienne voiture, de consulter le catalogue de voitures disponibles, de simuler le crédit en calculant les mensualités et le coût total, et de procéder à l'achat en utilisant différents moyens de paiement.
## Spécifications fonctionnelles

Les fonctionnalités principales de l'application incluent :
* Gestion du catalogue de voitures disponibles
* Renseignement des caractéristiques de l'ancienne voiture du client
* Simulation du crédit avec calcul des mensualités et du coût total
* Récapitulatif de la reprise et de l'achat
* Processus d'achat effectif avec choix du moyen de paiement (carte de crédit, chèque, espèces) et possibilité de faire un crédit
* Gestion des vendeurs avec affichage de la liste des vendeurs disponibles

## Spécifications techniques

L'application sera développée en utilisant les technologies suivantes :
* Langage de programmation : C#
* Framework : Windows Forms .NET Framework
* IDE : Visual Studio et Rider de JetBrains
* Base de données : SQL Server
* Gestion de projet : Notion
* Versioning : Git (travail sur des branches spécifiques)
* Modélisation conceptuelle des données : Looping
* Modélisation du diagramme de cas d'utilisation : StarUML
* Outils complémentaires : Git Bash & Tortoise Git

La sécurité sera prise en compte en utilisant des requêtes préparées pour éviter les attaques par injection SQL. De plus, l'application sera conforme aux réglementations sur la protection des données personnelles (RGPD).
## Installation et configuration

Pour installer et exécuter l'application sur votre système local, veuillez suivre les étapes suivantes :
* Assurez-vous d'avoir installé Visual Studio et SQL Server sur votre machine.
* Clonez le dépôt GitHub du projet en utilisant la commande suivante : `git clone https://github.com/alexcpr/creditceleste.git`
* Ouvrez le projet dans Visual Studio.
* Configurez la connexion à la base de données SQL Server en modifiant les paramètres de connexion dans le fichier `Globals.cs`.
* Importer la base de données dans votre serveur SQL Server avec le script SQL.
* Compilez le projet pour vérifier s'il y a des erreurs de compilation.
* Exécutez l'application en appuyant sur le bouton "Démarrer" dans Visual Studio.

## Auteur
Ce projet a été développé par [Alexandre CIPOR](https://alexandrecipor.com/).

Cette documentation fournit une vue d'ensemble du projet, ainsi que des instructions pour l'installation et l'utilisation.