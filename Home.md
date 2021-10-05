# 2021-JER-PO-Robocalypse
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/c90bf36b63b189d3531c435549c7c2dee971c726/graphique/exportation%20ai/plans%20de%20travail/titre.png)
## Table des matières
* [Introduction](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#introduction)
* [Présentation du jeu](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#pr%C3%A9sentation-du-jeu)
* [Déroulement du jeu](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#d%C3%A9roulement-du-jeu)
  * [Joueur Wii Board](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#joueur-wii-board)
  * [Boss](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#boss)
  * [Joueur HoloLens 1](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#joueur-hololens-1)
  * [Score](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#score)
* [Fonctionnement du jeu](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#fonctionnement-du-jeu)
  * [Environnement de travail](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#environnement-de-travail)
  * [Wii Board](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#wii-board)
  * [Hololens 1](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#hololens-1)
* [Matériel, logiciel et infrastructure](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#mat%C3%A9riel-logiciel-et-infrastructure)
  * [Liste matériel](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#r%C3%A9seau)
  * [Serveur Web](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#serveur-web)
    * [Mise en place](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#mise-en-place)
  * [Réseau](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#r%C3%A9seau)
  * [Passerelle](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#passerelle)
  * [Access Point](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#access-point)
* [Mise en place du jeu](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#mise-en-place-du-jeu)
* [Problème recontré](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#probl%C3%A8me-rencontr%C3%A9)
  * [Hololens](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki#hololens)

## Introduction
Notre projet portes ouvertes s'appelle Robocalypse, c'est un combat de boss en 3D aux graphisme cartoonesques. Le jeu se jouera à deux joueurs; un aura une Wii Board et l'autre un Hololens 1.

Le joueur doté de la Wii Board utilisera son corps afin de se déplacer dans le jeu.

Le joueur doté de l'Hololens 1 devra chercher des bonus, que seul lui verra, pour son coéquipier.
## Présentation du jeu
Nous avons pour but de créer un jeu de coopération. Les deux joueurs devront s’unir afin de terrasser Mr. Freeze.

Notre jeu se déroule après que l'intelligence artificielle ait pris le contrôle de la terre. Notre personnage essaye de fuir la terre à bord de sa fusée, mais il se fait vite rattraper par le vil Mr. Freeze.

Voici quelques éléments du jeu; Mr. Freeze, le joueur et le décor

<img src="https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/c90bf36b63b189d3531c435549c7c2dee971c726/graphique/exportation%20ai/boss/mr.freeze/mr.freeze.png" height="225">
<img src="https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/c90bf36b63b189d3531c435549c7c2dee971c726/graphique/exportation%20ai/joueur/astronaute/astronaute.png" height="225">
<img src="https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/c90bf36b63b189d3531c435549c7c2dee971c726/graphique/exportation%20ai/plans%20de%20travail/fond.png" height="225">

## Déroulement du jeu
### Joueur Wii Board
Vous ne pouvez pas cliquer sur le bouton « Jouer » tant que la personne avec l’HoloLens n’a pas fini son petit tutoriel qui consiste à appuyer 3 fois sur une cible.
La personne qui joue avec la Wii Board doit attendre que vous appuyez sur le bouton « Jouer » du menu et seulement ensuite elle se place sur la Wii Board.
Ensuite la partie se lance, la personne esquive grâce à la Wii Board. Elle doit communiquer à son partenaire si un obstacle lui barre la route ou si le visage du boss change de couleur.
Leur but est de marquer le plus de point. Pour y arriver, ils peuvent détruire des obstacles et tirer sur le boss (le tir est automatique, il faut seulement mettre la bonne couleur).
À la fin du temps, le boss explose et on est amené sur le menu des scores. Pour retourner au menu principal, il faut cliquer sur le hublot.
### Boss
Le boss aura deux types de visage (bleu et magenta). Les projectiles du joueur devront être de la même couleur que celui-ci pour marquer des points.
### Joueur Hololens 1
La personne met le casque et la partie commencera quand elle aura fait son tutoriel qui consiste à appuyer 3 fois sur une cible.
Dès que la personne terminée, elle change de vue et elle voit les différents objets devant elle.
La personne doit écouter ce que son coéquipier lui demande pour pouvoir marquer le plus de point
La personne peut toucher les différents objets tels que : 
* La carotte avec une cible, permet de détruire les carottes
* La pizza avec une cible, permet de détruire les pizzas en face du joueur
* La batterie bleue, change la couleur du tir en bleu (permet de marquer des points si le visage du boss est lui aussi bleu)
* La batterie rouge, change la couleur du tir en rouge (permet de marquer des points si le visage du boss est lui aussi rouge)

Quand le temps est écoulé, le joueur est ramené au menu avec le tutoriel de la cible.

### Score
Le score du duo s'incrémentera à chaque fois qu'il détruit un aliment ou qu'il touche le boss, attention à la couleur de ce dernier. Le score se décrémentera à chaque fois que le personnage à l'écran se fait toucher par le boss.
## Fonctionnement du jeu
### Environnement de travail
Pour réaliser ce projet, nous avons choisi de créer notre jeu dans Unity, nous créons nos scripts dans Rider ou Visual Studio Code 2019.

Les dessins ont été réalisés sur Adobe Illustrator.
### Wii Board
La Wii Board servira à un joueur de se déplacer dans le jeu.:
* En mettant du poids sur la gauche de la Wii Board, le personnage dans le jeu de déplacera sur la gauche.
* En mettant du poids sur la droite de la Wii Board, le personnage dans le jeu de déplacera sur la droite.
### Hololens 1
L'Hololens 1 servira à un joueur de voir et de sélectionner des boosts et des armes en réalité augmentée. La communication entre le jeu et l'Hololens 1 se fera via un serveur Web.
# Matériel, logiciel et infrastructure
## Liste du matériel
* Intel Nuc, il sert comme support pour lancer le jeu Robocalypse (la partie PC du jeu) et aussi il héberge le serveur Web
* Hololens, il sert comme support pour lancer le jeu Robocalypse (la partie Hololens du jeu)
* Wii Board, elle sert comme contrôleur pour le joueur (la partie PC du jeu)
* Passerelle, elle nous permet de créer notre réseau et de permettre aux deux jeux (jeu Hololens et jeu PC) de communiquer entre eux. La passerelle redirige vers le réseau de l'école
* Access Point, il permet d'avoir une connexion sans fil à notre réseau. Utile pour l'Hololens parce qu'il peut se connecter uniquement au réseau sans fil.
## Serveur Web
pour le serveur Web, on a utilisé une infrastructure Web minimaliste nommée : Express. On a aussi utilisé Visual Studio Code pour la partie codage du serveur.
### Mise en place
Express utilise Node.js donc il faut l'installer. Voici le lien vers l'installeur de node.js : https://nodejs.org/en/
On a aussi utilisé Visual Studio Code. Voici un autre lien pour l'installeur de Visual Studio Code : https://code.visualstudio.com/download
Une fois installé, vous pouvez lancer Visual Studio Code.
Dans Visual Studio Code : 
1. Aller dans file -> Open Folder et choisissez un dossier vide qui servira à accueillir le serveur Web
2. Ensuite allez dans Terminal -> New Terminal
3. Dans le Terminal, écrivez `npm install express`. Une installation se lance.
4. Une fois l'installation finie, un fichier package-lock.json a été crée.
5. Mettez votre curseur dessous et faite clic droit -> New File. Nommez-le index.js
6. C'est dans index.js qu'on va mettre le code pour le serveur.
7. Mettez se code dans index.js 

```
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
console.log(`Example app listening at http://localhost:${port}`)
})
```

8. Ensuite, retournez dans le terminal et écrivez `node index.js`
9. Normalement votre serveur c'est lancé et vous pouvez aller dans le navigateur et mettre l'URL (http://localhost:3000)
10. Le serveur affichera un Hello World ce qui signifie qu'il marche

## Réseau
Pour pouvoir établir la connexion du jeu entre la partie PC et Hololens, il nous fallait notre propre réseau.
### Passerelle
On a utilisé et configuré une passerelle pour créer notre propre petit réseau. la passerelle renvoie sur le réseau de l'école.
### Access Point
Comme pour la passerelle, on a du configuré un access point. il nous permet de pouvoir connecté, sans câble, l'HoloLens et le Nuc sur le réseau Robocalypse 


# Mise en place du jeu
Pour mettre en place le jeu, vous pouvez télécharger [l'exécutable pour PC](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/tree/main/2021-JER-PO-Robocalypse/exe/Robocalypse%20PC) et lancez le Robocalypse-3d.exe

Vous devez aussi télécharger la partie HoloLens du jeu ([ici](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/tree/main/2021-JER-PO-Robocalypse/exe/Robocalypse%20HoloLens)), ensuite vous pouvez mettre l'application sur l'HoloLens (si vous ne savez pas comment faire : [ici](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1#Lancement-du-projet-dans-le-casque-Hololens-%C3%A0-l-aide-de-Visual-Studio))

Ensuite suivez la documentation pour la [mise en route du jeu](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/PO2021-SAJ-Robocalypse-DocTecSansRaccourci.docx)
# Problème rencontré
## Hololens
On a eu pas mal de problème et beaucoup de temps perdu. L'un des problème était d'apprendre à coder pour l'Hololens. Pour régler ce problème, on a utilisé le package HoloToolkit qui fournit des scripts nous permettant d’interagir avec des objets via l'Hololens. Pour utiliser se package, on a dû utiliser la version 2017.4.40f1 d'Unity (HoloToolkit est seulement compatible avec cet version ou d'autre version antérieur).

 
Mais Le problème majeur était la communication entre le jeu qui se joue sur l'Hololens et le jeu qui se joue sur le PC. On a essayé plusieurs manière. Mais la manière qui a fonctionné est le serveur Web. Même si cet façon marche, il nous a fallu faire quelque modification dans les options du projet.

Voici les modifications à faire : 
1. dans Unity, allez sous : Edit -> Project Settings -> Player -> Publishing Settings
2. Ensuite descendez et vous trouverez sous Capabilities, cochez les case **InternetClient** et **InternetClientServer**

Sans cocher ces cases, quand vous compilerez le projet sur l'Hololens vous ne pourrez pas accéder au serveur Web et faire vos requêtes 