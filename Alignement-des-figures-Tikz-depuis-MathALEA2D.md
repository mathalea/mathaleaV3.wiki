Quand une figure est créée avec mathalea2d(params, mesObjets), on peut personnaliser les paramètres et passer des options TikZ

Par exemple, on peut aligner la figure pour qu'elle soit en dessous de la ligne de base :

params.optionsTikz = 'baseline={([yshift={-\\ht\\strutbox}]current bounding box.north)}'