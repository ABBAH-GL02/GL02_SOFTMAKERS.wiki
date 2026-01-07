# Technologies & choix techniques

L’application fonctionne **sans serveur**, **sans base de données**, et s’exécute localement sur la machine de l’utilisateur. les données sont stockées en format JSON.

## Langage & environnement

### JavaScript (Node.js)
Le projet est développé en **JavaScript** et s’exécute avec **Node.js** en utilisant principalement les **modules ES**.
**Pourquoi ce choix :**
- Exécution multiplateforme (Windows / Linux / macOS) demandée dans le cahier des charges
- Gestion simple des entrées/sorties terminal

### Utilisation des Modules ES
Les **modules ES** sont le système moderne de gestion des fichiers en JavaScript. L’utilisation des modules ES remplace l’ancien système `require`.  
Ce système permet de **structurer le code en fichiers indépendants**, chacun ayant une responsabilité claire.  

## Modules Node.js utilisés

- **readline/promises**  : Menus et saisie utilisateur dans le terminal
- **fs/promises**  : Lecture des fichiers GIFT, écriture des fichiers générés (GIFT, vCard, HTML)
- **path**  : Gestion des chemins de fichiers (portable multi-OS)
- **process**  : Entrées/sorties standard et détection du système
- **url**  : Gestion des chemins en ES Modules

## Bibliothèques externes

- **vcards-js**  : Génération de fichiers **vCard (.vcf)** conformes aux standards
- **jasmine** : Framework de tests unitaires

## Modules internes

- **colors.js**  : Centralise les couleurs pour l’interface CLI

## Visualisation des statistiques

- **Vega-Lite (par HTML généré)**  : Utilisé pour afficher les profils d’examen
