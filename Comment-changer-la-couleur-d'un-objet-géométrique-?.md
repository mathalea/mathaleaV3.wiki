Si je suis le programmeur d'un exo utilisant un objet 2d, que je crée la droite (AB) que j'ai envie de la mettre en rouge :

1ère possibilité :
``` js
const AB = droite(A, B, '(AB)', 'red')
```
2ème possibilité :
``` js
const AB = droite(A, B)
AB.color = colorToLatexOrHTML('red')
```
Par contre, si je fais `AB.color = 'red'` alors boum ! j'ai tout faux !

**Remarques :**

- COULEUR peut être n'importe quelle couleur HTML, et il y en a ! Vous les trouverez en suivant [ce lien](https://www.w3schools.com/colors/colors_names.asp)
- On peut aussi utiliser un codage RGB HTML pour obtenir une couleur précise.
Par exemple, pour créer une droite de couleur "orange MathALÉA" : 
``` js
const AB = droite(A, B, '(AB)', '#F15929')
```