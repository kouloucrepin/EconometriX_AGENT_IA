# Jeux de données de test

Ce dossier contient les données fournies sur `main` pour développer et tester EconometriX.
Chaque fichier doit être décrit ici (origine, fréquence, pièges éventuels, scénarios associés).

## `clean/` — fichiers propres

| Fichier | Type | Description | Scénarios |
|---|---|---|---|
| *(à ajouter)* | univarié | série temporelle propre (ex. mensuelle saisonnière) | 10, 12 |
| *(à ajouter)* | multivarié | plusieurs séries pour VAR/VECM/Granger | 15, 16, 17 |
| *(à ajouter)* | financier | rendements pour GARCH | 13 |

## `broken/` — fichiers volontairement défectueux

| Fichier | Défaut | Scénario |
|---|---|---|
| *(à ajouter)* | PDF en entrée (format refusé) | 5 |
| *(à ajouter)* | CSV séparateur `;` + décimale `,` | 6 |
| *(à ajouter)* | colonne de dates absente / dates en double | 7 |
| *(à ajouter)* | texte dans colonnes numériques + beaucoup de manquants | 8 |
| *(à ajouter)* | série trop courte pour le modèle demandé | 9 |

> Remplacez les lignes *(à ajouter)* par les vrais fichiers au fur et à mesure.
