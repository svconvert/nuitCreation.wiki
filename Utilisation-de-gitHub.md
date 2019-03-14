# Présentation rapide
Github est un outils de versioning très complet.
Il permet de partager les fichiers d'un projet tout en sauvegardant l'historique des contributions de chaque membre de l'équipe. Il n'y a ainsi plus à craindre que le travail de l'un ne soit écrasé par celui de l'autre.
Nous n'utiliserons pas toutes les fonctionnalités. Nous nous en servirons pour partager nos fichiers, conserver des informations utiles (ici, dans le wiki) et publier notre travail dans les [gh-pages](https://svconvert.github.io/nuitCreation/)
Nous pourrons également utiliser l'[outil de gestion de projet](https://github.com/svconvert/nuitCreation/projects/1) qui est très facile à prendre en main et très ludique

# Installation

1. Créer un compte [GitHub](https://github.com/)
2. Installer git : suivre cette [procédure](https://fr.atlassian.com/git/tutorials/install-git#windows), jusqu'à l'étape 4.
3. Récupérer le repository : dans un terminal, naviguer jusqu'à un dossier prêt à recevoir notre répertoire de travail, puis lancer la commande : `git clone https://github.com/svconvert/nuitCreation.git`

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
