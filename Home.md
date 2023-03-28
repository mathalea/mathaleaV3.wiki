La version 3 peut être testée sur [https://coopmaths.fr/beta](https://coopmaths.fr/beta)

# RoadMap

[Liste des fonctionnalités
](https://docs.google.com/spreadsheets/d/1fuXCzNlRXuPfhpwlvgWHpp-orGwRHmh57BzXiep00s8/edit#gid=0)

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

# Propositions d'améliorations

### Vue élève

* Une fois les exos choisis, proposer que les questions soient mélangées entre les exos. Ainsi Q2 de exo2 pourraitapparaître avant Q1 de exo1.
* Dans le mode 'une page par question', empêcher de zapper entre les questions. On impose (ou pas) un ordre des questions.
* Dans ce même mode, pourquoi ne pas proposer un mode graduel ? On ne peut passer à la question suivante que si la réponse a été vérifiée et est correcte. Si elle n'est pas correcte, alors cette même question est proposée avec de nouvelles données. Cela imposerait aux élèves de lire et comprendre la correction. Ce mode serait le mode "jeu vidéo". On passe à un level plus élevé que si on a réussi le level précédent.

### Exercices CAN qui posent problème

Le plus souvent car le nombre de questions ne peut pas être modifié.

- can2G12
- can2L05
- can3L04
- canC3C05
- canc3N01
