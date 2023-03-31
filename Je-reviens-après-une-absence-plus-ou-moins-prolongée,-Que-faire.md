# Première opération : récupérer tous les commits qu'on a loupé en notre absence
Saisir dans le terminal 
```
git checkout master
git pull
```

_On peut aussi utiliser Visual Studio, dans l'onglet « Contrôle de code source », après avoir basculé sur la branche master, effectuer la synchronisation._

# Deuxième opération : installer d'éventuelles nouvelles librairies
Toujours dans le terminal :

```
pnpm i
```

# Troisième opération : Créer une nouvelle branche et basculer dessus
Jeter un oeil à la page [Coder un exercice classique](https://github.com/mathalea/mathalea/wiki/Coder-un-exercice-classique) peut être une bonne idée !

Ou si vous voulez vous lancer directement dans la création d'un exercice :
```
git checkout -b maNouvelleBranche
```
et c'est parti !