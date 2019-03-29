# Definition
Le HTML (Hyper Text Mark-up Langage) n'est pas vraiment un langage de programmation. Il s'agit plutôt d'un langage permettant de décrire la façon dont est structuré le contenu de vos pages Web. Cette information est utilisée par les navigateurs Web (Safari, Edge, Internet Explorer, Chrome, Firefox...) pour afficher correctement la page. 

# Balises HTML

"Mark-up" signifie "balise" en anglais, car ce langage utilise des "balises" ouvrantes et fermantes pour délimiter les différentes parties structurantes de la page. C'est un peu comme quand on crée un jardin: avant de faire quoique ce soit, on délimite les différents massifs avec des cordes et on indique avec un signe quelle terre doit etre mise dans ce massif, le type de fleur qui doit y être planté...

En HTML ces balises sont utilisées pour entourer des zones de contenu et indiquer que le contenu ainsi délimité doit faire l'objet d'un traitement particulier

`<p>Ce projet est vraiment int&acuteressant</p>`

Dans cet exemple `<p>` est une balise ouvrante indiquant le début d'un paragraphe, `</p>` est la balise fermante associée indiquant la fin du paragraphe.
Il existe des balises pour indiquer beaucoup de choses différentes. Cette [page](https://jaetheme.com/balises-html5/#main) liste l'ensemble des balises disponibles en HTML5 et comprises par quasiment tous les navigateurs Web.

Il est bien sûr possible d'empiler les différentes balises comme dans cet exemple:

`<p>Ce projet est <em>vraiment</em> int&eacuteressant</p>`

A l'intérieur de ce paragraphe, je souhaite mettre en avant le mot "vraiment" en utilisant la balise `<em>` (em = emphasize = mettre en avant). J'ai donc introduit une balise ouvrante `<em>` alors que je n'ai pas encore fermé la balise `<p>`. 

Comme certains caractères ont un sens particulier en HTML, par exemple le caractère `<` qui est utilisé pour les balises, il faut trouver un moyen de différencier l'usage de ce caractère pour une balise ou simplement pour l'utiliser dans un contenu. On appelle cela gérer les caractères spéciaux. Voici une [liste](https://www.scriptol.fr/creation-site-web/accents-html.php) des caractères spéciaux et la façon de les gérer en HTML5. C'est pour cette raison que dans l'exemple précédent, on a remplacé le e accent aigü par `&eacute`

Pour votre culture, sachez que, informatiquement, l'analyse d'un fichier HTML, notamment le compte/décompte des balises ouvrantes et fermantes mène a une structure de données de type arbre, et le contenu est au niveau des feuilles de l'arbre. C'est le rôle du navigateur Web de créer cet arbre et de l'utiliser pour afficher correctement le contenu.

## Attributs de balise

Les balises peuvent avoir des attributs, avec la syntaxe suivante:

`<nom_de_balise attribut="toto"> </nom_de_balise>`

Voici quelques exemples:

`<p class="ma_classe">Le contenu</p>`: un attribut `class` est ajouté à la balise de paragraphe. Nous verrons que cet attribut permet d'associer un style particulier à ce paragraphe.

`<a href="https://www.qwant.com/?l=fr" title="Aller sur le site de Qwant">Lien vers le moteur de recherche Qwant.</a>`: un attribut `href` est associé à la balise d'ancre pour indiquer que cette ancre permet de définir un lien hyper text vers l'URL `https://www.qwant.com/?l=fr`

# Un premier exemple de page très simple

Voici un exemple de page le plus simple qu'on puisse imaginer, qui affiche tres simplement une page ayant pour pour titre "Ma page de test" et comme contenu la phrase "Salut à tous!"

`<!DOCTYPE html>`   
`<html>`   
  `<head>`   
    `<meta charset="utf-8">`   
    `<title>Ma page de test</title>`   
    `<link rel="stylesheet" href="style.css">`  
  `</head>`   
  `<body>`   
    `<p>Salut à tous!</p>`   
  `</body>`   
`</html>`   

## Balise `<html>`
Toute page HTML commence par une balise ouvrante `<html>` et se termine par la balise fermante correspondante `</html>`

## Balise `<head>`
Le contenu de la balise `<head>` permet de définir des infos qui ne vont pas être affichées mais qui seront utiles principalement:
*  pour les moteurs de recherche pour référencer la page, 
*  par le navigateur pour connaitre les conventions utilisées, les liens vers les feuilles de style CSS

## Balise `<body>`
La balise `<body>` contient le contenu à afficher. Bien sûr, le contenu lui même est structuré par de multiples sous-balises permettant d'expliquer auw navigateurs Web comment afficher le contenu, quel importance donner à tel cadre, à tel mot... 

# HTML 5: vers plus de sémantique

Au début de HTML, les balises permettait de donner des indications sur la manière d'afficher le contenu, mais sans donner d'information sur la nature/le rôle du contenu. Au lieu de dire "Cette partie c'est ma barre de navigation" et ensuite de spécifier éventuellement comment afficher cette barre de navigation, on disait simplement directement, avec des balises HTML adaptées "Affiche ce texte en haut, sur 5 cases et avec le texte en gras". Le résultat est le même mais on a perdu une information "sémantique" ("Cette partie est une barre de navigation"), qui aurait pu etre utile au navigateur et surtout aux moteurs de recherche.

En attribuant un rôle à chaque partie du contenu grâce au HTML5 sémantique, nous pouvons rendre la page beaucoup plus claire et plus facile à indexer pour les moteurs de recherche. Pour ce nouveau standard, des balises sémantiques ont été introduites, qui permettent de dissocier:
* la nature des différentes parties du document, l'information sémantique
* du style et de la mise en forme, qui pourra même être externalisée dans le CSS

Ce sont les balises suivantes:
* `<body>`
* `<main>`
* `<nav>`
* `<section>`
* `<aside>`

![](https://github.com/svconvert/nuitCreation/blob/master/imagesWiki/html5-semantique-finale-kalicube.png)

# Formatter du texte

## Titres et niveaux de titres

Les titres sont encapsulés par des balises "headings"  `<hN>Titre</hN>` (h pour heading) avec un chiffre N indiquant le niveau de titre, de 1 à 6: 1 indique un très gros titre, 6 un petit sous titre.

`<h1>Titre très important</h1>`


`<h6>Petit sous-titre quelque part dans le document</h6>`

Typiquement, un document structuré, un peu à la manière de vos plans de disserte, ressemble à cela:

`<h1>Le transhumanisme</h1>`

`<p>Par Raymond Kurzweil</p>`

`<h2>Chapter 1: La mort, c'est pas cool</h2>`

`<p>Ca serait sympa de ne plus mourir, non?</p>`

`<h2>Chapter 2: Et si on utilisait la science pour arrêter de mourir?</h2>`

`<p>Les avancées technologiques nous permettraient peut-être d'être immortels</p>`

`<h3>Les mutations génétiques</h3>`

Cela donne:

<h1>Le transhumanisme</h1>

<p>Par Raymond Kurzweil</p>

<h2>Chapter 1: La mort, c'est pas cool</h2>

<p>Ca serait sympa de ne plus mourir, non?</p>

<h2>Chapter 2: Et si on utilisait la science pour arrêter de mourir?</h2>

<p>Les avancées technologiques nous permettraient peut-être d'être immortels</p>

<h3>Les mutations génétiques</h3>

<p>J'ai entendu parler d'une révolution technologique appelée CRISPR-Cas9 qui pourrait bien nous aider à lutter contre la mort et le vieillissement</p>

Toujours en lien avec cette idée d'introduire de la sémantique dans la description, mieux vaut utiliser les balises de titre `<h1>` plutôt que d'indiquer directement comment doit apparaitre ce titre

Ceci:

`<h1>Ceci est un titre de haut niveau</h1>`

est mieux que cela:

`<span style="font-size: 32px; margin: 21px 0;">Ceci est un titre de haut niveau</span>`

même si l'affichage sera probablement identique. Dans le premier cas, le navigateur dispose d'une information supplémentaire sur la façon dont il doit considérer le contenu texte "Ceci est un titre de haut niveau".

## Listes

Il existe 3 types de listes:
* listes ordonnées `<ol>` (ol = ordered list)
* listes non ordonnées `<ul>` (ul = unordered list)
* listes de description `<dl>` (dl = description list)

### Liste non ordonnée

Dans ce cas, l'ordre des éléments n'a pas d'importance particulière. C'est par exemple le cas pour une liste de courses comme celle ci:

`<ul>`   
  `<li>lait</li>`   
  `<li>oeufs</li>`   
  `<li>pain</li>`   
  `<li>jus de fruit</li>`   
`</ul>`      

Cela donne:

<ul>  
  <li>lait</li>   
  <li>oeufs</li>   
  <li>pain</li>
  <li>jus de fruit</li>
</ul>


En utilisant la balise `<ul>` vous donnez de l'information sémantique au navigateur, mais vous n'indiquez pas précisément comment doit etre affichée la liste: avec des points, de petites étoiles rouge... Cela pourra être fait proprement dans le CSS.

### Liste ordonnée

Il faut utiliser `<ol>` quand l'ordre des éléments a une importance. 

`<ol>`      
  `<li>Va jusqu'au rond-point</li>`    
  `<li>Prends la deuxième sortie</li>`   
  `<li>Continue tout droit jusqu'au prochain carrefour</li>`   
  `<li>Prends à gauche</li>`   
  `<li>Le supermarché sera 200 mètres plus loin sur ta droite</li>`   
`</ol>`   

Cela donne

<ol>   
  <li>Va jusqu'au rond-point</li>   
  <li>Prends la deuxième sortie</li>
  <li>Continue tout droit jusqu'au prochain carrefour</li> 
  <li>Prends à gauche</li>   
  <li>Le supermarché sera 200 mètres plus loin sur ta droite</li>   
</ol>

En utilisant la balise `<ol>` vous donnez de l'information sémantique au navigateur (cette liste est une liste ordonnée), mais vous n'indiquez pas précisément comment doit etre affichée la liste ordonnée: avec 1) 2) 3), i) ii) iii), a) b) c)... Cela pourra être fait proprement dans le CSS.

