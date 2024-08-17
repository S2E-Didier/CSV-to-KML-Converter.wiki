### **Test du module de conversion : `test_conversion_fonctions.py`**

Ce module de test unitaire valide les fonctions de conversion principales de l'application, en s'assurant qu'elles fonctionnent correctement dans différents scénarios. Ces tests garantissent que les dates, coordonnées en DMS, et coordonnées décimales sont traitées correctement par l'application.

#### **Fonctions testées :**

1.  **`convert_date_to_iso(date_str, date_format)`** :
    
    -   Convertit une chaîne de date en format ISO 8601.
    -   Prend en charge plusieurs formats de date, y compris les formats configurables (`JJ/MM/AAAA` ou `MM/JJ/AAAA`) et les décalages horaires UTC.
2.  **`dms_to_decimal(dms_str)`** :
    
    -   Convertit des coordonnées en format Degrés, Minutes, Secondes (DMS) en coordonnées décimales.
    -   Vérifie la validité des coordonnées en DMS.
3.  **`convert_coord(coord_str)`** :
    
    -   Convertit une chaîne de coordonnées qui peut être en DMS ou en format décimal (avec points ou virgules comme séparateurs décimaux) en décimal.

#### **Structure des tests :**

1.  **`test_convert_date_to_iso`** :
    
    -   Valide la conversion de dates en ISO 8601 pour différents formats de date, y compris les formats spécifiques (JJ/MM/AAAA et MM/JJ/AAAA).
    -   Teste la conversion correcte des dates avec fuseau horaire UTC.
    -   Vérifie le comportement pour les dates sans heure (renvoyant minuit).
    -   Gère les formats de date invalides.
2.  **`test_dms_to_decimal`** :
    
    -   Teste la conversion correcte des coordonnées en DMS (Degrés, Minutes, Secondes) vers un format décimal.
    -   Gère les cas limites comme les coordonnées égales à zéro.
    -   Vérifie la validité des directions et des chaînes DMS.
3.  **`test_convert_coord`** :
    
    -   Teste la conversion de coordonnées en DMS et en décimal.
    -   Vérifie la gestion des formats décimaux avec des points ou des virgules.
    -   Gère les cas d'erreurs pour les coordonnées invalides ou mal formatées.

#### **Exécution des tests :**

Les tests sont exécutés en utilisant la bibliothèque `unittest` de Python. Pour exécuter les tests, utilisez la commande suivante dans votre terminal :

`python -m unittest test_conversion_fonctions.py` 

#### **Exemples de résultats attendus :**

-   **Conversion réussie des dates et heures en ISO 8601** : Les dates valides avec ou sans décalage UTC doivent être correctement converties en temps UTC.
-   **Validation correcte des coordonnées en DMS** : Les chaînes de caractères DMS valides doivent être converties en coordonnées décimales avec une précision de 5 décimales.
-   **Gestion des erreurs** : Les formats de date, de DMS, et de coordonnées invalides doivent déclencher des erreurs appropriées, garantissant la robustesse des fonctions.

#### **Conclusion :**

Ce module de test unitaire est essentiel pour garantir la fiabilité des fonctionnalités de conversion de l'application. Il couvre une gamme étendue de cas d'utilisation, y compris les formats de date internationaux, les coordonnées géographiques en DMS, et les conversions de formats décimaux. Ces tests jouent un rôle crucial dans le maintien de la qualité du code lors des futures mises à jour de l'application.