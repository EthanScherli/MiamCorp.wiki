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

Nous avons prévue de le faire mais cela n'as pas encore été effectuer 

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

Nous constatons qu'il y a 4 classes (Utilisateurs, Main, Application, Réservation). Je me suis occupé d'imaginer la classe Utilisateur, la classe Main  ainsi que la Classe Application. 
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

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
<img width="244" height="151" alt="image" src="https://github.com/user-attachments/assets/43004fea-91c0-40f2-9a02-03ba8277acfd" />

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
<img width="217" height="25" alt="image" src="https://github.com/user-attachments/assets/1eaccab9-bfa8-4d4f-b1c3-3b142d08f6c9" />

<img width="280" height="166" alt="image" src="https://github.com/user-attachments/assets/363631e9-ac3e-414c-9e3a-22096a2275e5" />

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

<img width="665" height="292" alt="image" src="https://github.com/user-attachments/assets/fc573d4f-edb4-4c48-8ed1-288662b06c58" />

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


---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  
- *dans l’organisation*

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