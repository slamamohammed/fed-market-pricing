# Ce que le marché price pour la Fed : de la lecture de la courbe au produit structuré

**Combien de baisses (ou de hausses) de taux de la Fed le marché anticipe-t-il, a-t-il eu raison, et comment transformer une vue différente en produit pour un client ?**

Le projet suit le chemin d'une idée sur un desk de taux, dans un seul notebook :

| Étape | Ce qu'on fait | Angle desk |
|---|---|---|
| **Lire** le marché | Courbe des taux US lissée par Nelson-Siegel → forwards → trajectoire de la Fed implicitement pricée | Sales |
| **Tester** le marché | Anticipé vs réalisé 2020-2026, contre une prévision naïve | Trading |
| **Transformer** une vue en produit | Pricer d'options de taux (Bachelier) branché sur la même courbe → note à capital garanti | Structuring |

C'est la logique de la fonction **WIRP** de Bloomberg (*World Interest Rate Probability*), que les desks rates consultent chaque matin. WIRP s'appuie sur les futures Fed Funds et les swaps OIS. Ici, l'exercice est reconstruit à la main à partir de la courbe des titres d'État, pour comprendre ce qu'il y a derrière le chiffre, puis prolongé par ce que WIRP n'affiche pas : la comparaison avec les décisions réelles et la traduction en produit.

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slamamohammed/fed-market-pricing/blob/main/fed_market_pricing.ipynb)

## 1. Lire et tester le marché

![Hairy chart](figures/3_hairy_chart.png)

### Résultats clés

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

### Méthode