### Liste descriptive

C'est un type de liste un peu différent, correspondant à une énumération descriptive. Pour chaque élément de la liste, il y a deux balises supplémentaire à utiliser:
* `<dt>` qui encapsule le terme qui va être décrit
* `<dd>` qui encapsule la description associée au terme

`<dl>`  
  `<dt>Limites physiques</dt>`  
  `<dd>L'humain vieillit, peut être malade, meurt, a des performances physiques limitées</dd>`
  `<dt>Limites émotionnelles</dt>`  
  `<dd>L'humain est sujet à la dépression, l'angoisse, la colère.</dd>`  
  `<dt>Limites intellectuelles</dt>`  
  `<dd>L'humain est très mauvais pour mémoriser de grandes quantités de données chiffrées, pour analyser des gros volumes de données complexes et hétérogènes. L'humain a de nombreux biais cognitifs.</dd>`  
`</dl>`

Ce qui donne:
<dl>  
  <dt>Limites physiques</dt>  
  <dd>L'humain vieillit, peut être malade, meurt, a des performances physiques limitées</dd>
  <dt>Limites émotionnelles</dt>  
  <dd>L'humain est sujet à la dépression, l'angoisse, la colère.</dd>
  <dt>Limites intellectuelles</dt>
  <dd>L'humain est très mauvais pour mémoriser de grandes quantités de données chiffrées, pour analyser des gros volumes de données complexes et hétérogènes. L'humain a de nombreux biais cognitifs.</dd>  
