### Pour modifier la taille du symbole qui représente un point
``` js
const traceA = tracePoint(A) // On stocke le symbole dans la variable traceA
traceA.taille = context.isHtml ? 2 : 1 // Dans cet exemple, on lui met une taille de 2 en HTML et une taille de 1 sinon (en LaTeX par exemple)
```

#### Remarque : 
Ne pas oublier d'ajouter `traceA` aux objets à passer à `mathalea2d()` (`objetsEnonce` par exemple)