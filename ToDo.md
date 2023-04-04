* Rendre le site responsive (Sylvain)
* Réparer clicFigure en vue élève
* Mettre un ascenseur pour toute la page à droite
* Effet hover des checkbox de settings.svelte à modifier (pour les paramètres sup et suivants)
* Gérer le this.comment
* Améliorer l'ordre des exercice (5P14 avant 5P14-1)
* Prévoir 2 colonnes sur des exercices (comme 6G11-1) en sortie diaporama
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
* Ajouter MG32 (pour 3G22)
* Dans la recherche, ajouter l'exercice avec entrée si la recherche correspond à un identifiant ou s'il n'y a qu'une seule référence 
* Dans le modal pour la vue élève ajouter le lien (crypté) et le QR-Code
* Vérifier le refresh du navigateur sur la page d'aperçu du diaporama  
  MAJ => le bouton refresh dans la vue can efface le store et la page est donc vide : à réparer
* Bouton « Nouvelles données » sur l'aperçu
* Affichage dans Moodle avec enregistrement du score
* Vérifier intervalle dans le format interactif des questions MathLive

### Exercices statiques

- Les annales de CRPE post 2022 ont un fond transparent. Est-ce qu'on garde ainsi ?

### Travail du mois de mars

* ~~Responsive de la page d'accueil Mathalea~~
* Diaporama avec alternance question / correction 
* Nettoyage du code
* ~~Problème de l'affichage des aides dans la V3 (voir `4p10`)~~
* ~~Problème de l'apparition du menu de choix des exos lorsque que de nouvelles données sont chargées ou que le zoom est cliqué~~
* ~~Couleurs textes correction + correction en mode mobile~~

### Travail du printemps

* Page d'accueil Coopmaths.fr 
* Partie statique, passage sveltekit, mdsvex

### Vue LaTeX

Paramétrer exercice par exercice : 

* interligne
* nombre de colonnes
* choisir le nombre de questions par colonne ?
* pouvoir forcer un saut de page avant un exercice 

Paramètres globaux : 
* forcer noir et blanc
* changement de fontes
* changement de marges
* encadrement ou pas
* multicolonnes
