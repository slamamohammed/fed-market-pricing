# Ce que le marché price pour la Fed

**Combien de baisses (ou de hausses) de taux de la Fed le marché anticipe-t-il, et a-t-il eu raison ?**

À partir de la courbe des taux d'État US, ce projet reconstruit chaque mois la trajectoire de la Fed implicitement pricée par le marché, puis la compare à ce que la Fed a réellement fait entre 2020 et 2026.

C'est la logique de la fonction **WIRP** de Bloomberg (*World Interest Rate Probability*), que les desks rates consultent chaque matin. WIRP s'appuie sur les futures Fed Funds et les swaps OIS. Ici, l'exercice est reconstruit à la main à partir de la courbe des titres d'État, pour comprendre ce qu'il y a derrière le chiffre. Le projet ajoute aussi ce que WIRP n'affiche pas : la comparaison avec les décisions réelles.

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
- **Sur toute la période :** l'erreur absolue moyenne à 12 mois est d'environ **0,8 point de %**, contre **1,3 point** pour une prévision naïve (« la Fed ne bouge pas »). Le marché apporte donc de l'information, mais il se trompe le plus aux points de retournement, là où les clients ont le plus besoin d'un avis.

![Anticipé vs réalisé](figures/4_anticipe_vs_realise.png)

## Méthode

1. **Données :** taux d'État US de 1 mois à 30 ans et Fed Funds effectif, en moyennes mensuelles depuis 2020 (source : [FRED](https://fred.stlouisfed.org/), St. Louis Fed).
2. **Courbe lissée :** modèle **Nelson-Siegel** (niveau, pente, courbure) estimé chaque mois. Les β sont obtenus par MCO pour chaque λ d'une grille, et on garde le λ qui minimise l'erreur. L'erreur moyenne d'ajustement est d'environ 6 pb.
3. **Forwards :** la courbe des taux forwards instantanés donne le chemin de taux courts anticipé.
4. **Recalage :** le point de départ du chemin est recalé sur le Fed Funds pour neutraliser l'écart entre T-bills et Fed Funds.
5. **Mouvements pricés :** (taux implicite à l'horizon − Fed Funds) / 25 pb.

![Nelson-Siegel](figures/2_nelson_siegel.png)

## Analyse critique : ce qu'un desk reprocherait à ce projet

1. **Le mauvais instrument.** Les titres d'État reflètent la Fed de façon indirecte. Leur taux dépend aussi de l'offre de T-bills, du plafond de la dette (avril 2023 : le pire ajustement du projet, ~25 pb d'erreur) et du QE/QT. Un desk utiliserait les futures SOFR / Fed Funds et les swaps OIS, comme WIRP.
2. **La prime de terme n'est pas retirée.** Les forwards mélangent anticipations et rémunération du risque. Les « hausses pricées » du dernier point (environ +1 à 12 mois) peuvent donc n'être que de la prime de terme : **cette lecture « aujourd'hui » n'est pas fiable** sans correction (modèle ACM ou Kim-Wright).
3. **Pas de granularité par réunion.** WIRP donne une probabilité pour chaque réunion du FOMC. Ce projet raisonne par horizon fixe, sur des moyennes mensuelles.
4. **Un modèle de courbe rudimentaire.** Nelson-Siegel colle mal aux courbes inversées et « bossues » de 2023, et λ bute sur les bornes de sa grille dans 18 mois sur 80. Les rendements au pair sont traités comme des taux zéro-coupon, sans bootstrapping. *Nuance :* le chemin à 12 mois est corrélé à 0,99 avec un simple forward 1a1a calculé sans modèle, donc les conclusions ne dépendent pas de ce choix.
5. **Un recalage arbitraire.** Le chemin est décalé en bloc pour partir du Fed Funds, ce qui suppose un écart titres d'État / Fed Funds constant à tous les horizons.
6. **Un backtest statistiquement faible.** 68 mois, mais des fenêtres de 12 mois qui se chevauchent : environ 5 observations réellement indépendantes, dominées par l'épisode 2022. Pas de test statistique, une seule banque centrale.

**Pistes d'amélioration :** reconstruire le chemin réunion par réunion à partir des futures SOFR / OIS (la vraie logique WIRP) ; corriger la prime de terme avec les estimations ACM de la Fed de New York ; passer en données quotidiennes ; appliquer la méthode à la BCE (€STR) ; ajouter un test statistique.

## Structure

```
fed_market_pricing.ipynb   notebook complet et commenté
note_methodologique.pdf    note de 8 pages : méthode, résultats, lien avec WIRP, analyse critique
data/taux_mensuels.csv     copie des données (utilisée si FRED ne répond pas)
figures/                   graphiques
```

Le notebook télécharge les données à jour depuis FRED à chaque exécution. Il tourne dans Google Colab sans installation.

---

**Mohammed SLAMA**, emlyon business school (Programme Grande École), M1 Ingénierie financière (Université Paris Nanterre)
