---
documentclass: "report"
papersize: "a4"
title: "Rapport - échoppe - Projet JEE"
institute: "Haute École Arc"
author: "Sergiy Goloviatinski / Damian Petroff / Quentin Michel, inf3dlm-b"
date: "Haute École Arc, le 25 avril 2019"
geometry: margin=2cm
linestretch: 1.0
output: pdf_document
toc: toc
---

# Introduction

## But

Le but de notre application web était de développer un site d'e-shop, ayant un paiement simulé.

## Architecture
Notre application est un monolithe.

![Schéma d'architecture](img/architecture_echoppe.png)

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


# Fonctionnalités

- Barre de recherche et recherche avancée
- Lister et trier les articles (nom, prix ou catégorie)
- Pagination
- Ajout,modification, suppression d’articles en tant qu’admin
- Connexion et inscription d’utilisateur
- Rôle administrateur, user, et invité (non-connecté)
- Panier d’articles côté serveur
- Payer une commande
- Historique des commandes payées
- Commenter et noter un article

# Droits et sécurité

- Un invité (personne non connectée) peut consulter les articles
- Un utilisateur peut acheter, commenter, noter des articles
- Un administrateur peut ajouter, modifier et supprimer des articles

Un utilisateur d’un rôle “supérieur” a accès aux droits des rôles “inférieurs”

# Conclusion

## Bugs connus

- Les commentaires et les ratings sont passés à la vue via un dictionnaire, mais ni les commentaires ni les ratings ne sont garantis être uniques (clé)
- Quand on supprime un article déjà présent dans une commande, l’affichage des commandes concernées bug (problème de cascade?)
