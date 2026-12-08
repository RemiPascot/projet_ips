# Projet IPS
Mon main.py affiche des KPIs liés aux IPS des établissements scolaires du Rhone
## Les données
fichier 1 : "data/ips-colleges-rhone.csv"
fichier 2 : "data/ips-lycees-rhone.csv"
Exemple d'une ligne : 2024-2025,01,84,AUVERGNE-RHONE-ALPES,10,LYON,69,RHONE,69385,LYON 5E ARRONDISSEMENT,0690028F,LYCEE GENERAL ET TECHNOLOGIQUE SAINT JUST,public,LEGT,131,,144.2,133.2,37.1,,36.6,119.6,104.2,89.5,134.0,114.7,117.4,101.7,104.7,85.9,121.9,105.4,93.5,136.9,114.4,120.1,104.5,110.3,84.5,126.5,102.4,95.0,140.1,117.1,126.1,101.9,115.7,83.6
Source : DEPP, data.education.gouv.fr
Licence : Licence Ouverte 2.0
Les deux fichiers sont à placer dans le dossier data à la racine
## Installer
uv venv
uv pip install -r requirements.txt
uv run python main.py
## Lancer
Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3
## La grande question sur la vie, l’univers et le reste
"""42"""
## Résultats
Niveaux : 2                          
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3