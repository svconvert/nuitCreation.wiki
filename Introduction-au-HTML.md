Le HTML (Hyper Text Mark-up Langage) n'est pas vraiment un langage de programmation. Il s'agit plutôt d'un langage permettant de décrire la façon dont est structuré le contenu de vos pages Web. Cette information est utilisée par les navigateurs Web pour afficher correctement la page. 
"Mark-up" signifie "balise" en anglais, car ce langage utilise des "balises" ouvrantes et fermantes pour délimiter les différentes parties structurantes de la page. C'est un peu comme quand on crée un jardin: avant de faire quoique ce soit, on délimite les différents massifs avec des cordes et on indique avec un signe quelle terre doit etre mise dans ce massif, le type de fleur qui doit y être planté...

En HTML ces balises sont utilisées pour entourer des zones de contenu et indiquer que le contenu ainsi délimité doit faire l'objet d'un traitement particulier

`<p>Ce projet est vraiment int&acuteressant</p>`

Dans cet exemple `<p>` est une balise ouvrante indiquant le début d'un paragraphe, `</p>` est la balise fermante associée indiquant la fin du paragraphe.
Il existe des balises pour indiquer pleins de choses différentes. Cette [page](https://jaetheme.com/balises-html5/#main) liste l'ensemble des balises disponibles en HTML5 et comprises par les navigateurs Web.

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

