Cette documentation explique comment créer un fichier exécutable `.exe` à partir de votre script Python `csv_to_kml_converter.py` en utilisant PyInstaller. L'objectif est de créer un exécutable autonome que vous pouvez distribuer à d'autres utilisateurs, même s'ils n'ont pas Python installé sur leur machine, tout en optimisant la taille de cet exécutable.

## Prérequis

1.  **Python 3.x** installé sur votre machine.
2.  **PyInstaller** installé via `pip`.
3.  **Environnement virtuel Python** pour isoler les dépendances nécessaires.

## Étape 1 : Créer un environnement virtuel minimal

1.  Ouvrez un terminal ou une invite de commandes.
    
2.  Créez un environnement virtuel pour isoler les dépendances :
    
    `python -m venv CSV2KML` 
    
3.  Activez l'environnement virtuel :
    
    -   **Sous Windows** :

        `CSV2KML\Scripts\activate` 
        
    -   **Sous macOS/Linux** :

        `source CSV2KML/bin/activate` 
        

## Étape 2 : Installer les dépendances nécessaires

1.  Assurez-vous que vous êtes dans l'environnement virtuel.
    
2.  Installez uniquement les bibliothèques nécessaires :

    `pip install simplekml pandas pytz` 
    
    **Remarque** : `tkinter` est inclus dans la bibliothèque standard de Python et n'a pas besoin d'être installé via `pip`.
    

## Étape 3 : Installer PyInstaller dans l'environnement virtuel

1.  Installez PyInstaller dans l'environnement virtuel :
 
    `pip install pyinstaller` 
    

## Étape 4 : Créer l'exécutable avec PyInstaller

1.  Accédez au répertoire où se trouve votre script Python :
 
    `cd chemin/vers/votre/dossier` 
    
2.  Exécutez la commande suivante pour créer un exécutable :

    `python -m PyInstaller --onefile --noconsole --icon=path/to/icon.ico csv_to_kml_converter.py` 
    
    -   **`--onefile`** : Cette option génère un fichier exécutable unique contenant toutes les dépendances nécessaires.
    -   **`--noconsole`** : Cette option supprime la console (fenêtre noire) qui s'ouvre par défaut avec les applications Python GUI.
    -   **`--icon=path/to/icon.ico`** : Cette option permet d'ajouter une icône personnalisée à l'exécutable.

## Étape 5 : Résultats et vérification

1.  **Dossiers générés** :
    
    -   PyInstaller crée deux dossiers : `build` et `dist`.
    -   Le dossier `dist` contient l'exécutable final.
2.  **Localisation de l'exécutable** :
    
    -   L'exécutable généré se trouve dans le dossier `dist` et sera nommé `csv_to_kml_converter.exe`.
3.  **Tester l'exécutable** :
    
    -   Double-cliquez sur le fichier `.exe` dans le dossier `dist` pour tester son fonctionnement.

## Étape 6 : Distribution de l'exécutable

Vous pouvez maintenant distribuer le fichier `.exe` à d'autres utilisateurs. Ils pourront exécuter votre programme sans avoir besoin d'installer Python ou des dépendances supplémentaires.

## Remarques supplémentaires

-   **Optimisation** :
    
    -   La réduction de la taille de l'exécutable a été obtenue en utilisant un environnement virtuel minimal et en installant uniquement les bibliothèques nécessaires.
-   **Personnalisation** :
    
    -   Vous pouvez ajouter d'autres options à PyInstaller, comme `--exclude-module` pour exclure des modules inutiles.
-   **Dépannage** :
    
    -   En cas de problème, consultez les fichiers de log dans le dossier `build` pour obtenir des détails supplémentaires.

## Conclusion

En suivant ces étapes, vous pouvez transformer efficacement votre script Python en un fichier exécutable autonome, optimisé en taille, prêt à être distribué. Cette méthode est idéale pour partager des applications Python avec des utilisateurs qui n'ont pas Python installé sur leur machine.