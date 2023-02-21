- Rendre le site responsive (Sylvain)
- Questions avec liste déroulante (Rémi)
- Ajouter un paramètre d'url &eleve=1 pour masquer les boutons de réglages
- Gérer le this.comment
- Faire une ébauche graphique de la sortie LaTeX
- Gérer les tooltips avec sauts de ligne
- Sur la page d'accueil, indiquer les nouveautés ou mettre un niveau « Nouveautés »
- Ajouter une vue exercice par exercice dans des onglets (vue eval de la v2)
- Ajouter une vue question par question dans des onglets (diaporama en vue interactive, vue can de la v2)
- Exercices interactif : cases à cocher, liste déroulante...
- Exercices interactif : affichage du score (ex 3L11)
- Terminer la gestion de l'affichage des aides
- Bug : afficher la correction des exercices statiques (DNB)
- QCM en ligne ou en colonne (voir https://coopmaths.fr/mathalea.html?ex=6N43-2,s=false,n=5,i=1&serie=cad6&v=exEtChoix&z=1)


### Diapo

- Améliorer le style de la vue « Can »
- Mettre de la couleur en fond des corrections du diaporama
- Ajouter zoom à la page CAN
- Débuguer défilement manuel
- Sur la page d'accueil du diapo, prévoir un défilement manuel avec checkbox
- En mode diaporama, affiche-t-on « question ou correction » ou « question et correction » ?
- Vérifier le refresh du navigateur sur la page d'aperçu du diaporama
- Bouton « Nouvelles données » sur l'aperçu
- Diaporama, barre de progression à rendre smooth
- Initialiser  la can avec le $globalOptions pour choice et shuffled
- Sauvegarder le son préféré (url ou localStorage ?)
- Dans Can, enlever les boutons d'actualisation
- Gérer une graine différente par série en multivues pour pouvoir aléatoiriser qu'une série

### Fruit des discussions Rémi + Sylvain

* ~~Mettre de la couleur en fond des corrections du diaporama~~  
  *J'ai changé la couleur bg-coopmaths-lightest et l'ai affecté aux fonds dans les exercices et le diapo.*
* ~~Ajout d'une rubrique « Nouveautés » dans la liste des exercices~~  
  *J'ai ajouté un objet Nouveautés avec les exos ayant un tag NEW ou MAJ directement dans l'objet découlant du référentiel*
* Ajouter zoom à la page CAN
* ~~Débuguer défilement manuel~~
* Sur la page d'accueil du diapo, prévoir un défilement manuel avec checkbox
* ~~En mode diaporama, affiche-t-on « question ou correction » ou « question et correction » ?~~  
  *Implémentation sur le bouton Correction d'un cycle  d'affichage Question → Question+Correction → Correction*
* Ajouter une vue exercice par exercice dans des onglets (vue eval de la v2) : dans un modal, proposer le titre, le mode d'affichage (page unique, exo par exo, question par question), visibilité correction, interactif, feuille statique ou pas  
  Revoir barre navigation.   
  Dans le modal, possibilité d'avoir le lien et le QR-Code
* Ajouter une vue question par question dans des onglets (diaporama en vue interactive, vue can de la v2)
* Vérifier le refresh du navigateur sur la page d'aperçu du diaporama  
  MAJ => le bouton refresh dans la vue can efface le store et la page est donc vide : à réparer
* Bouton « Nouvelles données » sur l'aperçu
* ~~Diaporama, barre de progression à rendre smooth~~  
  *Ajouté directement au style du div une transition basée sur la variable* `currentDuration` *et liée à* `width`
* ~~Initialiser  la can avec le $globalOptions pour choice et shuffled~~
* ~~Sauvegarder le son préféré~~  
  *Le choix de mettre des cartons et/ou de mettre un son entre les questions est sauvegardé dans l'URL*
* ~~Dans Can, enlever les boutons d'actualisation~~
* Exercices interactif : cases à cocher, liste déroulante...
* ~~Exercices interactif : affichage du score (ex 3L11)~~
* Affichage des aides
* Bug : afficher la correction des exercices statiques (DNB)
* ~~Refactorisation de la gestion des couleurs~~  
  *Ajout dans* `tailwind.config.cjs` *de noms de couleurs* `coopmaths-...` *afin de rendre plus simple le changement de thème.*