</dl>

## Mise en forme: gras, italique et souligné

Comme on essaie de faire du HTML sémantique, en toute logique, on ne devrait plus donner des indications de police dans le HTML, mais donner de l'information sémantique avec des indications de style à part dans la feuille CSS. 

 Petit rappel explicatif des différentes balises :
*   `<i> `: Indique une portion de texte "décalée" du contenu principal (par défaut en italique)
*   `<b>` : Indique un texte mis en valeur différemment (par défaut en gras)
*   `<em>` : Indique une portion de texte affectée par une emphase.
*   `<strong>` : Indique une mise en exergue plus forte (renforcement)


La confusion réside dans le fait que les navigateurs ont en règle générale adopté un rendu italique pour la balise `<em>` et une mise en gras pour la balise `<strong>`. Or, ce choix conventionnel des navigateurs ne repose sur aucune règle établie : dans le futur, ils pourraient très bien décider d'afficher `<strong>` en taille de caractère agrandie ou `<em>` avec un retrait à gauche et en couleur, etc.

Il faut reconnaître que les balises `<i> `et `<b>` n'apportent aucun sens (sémantique) au document contrairement aux éléments `<strong>` et `<em>` qui sont des mises en exergue. Or il faut bien comprendre qu'une mise en italique et une mise en gras n'implique pas forcément que le texte doit être plus important. Si c'est souvent le cas, il ne faut pas penser que les balises sont équivalentes.

