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
- interactif : gestion des exercices interactifs
- json : liste des exercices et traductions
- lib : tous les fichiers partagés et qui à terme doit remplacer modules
- modules : fichiers partagés en provenance de la v2, ce qui est spécifique à la v3 doit aller dans lib

# Stores

- src/components/store.ts pour stocker toutes les informations partagées entre les composants 
- src/modules/context.js déjà utilisé dans la v2 permet de partager des états entre les exercices
    - context.versionMathalea (2 ou 3)
    - context.isHtml (pour différencier la sortie Html de la sortie LaTeX)
    - context.isDiaporama (pour différencier l'affichage en sortie diaporama)
    - ...


