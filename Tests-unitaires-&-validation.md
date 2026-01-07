# Tests unitaires & validation

Cette page décrit la stratégie de tests mise en place afin de **valider le cahier des charges** et de garantir la **robustesse du logiciel**, conformément à l’exigence **NF3 – Robustesse**.


## Validation du cahier des charges

La validation du cahier des charges est réalisée à l’aide d’un **cahier de tests** qui permet de vérifier que chaque exigence fonctionnelle (F1 à F10) est correctement implémentée.

📄 **Cahier de tests** :  
https://docs.google.com/document/d/1P_20yUeJQC0s4P3myrW6YvKTgCeOlJ5VLEgTyn9Szew/edit?usp=sharing

***

## Tests unitaires

### Outil utilisé
Les tests unitaires sont réalisés avec **Jasmine**, une bibliothèque externe de test JavaScript.

Ils permettent de :
- tester les fonctions indépendamment les unes des autres,
- vérifier les résultats attendus,
- détecter les erreurs et régressions.

### Organisation des tests

Les tests sont regroupés dans le dossier `/spec/`

### Configuration Jasmine

La configuration sur trouve dans le fichier `/spec/support/jasmine.json
Rôle des paramètres :
- `spec_dir` : dossier contenant l’ensemble des tests unitaires
- `spec_files` : fichiers considérés comme des tests (*Spec.js)
- `helpers : []` : aucun script d’assistance global utilisé
- `random: false` : ordre d’exécution fixe pour faciliter le débogage et la reproductibilité

### Lancement des tests Jasmine

Merci de suivre la page installation avant de lancer les test unitaires.
Les tests unitaires peuvent être lancés depuis la racine du projet avec la commande :
```npm jasmine```