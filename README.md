ButterFlower — Interactive Music Platform

ButterFlower est une application web full-stack dédiée à la découverte musicale, aux critiques d’albums et à l’interaction communautaire.
Le projet s’inspire de plateformes comme Letterboxd, mais appliqué au domaine musical, accompagné d'un blind test interactif  dans le cadre d'un projet étudiant EFREI.

Fonctionnalités principales :

- Authentification sécurisée

Inscription / connexion avec mots de passe hashés (bcrypt)

Authentification par JWT

Rôles utilisateur / administrateur

- Exploration musicale

Consultation d’albums et de morceaux

Pages album détaillées (tracklist, previews audio)

Intégration de l’API Deezer (extraits audio de 30s)

- Système de notes & critiques

Notation des albums (1–10)

Notation des morceaux (étoiles)

Rédaction, modification et suppression de reviews

Profils utilisateurs avec historique des avis

- Blind Test musical

Quiz basé sur des extraits audio aléatoires

Score dynamique et feedback en fin de partie

Logique client–serveur complète

- Interface administrateur

Gestion des albums (CRUD)

Modération des utilisateurs et des avis

Blocage/déblocage des droits de commentaire

- Multilingue

Français / Anglais avec Vue i18n

Langue persistée côté client

- Stack technique

Frontend

Vue.js 3

Vue Router

Axios

Backend

Node.js

Express.js

JWT (authentification)

bcrypt (sécurité)

Base de données

MySQL

Modèle relationnel (users, albums, songs, reviews, ratings)

API externe

Deezer API (métadonnées & previews audio)

- Architecture

Architecture client–serveur REST

Séparation claire des responsabilités (frontend / backend / DB)

Gestion centralisée des appels API

Projet académique

Projet réalisé en équipe dans le cadre d’un cursus en développement web.
