**<a id="1" href="#1">#</a> Message d'erreur :**

![Conflit-0](https://user-images.githubusercontent.com/85620848/155876508-c19a376a-f83a-40fc-b5d1-f3478306475b.png)

Ce n'est pas un message d'erreur ! Il vous dit juste que ça c'est bien passé ! (et qu'il aimerait un petit commentaire). Il suffit de faire ctrl + x pour quitter, la fusion sera effective quand même :)

---
**<a id="2" href="#2">#</a> Message d'erreur :**

![Erreur-1](https://user-images.githubusercontent.com/85620848/155876536-c8f5bd66-7ac6-449f-8ddc-cb04a3f49f34.png)

**Description de l'erreur :**
* Vous avez des fichiers enregistrés avec des modifications
* Vous n'avez pas commit les modifications
* Vous essayez de changer de branche
* Si vous changez de branche, vos modifications non commit seront perdues

**Solution :**
* Vous pouvez choisir de commit vos modifications si vous êtes prêt à le faire :
    * `git commit -am "message de description du commit"`
* Si vous n'êtes pas prêt à commit, vous pouvez mettre de côté vos modifications pour les reprendre plus tard :
    * `git stash` pour mettre de côté
    * faites ce que vous avez à faire
    * une fois que vous avez terminé, revenez sur votre branche avec `git checkout laBrancheOuJaiEuLeMessageDErreur`
    * puis ressortez tous vos fichiers avec `git stash pop`
---
**<a id="3" href="#3">#</a> Message d'erreur :**

![Erreur-2](https://user-images.githubusercontent.com/85620848/155876566-6d8ed813-d3f5-45ac-ac21-62993923c470.png)

**Description de l'erreur :**
* Vous avez essayé de **Pull Request** une branche sur github
* Il y a un conflit

**Solution :**
* Vous pouvez poursuivre le merge et laisser Rémi Angot gérer le conflit si vous n'êtes pas à l'aise
* Vous pouvez aussi le gérer vous-même : pour le soulager d'une part, et d'autre part si le conflit concerne un fichier sur lequel vous êtes en train de travailler, vous pourrez décider d'adapter votre code en fonction de ces nouvelles informations.
    * `git checkout master` pour se positionner sur le master
    * `git pull` pour le mettre à jour
    * `git checkout laBranqueQueJeVeuxPullRequest` pour se repositionner sur la branche avec qu'on veut **Pull Request**
    * `git merge master` pour la fusionner (merge) avec le master
    * Suivre ensuite les [instructions pour gérer un conflit de merge](https://coopmaths.fr/documentation/tutorial-Utiliser_git_en_ligne_de_commandes.html#12)

---
**<a id="4" href="#4">#</a> Message d'erreur :**

![Erreur-3](https://user-images.githubusercontent.com/85620848/155876587-3ff88102-0863-4fe2-9cb3-8f43dc318c47.png)

**Description de l'erreur :**
* Vous avez lancé `pnpm run build:dicos` ou `pnpm start`
* Il y a un problème dans le dictionnaire des exercices aléatoires
* Ça arrive souvent après un merge

**Solution :**
* Reconstruire le dictionnaire des exercices aléatoires :
    * `pnpm run build:dicos` dans un terminal pour le faire
    * On enregistre le(s) fichier(s)
    * Et voilà !

---
**<a id="5" href="#5">#</a> Message d'erreur :**

![Erreur-4](https://user-images.githubusercontent.com/85620848/155876616-432a9dce-5fa2-44aa-8d2c-83785afab392.png)

**Description de l'erreur :**
* Vous avez voulu mettre à jour une branche autre que master
* Vous avez oublié de préciser qu'il fallait la mettre à jour à partir du dépôt distant "origin"

**Solution :**
* Lancer
    * `git pull origin nomDeLaBranche` dans un terminal

---
**<a id="6" href="#6">#</a> Message d'erreur :**

![Erreur-5](https://user-images.githubusercontent.com/85620848/155876622-0b460481-5c21-4f55-8820-a2488031987f.png)

**Description de l'erreur :**
* Vous avez lancé un `pnpm i` (par exemple lors de la première installation)
* Il y a un souci avec le serveur de certificats de votre système Linux

**Solution :**
* Lancer
    * `sudo apt-get install --reinstall ca-certificates` dans un terminal
    * puis à nouveau `pnpm i`

---
**<a id="7" href="#7">#</a> Message d'erreur :**

![Erreur-6](https://user-images.githubusercontent.com/85620848/155876626-50ceb75e-9615-4f9e-b4ce-aa5f5f3095b2.png)

**Description de l'erreur :**
* Vous avez voulu installer pnpm en lançant `npm install -g pnpm` ou `sudo npm install -g pnpm`
* pnpm est déjà installé

**Solution :**
* Il n'y a rien à faire, c'est bon ! pnpm est installé !