# Projet Data Mining

# Analyse de la polarisation politique autour des élections américaines sur Bluesky

## Présentation du projet
Ce projet a été réalisé dans le cadre du module **Data Mining** à l’Université Claude Bernard Lyon 1.  
Il explore la **polarisation politique sur le réseau social Bluesky** à l’approche des élections présidentielles américaines opposant **Donald Trump** et **Kamala Harris**.

L’objectif principal était d’analyser comment les **interactions sociales**, les **discours** et les **positions politiques** s’organisent en ligne, en combinant des approches de **data mining**, **analyse de réseaux** et **traitement du langage naturel (NLP)**.

Le projet s’appuie sur des données ouvertes issues du jeu de données scientifique **POLITISKY24**, qui fournit :
- un graphe d’interactions entre utilisateurs (`user_network_dataset.parquet`),
- l’historique des publications textuelles (`user_post_history_dataset.parquet`),
- et des annotations automatiques de stance politique (`llm_annotated_full_user_stance_dataset.parquet`).

## Méthodologie
L’analyse a été menée en plusieurs étapes :
1. **Construction du graphe orienté** à partir des interactions Bluesky (NetworkX)  
2. **Mesures de centralité** pour identifier les acteurs influents (degree, betweenness, eigenvector)  
3. **Détection de communautés** (méthode de Louvain et Greedy Modularity)  
4. **Intégration des stances politiques** pour visualiser la polarisation du réseau  
5. **Analyse textuelle** via nettoyage linguistique, vectorisation TF-IDF, clustering K-Means, PCA et t-SNE  
6. **Visualisations** interactives et statiques pour interpréter les structures sociales et sémantiques

## Données
Les données utilisées proviennent de l’article scientifique suivant :

> **POLITISKY24: U.S. Political Bluesky Dataset with User Stance Labels (2024)**  
> Disponible sur : [https://arxiv.org/abs/2410.10875](https://arxiv.org/abs/2410.10875)

Ce dataset combine structure du réseau, contenu textuel et positions idéologiques des utilisateurs du réseau **Bluesky**.

---

> Ce projet illustre la complémentarité entre analyse de réseaux, traitement du langage et exploration des dynamiques politiques dans les environnements numériques ouverts.
