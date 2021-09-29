# Projet de base Wii Board
## Table des matières
* [Introduction](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard/WiiBoard#Introduction)
* [Matériel](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard/WiiBoard#Matériel)
* [Installation](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard/WiiBoard#Installation)
* [Création du projet Unity utilisant la WiiBoard](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#création-du-projet-unity-utilisant-la-wii-board)
  * [Créer le projet Unity](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#cr%C3%A9er-le-projet-unity)
  * [Créer un objet](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#cr%C3%A9er-le-projet-unity)
  * [Mettre un script sur l'objet](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#mettre-un-script-sur-lobjet)
  * [Créer l'application](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#cr%C3%A9er-lapplication)
  * [Connecté la WiiBoard](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#connect%C3%A9-la-wii-board)
* [Conclusion](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#conclusion)
## Introduction
La Wii Balance Board ou Wii Board est un accessoire en forme de pèse-personne électronique conçu par Nintendo pour les consoles de jeu vidéo Wii et Wii U. Nous allons vous montrer comment connecter la Wii Board à un PC et comment l'utiliser sur un projet Unity.
## Matériel
* Ordinateur
* Wii Board
## Installation
* Unity Hub ([https://unity3d.com/fr/get-unity/download](https://unity3d.com/fr/get-unity/download))
  * Version : 2020.3.5f1 ([https://unity3d.com/get-unity/download/archive](https://unity3d.com/get-unity/download/archive))
  * Visual Studio ([https://developer.microsoft.com/fr-fr/windows/downloads/](https://developer.microsoft.com/fr-fr/windows/downloads/))
* Wii Balance Walker ([https://github.com/lshachar/WiiBalanceWalker/releases/tag/v0.5](https://github.com/lshachar/WiiBalanceWalker/releases/tag/v0.5))
## Création du projet Unity utilisant la Wii Board
### Créer le projet Unity
1. 
### Créer un objet
### Mettre un script sur l'objet
### Créer l'application
### Connecté la Wii Board
1. Allez dans les paramètres -> système -> Bluetooth et autres paramètres d’appareils 
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1-Param%C3%A8treBluetooth.PNG)
2. Vérifiez qu’il n’y ait pas d’appareil ayant un nom avec « Nintendo ». S’il y en a supprimez-les
3. Ensuite, allez dans le panneau de configuration et marquez dans la barre de recherche « Bluetooth »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape3-PanneauxDeConfigurationAddP%C3%A9riph%C3%A9rique.PNG)
4. Cliquez sur « ajouter un périphérique Bluetooth »
5. Ensuite cliquez sur le bouton rouge de la Wii Board
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape5-BoutonSyncWiiBoard.PNG)
6. Vous verrez apparaître la Wii Board, Sélectionnez la et cliquez sur suivant
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape6-AjouterUnP%C3%A9riph%C3%A9rique.PNG)
7. On vous demandera un code PIN, ne mettez rien et cliquez sur suivant
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape7-CodePinWiiBoard.PNG)
8. Une installation se lance, attendez que l’installation se finisse. La fenêtre se fermera toute seule
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape8-InstallationP%C3%A9riph%C3%A9rique.PNG)
9. L'installation terminée, allez sur le bureau et lancez le raccourci « WiiBalanceWalker.exe »
10. Une fois le programme lancé, cliquez sur « Connect To Wii Balance Board »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape10-ConnectWiiBoard.PNG)
11. Maintenant la Wii Board est connectée. Vérifiez que dans « Balance Ratio Triggers Left / Right » la valeur 15 s’y trouve
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape11-SetValueTrigger.PNG)
12. Pour activer les mouvements de la Wii Board, il ne faut pas oublier de décochez la case « Disable All Actions »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape12-DisableAllActions.PNG)
## Conclusion
