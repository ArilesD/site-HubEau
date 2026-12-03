# Hub’Eau - Exploration des données sur l’eau potable

Projet universitaire réalisé en équipe. Cette application propose deux vues :

- **Carte** : choisir un département puis une commune pour consulter ses réseaux d’eau. Les données sont fournies dans une base SQLite locale.
- **Tableau** : consulter les analyses de l’eau potable et trier les résultats par date, lieu ou paramètre grâce à l’API Hub’Eau.

**Outils :** Python, Flask, SQLite et API REST.

[Présentation du projet dans mon portfolio](https://ariles.pages.dev/#fiche-hubeau)

## Aperçus du projet

### Choisir un département et une commune

Cliquer sur un département pour afficher les communes présentes dans la base locale. Ici, la sélection porte sur le **Val-de-Marne (94)**.

![Carte de France et liste des communes du Val-de-Marne présentes dans la base.](docs/carte-communes.png)

### Retrouver les réseaux d’eau d’une commune

Cliquer sur une commune de la liste pour consulter les réseaux qui la desservent. Cet exemple montre le résultat pour **Créteil**.

![Réseau d’eau desservant Créteil dans la base locale du projet.](docs/reseaux-commune.png)

### Consulter les analyses de l’eau potable

La vue **Tableau** utilise séparément l’API Hub’Eau. Elle présente notamment la date, la commune, le paramètre mesuré, le résultat et la conclusion du prélèvement. Les commandes permettent de trier jusqu’à 50 analyses parmi les 1 000 résultats demandés à l’API.

![Exemple du tableau des analyses d’eau potable renvoyées par l’API Hub’Eau.](docs/tableau-hubeau.jpg)

## Télécharger et lancer

1. Installe [Python 3.14](https://www.python.org/downloads/) si besoin, en cochant **Add python.exe to PATH**.
2. [Télécharge le projet en ZIP](https://github.com/ArilesD/site-HubEau/archive/refs/heads/main.zip), fais **Extraire tout**, puis ouvre le dossier extrait.
3. Double-clique sur **LANCER.cmd**.

Le premier lancement nécessite Internet pour installer les bibliothèques. Garde la fenêtre de lancement ouverte pendant l’utilisation et appuie sur **Entrée** dans cette fenêtre pour arrêter le projet.

Dans **Carte de France**, sélectionne un département puis une commune. La base est fournie dans `data/`.

Le tableau des analyses nécessite une connexion Internet.

## Comprendre les fichiers

| Fichier ou dossier | Rôle |
| --- | --- |
| `LANCER.cmd` et `lancer.py` | Préparent et démarrent l’application. |
| `app.py` | Point d’entrée de l’application. |
| `controller/` | Pages de la carte et du tableau. |
| `model/` | Requêtes SQLite et récupération des données de l’API. |
| `templates/` et `static/` | Pages HTML, styles et images. |

[Documentation de l’API Hub’Eau](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable)
