* Rendre le site responsive (Sylvain)
* Gérer le this.comment
* Ajouter une 2e chance pour les exercices interactif quand l'unité est manquante
* Faire une ébauche graphique de la sortie LaTeX
* `.katex { font-size: 1em; }` à mettre ailleurs que dans index.html
* Gérer les tooltips avec sauts de ligne :
  *fait pour les tooltips du menu settings pour les formulaire de type texte*
* Terminer la gestion de l'affichage des aides
* Vérifier la gestion des polices
* Le zoom pourrait changer la taille des images des exercices statiques
* Fusionner les exercices statiques de la v2 et de la v3 car ils prennent beaucoup de place
* Fusionner le chargement des exercices la gestion de la lecture des paramètres
* Vérifier le refresh du navigateur sur la page d'aperçu du diaporama
* Sauvegarder le son préféré (url ou localStorage ?)
* Ajouter zoom à la page CAN
* Dans la recherche, ajouter l'exercice avec entrée si la recherche correspond à un identifiant ou s'il n'y a qu'une seule référence 
* Dans le modal pour la vue élève ajouter le lien (crypté) et le QR-Code
* Vérifier le refresh du navigateur sur la page d'aperçu du diaporama  
  MAJ => le bouton refresh dans la vue can efface le store et la page est donc vide : à réparer
* Bouton « Nouvelles données » sur l'aperçu
* Affichage dans Moodle avec enregistrement du score
* Vérifier intervalle dans le format interactif des questions MathLive
* ~~Diaporama, barre de progression à rendre smooth~~  
  *Ajouté directement au style du div une transition basée sur la variable* `currentDuration` *et liée à* `width`
* ~~Initialiser  la can avec le $globalOptions pour choice et shuffled~~
* ~~Sauvegarder le son préféré~~  
  *Le choix de mettre des cartons et/ou de mettre un son entre les questions est sauvegardé dans l'URL*
* ~~Dans Can, enlever les boutons d'actualisation~~
* ~~Refactorisation de la gestion des couleurs~~  
  *Ajout dans* `tailwind.config.cjs` *de noms de couleurs* `coopmaths-...` *afin de rendre plus simple le changement de thème.*
* ~~Mettre de la couleur en fond des corrections du diaporama~~  
  *J'ai changé la couleur bg-coopmaths-lightest et l'ai affecté aux fonds dans les exercices et le diapo.*
* ~~Ajout d'une rubrique « Nouveautés » dans la liste des exercices~~  
  *J'ai ajouté un objet Nouveautés avec les exos ayant un tag NEW ou MAJ directement dans l'objet découlant du référentiel*
* ~~Exercices interactif : affichage du score (ex 3L11)~~
* ~~En mode diaporama, affiche-t-on « question ou correction » ou « question et correction » ?~~  
  *Implémentation sur le bouton Correction d'un cycle  d'affichage Question → Question+Correction → Correction*
* ~~Débuguer défilement manuel~~
* ~~Bug : afficher la correction des exercices statiques (DNB)~~
* ~~QCM en ligne ou en colonne (voir https://coopmaths.fr/mathalea.html?ex=6N43-2,s=false,n=5,i=1&serie=cad6&v=exEtChoix&z=1)~~
* ~~Exercices interactif : cases à cocher, liste déroulante...~~
~~Ajouter une vue exercice par exercice dans des onglets (vue eval de la v2) : dans un modal, proposer le titre, le mode d'affichage (page unique, exo par exo, question par question), visibilité correction, interactif, feuille statique ou pas  
  Revoir barre navigation.~~  
* ~~Ajouter une vue question par question dans des onglets (diaporama en vue interactive, vue can de la v2)~~

### Exercices statiques

- Les annales de CRPE post 2022 ont un fond transparent. Est-ce qu'on garde ainsi ?

### Travail du mois de mars

* Responsive de la page d'accueil Mathalea
* Diaporama avec alternance question / correction 
* Nettoyage du code
* Problème de l'affichage des aides dans la V3 (voir `4p10`)
* Problème de l'apparition du menu de choix des exos lorsque que de nouvelles données sont chargées ou que le zoom est cliqué
* Couleurs textes correction + correction en mode mobile

### Travail du printemps

* Page d'accueil Coopmaths.fr 
* Partie statique, passage sveltekit, mdsvex
* 
