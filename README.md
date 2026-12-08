# Projet IPS

Ce programme lit les fichiers CSV des collèges et des lycées du Rhône afin de récupérer leurs valeurs d'Indice de Position Sociale. Il calcule pour chaque niveau le nombre d'établissements ainsi que l'IPS moyen, minimum et maximum. 

Les résultats sont regroupés dans un tableau de synthèse puis enregistrés dans le fichier.

## Les données

les deux fichiers sont ips-colleges-rhone.csv et ips-lycees-rhone.csv, une ligne représente un établissement scolaire avec ses caractéristiques (commune, secteur, nom de l'établissement, IPS, etc.), la source (DEPP, data.education.gouv.fr), la licence (Licence Ouverte 2.0).

Avant d'exécuter le programme, copier les fichiers dans le dossier data/.

## Installer

Les commandes d'installation depuis le dossier :

```
uv venv
uv pip install -r requirements.txt
```

## Lancer la commande, et la sortie que l'on doit obtenir

```
uv run python main.py

Sortie

Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3

```

## Résultats

| niveau | etablissements | ips_moyen | ips_median | ips_min | ips_max |
| :--- | :---: | :---: | :---: | :---: | :---: |
| collèges | 173 | 110.8 | 110.5 |69.1 | 154.1 |
| lycées | 115 | 112.1 | 114.7 | 69.6 | 153.3 |

Les lycées ont un IPS moyen légèrement plus élevé que les collèges (112,1 contre 110,8), mais les deux niveaux présentent des écarts comparables entre les établissements les plus favorisés et les moins favorisés.




