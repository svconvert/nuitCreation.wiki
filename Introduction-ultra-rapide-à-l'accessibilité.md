Ultra-rapide parce qu'on a trop de choses à faire. Pourtant l'accessibilité est très importante. Obligation légale pour les sites publiques et morale pour les privés.

# Introduction
L'accessibilité, c'est permettre aux personnes handicapées d'accéder à un site. On dirait qu'on parle d'un monument ou d'une administration, hé bien c'est pareil pour les sites internet. On a des moyens de rendre nos sites accessibles aux aveugles et aux sourds.   
[Article "Comment les aveugles utilisent-ils internet ?" du Nouvel Obs](https://www.nouvelobs.com/les-internets/20150729.OBS3338/comment-les-aveugles-utilisent-ils-internet.html)   

# Le b.a. ba
1. Les images   
Les aveugles ne peuvent pas voir les images, nous devons donc **éviter absolument de mettre du texte utile sous forme d'image**. Tous nos textes doivent être écrits. Pour les images "décoratives", nous devons ajouter, dans toutes nos balises `<img...>` **l'attribut `alt`** dans lequel on met une rapide description de l'image.   
Il faut également, pour les gens qui voient très mal, faire attention au contraste. On ne met pas une police bleu ciel sur un fond bleu roy. Idem pour les images, elles doivent p^être bien contrastées. Certains site proposent même des versions très contrastées pour leurs visiteurs mal-voyants.
2. Les liens   
Il faut qu'ils soient très clairement identifiés, dans la balise `<a...>` et du texte qui explique clairement où on va entre le `<a>` et le `</a>`   
Il ne doit pas y en avoir trop dans une page.
3. Les vidéos   
Pour les sourds, les vidéos doivent être sous-titrées. Ou alors on ajoute un texte qui explique ce qui se passe dans la vidéo.

# Plus...
Bien entendu, il existe des tas d'autres recommandations, mais elles exigent un bon niveau de HTML. Les liens d'évitement, permettent d'aller directement de chapitre en chapitre, penser la navigation au clavier.   
Il existe enfin la norme "Aria" qui permet d'ajouter des attributs aux balises pour donner davantage de sens.