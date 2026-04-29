#  Analyse du dataset Facebook100

Ce projet a été réalisé dans le cadre du cours **NET 4103 : Réseaux Complexes**. Il porte sur l'analyse structurelle et l'apprentissage sur graphes à partir du dataset **Facebook100** (instantané des réseaux universitaires américains en 2005).

##  Objectifs du Projet

L'analyse est divisée en plusieurs étapes clés :
- **Statistiques Globales** : Étude de la densité, du clustering et de la distribution des degrés.
- **Assortativité** : Analyse de l'homophilie selon les attributs (dortoir, filière, genre, etc.).
- **Prédiction de Liens** : Comparaison d'algorithmes heuristiques (Adamic/Adar, Jaccard) et de Deep Learning (GraphSAGE).
- **Classification de Nœuds** : Prédiction d'attributs manquants via des réseaux de neurones convolutionnels sur graphes (GCN).
- **Détection de Communautés** : Utilisation de l'algorithme de Louvain pour tester des hypothèses sociologiques.

##  Installation

Le projet utilise Python 3.8+ et les bibliothèques suivantes :

```bash
pip install networkx torch torch-geometric scikit-learn matplotlib numpy