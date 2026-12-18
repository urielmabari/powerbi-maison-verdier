# Maison Verdier : tableau de bord des ventes 2024-2025 (Power BI)

Cas pratique Power BI réalisé sur un **jeu de données d'entraînement fictif** : Maison Verdier est une enseigne
inventée (5 boutiques et une boutique en ligne) qui vend de l'informatique, de la téléphonie, de l'électroménager,
du gaming et des accessoires. Les noms et les chiffres sont inventés.

![Tableau de bord Maison Verdier, année 2025](docs/tableau_de_bord.png)

## La mission

La directrice générale prépare le bilan 2025 pour le conseil d'administration et veut un tableau de bord qui réponde à :

1. Quel est notre CA et notre marge en 2025 ? Progressent-ils par rapport à 2024 ?
2. Quelles boutiques progressent, et lesquelles reculent ?
3. Chaque boutique a-t-elle atteint son objectif de CA ?
4. Quelles catégories rapportent le plus (et le moins) de marge ?
5. Comment évoluent les ventes au fil des mois ?
6. Qui sont les meilleurs clients ? Les entreprises sont-elles plus rentables que les particuliers ?
7. Bonus : une boutique a un problème. Laquelle, et pourquoi ?

## Le tableau de bord

| Bloc | Visuel |
|---|---|
| A | Segment Année (2025 par défaut) |
| B | Cartes : CA, évolution du CA, marge, évolution de la marge, taux de marge, nombre de commandes, panier moyen |
| C | Évolution du CA par boutique vs N-1 (en rouge si recul) |
| D | Atteinte des objectifs de CA par boutique (en rouge sous 100 %) |
| E | Marge par catégorie + taux de marge entreprises vs particuliers |
| F | Évolution mensuelle du CA, année N vs N-1 |
| G | Top 10 clients |
| H | Remise moyenne par boutique (en rouge au-delà de 5 %) |

## Résultats clés (2025)

- **CA : 2,78 M€ (+11,7 %)**, marge : 538 k€ (+7,9 %), taux de marge : 19,3 %.
- 4 boutiques sur 6 dépassent leur objectif ; la boutique en ligne atteint 125 %.
- Les **Accessoires** portent le meilleur taux de marge (53 %), le **Gaming** le plus faible (7 %).
- Les **particuliers** sont plus rentables que les entreprises (20,5 % de marge contre 16,5 %).
- Décembre est de loin le mois le plus fort.

### La boutique qui a un problème : Marseille

- Remise moyenne de **6,9 % en 2025** contre 2,7 % en 2024, alors que les autres boutiques restent autour de 3 %.
  La hausse dure toute l'année, pas seulement pendant les promotions de novembre.
- Taux de marge en chute : **20,0 % → 15,7 %**, le plus bas du réseau.
- CA en **recul de 14 %** alors que l'enseigne progresse de 12 %.
- Objectif atteint à **78 %** seulement, le pire score.

Les remises massives n'ont pas fait venir de ventes supplémentaires : Marseille perd à la fois du CA et de la marge.

## Le modèle

- Schéma en étoile : table de faits `Ventes`, dimensions `Produits`, `Clients`, `Magasins`, `calendrier`
  (table DAX 2024-2025) et table `Objectifs` (objectif mensuel par boutique).
- Nettoyage Power Query : suppression des lignes de vente en double, villes normalisées, noms de clients sans
  espaces superflus, clients sans segment conservés sous « Non renseigné ».
- Mesures DAX principales :

```dax
CA = SUMX(Ventes, Ventes[Quantite] * Ventes[Prix_unitaire] * (1 - Ventes[Remise]))
Marge = [CA] - [Cout]
Taux de marge = DIVIDE([Marge], [CA])
CA N-1 = CALCULATE([CA], SAMEPERIODLASTYEAR(calendrier[Date]))
Evolution CA % = DIVIDE([CA] - [CA N-1], [CA N-1])
Atteinte objectif % = DIVIDE([CA], [Objectif])
Remise moyenne = AVERAGE(Ventes[Remise])
Rang client = IF(NOT ISBLANK([CA]), RANKX(ALLSELECTED(Clients), [CA], , DESC, Dense))
```

À noter : 89 noms de clients sont portés par plusieurs personnes différentes ; le Top 10 est donc calculé par
identifiant client et non par nom.

## Ouvrir le projet

Le projet est au format **PBIP** (Power BI Project) : ouvrir `tp.pbip` avec Power BI Desktop.
La source de données (`Maison_Verdier_donnees_ventes.xlsx`) n'est pas incluse : modifier le chemin du fichier
dans Power Query (*Transformer les données*), puis actualiser.
