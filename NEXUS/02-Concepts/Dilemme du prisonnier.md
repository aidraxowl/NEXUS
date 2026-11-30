---
title: "Dilemme du prisonnier"
aliases:
  - Gefangenendilemma
  - Prisoners' dilemma
  - Wiederholte Spiele
  - Jeux répétés
  - Wettrüsten
tags:
  - type/concept
  - cours/vwl
  - exam/basis-2027-b2
---

> [!abstract] L'essentiel
> **Définition :** jeu à deux joueurs où chacun a une **stratégie dominante** (ne pas coopérer), si bien que l'unique équilibre de Nash est **pire pour les deux** que la coopération (==Gefangenendilemma==).
> **Pourquoi c'est important :** il montre que l'intérêt personnel peut empêcher une coopération qui profiterait à tous. La même structure se retrouve dans la course aux armements, la publicité, les cartels ou la concurrence fiscale.
> **Exemple :** Bonnie et Clyde avouent tous les deux et prennent 5 ans, alors qu'en niant tous les deux ils n'auraient pris qu'un an.

^essentiel

## Explication
**Le jeu de base (V12).** Deux criminels interrogés séparément. Gains en années de prison (négatifs) :

| | Clyde avoue | Clyde nie |
|---|---|---|
| **Bonnie avoue** | −5 / −5 | 0 / −10 |
| **Bonnie nie** | −10 / 0 | −1 / −1 |

Méthode : pour chaque choix de l'autre, chercher la meilleure réponse.
- Si Clyde avoue, Bonnie préfère avouer (−5 > −10).
- Si Clyde nie, Bonnie préfère avouer (0 > −1).

Avouer est donc la ==dominante Strategie== de Bonnie, et par symétrie de Clyde. Équilibre : les deux avouent (−5 / −5). L'optimum commun (−1 / −1) n'est pas stable, car chacun y gagne à dévier.

**La structure générale.** On reconnaît un dilemme du prisonnier à trois éléments : chaque joueur a une stratégie dominante ; l'équilibre est unique ; tous seraient mieux en coopérant. Le cours en donne trois variantes :

| Jeu | Coopération | Équilibre (dominant) | Gains coopération -> équilibre |
|---|---|---|---|
| Course aux armements (2 nations) | ne pas s'armer | s'armer | 0 / 0 -> −5 / −5 |
| Publicité (Marlboro / Camel, mio $) | pas de pub | pub | 4 / 4 -> 3 / 3 |
| Oligopole (Shell / BP, mrd $) | production basse | production haute | 5 / 5 -> 4 / 4 |

**Bon ou mauvais pour la société ?** Le slide 24 parle d'un résultat « socialement » non optimal. Il faut préciser **pour qui**. Pour les prisonniers ou les nations qui s'arment, le dilemme est un échec. Pour les cartels, c'est l'inverse : la non-coopération des firmes donne une production plus élevée et un prix plus bas, donc un gain pour les consommateurs (ajout, Mankiw chap. 17, « Prisoners' dilemma and the welfare of society »).

**Sortir du dilemme : les jeux répétés.** Quand le même jeu se répète (==wiederholte Spiele==, repeated games), coopérer devient plus probable. Selon le cours, la coopération rapporte si son gain est au moins égal au gain immédiat de la trahison plus la valeur actuelle des gains futurs sans coopération. L'idée : trahir rapporte une fois, mais l'autre ne coopère plus ensuite. Une stratégie connue est le « tit for tat » (coopérer d'abord, puis imiter le dernier coup de l'autre ; ajout, Mankiw chap. 17, tournoi d'Axelrod).

## Exemples
- **Militaire :** course aux armements entre deux États rivaux : chacun s'arme pour ne pas être dominé, et les deux paient sans gagner en sécurité. Les accords de contrôle des armements avec vérification essaient de rendre la coopération stable (lien avec le dilemme de sécurité vu en PW).
- **Civil :** concurrence fiscale entre cantons ou pays ; surpêche ; ménage dans une colocation ([[Action collective]]).

## Forces / Limites
**Forces**
- Un modèle minimal qui s'applique à des domaines très différents.
- Explique pourquoi les accords ont besoin de sanctions, de contrôle ou de répétition.

**Limites**
- Suppose des joueurs strictement rationnels et sans communication ; en laboratoire, beaucoup de gens coopèrent plus que prévu.
- Le jeu « one shot » est rare dans la réalité : la plupart des relations se répètent.

## Comparaison / Pièges
| Concept | Différence clé | ⚠️ Piège |
|---|---|---|
| [[Équilibre de Nash]] | notion générale d'équilibre | dans le dilemme, l'équilibre de Nash coïncide avec l'équilibre en stratégies dominantes |
| Kampf der Geschlechter, Chicken | pas de stratégie dominante, **deux** équilibres | ne pas appeler « dilemme du prisonnier » tout jeu avec un mauvais résultat |
| [[Action collective]] | même logique à **n** joueurs (free riding) | le dilemme du prisonnier est le cas à 2 joueurs |

## Liens
- **Thème :** [[Théorie des jeux]]
- **Proche de :** [[Équilibre de Nash]], [[Oligopole]], [[Action collective]], [[Bien public]]
- **Penseur :** John Nash ; Robert Axelrod (ajout)
- **U-Fragen :** [[UF VWL V12]]

## Questions de compréhension
> [!question]- Pourquoi l'optimum commun « les deux nient » n'est-il pas un équilibre ?
> Si l'autre nie, avouer fait passer de −1 à 0 : chacun a intérêt à dévier. Un équilibre exige qu'aucun joueur ne puisse améliorer son sort seul.

> [!question]- Pourquoi la répétition du jeu favorise-t-elle la coopération ?
> Parce que la trahison est punie aux tours suivants : le gain immédiat de la trahison doit être comparé à la perte de tous les gains futurs de la coopération.

## Sources
- Notes brutes : [[NB VWL V12 - 20261203]]
- Mankiw/Taylor, *Grundzüge der VWL*, 9e éd., chap. 13
- Mankiw, *Principles of Economics*, 9e éd. (angl.), sections 17-2 (dilemme et bien-être, tournoi d'Axelrod)
