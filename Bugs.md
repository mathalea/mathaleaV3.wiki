# Bugs connus

### Affichage des exercices

- Réparer les vues élève par question avec les exercices statiques 
- Changer le nombre de questions ou des paramètres quand l'exercice est affiché peut créer un bug (exemple avec 3L10-2)
- Certains exercices ne s'affichent pas (cf 4G12-1)
- Vérifier les QCM can
- maths semble ne plus fonctionner de la même manière et être plus strict sur les type (voir 2F10-5 correction alternative). Il faudra vérifier tous les usages de mathjs (qui peuvent sans doute être remplacés).
- Gestion de this.aide
- Gestion des différents boutons et modaux d'aides des exercices (cf 6I11)
- Coups de pouce (cf 4A10)
- MG32
- Vérifier exo.customResulatat
- 1E15 (xCas)
- exercice cliquePoint en vue élève
- timeStamp pour les exercices avec aide
- 3F13-1 en vue élève
- Tous les exercices qui utilisent this.contenu plutôt que la liste des questions

### Recherche

- Les écritures mathématiques ne sont pas rendues par KaTeX

### Exercices CAN qui posent problème

Le plus souvent car le nombre de questions ne peut pas être modifié.

- can2G12
- can2L05
- can3L04
- canC3C05
- canc3N01
