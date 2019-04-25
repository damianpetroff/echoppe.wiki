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
