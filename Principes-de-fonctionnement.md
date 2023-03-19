# url

Les paramètres pour un exercice (les exercices sont séparés par le premier `&uuid` ou le premier `&id` rencontré)

- `uuid` : identifiant éternel d'un exercice
- `id` : identifiant dépendant du référentiel actuel, il n'est utilisé qu'en cas d'absence de l'uuid
- `s`, `s2`, `s3`, `s4` : les paramètres de l'exercice
- `n` : nombre de questions
- `alea` : clé pour l'aléatoire de l'exercice
- `i` : interactif ou pas
- `cd` : correction détaillée ou pas
- `cols` : nombre de colonnes
- `d` : durée pour le diaporama

Les paramètres globaux

- `v` : pour la vue (eleve, diaporama, latex...)
- `dGlobal` : temps identique pour tous les exercices du diaporama (a la priorité sur le paramètre d'exercice `d`)
- `nbVues` : nombre de vues pour le diaporama
- `shuffle` : ordre aléatoire pour le diaporama
- `choice` : nombre de questions à tirer au sort pour le diaporama
- `trans` : carton de transition pour le diaporama
- `sound` : son pour le diaporama
- `es` : réglages pour la vue élève avec un caractère par réglage presMode|setInteractive|isSolutionAccessible|isInteractiveFree
- `title` : titre pour la vue élève

# Principes de fonctionnement de l'interactivité

- Initialement l'interactivité se faisait exercice par exercice mais avec l'arrivée de la course aux nombres et maintenant les vues élève avec une question par page ou toutes les questions sur la même page il faut gérer la vérification des réponses question par question.
- Pour ne pas avoir à toucher les exercices provenant de la v2, les fonctions `setReponse` `ajouteChampTexteMathlive`... sont toujours rangées dans `src/modules`.
- Les composants de la v3 `ExerciceMathalea.svelte`, `ExerciceVueEleve.svelte` et `Eleve.svelte` utilisent la fonction `exerciceInteractif` issue de `src/lib/interactif/interactif.js`.
- Dans `src/lib/interactif/interactif.js` on retrouve les fonctions `verifExerciceMathLive`, `verifExerciceQcm`... qui s'exécutent au moment de l'appui sur le bouton « Vérifier les réponses »
- Chaque fonction verifExerciceXXX appelle ensuite une fonction pour vérifier une question.
- Pour les exercices Mathlive, c'est donc `verifQuestionMathlive` de `src/lib/interactif/mathlive.js` qui vérifie chacune des questions.
- Si on ajoute &triche dans l'url alors la console affichera les réponses à condition d'être sur localhost, ce qui sera pratique pour le débugage

# Json

- referentiel2022.json (généré par buildJson) pour le menu arborescent avec la liste de tous les exercices
- uuidsToUrl.json (généré par buildJson) pour le chargement des exercices dans Mathalea.ts
- refToUuid.json (généré par buildJson) pour le champ de saisie des références dans le Header2
- codeToLevelList.json (fichier manuel) pour les titres des niveaux du menu (si absence de référence, pas de titre mais le niveau apparait bien)
- levelsThemesList.json (fichier manuel) pour les titre des thèmes par niveau (si absence de référence, pas de titre mais le thème apparait bien)

# Structure des répertoires

- components : gestion de l'interface avec les fichiers .svelte 
- exercices
- exercicesStatiques : pour toutes les annales
- json : liste des exercices et traductions
- lib : tous les fichiers partagés à partir de la v3 et qui à terme doit remplacer modules
- modules : fichiers partagés en provenance de la v2, ce qui est spécifique à la v3 doit aller dans lib

Lorsqu'on modifie un exercice ou une fonction de modules sans vouloir affecter la v2, il faut faire :

```js
if (context.versionMathalea > 2) {

}
```

# Stores

- src/components/store.ts pour stocker toutes les informations partagées entre les composants 
- src/modules/context.js déjà utilisé dans la v2 permet de partager des états entre les exercices
    - context.versionMathalea (2 ou 3)
    - context.isHtml (pour différencier la sortie Html de la sortie LaTeX)
    - context.isDiaporama (pour différencier l'affichage en sortie diaporama)
    - ...


