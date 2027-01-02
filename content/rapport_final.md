# Rapport final

## 2.1 Contexte et objectifs

Cette étude cherche à comprendre où se trouvent les parcs à Lausanne et dans l’Ouest lausannois, à partir de deux caractéristiques du voisinage : la densité de population et la part de surface bâtie. Elle vise aussi à repérer les zones sans parc qui ressemblent pourtant à des zones qui en possèdent.

### Question de recherche

Dans quelle mesure la densité de population et la part de surface bâtie du voisinage (rayon de 250 m) expliquent-elles la présence d’un parc dans un hectare, à Lausanne et dans l’Ouest lausannois, et quelles zones sans parc ont pourtant le profil d’hectares qui en possèdent ?

### Plan d’étude (mis à jour pour refléter les visualisations finales)

- Unité d’analyse : l’hectare de la grille STATPOP (100 m × 100 m), soit 4 043 hectares habités ; le lac est retiré du domaine d’étude.
- Variable à expliquer : présence (1) ou absence (0) d’un parc, binaire car 91 % des hectares n’ont aucun parc. Variables explicatives : densité de population (hab./ha) et part bâtie (%) dans un rayon de 250 m autour du centre de l’hectare, pour qu’un parc ne réduise pas mécaniquement le bâti de son propre hectare.
- Modèle et sorties : régression logistique évaluée sur des blocs de 1 km non vus ; carte principale de la probabilité prédite de parc dans les hectares sans parc, résidus et incertitudes.

### Hypothèses

- **H1** : plus la densité de population du voisinage est élevée, plus la probabilité qu’un hectare contienne un parc est grande.
- **H2** : une forte part de surface bâtie réduit la probabilité de parc.

## 2.2 Méthodologie

### Géodonnées

