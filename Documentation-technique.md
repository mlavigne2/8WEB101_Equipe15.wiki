# Documentation technique – SmashOrPass.gg

## Objectif du projet

SmashOrPass.gg est une application web permettant aux utilisateurs de jouer au concept « Smash or Pass » à partir de listes existantes ou personnalisées.  
Le projet repose sur une architecture web classique combinant HTML, CSS, JavaScript et PHP, avec une base de données relationnelle pour la persistance des données.

Cette documentation vise à faciliter la compréhension, la maintenance et l’évolution du projet, notamment lors d’une reprise du code à moyen ou long terme.

---

## Architecture générale

L’application suit une architecture en trois niveaux :

1. **Interface utilisateur**
   - HTML pour la structure des pages  
   - CSS pour la mise en forme et les animations  

2. **Logique côté client**
   - JavaScript pour la gestion du jeu, des formulaires dynamiques et des interactions utilisateur  

3. **Backend**
   - PHP pour la communication avec la base de données et la gestion des données persistantes  

Les échanges entre le client et le serveur se font principalement via des requêtes HTTP retournant des données au format JSON.

---

## Structure du projet

/Assets
 ├── /Images
 │    └── /Listes              (images associées aux listes)
 ├── /Pages
 │    ├── game.html             (page de jeu)
 │    ├── creationListe.html    (création de listes)
 │    ├── compte.html           (connexion / inscription – interface)
 │    └── explorer.php          (exploration des listes)
 ├── /Scripts
 │    ├── /Game
 │    │    ├── script.js
 │    │    └── retrieveOpponents.php
 │    └── /CreationListes
 │         ├── creationListes.js
 │         └── creationListes.php
 └── /Styles
      └── style.css

---

## Description des pages principales

### index.php

Page d’accueil de l’application.  
Elle permet :
- d’accéder rapidement au jeu,
- de consulter les listes disponibles,
- de créer une nouvelle liste.

---

### game.html

Page principale du gameplay Smash or Pass.

Responsabilités :
- affichage du concurrent courant,
- gestion des boutons Smash et Pass,
- suivi de la progression,
- affichage de l’écran de fin.

Toute la logique fonctionnelle est déléguée au fichier `script.js`.

---

### creationListe.html

Page permettant la création de listes personnalisées.

Fonctionnalités :
- saisie des informations générales de la liste,
- ajout dynamique de concurrents,
- envoi des données (texte et images) vers le serveur.

---

## Logique JavaScript

### creationListes.js

Ce fichier gère la génération dynamique des champs du formulaire de création de listes.

Fonction centrale :
- `addOpponent(count)`  
  Génère dynamiquement les champs nécessaires à l’ajout d’un concurrent.

Ce fichier constitue le point d’entrée principal pour toute évolution liée à la création de listes (validation, suppression, mode combat, etc.).

---

### script.js

Ce fichier contient l’intégralité de la logique de jeu.

Responsabilités principales :
- récupération des concurrents depuis le serveur,
- gestion de l’index du concurrent courant,
- synchronisation des animations CSS avec la logique JavaScript.

Fonctions clés :
- `updateCharacter()` : met à jour l’affichage du concurrent,
- `moveNext()` : passe au concurrent suivant,
- `endScreen()` : affiche l’écran de fin de partie.

La durée des temporisations JavaScript doit toujours correspondre à la durée des animations CSS afin d’éviter des incohérences visuelles.

---

## Communication client / serveur

### retrieveOpponents.php

Script PHP chargé de :
- recevoir l’identifiant de la liste via une requête GET,
- récupérer les concurrents en base de données,
- retourner les données au format JSON.

Toute modification de la structure des données retournées doit être répercutée côté client dans `script.js`.

---

### creationListes.php

Script PHP responsable de :
- la réception des données du formulaire,
- l’upload des images,
- l’insertion des informations en base de données,
- l’organisation des fichiers d’images sur le serveur.

---

## Points importants pour la maintenance

### Limitations actuelles

- absence d’authentification fonctionnelle côté serveur,
- aucun stockage des votes Smash/Pass,
- validation limitée des fichiers envoyés,
- gestion des erreurs serveur minimale.

---

### Pistes d’amélioration

- mise en place d’un système de comptes utilisateurs,
- sauvegarde et analyse des votes,
- ajout de statistiques,
- renforcement de la sécurité (XSS, CSRF, validation des fichiers),
- implémentation complète du mode combat déjà esquissé dans le code.