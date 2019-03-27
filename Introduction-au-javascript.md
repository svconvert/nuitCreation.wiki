# Introduction

Javascript est le langage informatique qui permet de rendre les pages html dynamiques.   
Javascript est écrit dans la page HTML (ou importé dans) et s'exécute directement dans le navigateur, sur le poste de la personne qui regarde la page. Pour des raisons de sécurité bien évidentes, javascript (côté client) est très limité : pas de lecture ni d'écriture sur le disque dur (sauf les cookies, mais très sécurisé), pas d'envoi de mail, pas de sauvegarde de données personnelles, ...

Javascript permet notamment de manipuler les différents éléments de formulaire, d'associer des actions aux différents événements qui arrivent sur la page, de modifier du texte, d'ajouter ou supprimer des paragraphes, de changer l'url d'une page, de faire un diaporama, des menus tiroirs, des menus déroulants, des fenêtres modales... De modifier les styles... D'écrire des algorithmes complexes...

Javascript existe depuis le tout début du Web. Il a énormément évolué, il existe plein de librairies qui le complètent ou l'améliorent en fonction de l'utilisation qu'on veut en faire. L'une de plus connues est JQuery. Pour le côté serveur, c'est à dire le code qui s'exécute à l'endroit où le site est hébergé, il existe maintenant une possibilité de programmer également en javascript (nodejs) et sans aller aussi loin, on peut interroger des fonctions serveur directement en javascript depuis une page HTML (Ajax) Tout ça pour dire que Javascript est et va rester très longtemps un incontournable du web.

# Les sélecteurs
Comme pour le CSS, javascript accède aux éléments de la page grâce à des **sélecteurs**.
`document.getElementById("unId")`   
`document.getElementsByClassName("uneClass")`   
`document.getElementsByName("unName")`   
`document.getElementsByTagName("unTag")`   

# Les événements
Une fonction javascript ne se lance pas toute seule, elle doit attendre un appel. Les fonctions sont toujours appelées par des **événements**. Un événement est quelque chose qui arrive à la page HTML ou à un de ses éléments. Voici quelques événements en vrac : `onLoad`, `onClick`, `onChange`, `onMouseOver`, `onMouseOut`, `onKeyDown`, `onKeyUp`, `onFocus`, `onBlur`, ...

# Ecrire du javascript
## Où ?
Dans le tag `<script language="javascript"></script>`    
ou dans un fichier nommé avec l'extension `.js` et importé dans la page grâce à la commande `<script src="myscript.js" type="text/javascript"></script>`   
Le tag `script` doit être placé à la fin de la page HTML
## Ecrire une fonction
```
function maFonction() {
   console.log("Salut à tous");
}
```
## Appeler la fonction
Placer l'événement dans un tag et appeler la fonction :   
```
<div onClick="maFonction()">Cliquer ici pour activer la fonction</div>
```
## Modifier du contenu
```
// Si le bouton est un élément quelconque (<div>, <span>...)
document.getElementById("contenu").innerHTML = "Mon nouveau texte";
// ou si le bouton est un élément de formulaire <button> <imput> ...
document.getElementById("element").value = "Mon nouveau texte";
```

# Pour aller plus loin

1. [W3School.com](https://www.w3schools.com/jsref) un site qui permet de tester du code fonctionnel de façon ludique
2. OpenClassRooms propose toute une sélection de cours dont plusieurs sur [Javascript](https://openclassrooms.com/fr/search?page=1&query=javascript)