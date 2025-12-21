#  Validation individuelle
## Nom de l’étudiant
Colard Manon

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges

J'ai interrogé le client pour comprendre ces besoins. 
J'ai réalisé la première version du cahier des charges qui a par la suite été évalué et amélioré par un de mes collègues. 

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML

J'ai fait la classe réservation.
Cela permettra aux utilisateurs de créer leur réservation. On y a ajouter une méthode pour pouvoir supprimer une réservation une fois sa date dépassée.

<img width="322" height="401" alt="image" src="https://github.com/user-attachments/assets/ede7903b-3297-4588-8750-e20ea854d5b2" />


## Écrire une application Python, en suivant les bonnes pratiques de programmation
3. Séance 1 — Base OO
Principes orienté-objet : définir, instancier et utiliser.

J'ai créé la classe réservations.
→ https://github.com/EthanScherli/MiamCorp/blob/main/Reservations.py 

### 4. Séance 2 — @property
@property : utilisation des getters et setters.

5. Séance 2 — Containers
Structures de données en Python (listes, dictionnaires, ensembles, tuples…).

J'ai créé la base de donnée qui va nous être utile afin d'enregistrer les informations des utilisateurs, des réservations et des tables disponibles du restaurant.
pour cela j'ai utilisé Sqlite via le programme VSCode.

<img width="2360" height="640" alt="image" src="https://github.com/user-attachments/assets/c9eca01c-0d28-4923-b040-57b5159765d1" />


<img width="271" height="430" alt="image" src="https://github.com/user-attachments/assets/f266202c-c681-42a7-a3a6-3fe37ca4889b" />

<img width="695" height="228" alt="image" src="https://github.com/user-attachments/assets/4e4dc569-a962-44d7-87d6-66e9ea2eba88" />

<img width="526" height="488" alt="image" src="https://github.com/user-attachments/assets/5ae360e3-4197-4edd-a67f-5fa9bf805b6c" />

<img width="754" height="319" alt="image" src="https://github.com/user-attachments/assets/3b9f9f59-db3f-48ef-b4ee-a47e6c67ed0e" />



→ https://github.com/EthanScherli/MiamCorp/blob/main/Gaston_db.sqlite 

### 6. Séance 2 — Exception
J'ai codé une exception qui permet de vérifier que le nombre de personnes indiquées ne dépasse pas la capacité de la table choisie.
(CapaciteTableDepasseeError)

--> https://github.com/EthanScherli/MiamCorp/blob/main/application.py 

### 7. Séance 2 — Avancé
Utilisation d’au moins trois fonctionnalités parmi :

* J'ai modifié la fonction "voirReservation" afin que le Chef Gourmet puisse avoir accès a toutes les réservations lorsqu'il se connecte en tant qu'admin.

--> https://github.com/EthanScherli/MiamCorp/blob/main/application.py 

* J'ai ajouté une vérification afin qu'on ne puisse pas réserva une table si le nombre de personne dépasse sa capacité.

<img width="989" height="581" alt="image" src="https://github.com/user-attachments/assets/6742c17c-3df9-4296-978e-35bf5556ec30" />

-->https://github.com/EthanScherli/MiamCorp/blob/main/application.py

* J'ai ajouté une vérification afin qu'on ne puisse pas réserver une table qui n'existe pas.

<img width="890" height="341" alt="image" src="https://github.com/user-attachments/assets/d860f8f3-a073-4e4e-a0d6-aa8fccc5c01e" />

-->https://github.com/EthanScherli/MiamCorp/blob/main/application.py

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
1) test qui vérifie que la capacité de la table n'est pas depassée.

<img width="747" height="293" alt="image" src="https://github.com/user-attachments/assets/49c86a88-a23a-4833-a3fe-3a43f02702e5" />

-->https://github.com/EthanScherli/MiamCorp/blob/main/test_unitaire.py 

2)test qui vérifie que l'id de la table existe.

<img width="765" height="878" alt="image" src="https://github.com/user-attachments/assets/e3e792e3-8217-489e-9ba3-fa573a160353" />

-->https://github.com/EthanScherli/MiamCorp/blob/main/test_unitaire.py

Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
Expliquer votre apport dans le projet :

J'ai fait l'interface graphique de notre application.
Pour cela, j'ai utilisé tkinter via vscode.
Le chef Gaston Gourmet nous a fait part de sa volonté d'avoir une interface chaleureuse et gourmande qui fait penser à l'ambiance de son restaurant. 

<img width="469" height="430" alt="image" src="https://github.com/user-attachments/assets/f51874f9-0535-4641-86e2-90a626a4fe68" />


Afin que les client puissent avoir une meilleure idée de la table qu'ils choisissent, on a opté pour faire le choix de table via un schéma.
Les tables déja réservées a l'heure prévue se mettent en rouge afin de pas avoir de doubles réservations.

<img width="1171" height="865" alt="image" src="https://github.com/user-attachments/assets/fbd31001-5765-44a5-8f6c-d176a97ff42d" />

--> discussion avec le chef afin de comprendre la disposition de son restaurent.

<img width="746" height="363" alt="image" src="https://github.com/user-attachments/assets/3b95b9a7-49f5-4f6a-a650-839010e10faa" />

--> plan utilisé pour permettre aux clients de choisir leur table.

→ https://github.com/EthanScherli/MiamCorp/blob/main/interface.py 

en pratique
dans l’organisation
### 10. Séance 3 — Git
Expliquer votre usage de Git :

format de noms de commits
nombre de commits
utilisation de branches
autres éléments pertinents
## Bonus
Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

Quantité de travail exceptionnelle
Qualité du travail remarquable
Concepts avancés bien utilisés
Réalisation particulièrement intéressante → ajouter lien GitHub
Explications claires et structurées
Description sous forme de User Story
## Exemples supplémentaires possibles :
Application communiquant via des sockets
Application exploitant une base de données
Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
Programmation concurrente
Packaging complet d’une application (exécutable autonome)
Mise en place d’un système de logs adéquat
Workflow collaboratif Git (branches parallèles)
Automatisation d’étapes DevOps (CI/CD)
Pipeline avec GitHub Actions
Script automatisant des tâches système
...
Dernière mise à jour : [date]