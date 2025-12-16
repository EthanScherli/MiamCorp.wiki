# Validation individuelle

---

## Nom de l’étudiant

Mostin-Vanderplanck Kylian

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

Ethan et moi avons effectué une relecture du cahier des charges pour qu'il soit à jour et factuel. Nous avons rédigé entièrement aussi les contraites et le prototype

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
<img width="967" height="938" alt="image" src="https://github.com/user-attachments/assets/a65d5cb9-5f9e-4ce9-94c5-2be7bebe4dc6" />

J'ai participé à l'élaboration de la classe Utilisateur et j'ai aussi aidé Ethan à la réalisation du UtilisateurTest

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
Création de la classe "Utilisateur" avec constructeur, attributs privés et méthodes publiques. Instanciation des objets lors de la récupération depuis la base de données  
→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/Utilisateur.py#L4-L22

### 4. Séance 2 — @property

@property : utilisation des getters et setters. Utilisation dans la classe "Reservation" pour le champ date (vérification que la date n'est pas passée) et dans Utilisateur pour le champ email (vérification du format).
→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/Reservations.py#L19-L21

### 5. Séance 2 — Containers
Structures de données en Python. Utilisation de Listes pour stocker les objets utilisateurs (Main.liste_utilisateur, de Tuples pour récupérer les résultats bruts de la base de données SQLite (fetchall) et de Dictionnaires (**kwargs) dans le décorateur de log.
→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/main.py#L70

### 6. Séance 2 — Exception
Création de l'exception personnalisée, class DateInvalideError(Exception) dans "Reservations". Elle est levée si on tente de réserver dans le passé, et attrapée dans l'interface grapgique pour afficher un pop-up.
→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/Reservations.py#L6-L7

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- Expressions régulières (Regex) : Une validation robust de l'email dans le setter dans "Utilisateur"
→ https://github.com/EthanScherli/MiamCorp/blob/1159e5e00cf361bf7fce42b053381cd1e5250a77/Utilisateur.py#L16-L22
- Décorateurs : Création de @log_action dans "application" pour enregistrer automatiquement toutes les actions utilisateurs dans un fichier texte
→ https://github.com/EthanScherli/MiamCorp/blob/1159e5e00cf361bf7fce42b053381cd1e5250a77/application.py#L8-L25
- Filtres et Lambda : Utilisation de filter() avec une fonction lambda pour trier les tables du restaurant selon leur capacité d'accueil.
→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/application.py#L172-L184

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
Un test pour voir ce qui se passe quand on réserve dans le passé et un dans le futur pour voir comment cela est traité
→ https://github.com/EthanScherli/MiamCorp/blob/main/test_unitaire.py

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- ******En pratique****** : J'ai effectué des relectures pour corriger divers bugs différents dont l'intégrité de la base de données. J'ai implémenté la sécurisation des saises avec Regex et des Exceptions.
- ******Dans l’organisation****** : 

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  
- *nombre de commits*  
- *utilisation de branches*  
- *autres éléments pertinents*

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : [date]*
