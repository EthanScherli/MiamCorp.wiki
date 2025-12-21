# Validation individuelle

---

## Nom de l’étudiant

Mostin-Vanderplanck Kylian

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

Ethan et moi avons effectué une relecture du cahier des charges pour qu'il soit à jour et factuel. Nous avons rédigé entièrement aussi les points sur les contraintes et le prototype. J'ai aussi réalisé la mise en page

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
<img width="1135" height="748" alt="image" src="https://github.com/user-attachments/assets/559f9e25-53f5-4e8a-a955-8158a235b9e8" />

J'ai réalisé le Menu qui liste le menu du jour au restaurant, il contient le nom de l'article, son prix, ainsi que sa catégorie (boissons, entrée, plat, dessert). Il y a aussi get_menu_du_jour qui sert à envoyer le menu du jour 

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
Création de la classe "Plat" ainsi qu'une fonction de génération de données, "get_menu_du_jour", l'application le récupère pour afficher le menu du jour.

→ https://github.com/EthanScherli/MiamCorp/blob/fbbbddfc92ee001699711a61ed51c8487bf439b6/Menu.py#L1-L5

### 4. Séance 2 — @property

@property : utilisation des getters et setters. Utilisation dans la classe "Reservation" pour le champ date (vérification que la date n'est pas passée) et dans Utilisateur pour le champ email (vérification du format).

→ https://github.com/EthanScherli/MiamCorp/blob/4906600911e8bbc25f4a47de9e1ff46de883c6ed/Reservations.py#L19-L21

### 5. Séance 2 — Containers
Structures de données en Python. Utilisation de Tuples pour récupérer les résultats bruts  de Dictionnaires (**kwargs) dans le décorateur de log.

→ https://github.com/EthanScherli/MiamCorp/blob/fbbbddfc92ee001699711a61ed51c8487bf439b6/application.py#L12-L29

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

→ https://github.com/EthanScherli/MiamCorp/blob/4e1f239bc9b29b6ff6b99d32133b7dcdf554531e/test_unitaire.py#L1-L51

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- ******En pratique****** : J'ai effectué des relectures pour corriger divers bugs différents dont sur la base de données. J'ai implémenté la sécurisation des saisies avec l'email avec Regex et des Exceptions. J'ai réalisé 2 tests unitaire pour m'assurer la bonne fonction de la date de réservation, ainsi que le fichier "Menu" pour montrer la liste des plats du jour et le système de logs. 
- ******Dans l’organisation****** : Le groupe de 4 était séparé en 2 groupes de 2 avec peu de communication entre les 2, nous avons tous probablement laissé couler et ce pourquoi il y a une base de données non-utilisée, cependant nous avons essayé de fournir la part de travail nécessaire dans le projet.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits* : Explication brève 
- *nombre de commits* : 18 
- *utilisation de branches* : utilisation du main 
- *autres éléments pertinents* : mise en forme du texte

---

## Bonus
- *Explications claires et structurées*  
Get et Post clairs

→ https://github.com/EthanScherli/MiamCorp/blob/4e1f239bc9b29b6ff6b99d32133b7dcdf554531e/test_unitaire.py#L1-L51

- *Application exploitant une base de données*  

Création d'une Base de données au cas où elle n'existe pas ou plus.

→ https://github.com/EthanScherli/MiamCorp/blob/7f56f4dd9803bcffc3759fac002327ebf93c21a0/main.py#L14-L59

- *Mise en place d’un système de logs adéquat*  

Les logs sont affichés dans un fichier texte adéquat quand nous utilisons une commande, dont celle pour réserver une table, elle affiche si c'est un 
succès ou non et la date de l'exécution

→ https://github.com/EthanScherli/MiamCorp/blob/1159e5e00cf361bf7fce42b053381cd1e5250a77/application.py#L8-L25


---

*Dernière mise à jour : 21/12/2025*
