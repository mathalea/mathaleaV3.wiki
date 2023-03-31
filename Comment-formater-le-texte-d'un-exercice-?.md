## Texte "normal" (en dehors des $)
- `texteCentre(TEXTE)` centre le TEXTE
- `texteGras(TEXTE)` met le TEXTE en gras
- `texteEnCouleur(TEXTE)` met le TEXTE en orange
- `texteEnCouleur(TEXTE, COULEUR)` met le TEXTE en COULEUR
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
- `texteEnCouleurEtGras(TEXTE)` met le TEXTE en orange et en gras
- `texteEnCouleurEtGras(TEXTE, COULEUR)` met le TEXTE en COULEUR et en gras
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal

## LateX (entre des $)
- `miseEnCouleur(TEXTE, COULEUR)` met le TEXTE en COULEUR
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
- `miseEnEvidence(TEXTE, COULEUR)` met le TEXTE en COULEUR et en gras
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
  - par exemple, si on veut juste mettre le TEXTE en gras et le garder en noir on peut faire `miseEnEvidence(TEXTE, 'black')`

## Quelles couleurs ?
COULEUR peut être n'importe quelle couleur HTML, et il y en a ! Vous les trouverez en suivant [ce lien](https://www.w3schools.com/colors/colors_names.asp)

Ou alors un codage RGB HTML pour obtenir une couleur précise.
Par exemple `'#F15929'` pour créer une droite de couleur "orange MathALÉA"