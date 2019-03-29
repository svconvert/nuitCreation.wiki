## I- Introduction
Les styles CSS (Cascading Style Sheets) permettent de positionner les éléments HTML dans la page, de choisir couleurs, polices, fonds, soulignés, bref, l'apparence générale de la page HTML. Grâce aux styles CSS, on peut définir des apparences différentes selon le media qui affiche la page : par exemple cacher certaines parties (les menus par exemple) lorsqu'on envoie la page vers l'imprimante, ou agrandir et déplacer les éléments si on visionne la page sur un téléphone portable. Pour aller plus loin, on peut également créer des animations en CSS, bref, c'est un outil très puissant qu'il ne faut pas négliger.

## II- Styler les textes
1. Dans le tag (c'est pas bien)   
`<h2 style="color:green; background-color:cornflowerblue">Mon titre pas beau</h2>`
2. Dans la balise `<style>` : c'est mieux   
Les sélecteurs : `tag`, `classe` ou `id`   
Choisir une police et une taille de base que l'on met donc dans le tag `<body>`.
3. Idéalement dans un fichier .css séparé    
... Pour qu'on puisse réutiliser nos styles d'une page à l'autre   
`<link rel="stylesheet" href="styles/styles.css">`
```    
font-size:36px;   
font-family:"Segoe UI",Arial,sans-serif;   
font-weight:400;margin:10px 0   
```

## III- Styler le header et le footer.
Passer dans une feuille de styles.   
Le tag `div` sert souvent de conteneur   
Positionner un tag   
`position: relative ou fixed`   
`width`, `top`, `bottom`, `z-index`, `background-color`   
Utiliser les outils du développeur pour voir ce que l'on fait en temps réel.

## IV- Styler les blocs de chaque création
`float: left ou right`
`width` en %
`padding` `margin`

## V- Voir le résultat sur mon portable.
Gasp ! Ça ne va pas du tout !   
On va arranger ça avec les media queries.   
`@media all and (max-width: 480px)`

## VI- Champs libre pour modifier le look de notre page.

