# Installation & utilisation de l'application

Cette page décrit comment installer, configurer et utiliser le projet.  

## Prérequis

Avant toute installation, assurez-vous que les éléments suivants sont disponibles sur votre machine :

- **Node.js** installé  
  Vérification possible avec :
  ```bash
  node -v 

- **npm** (fourni avec Node.js)
  Vérification :

  ```bash
  npm -v
  ```
* Un terminal :

  * Windows : Invite de commandes / PowerShell
  * macOS : Terminal
  * Linux : Terminal

## Récupération du projet

1. Cloner le dépôt GitHub :

```bash
git clone https://github.com/ABBAH-GL02/GL02_SOFTMAKERS.git
```

2. Se placer dans le dossier du projet :

```bash
cd GL02_SOFTMAKERS
```


## Installation des dépendances

Dans le dossier du projet, exécuter la commande :

```bash
npm install
```

**Cette étape est obligatoire avant tout lancement.**


## Lancement du logiciel

L’application se lance depuis le terminal.

```bash
npm start
```

Les deux commandes démarrent le menu de connexion de l’application.


## Connexion (login)

Au démarrage, l’application affiche une **page de connexion** demandant à l’utilisateur de s’authentifier.

Deux profils sont disponibles pour tester le logiciel :

### Connexion professeur

* **Identifiant** : `pierre`
* **Mot de passe** : `1234`

Ce profil permet d’accéder aux fonctionnalités destinées aux enseignants :

* recherche et sélection de questions,
* génération d’examens GIFT,
* génération de vCard,
* analyse et profilage d’examens.

### Connexion étudiant

* **Identifiant** : `jean`
* **Mot de passe** : `2345`

Ce profil permet d’accéder aux fonctionnalités étudiantes :

* simulation de passage d’un examen,
* consultation des résultats et du score.

## Navigation dans l’application

Une fois connecté :

* la navigation se fait **via des menus textuels**
* l’utilisateur sélectionne les actions en entrant un numéro
* les messages d’erreur et de validation sont affichés directement dans le terminal

Les options disponibles dépendent du **rôle** (professeur ou étudiant).


## Arrêt du programme

Pour quitter l’application :

* fermer le terminal


## Problèmes courants

* **Erreur au lancement**
  → Vérifier que `npm install` a bien été exécuté

* **Identifiants incorrects**
  → Utiliser exactement les identifiants fournis ci-dessus
