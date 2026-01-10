# Architecture logicielle

Cette page décrit l'organisation architecturale du projet, les flux de données et les choix de conception.

## Vue d'ensemble

L'application suit une **architecture modulaire en couches** avec un point d'entrée unique (`menu.js`).

```
┌─────────────────────────────────────┐
│         Interface CLI               │
│      (menu.js, menuLogin.js)        │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Couche Actions                 │
│  (actions/*.js)                     │
│  - chercherQuestions                │
│  - creerExamen                      │
│  - genererVCard                     │
│  - simulerExamen                    │
│  - verifierExamen                   │
│  - visualiserProfil                 │
│  - comparerProfils                  │
│  - gererInfosPersonnelles           │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Couche Utilitaires & Parsers      │
│  - GiftParser.js                    │
│  - utils/statsExamen.js             │
│  - utils/colors.js                  │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Couche Données                 │
│  - SujetB_data/ (questions GIFT)    │
│  - examens/ (examens générés)       │
│  - actions/account.json (comptes)   │
│  - database_profils.json (stats)    │
│  - vcards/ (fichiers VCard)         │
└─────────────────────────────────────┘
```

## Composants principaux

### Point d'entrée (`menu.js`)

Le fichier `menu.js` constitue le point d'entrée unique de l'application.

Il gère :
* l'authentification via `menuLogin.js`,
* l'affichage des menus différenciés (enseignant / étudiant),
* le routage vers les actions appropriées.

### Couche Actions (`actions/`)

Chaque fonctionnalité métier est encapsulée dans un module dédié :

| Module | Responsabilité | Spec associée |
|--------|----------------|---------------|
| `chercherQuestions.js` | Recherche par mot-clé, navigation par unité/page | F1 |
| `creerExamen.js` | Sélection interactive et composition d'examens | F2 |
| `genererVCard.js` | Génération de fichiers VCard pour enseignants | F3 |
| `verifierExamen.js` | Validation du nombre et de l'unicité des questions | F4 |
| `visualiserProfil.js` | Génération de graphiques HTML (Vega-Lite) | F5 |
| `simulerExamen.js` | Passation interactive d'un examen | F6 |
| `comparerProfils.js` | Comparaison avec la base de référence | F7 |
| `gererInfosPersonnelles.js` | Modification/suppression de compte | Extension |

**Principe** : chaque action est une fonction asynchrone exportée par défaut, acceptant un objet `readline` optionnel pour faciliter les tests.

### Parseur GIFT (`GiftParser.js`)

Module central pour la manipulation des fichiers GIFT.

**Fonctions principales** :
```javascriptreadGiftFile(path) → Array<string>
parseGiftQuestion(block) → QuestionObject
```


**Structure d'une question parsée** :
```javascript{
title: string,
text: string,
answers: Array<string>,
correctAnswers: Array<string>,
type: 'multiplechoice' | 'shortanswer' | 'cloze' | 'matching' | 'truefalse' | 'unknown',
choices: Array<{text: string, correct: boolean}> | null,
matchingPairs: Array<{left: string, right: string}> | null,
raw: string,
display: string
}
```

### Utilitaires (`utils/`)

#### `utils/statsExamen.js`
* Calcul des statistiques (nombre total, répartition par type)
* Filtrage des consignes (questions sans réponses, mots-clés spécifiques)
* Mappings pour l'affichage (`typeMapping`, `colorMapping`)

#### `utils/colors.js`
* Codes ANSI pour la colorisation du terminal
* Fonctions utilitaires (`error()`, `success()`, `warning()`, etc.)

## Flux de données

### Exemple : Création d'un examen (F2)
```[text](url)
menu.js → creerExamen()
↓
discoverSujetStructure() → Scan SujetB_data/
↓
Sélection interactive → Unité → Page → Fichier → Questions
↓
readGiftFile() → Lecture des blocs GIFT
↓
parseGiftQuestion() → Parsing et filtrage des consignes
↓
composeExamFromBlocks() → Validation (15-20 questions, unicité)
↓
saveExamToDir() → Écriture dans examens/
```

### Exemple : Comparaison de profils (F7)
```
Lecture examen utilisateur → calculateExamStats()
↓
Chargement database_profils.json
↓
Calcul des moyennes nationales
↓
Génération spec Vega-Lite → Graphique en barres groupées
↓
Création HTML + auto-ouverture navigateur
```

## Gestion de l'état

L'application est **stateless** au niveau des modules :
* pas de variables globales partagées,
* chaque action reçoit ses dépendances explicitement,
* les données persistantes sont stockées en JSON (`account.json`, `database_profils.json`).

**Avantages** :
* testabilité accrue,
* absence d'effets de bord entre actions,
* facilité de parallélisation future.

## Patterns de conception

| Pattern | Utilisation | Localisation |
|---------|-------------|--------------|
| **Façade** | `menu.js` masque la complexité des actions | Point d'entrée |
| **Strategy** | Différents menus selon le rôle utilisateur | `menuPrincipal()` |
| **Factory** | `parseGiftQuestion()` crée différents types de questions | `GiftParser.js` |
| **Template Method** | Structure commune des actions (init, process, save) | Modules `actions/` |

## Gestion des erreurs

Stratégie adoptée :
* **try-catch** systématique dans les actions principales,
* validation précoce des entrées utilisateur,
* messages colorés pour distinguer erreurs/succès/avertissements,
* retours gracieux : pas d'arrêt brutal, retour au menu.

Exemple :
```javascripttry {
const content = composeExamFromBlocks(selectedBlocks);
// ...
} catch (e) {
console.error(${colors.red}Erreur : ${e.message}${colors.reset});
// Retour au menu, pas de process.exit()
}
```

## Évolutivité

L'architecture facilite :
* **ajout de nouvelles actions** : créer un module dans `actions/`, l'exporter dans `index.js`,
* **nouveaux formats d'export** : isoler la logique dans `utils/`,
* **support multilingue** : centraliser les messages dans un fichier de ressources,
* **interface web** : réutiliser les modules `actions/` avec Express/Fastify.