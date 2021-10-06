# Projet de base Hololens 1

## Table des matières
* [Introduction](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Introduction)
* [Matériel](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Matériel)
* [Installation](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Installation)
* [Ouverture d'unity](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Ouverture-d-Unity)

* [Création et visualisation d'un cube dans l'Hololens](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Création-et-visualisation-d-un-cube-dans-l-hololens)
  * [Création d'un objet 3D](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Création-d-un-objet-3D)
  * [Modification des player settings](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Player-settings)
  * [Lancement du projet dans le casque](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Lancement-du-projet-dans-le-casque-Hololens-à-l-aide-de-Visual-Studio)
  * [Partie Hololens](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Trouver-le-code-pin-de-l-hololens)
* [Conclusion](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/Hololens-1/Hololens-1#Conclusion)


## Introduction
L'Hololens est un casque de réalité augmentée créé par Microsoft. Il permet de visualiser des éléments holographiques et d’interagir avec ceux-ci.
Ce wiki permettra de visualiser un cube dans l'Hololens et de se déplacer autour.

## Matériel
* PC
* Casque Hololens 1

## Installation
* Unity Hub [https://unity3d.com/fr/get-unity/download](https://unity3d.com/fr/get-unity/download)
* * Version 2017.4.40: https://unity3d.com/fr/get-unity/download/archive
* Visual Studio
* * La version 2017 de Visual Studio s'installera auomatiquement.
Télécharger la version 2017: [https://visualstudio.microsoft.com/fr/vs/older-downloads/](https://visualstudio.microsoft.com/fr/vs/older-downloads//)


## Ouverture d Unity
* Ouvrir Unity Hub
* Créer un nouveau projet
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/creation%20projet.png?raw=true)
* Choisir l'option "projet 3d"
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/creation%20projet2.png)
* Ouvrir ensuite le projet en choisissant la version 2017 d'Unity
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/ouverture%20projet.png)
En ouvrant ce projet dans **Unity 2017**, vous vous retrouverez dans cette interface:
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/interface.png?token=AQXB25NYNZ5F5YBFS45BL5TBLVDXU)
Il est possible que la caméra et la lumière par défaut ne soient pas visibles.

# Création et visualisation d un cube dans l Hololens

## Création d un objet 3D
* Rendez-vous sur la partie gauche de l'interface, faites un clic droit puis sélectionnez "3d object > Cube".
* Si la caméra et la lumière ne sont pas présents, ajoutez les:
  * Faites un clic droit sur la partie gauche de l'interface, puis "camera"
  * Faites un nouveau clic droit sur la partie gauche de l'interface, puis sélectionnez "Light > Directional light"
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/creer%20cube.png?token=AQXB25NEVJNNDSZS3ZGZ6W3BLVEEE)

Votre cube a été créé.
# Paramètres camera
1. Paramètre Clear Flags > Solid Color
2. Paramètre Background > NOIR
3. Paramètre Clipping Planes Near > 0.85
4. Le cube doit se trouver dans le "champ de vision" de la caméra (limites grises)
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/parametres_camera.png?token=AQXB25NMY5HEDTIKH7Y5SILBLVFV4)


## Player settings
1. Dans file > Build Settings
2. Dans la liste des plateformes disponibles, sélectionner "Universal Studio Platform"
3. CLiquer sur "Open download page"
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/build%20settings.png)
___
4. Ce lien vous mènera sur cette page:
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/universal%20windows%20platform.png)
___
5. Fermer ensuite Unity.
6. Une fois le téléchargement terminé, cliquer sur celui-ci pour lancer l'installation
7. Une fois l'installation terminée, ouvrir le projet Unity à nouveau  

8. Cliquer sur Player Settings
9. Dans Publishing Settings > activer la capacité Bluetooth et SpatialPerception


![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/player_settings.png?token=AQXB25LVRTM6LKSSKNDYCYLBLVGHM)
10. Toujours dans Player Settings, dans l'option **Other settings** > configuration changer l'option "scripting backend": remplacer IL2CPP par **.NET**

![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/.net.png?raw=true)

11. Dans XR Settings > activer Virtual Reality Supported

![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/player_settings_2.png?token=AQXB25IY333Y56VJGXDQUC3BLVGJW)

## Lancement du projet dans le casque Hololens à l aide de Visual Studio
1. Depuis Unity, ouvrir à nouveau l'onglet file > Build Settings
2. Sélectionner le SDK et la version de Visual Studio installée (ici 2017)
3. Cliquer sur **Build**.
4. Sélectionner un nouveau dossier pour le build. Après un temps de chargement, ce dossier va s'ouvrir et contiendra le build effectué.
5. Allumer l'hololens et le brancher au PC grâce au câble se trouvant dans la boîte
6. Dans le dossier qui a été ouvert après le build, ouvrir le fichier **.sln** avec **Visual Studio 2017**.
7. Un message apparaîtra: cliquer sur "installer"
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/visual%20studio%202017.png)
8. Sur la fenêtre suivante, sélectionner "installer"
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/visual%20studio20172.png)
9. Attendre la fin de l'installation
![](https://raw.githubusercontent.com/divtec-cejef/2021-JER-PO-Robocalypse/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/Hololens/v2/visual%20studio%20sdk%20installer.png)
___
10. Une fois dans Visual Studio, sélectionner Release / x86 / Device
11. Clic droit dans la fenêtre du fichier > Déployer
![](https://raw.githubusercontent.com/divtec-cejef/2020-PO-HoloLens/main/img/d%C3%A9ployement_solution.png)
12. Un code pin vous sera demandé: il faudra le trouver sur l'Hololens.

## Trouver le code pin de l Hololens
* Vérifier si l'HoloLens est connecté au Wifi, sinon se connecter au réseau **DIVTEC-EXT**
  * Si vous n'y arrivez pas, connectez-vous à DIVTEC-HOTSPOT
* Pour trouver le code pin dans l'Hololens, se rendre dans **Settings/Update&Security/For developers.** et cliquer sur **pair**
![](https://us.v-cdn.net/6026774/uploads/editor/1b/7hjxeuc4iwff.png)
___
* Entrer ensuite le code PIN dans Visual Studio. Le build se lancera ensuite.


## Conclusion
Un cube est alors visible à travers l'Hololens: il est possible de se déplacer autour de celui-ci.

Notre projet est disponible sur la branche main de ce Github. Le dossier [PO-SAJ-Hololens](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/tree/main/2021-JER-PO-Robocalypse/PO-SAJ-Hololens) contient le projet Hololens créé pour les portes ouvertes.
