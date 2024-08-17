
Cette documentation explique comment créer un fichier exécutable `.exe` à partir de votre script Python `csv_to_kml_converter.py` en utilisant PyInstaller. L'objectif est de créer un exécutable autonome que vous pouvez distribuer à d'autres utilisateurs, même s'ils n'ont pas Python installé sur leur machine, tout en optimisant la taille de cet exécutable.

## Prérequis

1.  **Python 3.x** installé sur votre machine.
2.  **PyInstaller** installé via `pip`.
3.  **Environnement virtuel Python** pour isoler les dépendances nécessaires.

## Étape 1 : Autoriser l'exécution de scripts PowerShell (Windows)

Sous Windows, l'exécution de scripts PowerShell peut être désactivée pour des raisons de sécurité. Suivez ces étapes pour autoriser l'exécution de scripts nécessaires à l'activation de l'environnement virtuel.

1.  **Ouvrir PowerShell en tant qu'administrateur** :
    
    -   Cliquez sur le bouton Démarrer, tapez "PowerShell".
    -   Faites un clic droit sur "Windows PowerShell" et sélectionnez "Exécuter en tant qu'administrateur".
2.  **Vérifier la politique d'exécution actuelle** :
    
    -   Dans PowerShell, tapez la commande suivante pour vérifier la politique actuelle :
        
        `Get-ExecutionPolicy` 
        
    -   La politique par défaut peut être `Restricted`, ce qui bloque l'exécution des scripts.
3.  **Modifier la politique d'exécution** :
    
    -   Pour permettre l'exécution des scripts, tapez :

        `Set-ExecutionPolicy RemoteSigned` 
        
    -   Cela permet l'exécution des scripts locaux non signés, mais requiert une signature pour les scripts téléchargés.
4.  **Confirmer la modification** :
    
    -   Lorsque vous y êtes invité, tapez `Y` pour confirmer.

## Étape 2 : Créer un environnement virtuel minimal

1.  **Créer un environnement virtuel** :
    
    -   Ouvrez un terminal ou une invite de commandes et exécutez :
        
        `python -m venv CSV2KML` 
        
2.  **Activer l'environnement virtuel** :
    
    -   **Sous Windows** :
        
        `CSV2KML\Scripts\activate` 
        
    -   **Sous macOS/Linux** :
    
        `source CSV2KML/bin/activate` 
        

## Étape 3 : Installer les dépendances nécessaires

1.  **Assurez-vous que l'environnement virtuel est activé**.
    
2.  **Installez les bibliothèques** :
    
    `pip install simplekml pandas pytz` 
    
    **Remarque** : `tkinter` est inclus dans la bibliothèque standard de Python et n'a pas besoin d'être installé via `pip`.
    

## Étape 4 : Installer PyInstaller dans l'environnement virtuel

1.  **Installer PyInstaller** :
    
    `pip install pyinstaller` 
    

## Étape 5 : Créer l'exécutable avec PyInstaller

1.  **Accédez au répertoire contenant votre script Python** :
    
    `cd chemin/vers/votre/dossier` 
    
2.  **Créer l'exécutable** :
    
    `python -m PyInstaller --onefile --noconsole --icon=path/to/icon.ico csv_to_kml_converter.py` 
    
    -   **`--onefile`** : Génère un fichier exécutable unique.
    -   **`--noconsole`** : Supprime la console (fenêtre noire) pour les applications GUI.
    -   **`--icon=path/to/icon.ico`** : Ajoute une icône personnalisée à l'exécutable.

## Étape 6 : Résultats et vérification

1.  **Dossiers générés** :
    
    -   PyInstaller crée deux dossiers : `build` et `dist`.
    -   Le dossier `dist` contient l'exécutable final.
2.  **Localisation de l'exécutable** :
    
    -   L'exécutable généré se trouve dans le dossier `dist` et sera nommé `csv_to_kml_converter.exe`.
3.  **Tester l'exécutable** :
    
    -   Double-cliquez sur le fichier `.exe` dans le dossier `dist` pour tester son fonctionnement.

## Étape 7 : Distribution de l'exécutable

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