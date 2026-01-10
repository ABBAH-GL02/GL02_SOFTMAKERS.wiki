# Limites et pistes d'amélioration

Cette page identifie les limitations actuelles du projet et propose des pistes d'amélioration pour l'application. Cela ne prends pas en compte les améliorations et corrections de bug présentes dans les différentes branches, mais uniquement code qui a été rendu.

## Limites actuelles

### Parser GIFT

**Robustesse**
Le système de parsing repose sur des expressions régulières sensibles aux variations de syntaxe. L'absence de validation stricte du format GIFT entraîne des erreurs silencieuses pour certains blocs malformés. Ces faiblesses créent un risque de parsing incorrect sans notification à l'utilisateur, ce qui peut compromettre l'intégrité des examens générés.

### Interface utilisateur

**UI fonctionnelle**
La navigation dans l'application se fait par index numérique, sans possibilité de recherche avancée avec filtres multiples ou tri. Les utilisateurs ne bénéficient d'aucune prévisualisation des questions avant de les ajouter à un examen, et la sélection se fait question par question, ce qui s'avère très fastidieuse.


## Pistes d'amélioration

**P1 : Sécurisation**
Une amélioration importante consiste à implémenter le hachage des mots de passe, ce qui éliminera la vulnérabilité du stockage en clair dans le code.

**P2 : Amélioration UX**
L'expérience utilisateur étant pour le moins limité par l'interface via ligne de commande, il reste quand même des améliorations possible, notamment pendant la création d'un examen.

**P3 : Tests complets**
L'augmentation de la couverture de tests serait intéressante pour garantir la stabilité de l'application, et diminuer les potentielles cas d'erreurs que pourrait rencontrer les utilisateurs.

**P4 : Version web**
Le développement d'une interface web permettrait une expérience utilisateur beaucoup simple, tant pour l'accessibilité de l'application, que pour l'utilisation en elle-même.