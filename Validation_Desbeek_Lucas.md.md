# Validation individuelle

---

## Nom de l’étudiant
*Desbeek Lucas*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?* 
   
Manon Colard et moi même, nous sommes occupés de rédiger l'intégralité du cahier des charges à l'aide du client qui nous a aidé à comprendre ce dont il avait besoin point par point. Manon s'est occupé de rédiger en amont le cahier des charges et ensuite je suis repassé dessus pour corriger et rajouter les manques a ce dernier.

*Les avez-vous relues, complétées et corrigées ?*  

Nous sommes repassé dessus avec Manon quelques semaines après l'avoir écrit pour le mettre à jour et le corrigé.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

Nous constatons qu'il y a 4 classes (Utilisateurs, Main, Application, Réservation). Je me suis occupé d'imaginer la classe Utilisateur, la classe Main  ainsi que la Classe Application dans la V1 du diagrammes des classes.
<img width="1267" height="543" alt="image" src="https://github.com/user-attachments/assets/3a63d038-de92-4319-9d6e-e1004bfe1bc5" />

### La classe Utilisateur  

 Permettra de créer les user qui pourront se connecter à l'application, c'est pour cela que cette dernière ne possède aucune méthode elle n'en a pas besoin.

### La classe Main
 Il s'agit entre guillemets du sas de connexion/création des comptes pour pouvoir aller sur l'application.

### La classe Application 

Il s'agit de la classe qui gère le plus de choses, grâce à ses différentes méthodes, elle permet entre autre de rajouter/modifier/supprimer des réservation mais également d'afficher toutes ces dernières pour l'admin. Enfin elle peut déconnecter l'utilisateur en cours de réservation.

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  

<img width="306" height="73" alt="image" src="https://github.com/user-attachments/assets/23815b4b-477a-4c18-be27-6638d8ece1ea" />

- on constate que j'instance simplement ma liste à une liste vide et utilisateur connecté à None

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
<img width="244" height="151" alt="image" src="https://github.com/user-attachments/assets/43004fea-91c0-40f2-9a02-03ba8277acfd" />

- On constate que le property est associé à la fonction qui permet de récupéré la valeur de l'attribut nom.


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
<img width="217" height="25" alt="image" src="https://github.com/user-attachments/assets/1eaccab9-bfa8-4d4f-b1c3-3b142d08f6c9" />

<img width="280" height="166" alt="image" src="https://github.com/user-attachments/assets/363631e9-ac3e-414c-9e3a-22096a2275e5" />

- Ici nous voyons l'utilisation de la liste des utilisateurs qui est rempli grâce à la database, on y voit son utilisations dans le cadre de la connexion à l'application.

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

<img width="665" height="292" alt="image" src="https://github.com/user-attachments/assets/fc573d4f-edb4-4c48-8ed1-288662b06c58" />

- Ici le code nous montres qu'ils essayent d'abord de supprimé la réservation mais si il y a une erreur qui l'empêche d'exécuter le try le execpt prendra le relais en précisant qu'il y a eu une erreur lors de la suppression 

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  

<img width="665" height="468" alt="image" src="https://github.com/user-attachments/assets/f3b3d43e-714a-4b05-a350-f6cda20e63a7" />

- Sur l'image ci-dessus nous y voyons l'utilisation d'un décorateur @staticmethod. Ce dernier permet de créer une fonction sans self car elle à un lien direct avec cette classe mais n'as pas besoin d'accéder à l'objet en question.

<img width="316" height="196" alt="image" src="https://github.com/user-attachments/assets/3b4a8da3-8d03-4364-892b-99fd9f26074e" />

- Sur l'image ci-dessus nous y voyons l'initiation pour la connexion à la base de données relier à l'application.

<img width="629" height="359" alt="image" src="https://github.com/user-attachments/assets/9c8098d2-9311-4b83-893d-b8d098e25e6d" /> 

- Sur l'image ci-dessus nous y voyons l'utilisation de requête SQL directement en python pour pouvoir extraire/modifier/ajouter des données dans la base de données.



---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

<img width="728" height="400" alt="image" src="https://github.com/user-attachments/assets/02700a2f-4198-4ec7-9363-1feeced354c5" />

<img width="868" height="180" alt="image" src="https://github.com/user-attachments/assets/c9af4f7a-45fc-40f4-a2e8-d146101d2a57" />


- Je me suis occupé d'écrire les tests unitaires pour la fonction connecterUtilisateurs. ils vérifient toutes le possibilité d'erreur pouvant affecter cette classe ainsi que si elle marche correctement si nous y entrons des données valides.
---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique* : 
   - Je me suis occupé d'une très grande partie du code et je pense donc avoir apporter des qualités technique à ce projet. J'ai également utilisé mes       compétences en python pour aidé Manon qui avait moins de bases que moi pour lui permettre de comprendre ce qu'il fallait coder.   
   - J'ai également pu apporter mes connaissances sur le diagrammes des classes pour réaliser la V1 de celui pour avoir une bonne base de travail.

- *dans l’organisation*
   - Je pense m'être rendu très disponible et à l'écoute pendant toute la durée du projet, Mais je ne me suis pas amusé à courir après mes camarades moins motivés car cela aurait été trop énergivore alors qu'on avait une deadline très proche et que je préférais avancer sur le projet de manière efficaces avec ceux et celle qui était vraiment motivé a travailler. Nous avons pu discuter des tâches à effectuer en priorité ainsi de la répartition de ces dernières. La communications est très bien passé surtout avec Manon qui était vraiment motivé pour travaillé et nous avons été très productifs à deux. 

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
-Nous avons décidé d'utiliser Git de manière très simples : Utilisations de noms de commits simples mais clairs pour une compréhension optimales
-J'ai effectuer une quinzaine de commits minimum avec à chaque fois des ajouts majeurs ou des corrections de codes essentiels au bon fonctionnement du projet.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  

-Comme nous pouvons le voir plus haut dans le rapport, Nous avons réalisé, pour ce projet, une base de données. Cette base de données à été pensées par Manon et moi même car nous nous sommes rendu comptes qu'elle nous serait d'une grande utilité pour notre application de réservation. Vous trouverez ci-dessous les différentes tables de notre base de données : 

<img width="419" height="694" alt="image" src="https://github.com/user-attachments/assets/3d30cf20-f8e1-4579-b193-c285bb70603a" />


---

*Dernière mise à jour : [21-12-2025]*