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
1. Ouvrez Unity Hub
2. Cliquez sur « New » 
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1Projet-CreateNew.PNG)
3. Dans Templates et Mettez 3D. Donnez un nom au projet et choisissez où le sauvegarder. Ensuite, cliquez sur « CREATE »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape2Projet-Template.PNG)
4. Après avoir cliqué sur « CREATE », le projet est créé et se lance automatiquement
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape3Projet-R%C3%A9sultat.png)
### Créer un objet
1. Allez dans GameObject -> 3D Object -> Cube
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1Objet-Cr%C3%A9erCube.PNG)
2. Voilà, Le cube est crée et mis au milieu de votre scène
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape2Objet-CubeEstCr%C3%A9%C3%A9.PNG)
### Mettre un script sur l'objet

1. Aller dans le dossier Asset et faites un clic droit -> Create -> Folder. Appellez-le « Script »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1Script-DossierScript.PNG)
2. Allez dans le dossier que vous venez de créer. Et cet fois faites clic droit -> Create -> C# Script. Appellez-le MovePlayer
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape2Script-Cr%C3%A9erScript.PNG)
3. Ouvrez-le, effacez tout et copier-coller le code suivant dedans :
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MovePlayer : MonoBehaviour
{
    // Vitesse de déplacement du personnage
    public float speed = 6f;
    
    void Update()
    {
        // Déplace le joueur si il appuie sur les touche de déplacement horizontal
        Vector3 horizontal = new Vector3(Input.GetAxis("Horizontal"), 0, 0);
        transform.Translate(Time.deltaTime * speed * horizontal);
    }
}
```
ensuite sauvegardez (CTRL + S) et fermez la fenêtre


4. Cliquez sur le cube. À droite, descendez en tout en bas de la scroll bar et cliquez sur « Add Component »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape5Script-AddCompenent.PNG)
5. Mettez dans la barre de recherche « MovePlayer », et double cliquez sur le Script « MovePlayer »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape6Script-SearchScript.PNG)


Voilà, votre script est mis et opérationnel

### Créer l'application

1. Aller dans File -> Build Settings…


![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1App-BuildSettings.PNG)


2. Une fenêtre s’ouvre, cliquez sur « Add Open Scenes »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape2App-AddScenes.PNG)
3. Ensuite, vérifiez bien que sous « Plateform » est bien sélectionné « PC, Mac & Linux Standalone. Après appuyez sur Build et choisissez un dossier où mettre le jeu. 
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape3-PlateformBuild.PNG)
4. Vous obtiendrez ceci :
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape4App-R%C3%A9sultat.PNG)

Si vous exécutez le « NomDeVotreProjet.exe », le jeu se lancera mais attendez !!! Connecter la Wii Board d’abord.


### Connecté la Wii Board
1. Allez dans les paramètres -> système -> Bluetooth et autres paramètres d’appareils 
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape1-Param%C3%A8treBluetooth.PNG)
2. Vérifiez qu’il n’y ait pas d’appareil ayant un nom avec « Nintendo ». S’il y en a supprimez-les
3. Ensuite, allez dans le panneau de configuration et marquez dans la barre de recherche « Bluetooth »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape3-PanneauxDeConfigurationAddP%C3%A9riph%C3%A9rique.PNG)
4. À partir de là, vous devez faire les prochaines étapes rapidement (vous avez quand même le temps) pour que la WiiBoard ne se déconnecte pas en route. Cliquez sur « ajouter un périphérique Bluetooth » 
5. Ensuite cliquez sur le bouton rouge de la Wii Board
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape5-BoutonSyncWiiBoard.PNG)
6. Vous verrez apparaître la Wii Board, Sélectionnez la et cliquez sur suivant (le nom est Nintendo xxx-xxx-xx ou Périphérique d'entrée)
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape6-AjouterUnP%C3%A9riph%C3%A9rique.PNG)
7. On vous demandera un code PIN, ne mettez rien et cliquez sur suivant
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape7-CodePinWiiBoard.PNG)
8. Une installation se lance, attendez que l’installation se finisse. La fenêtre se fermera toute seule. Si se n'est pas le cas, réessayez depuis le début
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape8-InstallationP%C3%A9riph%C3%A9rique.PNG)
9. L'installation terminée, allez sur le bureau et lancez le raccourci « WiiBalanceWalker.exe »
10. Une fois le programme lancé, cliquez sur « Connect To Wii Balance Board »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape10-ConnectWiiBoard.PNG)
11. Maintenant la Wii Board est connectée. Vérifiez que dans « Balance Ratio Triggers Left / Right » la valeur 15 s’y trouve
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape11-2-SetValueTrigger.PNG)
12. Pour activer les mouvements de la Wii Board, il ne faut pas oublier de décochez la case « Disable All Actions »
![](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/Image%20Wiki%20Github/WiiBoard/Etape12-2DisableAllActions.PNG)
12. Ne fermez surtout pas la fenêtre et Maintenant vous pouvez lancer l’exécutable que vous avez créer précédemment ([Créer l'application](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/wiki/WiiBoard#cr%C3%A9er-lapplication))
## Conclusion
Vous pouvez visionnez avec cet vidéo : [WiiBoardTest](https://github.com/divtec-cejef/2021-JER-PO-Robocalypse/blob/main/2021-JER-PO-Robocalypse/Documentation/R%C3%A9sultatWiiBoardTestProjet.webm)
