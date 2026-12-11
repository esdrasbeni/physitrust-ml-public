# PhysiTrust ML

**Indicateurs physiques et seuils à taux de fausses alertes contrôlé pour la détection précoce des fuites d'air d'un compresseur ferroviaire**

Projet de recherche appliquée en apprentissage automatique sur des données réelles d'exploitation (jeu de données public MetroPT-3, métro de Porto). Prototype de recherche, pas un système industriel.

> Le code source est privé. Ce dépôt présente la question, la méthode, les résultats et leurs limites.

## La question

Le compresseur d'air d'un train fonctionne par cycles : il remplit un réservoir jusqu'à environ 10 bar, s'arrête, et la pression baisse sous l'effet de la consommation du train et des fuites jusqu'à environ 8 bar. Une fuite augmente le débit sortant.

**Des indicateurs tirés d'un modèle physique de ce réservoir détectent-ils les fuites plus tôt, à nombre de fausses alertes égal, que des statistiques génériques des capteurs ?**

## Données

- MetroPT-3 : 1 516 948 mesures de 15 capteurs, février à août 2020, 4 fuites d'air déclarées par l'opérateur.
- Contrôle qualité : 17,8 % de la période sans données ; **170 h de valeurs figées** (enregistreur bloqué) détectées et retirées. Sans ce filtre, deux de ces épisodes ressemblent à des pannes.

![Couverture des données](figures/01_couverture.png)

## Méthode

1. **Modèle physique** (bilan de masse d'un réservoir, gaz parfait, isotherme). Chaque cycle du compresseur est segmenté, et l'on mesure la constante de décharge τ, la pente de décharge, la durée de charge, le rapport de charge, et le débit sortant estimé par bilan de masse.
2. **Sept détecteurs** comparés : l'alarme industrielle existante (pression < 7 bar), des z-scores robustes et des Isolation Forest sur indicateurs statistiques, physiques ou les deux, et un détecteur de tendance sur 24 h.
3. **Même règle pour tous** : seuil choisi sur une période de calibration saine pour ne pas dépasser **1 fausse alerte par semaine**, puis évaluation sur 4,5 mois de test jamais vus, dans l'ordre chronologique.
4. **Métriques** : fausses alertes par semaine, pannes détectées avec intervalle de confiance exact, anticipation par panne, courbe anticipation / fausses alertes, ablation, sensibilité à l'horizon. Pas d'accuracy (moins de 2 % du temps est en panne).

![Un cycle du compresseur](figures/02_cycle_exemple.png)

## Résultats

### 1. Le modèle physique est cohérent avec les mesures

Sur **10 309 cycles valides**, la décharge est ajustée avec un R² médian de 0,996. Le débit sortant estimé par bilan de masse (médiane 0,099 du débit du compresseur) prédit le rapport de charge mesuré (médiane 0,110 ; corrélation 0,77).

### 2. Comparaison à 1 fausse alerte par semaine (test : 17/04 → 01/09/2020)

| Détecteur | Fausses alertes / semaine | Pannes détectées | Anticipation médiane |
|---|---|---|---|
| Alarme industrielle (pression < 7 bar) | 4,85 | 3/4 | coïncidences |
| Z-score statistiques | 0,08 | 4/4 | −1,3 h |
| **Z-score physique** | **0,00** | **4/4** | −1,8 h |
| Isolation Forest statistiques | 0,37 | 4/4 | −1,5 h |
| Isolation Forest physique | 0,52 | 4/4 | −1,4 h |
| Isolation Forest stats + physique | 0,37 | 4/4 | −1,6 h |
| Tendance physique 24 h (exploratoire) | 2,09 | 1/4 | +13,5 h |

Anticipation négative = première alarme **après** le début déclaré.

- Tous les détecteurs appris trouvent les 4 pannes, environ 1 à 2 h après leur début déclaré.
- Le détecteur le plus simple, sur 8 indicateurs physiques lisibles, n'a produit **aucune fausse alerte en 4,5 mois** (hors jours suspects).
- L'alarme industrielle produit près de 5 fausses alertes par semaine : elle s'allume surtout aux redémarrages après stationnement.

![Scores des détecteurs](figures/04_scores.png)

### 3. Les indicateurs physiques tiennent mieux le budget quand l'exploitation dérive

La consommation d'air du train change fortement avec la saison (τ passe d'environ 170 min en février à 65-110 min l'été). Quand on desserre le budget, les détecteurs statistiques dépassent nettement la cible sur le test (jusqu'à 21,7 fausses alertes par semaine pour une cible de 14), les détecteurs physiques restent en dessous.

![Compromis](figures/05_compromis.png)

### 4. Une panne sur quatre avait un précurseur physique

Dans les 72 h précédant la panne 4, τ médian tombe à 47 min (1er centile des périodes saines) et le rapport de charge monte au 99e centile : la fuite était mesurable environ 14 h avant sa déclaration. Les pannes 2 et 3 n'ont aucun précurseur mesurable ; la panne 1 est précédée de 15 h de données figées.

![72 h avant chaque panne](figures/07_zoom_pannes.png)

## Conclusion

L'hypothèse « les indicateurs physiques anticipent mieux » **n'est pas confirmée** dans sa forme forte : 3 pannes sur 4 apparaissent brutales à cette résolution, quels que soient les indicateurs. Les indicateurs physiques apportent en revanche :

- le **taux de fausses alertes le plus bas** à détection égale ;
- une **meilleure tenue du budget** de fausses alertes sous dérive saisonnière ;
- des **alertes explicables** (charge continue, débit sortant, pente de décharge) ;
- un **précurseur mesurable** pour la seule panne progressive.

## Apports

1. Une chaîne reproductible et chronologiquement propre sur MetroPT-3, avec un contrôle qualité qui retire 170 h de données invalides.
2. Un modèle physique de réservoir confronté à plus de 10 000 cycles réels.
3. Une comparaison à budget de fausses alertes identique pour tous les détecteurs, avec ablation, sensibilité et résultats par panne, résultat négatif compris.
4. Un précurseur physique identifié (panne 4) et un événement non déclaré probable (23 août 2020).

## Limites

- **4 pannes seulement** : l'intervalle de confiance à 95 % d'un rappel de 4/4 est [0,40 ; 1]. Aucune différence de détection n'est statistiquement établie ; les comparaisons de fausses alertes, mesurées sur des mois, sont plus solides.
- Annotations imprécises et probablement incomplètes ; une seule machine ; une seule saison.
- Le détecteur de tendance a été conçu après l'analyse des précurseurs : il doit être validé sur d'autres données.

## Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Quarto · pytest

## Données et licence

Davari, N., Veloso, B., Ribeiro, R., & Gama, J. (2021). *MetroPT-3 Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5VW3R — CC BY 4.0. Les données ne sont pas redistribuées ici.
