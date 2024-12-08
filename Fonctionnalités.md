# Fonctionnalités du Programme (SMART)

Le programme **CSV Manager** simplifie la gestion et l’analyse des données de stock stockées dans des fichiers CSV. Il propose plusieurs fonctionnalités, accessibles en ligne de commande, permettant à l’utilisateur de manipuler ses données efficacement, sans avoir à recoder des processus complexes. Voici les fonctionnalités définies selon la méthode SMART (Spécifique, Mesurable, Atteignable, Réaliste, Temporellement défini) :

## 1. Fusion de fichiers CSV :
- **Spécifique** : Fusionne plusieurs fichiers CSV situés dans un dossier donné en un seul fichier de sortie.
- **Mesurable** : Le nombre de fichiers CSV dans le dossier d'entrée est pris en compte pour le traitement.
- **Atteignable** : Le programme assure la gestion des en-têtes pour ne les écrire qu'une seule fois.
- **Réaliste** : Utilise la bibliothèque Python `csv` pour fusionner les fichiers sans nécessiter de dépendances externes.
- **Temporellement défini** : Le processus de fusion est effectué en moins de 2 secondes pour un fichier de taille moyenne (10 000 lignes), garantissant une exécution rapide et efficace.

## 2. Tri des données d'un fichier CSV :
- **Spécifique** : Permet de trier un fichier CSV sur des critères comme le nom, la quantité, le prix ou le type.
- **Mesurable** : Le tri peut être effectué dans l'ordre croissant ou décroissant, selon la demande de l'utilisateur.
- **Atteignable** : Le tri est effectué en utilisant la fonction de tri native de Python, garantissant une performance optimale pour des fichiers modérés en taille.
- **Réaliste** : L'utilisateur peut choisir plusieurs critères de tri et appliquer un ordre décroissant si nécessaire.
- **Temporellement défini** : Le programme exécute le tri en moins de 5 secondes pour un fichier de 50 000 lignes, offrant ainsi un délai raisonnable pour le traitement.

## 3. Filtrage des données CSV :
- **Spécifique** : Permet à l'utilisateur de filtrer un fichier CSV sur des critères comme le nom, la quantité, le prix ou le type.
- **Mesurable** : Le filtrage se base sur une valeur précise pour chaque colonne filtrée.
- **Atteignable** : La fonction utilise des filtres par colonnes avec des valeurs exactes.
- **Réaliste** : Le programme garantit que seules les lignes correspondant aux critères sont exportées.
- **Temporellement défini** : Le filtrage est effectué en moins de 3 secondes pour un fichier de 20 000 lignes, ce qui permet un traitement rapide et efficace même pour des fichiers volumineux.

## 4. Rapport d'analyse des stocks :
- **Spécifique** : Génère un rapport détaillant les stocks avec des totaux pour chaque article ainsi que des informations additionnelles (quantité totale, prix total, valeur totale).
- **Mesurable** : Inclut des totaux sur les quantités, les prix, et des informations générales sur le stock (valeurs totales, articles les plus/moins demandés).
- **Atteignable** : Un rapport complet peut être généré pour une analyse rapide des stocks.
- **Réaliste** : Ce rapport peut être utilisé pour des audits ou des mises à jour de stock.
- **Temporellement défini** : Le rapport est généré en moins de 5 secondes pour un fichier de 50 000 lignes, assurant une génération rapide du rapport sans surcharge.