Dans la plupart des cas, les balises `<i> `et `<b>` sont utilisés pour donner de l'importance au texte, de façon visuelle. L'emploi des balises `<strong>` et `<em>` est donc tout à fait pertinent selon la force que l'on veut conférer au texte déterminé.

Par contre, il ne faut pas préjuger du rendu que va choisir le navigateur. Il est préférable de préciser la mise en forme désirée via les styles CSS (`font-style: italic` et `font-weight: bold`). Selon les autres cas, et selon le sens donné à l'élément, les balises `<dfn>`, `<var>`, `<cite>`, `<samp>`, `<code>` ou  `<span>` sont bien plus pertinentes.

## Mise en forme "customisée": balises `<div>` et `<span>`

Les éléments `<div>` et `<span>`, en conjonction avec les attributs `id` et `class`, offrent un mécanisme générique qui rajoute de la structure aux documents. Ces éléments définissent le contenu comme étant en-ligne `<span>` ou de bloc `<div>` mais n'imposent aucune autre expression de présentation sur le contenu. Ainsi, les auteurs peuvent utiliser ceux-ci en conjonction avec les feuilles de style, l'attribut lang, etc., pour exploiter HTML selon leurs besoins et leurs goûts propres.

Dans le HTML:
`<p>Un texte affiché <span class="italique">en italique</span></p>`

et dans le CSS
`.italique {font-style: italic;}`

# Afficher des images

La syntaxe est la suivante:

`<img src="images/mon_image.jpg"`
     `alt="Mince... mon image ne s'affiche pas"`
     `width="400"`
     `height="341"`
     `title="Une super image">`

Les attributs ont le sens suivant:
* `src`: URL de l'image à afficher
* `alt`: texte à afficher à la place de l'image au cas où le navigateur ne parviant pas à afficher l'image
* `width` et `height`: dimensions de l'image à afficher
* `title`: texte qui va apparaitre quand on passe la souris sur l'image... pas recommandé

Si vous souhaitez présenter cette image sous la forme d'une figure avec une légende, vous pouvez utiliser la nouvelle balise HTML5 `<figure>`:

`<figure>`
  `<img src="images/mon_image.jpg"`
       `alt="Mince... mon image ne s'affiche pas"`
       `width="400"`
       `height="341">`

  `<figcaption>Une super image.</figcaption>`
`</figure>`

# Créer des liens hypertext

Une ancre permet d'associer du contenu à d'autre contenus, d'autres références. La balise qui permet de baliser du contenu comme ancre est `<a>`

`<p>Je crée un lien vers le site Web du lycée`   
`<a href="https://lyceejeanrenou-lareole.net/"`   
   `title="Lien vers le site du lycée">Page web du lycée Jean Renou</a>.`   
`</p>`    

`<p>Je peux aussi référencer un document PDF stocké dans mon dépôt GitHub`
`<a href="images/doc.pdf"`
   `title="Lien vers une ressource PDF de mon site">Lien vers mon devoir de philo</a>.`
`</p>`

`<p>Je peux aussi référencer une autre page de mon site stockée dans mon dépôt GitHub`   
`<a href="images/page3.html"`   
   `title="Lien vers la page suivante">Suivant</a>.`   
`</p>`   

`<a href="mailto:toto@gmail.com">Envoyer un email à Toto</a>`




