## Epic 1 — Gestion des utilisateurs
_Description : Tout ce qui touche à la création, authentification et gestion des profils utilisateurs._

### User Stories
En tant qu’utilisateur, je peux créer un compte avec mes informations personnelles.
En tant qu’utilisateur, je peux me connecter à l’application avec mon identifiant et mot de passe.
En tant qu’utilisateur, je peux modifier mon profil (email, mot de passe, préférences).
En tant qu’administrateur, je peux supprimer ou désactiver des comptes utilisateurs.

## Epic 2 — Système de réservations
_Description : Tout le workflow de création, visualisation et gestion des réservations._

### User Stories 
En tant qu’utilisateur, je peux voir les créneaux disponibles pour réserver.
En tant qu’utilisateur, je peux créer une nouvelle réservation.
En tant qu’utilisateur, je peux annuler une réservation existante.
En tant qu’utilisateur, je peux modifier une réservation avant une date limite.
En tant qu’administrateur, je peux voir toutes les réservations de tous les utilisateurs.

## Epic 3 — Interface utilisateur
_Description : Tout ce qui concerne l’interaction utilisateur via l’interface._

### User Stories
En tant qu’utilisateur, je vois une interface claire avec mes options de réservations.
En tant qu’utilisateur, je reçois des messages d’erreur si une action n’est pas valide (ex : email invalide).
En tant qu’utilisateur, je peux naviguer entre la page d’accueil, mon profil et mes réservations.

## Epic 4 — Base de données et persistance
_Description : Assurer que les données des utilisateurs et réservations sont bien stockées et sûres._

### User Stories
En tant que développeur, je veux que les données utilisateurs soient stockées dans une base de données SQLite fiable.
En tant que développeur, je veux que les réservations soient persistantes entre les sessions.

## Epic 5 — Tests et qualité
_Description : Couvrir l’application par des tests pour garantir sa stabilité._

### User Stories
En tant que développeur, je veux des tests unitaires couvrant les fonctions critiques.

