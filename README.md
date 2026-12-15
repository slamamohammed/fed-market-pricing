# Ce que le marché price pour la Fed : de la lecture de la courbe au produit structuré

**Combien de baisses (ou de hausses) de taux de la Fed le marché anticipe-t-il, a-t-il eu raison, et comment transformer une vue différente en produit pour un client ?**

Le projet suit le chemin d'une idée sur un desk de taux, dans un seul notebook :

| Étape | Ce qu'on fait | Angle desk |
|---|---|---|
| **Lire** le marché | Courbe des taux US lissée par Nelson-Siegel → forwards → trajectoire de la Fed implicitement pricée | Sales |
| **Tester** le marché | Anticipé vs réalisé : 2020-2026 en détail, puis 1994-2026 cycle par cycle, contre une prévision naïve | Trading |
| **Transformer** une vue en produit | Pricer d'options de taux (Bachelier) branché sur la même courbe → note à capital garanti | Structuring |
| **Réagir** à l'actualité | Surprise de chacune des 40 réunions de la Fed (2022-2026) et impact sur la valeur de la note | Les trois |

C'est la logique de la fonction **WIRP** de Bloomberg (*World Interest Rate Probability*), que les desks rates consultent chaque matin. WIRP s'appuie sur les futures Fed Funds et les swaps OIS. Ici, l'exercice est reconstruit à la main à partir de la courbe des titres d'État, pour comprendre ce qu'il y a derrière le chiffre, puis prolongé par ce que WIRP n'affiche pas : la comparaison avec les décisions réelles et la traduction en produit.

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slamamohammed/fed-market-pricing/blob/main/fed_market_pricing.ipynb)

## 1. Lire et tester le marché

![Hairy chart](figures/3_hairy_chart.png)

### Résultats clés

| Date | Contexte | Fed Funds | Mouvements de 25 pb pricés à 12 mois | Anticipé à +12 mois | Réalisé à +12 mois |
|---|---|---|---|---|---|
| 01/2022 | Juste avant les hausses | 0,08 % | **+4 hausses** | 1,11 % | **4,33 %** |
| 06/2022 | En plein cycle de hausses | 1,20 % | +10,5 hausses | 3,83 % | 5,08 % |
| 07/2023 | Dernière hausse, courbe inversée | 5,12 % | −2 baisses | 4,59 % | 5,33 % |
| 01/2024 | Le marché parie sur 6 baisses | 5,33 % | **−6 baisses** | 3,82 % | 4,33 % |
| 09/2024 | Première baisse (−50 pb) | 5,13 % | −7,5 baisses | 3,25 % | 4,22 % |

- **2022 :** le marché a massivement sous-estimé le cycle de hausses. Il pricait environ 4 hausses, la Fed en a fait l'équivalent de 17.
- **2023-2024 :** il a anticipé les baisses trop tôt et en trop grand nombre.
- **Sur 2020-2026 :** l'erreur absolue moyenne à 12 mois est de **0,80 point de %**, contre **1,22 point** pour une prévision naïve (« la Fed ne bouge pas »). Le marché apporte donc de l'information, mais il se trompe le plus aux points de retournement, là où les clients ont le plus besoin d'un avis.

![Anticipé vs réalisé](figures/4_anticipe_vs_realise.png)

### Sur le long terme : 1994-2026, cycle par cycle

Le backtest 2020-2026 est dominé par un seul épisode (2022). Même test sur 1994-2026, chaque mois classé selon ce que la Fed a fait ensuite sur 12 mois :

| Régime | Mois | Erreur du marché | Erreur naïve | Biais du marché |
|---|---|---|---|---|
| Hausse | 107 | 0,81 pt | 1,55 pt | −0,65 pt |
| Baisse | 108 | 1,66 pt | 1,62 pt | +1,57 pt |
| Stable | 82 | 0,76 pt | 0,26 pt | +0,58 pt |
| Taux zéro | 85 | 0,31 pt | 0,05 pt | +0,31 pt |
| **Tout, hors taux zéro** | 297 | **1,10 pt** | **1,22 pt** | +0,50 pt |

- **Le marché sous-estime l'ampleur des cycles, dans les deux sens** : biais négatif en cycle de hausse, fortement positif en cycle de baisse. Le biais de 2020-2026 n'était pas une règle.
- **Il anticipe bien les hausses, mal les baisses** : deux fois mieux que le naïf quand la Fed monte, pas mieux quand elle baisse. Les grandes baisses (2001, 2008, 2020) répondent à des chocs que personne ne pricait.
- **En période stable, il price des hausses qui n'arrivent pas** : la trace de la prime de terme.