| Donnée | Source et lien public | Incertitude de mesure |
|---|---|---|
| Population par hectare (STATPOP 2025, 100 m) | OFS, [data.geo.admin.ch](https://data.geo.admin.ch/browser/index.html#/collections/ch.bfs.statistik-bevoelkerung_haushalte/items/statistik-bevoelkerung_haushalte_2025?.language=fr-CH&.asset=asset-statistik-bevoelkerung_haushalte_2025_2056-gpkg) | Protection des données : les hectares de 1 à 3 habitants sont regroupés en une classe (valeur minimale observée : 3 hab./ha). Erreur de 0 à +2 habitants par hectare concerné, soit au plus 0,1 hab./ha sur pop_dens (estimation de l’auteur). Date de référence : 31 décembre.| 
| Bâtiments (swissTLM3D) | swisstopo, [swissTLM3D](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d) | Précision géométrique de 0,2 à 1,5 m en 3D pour les objets bien définis comme les bâtiments (swisstopo). Pour 1 m de décalage : moins de 0,2 point de % sur pct_bati. |
| Parcs, classe park (OpenStreetMap) | Geofabrik, [download.geofabrik.de](https://download.geofabrik.de/europe/switzerland.html) | Aucune précision garantie ; qualité et complétude variables selon les lieux. Position : de l’ordre de quelques mètres (environ 6 m en moyenne face à l’Ordnance Survey au Royaume-Uni). Le risque principal est l’omission de parcs ou leur classement erroné. |
| Districts | swisstopo, [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d) | Précision géométrique de ± 0,5 m en position et en altitude (swisstopo) ; sans effet sur les variables. |
| Lac Léman (OpenStreetMap) | Geofabrik, [download.geofabrik.de](https://download.geofabrik.de/europe/switzerland.html) | utilisé seulement pour retirer le lac |

Données téléchargées du 25 au 29 octobre 2026.

### Chaîne de pré-traitement

La chaîne est réalisée sur QGIS. Son schéma est en annexe.

1. **Domaine d’étude** : extraire les districts de Lausanne et de l’Ouest lausannois, tampon de 300 m, regrouper, retirer le lac (*Différence*).
2. **Découpage** : *Couper* hectares, parcs (park) et bâtiments sur ce domaine ; regrouper les bâtiments.
3. **Part de parc** : *Analyse de superposition* hectares × parcs, qui donne `pct_parc` (%).
4. **Voisinage** : *Centroïdes* des hectares, puis *Tampon* de 250 m (16 segments).
5. **Part bâtie** : superposition voisinages × bâtiments, qui donne `pct_bati` (%).
6. **Densité** : *Joindre par localisation (résumé)* la somme de la population des centroïdes de chaque voisinage, divisée par sa surface en ha : `pop_dens` (hab./ha).
7. **Assemblage** : jointure par valeur de champ (`RELI`), puis *Refactoriser les champs* (4 043 lignes).

Le résultat est un tableau d’une ligne par hectare habité (4 043 lignes) : `RELI`, `pct_parc`, `pct_bati`, `pop_dens`, `pop_ha`.

### Modèle

La présence d’un parc (`pct_parc > 0`) est modélisée par une régression logistique sur les deux variables standardisées ; une forêt aléatoire (300 arbres) sert de comparaison. Comme les hectares voisins se ressemblent, 20 % des blocs de 1 km sont tirés au hasard pour le test (graine 25) : 3 405 hectares d’entraînement (300 parcs) et 638 de test (49 parcs). Les parcs étant rares (8,6 %), l’exactitude est trompeuse (91 % pour un modèle qui répond toujours « pas de parc ») : on utilise l’AUC, la précision moyenne, la sensibilité, la précision et le F1. Le seuil (0,086) est choisi sur l’entraînement par validation croisée spatiale.

## 2.3 Résultats

La densité de population du voisinage est associée positivement à la présence d’un parc, alors que la part bâtie n’a pas d’effet propre. Le pouvoir explicatif du modèle est très modeste.

### Modèle, prédictions et intervalles

La régression logistique est ajustée sur l’entraînement. Les erreurs-types sont robustes (regroupées par blocs), car les hectares voisins ne sont pas indépendants.

| Variable (par écart-type) | Rapport de cotes | IC 95 % robuste | p |
|---|---|---|---|
| Densité de population (`pop_dens`) | 1,78 | 1,36 à 2,33 | < 0,001 |
| Part bâtie (`pct_bati`) | 1,14 | 0,92 à 1,42 | 0,225 |

Une hausse d’environ 50 hab./ha de la densité (un écart-type) multiplie par 1,8 les cotes d’avoir un parc. Le pseudo-R² de McFadden est faible (0,076).

Sur le test (638 hectares), la régression logistique obtient une AUC de 0,79, une précision moyenne de 0,25 (hasard : 0,08) et un F1 de 0,27 ; la forêt aléatoire, respectivement 0,77, 0,24 et 0,27.

L’écart d’AUC entre les deux modèles n’est pas significatif (IC 95 % : −0,04 à +0,07) : on retient la régression logistique, plus simple et interprétable. Avec son seuil de 0,086, elle retrouve 42 des 49 parcs du test (sensibilité de 0,86) mais donne 222 fausses alertes (précision de 0,16) : elle repère des zones favorables, pas les parcs eux-mêmes.

![Carte de la probabilité prédite de présence d’un parc dans les hectares sans parc, districts de Lausanne et de l’Ouest lausannois](img/carte.png)

**Figure 1 : Quelles sont les zones les moins bien desservies en parc extérieur aménagé dans les districts de Lausanne et Lausanne Ouest ?** (Baptiste Grosso, 2026)


### Intervalle
La carte montre les hectares sans parc, colorés selon la probabilité prédite. Elle varie de 0,03 à 0,49 (moyenne de 0,09, proche du taux réel de 8,6 %). La carte n'affiche que les hectares à p >= 0,2. Les valeurs les plus élevées sont dans le centre de Lausanne et le long de l’axe urbain dense, à proximité de parcs existants. Ce sont des déficits relatifs au modèle, pas des manques absolus d’espaces verts : les forêts, jardins privés et terres agricoles ne sont pas comptés comme parcs. Les résidus (observé moins probabilité prédite) sont regroupés dans l’espace, ce qui indique des variables manquantes.

On calcule un intervalle de confiance de la probabilité prédite, et non un intervalle de prédiction. L’issue est binaire (0 ou 1) : un intervalle de prédiction « à la régression » n’aurait pas de sens, alors que l’incertitude porte sur la relation estimée. L’intervalle est calculé sur l’échelle logit puis transformé, ce qui le garde entre 0 et 1.

### Incertitude

| Type | Source | Valeur et unité |
|---|---|---|
| Mesure| Position des bâtiments (décalage de 1 m) | moins de 0,2 point de % sur la part bâtie |
| Mesure| Polygone du tampon de 250 m | environ 0,2 % de la surface du voisinage |
| Mesure| Population STATPOP, parcs OSM | voir 2.2 |
| Estimation  | Effet de la densité | rapport de cotes de 1,78 (IC 95 % de 1,36 à 2,33) |
| Estimation | Performance sur le test (bootstrap par blocs) | AUC de 0,78 (0,66 à 0,87) ; sensibilité de 0,86 (0,70 à 0,92) |
| Estimation | Probabilité prédite par hectare | largeur moyenne de l’IC de 0,053 (5 points de %), maximale de 0,35 |

Les intervalles de performance sont larges : seuls 6 des 24 blocs de test contiennent un parc. L’incertitude est aussi la plus grande là où la probabilité est la plus forte (centre dense), donc là où se trouvent les déficits repérés.

### Écart aux attentes

L’association avec la densité est positive, alors qu’on attendait moins de parcs en zone bâtie. STATPOP ne contient que des hectares habités et la classe *park* exclut forêts, champs et jardins : les périphéries peu denses sont donc entourées d’espaces verts qui ne sont pas comptés.

## 2.4 Données et métadonnées

Le projet empaqueté est téléchargeable ici: [grosso_baptiste_projet.zip](https://unils-my.sharepoint.com/:u:/r/personal/baptiste_grosso_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fbaptiste%5Fgrosso%5Funil%5Fch%2FDocuments%2FDocuments%2Fgrosso%5Fbaptiste%5Fprojet%2Ezip&parent=%2Fpersonal%2Fbaptiste%5Fgrosso%5Funil%5Fch%2FDocuments%2FDocuments&share=cQpBidwTYxLpTbfyyfCfNGZOEgUDfwzagEwoOYKkACVkb1Sj3g , également accessible depuis la page du projet : https://github.com/baptouuuuu08/portfolio/tree/main/content)

Le zip contient le GeoPackage `DONNEES_PROJET.gpkg`, le `README.md`, `requirements.txt`, le projet `.qgz` et le modèle `.model3`.

## 2.5 Utilisation de l'IA

Ce travail a été réalisé à l'aide de l'intelligence artificielle Claude Anthropic. Son utilisation a servi dans l'élaboration (écriture, déboguage, etc.) des scripts pythons présents dans le notebook maître.

## Annexe

### Chaîne de géo-traitement réalisée sur QGIS

![Schéma de la chaîne de géo-traitement réalisée sur QGIS ; les numéros (1) à (4) relient les deux parties du schéma](img/modele_qgis_1.png)
![Schéma de la chaîne de géo-traitement réalisée sur QGIS ; les numéros (1) à (4) relient les deux parties du schéma](img/modele_qgis_2.png) 