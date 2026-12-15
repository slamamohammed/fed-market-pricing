# Ce que le marché price pour la Fed

**Combien de baisses (ou de hausses) de taux de la Fed le marché anticipe-t-il, et a-t-il eu raison ?**

À partir de la courbe des taux d'État US, ce projet reconstruit chaque mois la trajectoire de la Fed implicitement pricée par le marché, puis la compare à ce que la Fed a réellement fait entre 2020 et 2026.

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slamamohammed/fed-market-pricing/blob/main/fed_market_pricing.ipynb)

![Hairy chart](figures/3_hairy_chart.png)

## Résultats clés

| Date | Contexte | Fed Funds | Mouvements de 25 pb pricés à 12 mois | Anticipé à +12 mois | Réalisé à +12 mois |
|---|---|---|---|---|---|
| 01/2022 | Juste avant les hausses | 0,08 % | **+4 hausses** | 1,11 % | **4,33 %** |
| 06/2022 | En plein cycle de hausses | 1,21 % | +10,5 hausses | 3,84 % | 5,08 % |
| 07/2023 | Dernière hausse, courbe inversée | 5,12 % | −2 baisses | 4,59 % | 5,33 % |
| 01/2024 | Le marché parie sur 6 baisses | 5,33 % | **−6 baisses** | 3,82 % | 4,33 % |
| 09/2024 | Première baisse (−50 pb) | 5,13 % | −7,5 baisses | 3,25 % | 4,22 % |

- **2022 :** le marché a massivement sous-estimé le cycle de hausses. Il pricait environ 4 hausses, la Fed en a fait l'équivalent de 17.
- **2023-2024 :** il a anticipé les baisses trop tôt et en trop grand nombre.
- **Sur toute la période :** l'erreur absolue moyenne à 12 mois est d'environ **0,8 point de %**. Les forwards sont un prix, pas une prévision.

![Anticipé vs réalisé](figures/4_anticipe_vs_realise.png)

## Méthode

1. **Données :** taux d'État US de 1 mois à 30 ans et Fed Funds effectif, en moyennes mensuelles depuis 2020 (source : [FRED](https://fred.stlouisfed.org/), St. Louis Fed).
2. **Courbe lissée :** modèle **Nelson-Siegel** (niveau, pente, courbure) estimé chaque mois. Les β sont obtenus par MCO pour chaque λ d'une grille, et on garde le λ qui minimise l'erreur. L'erreur moyenne d'ajustement est d'environ 6 pb.
3. **Forwards :** la courbe des taux forwards instantanés donne le chemin de taux courts anticipé.
4. **Recalage :** le point de départ du chemin est recalé sur le Fed Funds pour neutraliser l'écart entre T-bills et Fed Funds.
5. **Mouvements pricés :** (taux implicite à l'horizon − Fed Funds) / 25 pb.

![Nelson-Siegel](figures/2_nelson_siegel.png)

## Limites

- **Prime de terme :** les forwards contiennent une rémunération du risque, pas seulement des anticipations. Le biais augmente avec l'horizon.
- **Instrument :** les desks utilisent plutôt les futures Fed Funds / SOFR et les swaps OIS. Les titres d'État en sont une bonne approximation, mais imparfaite.
- **Simplifications :** données mensuelles, et rendements traités comme des taux zéro-coupon.
- **Extension possible :** faire la même chose sur la BCE (€STR / Bund).

## Structure

```
fed_market_pricing.ipynb   notebook complet et commenté
data/taux_mensuels.csv     copie des données (utilisée si FRED ne répond pas)
figures/                   graphiques
```

Le notebook télécharge les données à jour depuis FRED à chaque exécution. Il tourne dans Google Colab sans installation.

---

**Mohammed SLAMA**, emlyon business school (Programme Grande École), M1 Ingénierie financière (Université Paris Nanterre)