![Long terme](figures/8_long_terme.png)

### Méthode

1. **Données :** taux d'État US de 1 mois à 30 ans et Fed Funds effectif, en moyennes mensuelles depuis février 1994, quand la Fed commence à annoncer ses décisions (analyse détaillée depuis 2020), plus des données quotidiennes depuis 2021 pour les annonces (source : [FRED](https://fred.stlouisfed.org/), St. Louis Fed).
2. **Courbe lissée :** modèle **Nelson-Siegel** (niveau, pente, courbure) estimé chaque mois. Les β sont obtenus par MCO pour chaque λ d'une grille, et on garde le λ qui minimise l'erreur. L'erreur moyenne d'ajustement est d'environ 6 pb.
3. **Forwards :** la courbe des taux forwards instantanés donne le chemin de taux courts anticipé.
4. **Recalage :** le point de départ du chemin est recalé sur le Fed Funds pour neutraliser l'écart entre T-bills et Fed Funds.
5. **Mouvements pricés :** (taux implicite à l'horizon − Fed Funds) / 25 pb.

![Nelson-Siegel](figures/2_nelson_siegel.png)

## 2. Du constat au produit : le pricer

Le marché se trompe surtout aux retournements : un client qui a une vue différente veut l'exprimer. La section 8 du notebook utilise la courbe et les forwards de la partie 1 comme **inputs de pricing** : caps, floors et digitales sur le taux court, avec le modèle de **Bachelier** (le standard des desks de taux).

- **Validation :** parité cap − floor = swap (écart à la précision machine), Monte-Carlo (1,4032 % contre 1,4013 %), digitale égale à moins la dérivée du cap par rapport au strike.
- **Sensibilités (novembre 2026, 3 ans, 10 M$) :** cap et floor à la monnaie (4,28 %) ≈ 101 000 $ ; DV01 +1 240 $ / −1 590 $ par pb ; vega 1 160 $ par pb de vol.
- **Étude de cas, janvier 2024 :** le marché price ≈ 6 baisses ; un client pense qu'il y en aura moins. On structure une **note 2 ans à capital garanti avec coupon digital** (zéro-coupon d'État + budget d'options de 7,31 % après 1 % de marge), pricée uniquement avec les données de l'époque.

| Strike | Coupon promis | Trimestres attendus par le marché | Trimestres payés | Rendement réalisé |
|---|---|---|---|---|
| 4,00 % | 6,93 %/an | 4,4 / 8 | 8 / 8 | 6,93 %/an |
| 4,25 % | 8,24 %/an | 3,7 / 8 | 7 / 8 | 7,21 %/an |
| 4,50 % | 10,19 %/an | 3,0 / 8 | 4 / 8 | 5,10 %/an |

Placement sans risque 2 ans à la même date : ≈ 4,34 %/an. Le cas est choisi après coup : il illustre la mécanique, il ne prouve pas que la stratégie est rentable.

![Note digitale](figures/7_note_digitale.png)

## 3. Réagir à l'actualité : les annonces de la Fed (2022-2026)

Pour chacune des 40 réunions de la Fed de 2022 à 2026, on mesure la variation des taux entre la veille et le jour de l'annonce, en données quotidiennes et sans modèle : le taux 3 mois (surprise sur la décision) et le forward « 1 an dans 1 an » (surprise sur le message), dans la logique de Kuttner (2001) et de Gürkaynak, Sack et Swanson (2005).

| Réunion | Décision | Δ forward 1a1a | Ce qui s'est passé |
|---|---|---|---|
| 13/12/2023 | Statu quo | −34 pb | Le « pivot » : projections avec trois baisses en 2024 |
| 22/03/2023 | +25 pb | −30 pb | Une semaine après SVB : hausse, mais fin des hausses « continues » annoncées |
| 15/06/2022 | +75 pb | −28 pb | Hausse déjà annoncée par la presse ; Powell : ce rythme ne sera pas la norme |
| 01/02/2023 | +25 pb | −22 pb | Powell : la « désinflation » a commencé |
| 26/01/2022 | Statu quo | +17 pb | Première hausse annoncée pour mars |

- **Trois des quatre plus fortes baisses du chemin pricé ont eu lieu un jour de hausse** : la décision est anticipée, c'est le message sur la suite qui surprend.
- Les jours de réunion, le taux 2 ans bouge en moyenne de 7,9 pb, contre 4,7 pb les autres jours.
- **Impact sur la note de janvier 2024 :** à chaque annonce, le zéro-coupon et les coupons digitaux bougent souvent en sens inverse. Le 18/12/2024 (baisse de 25 pb, mais message plus dur), le zéro-coupon perd 4 000 $ et les coupons gagnent 44 000 $ : la note est en partie couverte contre une remontée des taux, ce qui colle à la vue du client.

![Surprises FOMC](figures/9_surprises_fomc.png)

## 4. Analyse critique : ce qu'un desk reprocherait à ce projet

1. **Le mauvais instrument.** Les titres d'État reflètent la Fed de façon indirecte. Leur taux dépend aussi de l'offre de T-bills, du plafond de la dette (avril 2023 : le pire ajustement du projet, ~25 pb d'erreur) et du QE/QT. Un desk utiliserait les futures SOFR / Fed Funds et les swaps OIS, comme WIRP.
2. **La prime de terme n'est pas retirée.** Les forwards mélangent anticipations et rémunération du risque. Les « hausses pricées » du dernier point (environ +1 à 12 mois) peuvent donc n'être que de la prime de terme : **cette lecture « aujourd'hui » n'est pas fiable** sans correction (modèle ACM ou Kim-Wright).
3. **Pas de granularité par réunion.** WIRP donne une probabilité pour chaque réunion du FOMC. Ce projet raisonne par horizon fixe, sur des moyennes mensuelles.
4. **Un modèle de courbe rudimentaire.** Nelson-Siegel colle mal aux courbes inversées et « bossues » de 2023, et λ bute sur les bornes de sa grille dans 18 mois sur 80. Les rendements au pair sont traités comme des taux zéro-coupon, sans bootstrapping. *Nuance :* le chemin à 12 mois est corrélé à 0,99 avec un simple forward 1a1a calculé sans modèle, donc les conclusions ne dépendent pas de ce choix.
5. **Un recalage arbitraire.** Le chemin est décalé en bloc pour partir du Fed Funds, ce qui suppose un écart titres d'État / Fed Funds constant à tous les horizons.
6. **Un backtest statistiquement fragile.** Sur 2020-2026, les fenêtres de 12 mois se chevauchent : environ 5 observations indépendantes, dominées par 2022. Le test 1994-2026 couvre plusieurs cycles, mais sans test statistique formel, sur une seule banque centrale.
7. **Volatilité historique, pas implicite (pricer).** Les volatilités implicites des caps et swaptions sont payantes. Calculée sur des moyennes mensuelles, la volatilité est en plus sous-estimée : les digitales hors de la monnaie sont trop bon marché et le coupon promis trop généreux. Les prix sont illustratifs.
8. **Pas de smile, fixing simplifié, pas de risque émetteur.** Une seule volatilité pour tous les strikes ; taux « terme » fixé en début de période au lieu du SOFR composé ; la garantie du capital dépend de la banque émettrice ; marge de 1 % arbitraire.
9. **Étude de cas choisie après coup.** Janvier 2024 illustre la mécanique de la note, pas sa rentabilité.
10. **Annonces mesurées sur un jour.** Les études académiques utilisent 30 minutes autour de l'annonce, avec des données intrajournalières payantes : sur une journée, d'autres nouvelles se mélangent à l'effet de la Fed.

**Pistes d'amélioration :** reconstruire le chemin réunion par réunion à partir des futures SOFR / OIS (la vraie logique WIRP) ; utiliser des volatilités implicites et un smile pour le pricer ; corriger la prime de terme avec les estimations ACM de la Fed de New York ; passer en données quotidiennes ; appliquer la méthode à la BCE (€STR) ; ajouter un test statistique.

## Structure

```
fed_market_pricing.ipynb   le projet complet : courbe, forwards, backtest, long terme, pricer, note, annonces de la Fed
note_methodologique.pdf    note de 13 pages : méthode, résultats, long terme, WIRP, pricer, annonces, analyse critique
data/taux_mensuels.csv     copie des données mensuelles 1994-2026 (utilisée si FRED ne répond pas)
data/taux_quotidiens.csv   copie des données quotidiennes 2021-2026 (annonces de la Fed)
figures/                   graphiques
```

Le notebook télécharge les données à jour depuis FRED à chaque exécution (sinon il utilise la copie du repo). Il tourne dans Google Colab sans installation.

---

**Mohammed SLAMA**, emlyon business school (Programme Grande École), M1 Ingénierie financière (Université Paris Nanterre)
