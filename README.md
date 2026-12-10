# kenz-data

Données de l'application mobile **Kenz** (chasse au trésor sur les sites archéologiques de Tunisie).

Ce dépôt sert d'API REST en lecture seule, publiée avec GitHub Pages :

`https://momo568.github.io/kenz-data/adventures.json`

L'application télécharge ce fichier avec `dio`. Si le réseau ne répond pas, elle utilise la copie locale `assets/data/adventures.json`.