1. **Données :** taux d'État US de 1 mois à 30 ans et Fed Funds effectif, en moyennes mensuelles depuis 2020 (source : [FRED](https://fred.stlouisfed.org/), St. Louis Fed).
2. **Courbe lissée :** modèle **Nelson-Siegel** (niveau, pente, courbure) estimé chaque mois. Les β sont obtenus par MCO pour chaque λ d'une grille, et on garde le λ qui minimise l'erreur. L'erreur moyenne d'ajustement est d'environ 6 pb.
3. **Forwards :** la courbe des taux forwards instantanés donne le chemin de taux courts anticipé.
4. **Recalage :** le point de départ du chemin est recalé sur le Fed Funds pour neutraliser l'écart entre T-bills et Fed Funds.
5. **Mouvements pricés :** (taux implicite à l'horizon − Fed Funds) / 25 pb.

![Nelson-Siegel](figures/2_nelson_siegel.png)

## 2. Du constat au produit : le pricer

Le marché se trompe surtout aux retournements : un client qui a une vue différente veut l'exprimer. La section 7 du notebook utilise la courbe et les forwards de la partie 1 comme **inputs de pricing** : caps, floors et digitales sur le taux court, avec le modèle de **Bachelier** (le standard des desks de taux).

- **Validation :** parité cap − floor = swap (écart à la précision machine), Monte-Carlo (1,0169 % contre 1,0150 %), digitale égale à moins la dérivée du cap par rapport au strike.
- **Sensibilités (août 2026, 3 ans, 10 M$) :** cap et floor à la monnaie ≈ 101 000 $ ; DV01 +1 244 $ / −1 598 $ par pb ; vega 1 166 $ par pb de vol.
- **Étude de cas, janvier 2024 :** le marché price ≈ 6 baisses ; un client pense qu'il y en aura moins. On structure une **note 2 ans à capital garanti avec coupon digital** (zéro-coupon d'État + budget d'options de 7,31 % après 1 % de marge), pricée uniquement avec les données de l'époque.

| Strike | Coupon promis | Trimestres attendus par le marché | Trimestres payés | Rendement réalisé |
|---|---|---|---|---|
| 4,00 % | 6,93 %/an | 4,4 / 8 | 8 / 8 | 6,93 %/an |
| 4,25 % | 8,24 %/an | 3,7 / 8 | 7 / 8 | 7,21 %/an |
| 4,50 % | 10,19 %/an | 3,0 / 8 | 4 / 8 | 5,10 %/an |

Placement sans risque 2 ans à la même date : ≈ 4,34 %/an. Le cas est choisi après coup : il illustre la mécanique, il ne prouve pas que la stratégie est rentable.

![Note digitale](figures/7_note_digitale.png)

## 3. Analyse critique : ce qu'un desk reprocherait à ce projet

1. **Le mauvais instrument.** Les titres d'État reflètent la Fed de façon indirecte. Leur taux dépend aussi de l'offre de T-bills, du plafond de la dette (avril 2023 : le pire ajustement du projet, ~25 pb d'erreur) et du QE/QT. Un desk utiliserait les futures SOFR / Fed Funds et les swaps OIS, comme WIRP.
2. **La prime de terme n'est pas retirée.** Les forwards mélangent anticipations et rémunération du risque. Les « hausses pricées » du dernier point (environ +1 à 12 mois) peuvent donc n'être que de la prime de terme : **cette lecture « aujourd'hui » n'est pas fiable** sans correction (modèle ACM ou Kim-Wright).
3. **Pas de granularité par réunion.** WIRP donne une probabilité pour chaque réunion du FOMC. Ce projet raisonne par horizon fixe, sur des moyennes mensuelles.
4. **Un modèle de courbe rudimentaire.** Nelson-Siegel colle mal aux courbes inversées et « bossues » de 2023, et λ bute sur les bornes de sa grille dans 18 mois sur 80. Les rendements au pair sont traités comme des taux zéro-coupon, sans bootstrapping. *Nuance :* le chemin à 12 mois est corrélé à 0,99 avec un simple forward 1a1a calculé sans modèle, donc les conclusions ne dépendent pas de ce choix.
5. **Un recalage arbitraire.** Le chemin est décalé en bloc pour partir du Fed Funds, ce qui suppose un écart titres d'État / Fed Funds constant à tous les horizons.
6. **Un backtest statistiquement faible.** 68 mois, mais des fenêtres de 12 mois qui se chevauchent : environ 5 observations réellement indépendantes, dominées par l'épisode 2022. Pas de test statistique, une seule banque centrale.
7. **Volatilité historique, pas implicite (pricer).** Les volatilités implicites des caps et swaptions sont payantes. Calculée sur des moyennes mensuelles, la volatilité est en plus sous-estimée : les digitales hors de la monnaie sont trop bon marché et le coupon promis trop généreux. Les prix sont illustratifs.
8. **Pas de smile, fixing simplifié, pas de risque émetteur.** Une seule volatilité pour tous les strikes ; taux « terme » fixé en début de période au lieu du SOFR composé ; la garantie du capital dépend de la banque émettrice ; marge de 1 % arbitraire.
9. **Étude de cas choisie après coup.** Janvier 2024 illustre la mécanique de la note, pas sa rentabilité.

**Pistes d'amélioration :** reconstruire le chemin réunion par réunion à partir des futures SOFR / OIS (la vraie logique WIRP) ; utiliser des volatilités implicites et un smile pour le pricer ; corriger la prime de terme avec les estimations ACM de la Fed de New York ; passer en données quotidiennes ; appliquer la méthode à la BCE (€STR) ; ajouter un test statistique.

## Structure

```
fed_market_pricing.ipynb   le projet complet : courbe, forwards, backtest, pricer, note
note_methodologique.pdf    note de 10 pages : méthode, résultats, WIRP, analyse critique, pricer
data/taux_mensuels.csv     copie des données (utilisée si FRED ne répond pas)
figures/                   graphiques
```

Le notebook télécharge les données à jour depuis FRED à chaque exécution (sinon il utilise la copie du repo). Il tourne dans Google Colab sans installation.

---

**Mohammed SLAMA**, emlyon business school (Programme Grande École), M1 Ingénierie financière (Université Paris Nanterre)
