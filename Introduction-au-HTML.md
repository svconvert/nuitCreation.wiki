# Definition
Le HTML (Hyper Text Mark-up Langage) n'est pas vraiment un langage de programmation. Il s'agit plutôt d'un langage permettant de décrire la façon dont est structuré le contenu de vos pages Web. Cette information est utilisée par les navigateurs Web (Safari, Edge, Internet Explorer, Chrome, Firefox...) pour afficher correctement la page. 

# Balises HTML

"Mark-up" signifie "balise" en anglais, car ce langage utilise des "balises" ouvrantes et fermantes pour délimiter les différentes parties structurantes de la page. C'est un peu comme quand on crée un jardin: avant de faire quoique ce soit, on délimite les différents massifs avec des cordes et on indique avec un signe quelle terre doit etre mise dans ce massif, le type de fleur qui doit y être planté...

En HTML ces balises sont utilisées pour entourer des zones de contenu et indiquer que le contenu ainsi délimité doit faire l'objet d'un traitement particulier

`<p>Ce projet est vraiment int&acuteressant</p>`

Dans cet exemple `<p>` est une balise ouvrante indiquant le début d'un paragraphe, `</p>` est la balise fermante associée indiquant la fin du paragraphe.
Il existe des balises pour indiquer beaucoup de choses différentes. Cette [page](https://jaetheme.com/balises-html5/#main) liste l'ensemble des balises disponibles en HTML5 et comprises par quasiment tous les navigateurs Web.

Il est bien sûr possible d'empiler les différentes balises comme dans cet exemple:

`<p>Ce projet est <em>vraiment</em> int&acuteressant</p>`

A l'intérieur de ce paragraphe, je souhaite mettre en avant le mot "vraiment" en utilisant la balise `<em>` (em = emphasize = mettre en avant). J'ai donc introduit une balise ouvrante `<em>` alors que je n'ai pas encore fermé la balise `<p>`. 

Pour votre culture, sachez que, informatiquement, l'analyse d'un fichier HTML, notamment le compte/décompte des balises ouvrantes et fermantes mène a une structure de données de type arbre, et le contenu est au niveau des feuilles de l'arbre. C'est le rôle du navigateur Web de créer cet arbre et de l'utiliser pour afficher correctement le contenu.

# Un exemple de page très simple

Voici un exemple de page le plus simple qu'on puisse imaginer, qui affiche tres simplement une page ayant pour pour titre "Ma page de test" et comme contenu la phrase "Salut à tous!"

`<!DOCTYPE html>`   
`<html>`   
  `<head>`   
    `<meta charset="utf-8">`   
    `<title>Ma page de test</title>`   
  `</head>`   
  `<body>`   
    `<p>Salut à tous!</p>`   
  `</body>`   
`</html>`   
Toute page HTML commence par une balise ouvrante `<html>` et se termine par la balise fermante correspondante `</html>`
Le contenu de la balise `<head>` permet de définir des infos qui ne vont pas être affichées mais qui seront utiles principalement:
*  pour les moteurs de recherche pour référencer la page, 
*  par le navigateur pour connaitre les conventions utilisées, les liens vers les feuilles de style CSS

La balise `<body>` contient le contenu à afficher avec toutes les balises définissant la structuration du contenu.

