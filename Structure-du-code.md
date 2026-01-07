# Structure du code

Cette page présente l’organisation générale du projet et le rôle des principaux fichiers et dossiers.


## Arborescence du projet

```
/actions            # Implémentation des fonctionnalités (logique métier)
/examens            # Fichiers d’examens au format GIFT
/profil_examen      # Profils d’examens générés (HTML)
/scripts            # Scripts utilitaires de test dev
/spec               # Tests unitaires (Jasmine)
/utils              # Fonctions utilitaires (ex : couleurs CLI)
/vcards             # Fichiers vCard générés

GiftParser.js       # Parsing et lecture du format GIFT
database_profils.json # Données de référence pour la comparaison de profils
menu.js             # Point d’entrée de l’application (menu principal)
menuLogin.js        # Gestion de la connexion utilisateur
package.json        # Configuration npm et dépendances
Sujet_B_ABBAH_cc_1.pdf # Cahier des charges

```


## Point d’entrée

- **`menu.js`** est le point d’entrée du projet.
- Il initialise l’interface CLI, gère la connexion et affiche les menus selon le rôle (enseignant / étudiant).
- Les actions du menu sont déléguées au dossier `actions/`.

---

## Dossier `actions/`

Le dossier `actions/` regroupe les fonctionnalités du logiciel :
- recherche et sélection de questions,
- génération d’examens GIFT,
- génération de vCard,
- simulation d’examen,
- vérification et analyse des examens.

Chaque action correspond à une option du menu.

## Dossier `utils/`

Le dossier `utils/` regroupe des **fonctions utilitaires réutilisables**, indépendantes des menus et de l’interface CLI.  

## Dossiers de données et de sorties

- **`examens/`** : fichiers GIFT générés
- **`vcards/`** : fichiers vCard générés
- **`profil_examen/`** : fichiers HTML de profil d’examen

---

## Dossiers `script/` et `spec/`

Le dossier `scripts/` contient des **scripts de développement et de vérification rapide**.  
Ils ne font pas partie du fonctionnement normal de l’application et ne sont **pas appelés depuis le menu principal**.

Le dossier `spec/` contient des **tests unitaires jasmine**.  
Se réferer à la page [Tests unitaires & Validation](https://github.com/ABBAH-GL02/GL02_SOFTMAKERS/wiki/Tests-unitaires-&-validation)
