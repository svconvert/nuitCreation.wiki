# Présentation rapide
Github est un outil de gestion de projet très complet.
Il permet de partager les fichiers d'un projet tout en sauvegardant l'historique des contributions de chaque membre de l'équipe (on appelle cela le "versioning"). Plus de risque de détruire ou d'effacer le travail d'un collègue, et l'on peut toujours revenir en arrière si une erreur a été commise, ou analyser toutes les contributions depuis l'apparition d'un bug, pour retrouver le coupable :-)
Nous n'utiliserons pas toutes les fonctionnalités. Nous nous en servirons pour partager nos fichiers, conserver des informations utiles (ici, dans le wiki) et publier notre travail dans les [gh-pages](https://svconvert.github.io/nuitCreation/)
Nous pourrons également utiliser l'[outil de gestion de projet](https://github.com/svconvert/nuitCreation/projects/1) qui est très facile à prendre en main et très ludique. En outre, cet outil est très proche de ce qui est souvent utilisé en gestion de projet SI (Sciences de l'Information) dans le monde du travail (méthodes Agile).

# Installation

1. Créer un compte [GitHub](https://github.com/)
2. Installer git : suivre cette [procédure](https://fr.atlassian.com/git/tutorials/install-git#windows), jusqu'à l'étape 4.   
2bis. Si problème de ssh procédure :
```
ssh-keygen -t rsa -b 4096 -C "s.convert@free.fr"   
eval $(ssh-agent -s)   
ssh-add ~/.ssh/id_rsa
```
Créer le dossier .ssh dans users/nomUser
3. Récupérer le dépôt de notre projet : dans un terminal de commande, naviguer jusqu'à un dossier prêt à recevoir notre répertoire de travail avec les commandes, suivantes:
- `dir`: liste le contenu d'un répertoire (répertoire = dossier = folder)
- `chdir` : navigue dans un sous ou sur répertoire, puis lancer la commande : `git clone https://github.com/svconvert/nuitCreation.git`

# Git, dépôt "local" et dépôt "serveur"

Le projet est physiquement stocké sur un serveur (ici un espace de stockage mis à disposition par GitHub). Chaque contributeur a accès en réseau à ce serveur, dans notre cas par Internet.
Chaque contributeur peut rapatrier chez lui depuis le serveur une version courante du projet (clone) ou la mettre à jour (pull). Il envoie une commande au serveur pour demander à ce que toutes les informations du dépôt et son contenu lui soient envoyés et soient copiés quelque part sur sa machine dans un répertoire (dossier) de son choix.
Le contributeur travaille ensuite sur sa machine dans ce répertoire: il indique qu'il va apporter des modifications (souvent en créant sa propre branche, ce que nous verrons juste après) puis modifie des fichiers, en ajoute, en efface...etc A chaque instant, il peut "commiter", c'est à dire enregistrer un "état" de modification intermédiaire et lui associer un numéro unique. 
Une fois son travail terminé, il va "merger". Il met à jour son dépôt, puis va fusionner dans sa branche toutes les nouvelles modifications qui ont pu etre faites dans l'intervalle par les autres. Il doit parfois résoudre des conflits à la main mais généralement, si on "merge" régulièrement, ce travail de fusion est rapide.
Une fois que le contributeur s'est mis à jour et a rendu son travail compatible avec les nouveautés apportées par ses collègues, il renvoie le tout (il "push") sur le serveur central, soit sous sa branche, sois après avoir refusionné sa branche dans la branche principale si le développement est complètement terminé. Chaque "push" donne lieu a un nouveau numéro de commit. Tous les commits intermédiaires qu'aura pu faire le contributeur pour marquer les étapes de son travail seront visibles par les autres.

# Les branches

Les branches sont différents états de notre répertoire de travail.   
Chaque personne peut avoir une branche dans laquelle elle travaille. Quand elle est satisfaite de son travail, elle 'mélange' sa branche avec la branche 'master' qui est notre branche commune, censée ne contenir que du travail propre et terminé. Lorsque tout le monde est satisfait du travail contenu dans la branche 'master', on publie la branche `master` dans la branche `gh-pages` pour la voir apparaître en https [sur notre site](https://svconvert.github.io/nuitCreation/)   
   
**Je résume :**
* Branche principale `master`
* Banche du site internet `gh-pages`
* Branche de Gaston `gaston`
* Branche de test d'un code un peu ardu `testArdu` (en cas d'échec, on abandonne la branche et on en refabrique une à partir de la branche `master` qui est restée propre) 

# Le principe
1. Je récupère le répertoire de travail (on dit "cloner")
2. Je me crée une branche
3. Dans ma branche, je fais de modifications au répertoire de travail.
4. Je suis content de mon travail, je le mets dans le master pour le partager avec les autres et le sauvegarder.
5. Je récupère le master car il contient également le travail des autres
6. Je recommence à travailler dans ma branche avec les derniers travaux de tous.
 
# Les commandes

* Cloner le répertoire de travail : `git clone https://github.com/svconvert/nuitCreation.git`
* Créer une nouvelle branche `git branch -b "nom branche"`
* Enregistrer son travail dans sa branche : `git add --all`
* Créer un commit (opération obligatoire avant de mélanger sa branche à une autre) : `git commit -m "Je dis ce que j'ai fait dans un petit message"`
* Publier son travail dans la branche principale : `git push origin nomDeMaBranche` Là, le travail de ma branche est en ligne, prête pour que chacun le récupère.
* Récupérer le master en ligne : 
1. Vérifier que le travail de la branche en cours est sauvegardé (git add... git commit... git push)
2. Se placer sur la branche `master` : `git checkout master`
3. Récupérer la branche `master` : `git pull`
4. Retourner dans sa branche : `git checkout "nomDeMaBranche"`
5. Mélanger le travail du master à ma branche : `git rebase master`

# Gestion du projet
Dans l'onglet "Projects", j'ai créé un projet vierge pour notre site. C'est ici que l'on pourra créer notre "cahier des charges" de manière ludique et que l'on pourra vérifier l'état d'avancement de notre projet.
Pour chaque tâche à accomplir :
1. Nous créons une "card" (cliquer sur le bouton "+" en regard de l'intitulé de la colonne "todo") Nous écrivons un texte court pour décrire la tâche qui doit être la plus granulaire possible (très petite), et nous l'affectons à une équipe.
2. Lorsque toutes les tâches auxquelles on peut penser sont mises sous forme de tâches, nous pouvons nous mettre au travail : chaque équipe choisit le premier travail auquel il veut s'atteler et place la card associée (drag and drop) dans la colonne "in progress" (la barre de progression du projet se met à jour)

# Les issues
Pour aller plus loin, nous pourrons également utiliser les issues : dans l'onglet issue. Lorsqu'on rencontre une erreur sur le site, on ouvre une issue (un ticket en quelque sorte). On lui donne un titre, on décrit précisément le problème, et on indique qui doit intervenir. L'issue peut être ajoutée au projet : cliquer sur `+ Add cards` en haut à droite de la page du projet et sélectionner l'issue.