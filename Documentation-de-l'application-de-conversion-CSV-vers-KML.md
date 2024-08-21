### **Fonctionnalités de l'application :**

-   **Conversion CSV vers KML** :
    -   L'application permet de convertir un fichier CSV contenant des coordonnées géographiques (latitude et longitude) en un fichier KML, utilisable dans des logiciels de cartographie tels que Google Earth.
-   **Relier les points** :
    -   L'utilisateur a la possibilité de relier les points (représentant des positions géographiques) entre eux pour former un trajet ou une route.
    -   **Ordre chronologique** : Si une colonne d'horodatage valide est fournie et que l'option "Relier les points" est sélectionnée, les points sont automatiquement ordonnés chronologiquement dans le fichier KML, selon les horodatages.
-   **Gestion des horodatages** :
    -   Si le fichier CSV contient une colonne d'horodatage, les points peuvent être affichés chronologiquement dans le fichier KML. Cela permet de visualiser l'évolution des points au fil du temps.
    -   **Support de multiples formats de date** : Les formats de date sont configurables en fonction de l'interface utilisateur (JJ/MM/AAAA ou MM/JJ/AAAA), permettant une flexibilité accrue dans la gestion des données.
    -   **Traitement des dates sans heure** : Si une date est fournie sans heure, le programme assigne automatiquement 00:00:00 comme heure par défaut.
    -   **Identification des dates supposées à minuit** : Le programme garde une trace des dates sans heure explicitement définie et les enregistre dans un fichier de log, indiquant que ces dates ont été supposées à minuit.
-   **Gestion des formats de coordonnées** :
    -   L'application supporte les coordonnées géographiques en format DMS (Degrés, Minutes, Secondes) et en format décimal. Elle gère également les coordonnées en format décimal avec des virgules comme séparateurs décimaux.
-   **Gestion des fuseaux horaires (UTC)** :
    -   L'application prend en charge les horodatages incluant des informations de fuseau horaire (UTC). Les horodatages peuvent inclure des offsets UTC, qui sont correctement interprétés et convertis en temps UTC standardisé (ISO 8601).
    -   Lors de la conversion, les heures locales avec des offsets de fuseaux horaires différents sont alignées sur le temps UTC, garantissant un ordre chronologique correct dans le fichier KML.
    -   **Normalisation en UTC** : Lors de la conversion, toutes les dates sont ajustées pour correspondre à l'heure UTC, ce qui signifie que le fuseau horaire d'origine est supprimé après conversion.
-   **Fichier de log** :
    -   Si des points sont ignorés en raison d'horodatages ou de coordonnées invalides, un fichier de log est généré pour indiquer les points problématiques et les raisons pour lesquelles ils ont été ignorés.

----------

### **Entrées de l'application :**

-   **Fichier CSV** :
    -   Le fichier d'entrée doit être au format CSV.
    -   Le délimiteur peut être une virgule ou un point-virgule. L'application détecte automatiquement le délimiteur utilisé.
    -   Les colonnes possibles incluent :
        -   **Nom** (facultatif) : Le nom ou la description du point.
        -   **Latitude** (obligatoire) : Les coordonnées de latitude. Doivent être valides et peuvent être en DMS ou en décimal.
        -   **Longitude** (obligatoire) : Les coordonnées de longitude. Doivent être valides et peuvent être en DMS ou en décimal.
        -   **Horodatage** (facultatif) : La date et l'heure associées au point. Plusieurs formats sont pris en charge, y compris ceux avec des informations de fuseau horaire (UTC).
        -   **Description** (facultatif) : Une description supplémentaire pour chaque point.
-   **Sélections dans l'interface utilisateur** :
    -   **Relier les points** : Une case à cocher permet de choisir si les points doivent être reliés pour former un trajet dans le fichier KML généré.
    -   **Format de date** : L'utilisateur peut choisir entre les formats JJ/MM/AAAA et MM/JJ/AAAA pour interpréter les dates dans le fichier CSV.

----------

### **Sorties de l'application :**

-   **Fichier KML** :
    -   Le fichier KML généré contient les points définis dans le fichier CSV, et éventuellement les segments reliant ces points si l'option "Relier les points" a été sélectionnée.
    -   Les points sont placés sur la carte avec leurs noms, descriptions, et, si présents, les horodatages sont utilisés pour créer une visualisation temporelle. Les points sont chronologiquement alignés selon le temps UTC, garantissant une visualisation correcte dans Google Earth.
-   **Fichier de log** :
    -   Si des points sont ignorés, un fichier de log est généré. Il contient un résumé du nombre de points ignorés et les détails des lignes concernées (coordonnées invalides ou horodatages incorrects).

