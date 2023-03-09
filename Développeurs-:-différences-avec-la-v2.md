# Principe général

 - On clone le dépôt https://github.com/mathalea/mathaleaV3 dans un nouveau répertoire.
 - On ouvre ce répertoire dans son éditeur de code préféré. 
 - `pnpm install` pour mettre à jour toutes les dépendances.
 - `pnpm start` pour tester le site en local.
 - `pnpm makeJson` après la création d'un nouvel exercice

# En-tête des fichiers

Les deux lignes ci-dessous sont à remplir par le développeur.


```js
export const ref = '3G20' // En cas d'absence, l'exercice ne sera pas présent dans les menus
export const uuid = '4efg' // On obtient un nouvel uuid avec `pnpm getNewUuid`
```

La ref, traditionnellement égale au nom du fichier et qui suit une convention pour que l'exercice soit bien rangé, doit être unique et pourra être modifiée dans le futur.
L'uuid doit être unique et éternelle, on ne le modifie en aucun cas.

Pour obtenir un uuid, il suffit de taper `pnpm getNewUuid` dans le terminal.

Seuls les exercices rangés dans les niveaux peuvent être exécutés. On n'utilise plus le répertoire beta.
Pour essayer un exercice en cours de développement, il suffit de lui mettre un uuid et de mettre ?uuid=... dans l'url.

Pour cacher un exercice, il suffit de ne pas lui mettre de ref.

Après avoir créé un fichier aven un uuid ou lorsqu'on met à jour la ref, le titre ou la date, il faut faire `pnpm makeJson` (mais on a gardé `pnpm build:dicos` pour ne pas casser l'habitude) pour mettre à jour les références de l'exercice.