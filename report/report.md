---
documentclass: "article"
papersize: "a4"
title: "Rapport - échoppe - Projet JEE"
institute: "Haute École Arc"
author: "Sergiy Goloviatinski / Damian Petroff / Quentin Michel, inf3dlm-b"
date: "Haute École Arc, le 3 mai 2019"
geometry: margin=2.5cm
linestretch: 1.0
output: pdf_document
toc: toc
---

\newpage

# Introduction

## But

Dans le cadre du cours Java Entreprise Edition (JEE), nous avons la tâche de réaliser une application web grâce au framework Spring.
Le but de notre projet est donc de développer un site d'e-shop ceci afin de découvrir et utiliser les divers services et fonctionnalités du framework Spring.

L'objectif du site va être de pouvoir visualiser un ensemble d'articles caractérisés par des catégories, pouvoir naviguer dans cette liste, la trier etc. L'utilisateur connecté pourra commander un article, le noter, payer sa commande (son panier).

Afin de ne pas compliquer l'implémentation et car cela ne fait pas partie de la partie intéressante du projet, le paiement de la commande sera simulé.



## Architecture
Notre application est un monolithe, l'ensemble de l'application est livrable en un seul bloc.

![Schéma d'architecture](https://github.com/damianpetroff/echoppe/wiki/img/architecture_echoppe.png)

\newpage

- ArticleController gère tout ce qui est lié aux articles:
    - servir la page listant les articles selon un critère de tri donné
    - servir la page contenant les détails d'un article
    - servir la page de recherche avancée
    - servir la page et gérer les requêtes pour l'ajout et la modification d'articles
    - gérer les requêtes pour la suppression d'articles
    - servir la page listant les articles
    - gérer les requêtes pour ajouter les commentaires et les notes pour un article donné
    - servir la page résumant une commande passée ou un paiement
    - gérer l'achat d'un article, en l'ajoutant dans la commande la plus récente, ou s'il n'y a pas de commande non-payée, on en crée une
    - recherche d'articles

- HomeController gère tout ce qui est lié aux utilisateurs:
    - servir la page de profil pour un utilisateur connecté, contenant la liste des commandes passées
    - gérer l'inscription d'un utilisateur


# Modèle de base de données
![](https://i.imgur.com/KbDZyOx.png)

# Fonctionnalités

Dans ce chapitre sont listées les principales fonctionnalités de notre application :

## Barre de recherche et recherche avancée

La barre de recherche dans la barre de navigation permet de rechercher des articles présents dans la base de données. La recherche ignore la casse et cherche également les noms contenant la châine de caractère entrée, ceci permet d'obtenir les résultats de manière simple et permissive pour l'utilisateur.

La recherche avancée, quant à elle, permet de rechercher des articles selon des condition de prix minimal et maximal, catégorie, et nom.

## Lister et trier les articles (nom, prix ou catégorie)

La page "articles" permet de lister simplement la liste de tous les articles, de les trier par prix ou par catégorie. 

## Pagination

La pagination permet, grâce au `PaginationAndSortingRepository` de Spring, d'avoir plusieurs pages lors de la recherche d'articles de manière très simple.

## Ajout, modification, suppression d’articles en tant qu’admin

Lors qu'un utilisateur ayant le rôle d'administrateur est connecté, il a la possibilité de modifier les articles présents de la base de données, mais également d'en ajouter et d'en supprimer.

## Connexion et inscription d’utilisateur

Le site fourni une interface de log in et d'inscription (sign in) fonctionnelle.

Pour des fins de test, deux utilisateurs sont disponibles:

- user
- admin

Tous les deux ont comme mot de passe "password"

## Rôle Administrateur, Utilisateur, et Invité

### Le rôle Administrateur

Ce rôle permet, comme cité précédemment, de modifier, ajouter et supprimer des articles. Dans une version future il pourra également gérer les commentaires des utilisateurs. 

En outre, les administrateurs, ont les droits des utilisateurs, ils peuvent donc également acheter et payer des commandes d'articles, ou encore laisser un commentaire sur la page de détails d'un article.

### Le rôle Utilisateur

Les utilisateurs sont les usagers standards du site web, ils ont la possibilité de visualiser les articles, ainsi que les détails de ces articles. Leur apport dans la base de données sont les commentaires et les ratings. Seul une seule note et un seul commentaire peut être ajouté par utilisateur, ceci afin de limiter les abus et également pour des raisons logiques. En effet, un utilisateur ne peut n'avoir qu'un seul et unique avis sur un seul produit.

Les utilisateurs connectés peuvent évidemment ajouter un article à leur panier, et sélectionner une quantité. Plusieurs articles différents peuvent donc être ajoutés au panier, et chacun d'eux en une quantité paramétrable.

### Le rôle Invité

Le rôle invité représente les visiteurs du site qui ne sont pas connectés, ces utilisateurs n'ont qu'un droit de lecture, ils ne peuvent faire aucune entrée en base de données.

## Panier d’articles côté serveur

Les articles et leurs quantités sont ajoutés à la commande non payée la plus récente (triée par date), ou si toutes les commandes pour un utilisateur donné sont payés, une nouvelle commande est crée.

## Payer une commande

Lors d'un paiement, une méthode est choisie (PayPal, Don de rein, etc.) ainsi que la date actuelle à laquelle l'utilisateur a cliqué sur "Payer" et cela va changer **l'état** du paiement lié à la commande. Cette commande va passer de non-payée à payée (status 0 ou 1). De ce fait, nous allons pouvoir les distinguer

##  Historique des commandes payées

Pour faire une historique des commandes non-payées et payées, comme expliqué dans le paragraphe de *Payer une commande*, l'état du paiement de celle-ci va être testé et si elle ne l'est pas (champs de base de donnée à 0), elle est considérée comme non payée et donc elle est affichée dans l'historique.

A noter que les commandes payées sont aussi visibles depuis le profil de l'utilisateur.

### Commenter et noter un article

Comme dit précédemment, les utilisateurs connectés ont la possibilité de laisser un commentaire sur un article ainsi qu'une note.

Lorsqu'un utilisateur poste un commentaire, une vérification est faite si l'utilisateur a déjà commenté cette article. Une amélioration pourraît être faite afin de désactiver le champ d'entrée du commentaire dans un tel cas.
Si l'utilisateur veut commenter un article pour la première fois, il entre le texte ainsi qu'une note sur allant de 1 à 5. Lorsque le commentaire et la note sont entrés et que l'utilisateur soumet le formulaire, le commentaire est ajouté et la note moyenne de l'article est mise à jour. 

### Insertion, suppréssion et modification d'article

Seul **l'administrateur** est autorisé à effectuer ces 3 actions, ce sont des actions de *CRUD* donc puisque ArticleRepository utilise l'implémentation *PagingAndSortingRepository* qui est une extension de *CrudRepository*, elles utilisent les fonctions proposées par celle-ci.

# Tests

Nous avons fait des tests unitaires pour tous les "Repository" et le Controller "ArticleController" bien que celui-ci ne se trouve pas dans le projet (disponible dans un dossier à côté) car pour qu'il fonctionne, il ne fallait pas "seeder" la base de donnée. A l'intérieur de "ArticleControllerTest", nous testons les cas simples et avons rencontré un problème lorsqu'il a fallu tester un accès avec un "role". On pense qu'il manquait une dépendance ou une brique dans Spring-security ou autres.

Mais dans l'ensemble, nous avons testé un maximum de choses malgré le peu de temps et de connaissances (peu vu en cours) envers les tests.

\newpage

# Conclusion

Pour conclure, nous avons réussi à réaliser toutes les tâches de notre cahier des charges et les contraintes qui ont été imposées. Nous rendons donc une application "Echoppe" fonctionnelle, relativement érgonomique et simple d'utilisation.

Malgré la difficulté à s'adapter à Spring en début de projet, la fin de de celui-ci s'est révélée plutôt rapide et efficace lorsque les bases sont en place et bien faites.

## Bugs connus

- Les commentaires et les ratings sont passés à la vue via un dictionnaire, mais ni les commentaires ni les ratings ne sont garantis être uniques (clé)
- Quand on supprime un article déjà présent dans une commande, l’affichage des commandes concernées bug (problème de cascade?)

## Améliorations futures

- Meilleure interface graphique
- Meilleure expérience utilisateur
- Mettre des images pour chaque articles
- Permettre la modification des information de l'utilisateur (mot de passe, email, etc.)
- Les utilisateurs connectés peuvent modifier leurs ratings et leur commentaires
- Les utilisateurs connectés peuvent vôter sur un commentaire
- Les commentaire peuvent être triés, soit par "relevance" soit par date comme c'est fait actuellement
- Afficher le rating moyen dans la liste des articles, et permettre de trier selon ce rating