----------

### **Ce qui est nécessaire dans le fichier d'entrée :**

-   **Latitude et Longitude** :
    -   Ces deux colonnes sont obligatoires pour que l'application puisse générer un fichier KML. Elles doivent contenir des coordonnées valides.
-   **Format de date (si applicable)** :
    -   Si la colonne d'horodatage est utilisée, les formats suivants sont supportés :
        -   `"%d/%m/%Y %H:%M:%S %z"` – Exemple : `03/07/2021 13:15:00 +0200`
        -   `"%d/%m/%Y %H:%M:%S"` – Exemple : `03/07/2021 13:15:00`
        -   `"%d/%m/%Y"` – Exemple : `03/07/2021` (Supposée à minuit)
        -   `"%d-%m-%Y %H:%M %z"` – Exemple : `03-07-2021 13:15 +0200`
        -   `"%d-%m-%Y %H:%M"` – Exemple : `03-07-2021 13:15`
        -   `"%Y-%m-%d %H:%M:%S %z"` – Exemple : `2021-07-03 13:15:00 +0000`
        -   `"%Y-%m-%d %H:%M:%S"` – Exemple : `2021-07-03 13:15:00`
        -   `"%Y-%m-%d"` – Exemple : `2021-07-03` (Supposée à minuit)
        -   `"%m/%d/%Y %I:%M:%S %p %z"` – Exemple : `07/03/2021 01:15:00 PM -0500`
        -   `"%m/%d/%Y %I:%M:%S %p"` – Exemple : `07/03/2021 01:15:00 PM`
        -   `"%m/%d/%Y"` – Exemple : `07/03/2021` (Supposée à minuit)
        -   `"%m-%d-%Y %H:%M %z"` – Exemple : `07-03-2021 13:15 +0200`
        -   `"%m-%d-%Y %H:%M"` – Exemple : `07-03-2021 13:15`
        -   `"%Y/%m/%d %H:%M:%S %z"` – Exemple : `2021/07/03 13:15:00 +0000`
        -   `"%Y/%m/%d %H:%M:%S"` – Exemple : `2021/07/03 13:15:00`
        -   `"%d %b %Y %H:%M:%S %z"` – Exemple : `03 Jul 2021 13:15:00 +0200`
        -   `"%d %b %Y %H:%M:%S"` – Exemple : `03 Jul 2021 13:15:00`
        -   `"%d/%m/%Y %H:%M:%S(UTC±H)` – Exemple : `03/07/2021 13:15:25(UTC+2)` : Ce format, qui inclut l'heure UTC dans une notation spécifique, est également pris en charge. L'application extrait et applique le décalage UTC pour convertir l'horodatage en temps UTC.

----------

### **Gestion des erreurs :**

-   **Sélection des colonnes** :
    -   Si les colonnes de Latitude et Longitude ne sont pas sélectionnées, l'application ne permettra pas de générer un fichier KML et affichera un message d'erreur.
-   **Validation des coordonnées** :
    -   Les coordonnées invalides (Latitude hors de [-90, 90] et Longitude hors de [-180, 180]) sont ignorées. Un message d'erreur est enregistré dans le fichier de log.
-   **Validation des horodatages et UTC** :
    -   Les horodatages invalides ou manquants dans les colonnes correspondantes sont ignorés. Les points associés sont enregistrés dans le fichier de log.
    -   Les horodatages avec offsets UTC sont correctement interprétés et convertis pour alignement chronologique.
    -   **Normalisation en UTC** : Les heures locales sont converties en UTC, ce qui signifie que le fuseau horaire d'origine est supprimé après conversion.
-   **Fichier de log** :
    -   Si des erreurs surviennent lors de la conversion (coordonnées ou horodatages invalides), un fichier de log est généré pour documenter les points ignorés.

----------

### **Utilisation de l'application :**

1.  **Lancer l'application** : Démarrez l'application, l'interface utilisateur apparaîtra.
2.  **Sélectionner un fichier CSV** : Cliquez sur le bouton pour sélectionner le fichier CSV à convertir.
3.  **Mapper les colonnes** : Associez les colonnes du fichier CSV aux champs KML. Les colonnes de Latitude et Longitude sont obligatoires.
4.  **Options supplémentaires** : Cochez la case pour relier les points si vous souhaitez visualiser un trajet dans Google Earth.
5.  **Convertir en KML** : Cliquez sur "Convertir en KML" pour générer le fichier KML. Un message de succès apparaîtra une fois la conversion terminée.
6.  **Vérifier les logs (si nécessaire)** : Si des points ont été ignorés, consultez le fichier de log généré pour plus de détails.