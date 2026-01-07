# Fonctionnalités du logiciel

Cette page présente les fonctionnalités proposées telles que définies dans le cahier des charges et implémentées via le menu principal de l’application.

Les fonctionnalités disponibles dépendent du **rôle** de l’utilisateur : enseignant ou étudiant.


## Authentification & rôles

Au lancement du logiciel, une **connexion utilisateur** est requise.

Deux rôles sont présents:
- **Enseignant**
- **Étudiant**

Le rôle détermine les options accessibles dans le menu principal.


## Fonctionnalités pour les enseignants

Les fonctionnalités suivantes sont accessibles après connexion avec un compte enseignant.


### Recherche et visualisation de questions  
**(F1 – Recherche de questions / F2 – Visualisation de questions)**

- Recherche de questions dans une banque de questions GIFT
- Filtrage selon différents critères
- Affichage du texte complet des questions et des réponses

---

### Création d’un examen  
**(F3 – Sélection de questions / F4 – Génération de fichier GIFT)**

- Sélection progressive de questions
- Constitution d’un examen
- Génération d’un fichier **.gift** conforme au format GIFT


### Génération d’un fichier vCard  
**(F5 – Génération de fichier vCard)**

- Création d’un fichier **.vcf** contenant les informations de l’enseignant
- Fichier conforme aux standards vCard


### Vérification de la qualité d’un examen  
**(F7 – Contrôle des doublons / F8 – Vérification du nombre de questions)**

- Vérification de l’unicité des questions (absence de doublons)
- Vérification du nombre de questions (entre 15 et 20)
- Affichage de messages de validation ou d’erreur


### Visualisation du profil d’un examen  
**(F9 – Génération de profil d’un examen)**

- Analyse de la répartition des types de questions
- Génération d’un **fichier HTML** contenant un graphique
- Visualisation du profil dans un navigateur


### Comparaison de profils d’examens  
**(F10 – Comparaison de profils)**

- Comparaison entre le profil d’un examen et celui de la banque de questions
- Mise en évidence des écarts de répartition
- Aide à l’évaluation de la qualité pédagogique d’un examen

***

## Fonctionnalités pour les étudiants

Les fonctionnalités suivantes sont accessibles après connexion avec un compte étudiant.

### Simulation de passation d’un examen  
**(F6 – Simulation d’examen)**

- Chargement d’un fichier d’examen GIFT
- Présentation des questions une par une
- Saisie des réponses par l’étudiant
- Calcul du score final
- Affichage d’un bilan des réponses


## Correspondance menu ↔ fonctionnalités

Le menu principal (`menu.js`) agit comme un **routeur** :
- chaque option du menu appelle une action spécifique,
- chaque action correspond à une ou plusieurs exigences fonctionnelles du cahier des charges.
