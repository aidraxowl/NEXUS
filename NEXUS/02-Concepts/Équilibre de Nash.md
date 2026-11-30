---
title: "Équilibre de Nash"
aliases:
  - Nash-Gleichgewicht
  - Nash equilibrium
  - Dominante Strategie
  - Stratégie dominante
  - Kampf der Geschlechter
  - Chicken Game
tags:
  - type/concept
  - cours/vwl
  - exam/basis-2027-b2
---

> [!abstract] L'essentiel
> **Définition :** situation où chaque joueur choisit sa meilleure stratégie **compte tenu des stratégies choisies par les autres** : personne ne peut améliorer son sort en changeant seul de stratégie (==Nash-Gleichgewicht==, John Nash, 1950). Une **stratégie dominante** est meilleure quoi que fassent les autres ; quand chaque joueur en a une, l'équilibre est facile à trouver.
> **Pourquoi c'est important :** c'est l'outil de base pour prédire le résultat d'une décision stratégique (oligopole, négociation, politique). Il peut y avoir un seul équilibre, plusieurs, et il n'est pas forcément bon pour les joueurs.
> **Exemple :** dans la « guerre des sexes », aller tous les deux danser et aller tous les deux au bar sont deux équilibres de Nash.

^essentiel

## Explication
**Penser stratégiquement.** Une décision stratégique tient compte des choix possibles et probables des autres, pas seulement de ses propres préférences. La théorie des jeux décrit un jeu par trois aspects : la situation stratégique (quelles stratégies donnent quels gains, ==Auszahlungen==), la structure temporelle (simultané ou séquentiel) et la structure de l'information (symétrique ou non).

**Trouver l'équilibre dans une matrice 2 × 2 (méthode).**
1. Pour chaque stratégie de B, souligner la meilleure réponse de A.
2. Pour chaque stratégie de A, souligner la meilleure réponse de B.
3. Une case où les deux gains sont soulignés est un équilibre de Nash.

Si un joueur a toujours la même meilleure réponse, c'est sa stratégie dominante.

**Trois cas types du cours :**

| Jeu | Stratégies dominantes | Équilibres de Nash | Problème |
|---|---|---|---|
| [[Dilemme du prisonnier]] | oui, pour les deux | un seul | l'équilibre est mauvais pour les deux |
| ==Kampf der Geschlechter== | non | deux | qui l'emporte ? coordination |
| ==Chicken Game== | non | deux | risque de catastrophe si chacun vise « son » équilibre |

**Guerre des sexes.** Elle veut danser, lui aller au bar, mais les deux veulent surtout être ensemble. Gains (elle / lui, lecture du slide) :

| | Lui : danse | Lui : bar |
|---|---|---|
| **Elle : danse** | 10 / 2 | 1 / 1 |
| **Elle : bar** | 0 / 0 | 2 / 10 |

La meilleure réponse est toujours de faire comme l'autre. Équilibres : (danse, danse) et (bar, bar). Le modèle ne dit pas lequel sera atteint.

**Chicken Game.** Deux voitures foncent l'une sur l'autre ; celui qui braque est le « chicken ».

| | B braque | B tout droit |
|---|---|---|
| **A braque** | −1 / −1 | −10 / 10 |
| **A tout droit** | 10 / −10 | −1000 / −1000 |

La meilleure réponse est de faire l'inverse de l'autre. Deux équilibres : l'un braque, l'autre va tout droit. Le danger vient de ce que chacun espère être celui qui va tout droit.

**Hypothèses (réponse du prof, question des vestes) :** joueurs rationnels, connaissance commune de cette rationalité (je sais qu'il sait que je sais…), information complète, jeu joué une seule fois et simultanément.

## Exemples
- **Militaire :** une crise entre deux États qui menacent chacun d'escalader a la structure d'un Chicken Game : chaque côté gagne si l'autre recule, mais si personne ne recule, le résultat est catastrophique pour les deux.
- **Civil :** choix d'un standard technique commun (deux entreprises préfèrent chacune le sien, mais surtout un standard commun) : structure de guerre des sexes.

## Forces / Limites
**Forces**
- Une seule notion d'équilibre pour des jeux très différents.
- Montre qu'un résultat stable n'est pas forcément souhaitable.

**Limites**
- Avec plusieurs équilibres, le modèle ne prédit pas lequel sera atteint.
- Les hypothèses de rationalité et d'information complète sont fortes.

## Comparaison / Pièges
| Concept | Différence clé | ⚠️ Piège |
|---|---|---|
| Stratégie dominante vs équilibre de Nash | la stratégie dominante ne dépend pas de l'autre ; l'équilibre de Nash est une meilleure réponse **à ce que l'autre fait** | il peut y avoir un équilibre de Nash sans stratégie dominante |
| Équilibre de Nash vs optimum | stable ≠ meilleur | dans le dilemme du prisonnier, l'optimum n'est pas un équilibre |
| [[Équilibre de marché]] | offre = demande | même idée de stabilité, mais sans interaction stratégique |

## Liens
- **Thème :** [[Théorie des jeux]]
- **Proche de :** [[Dilemme du prisonnier]], [[Jeu séquentiel]], [[Oligopole]]
- **Penseur :** John Nash (Nobel 1994 avec Harsanyi et Selten)
- **U-Fragen :** [[UF VWL V12]]

## Questions de compréhension
> [!question]- Un jeu peut-il avoir un équilibre de Nash sans qu'aucun joueur n'ait de stratégie dominante ?
> Oui. Dans la guerre des sexes, aucun joueur n'a de stratégie dominante (la meilleure réponse dépend de l'autre), mais il y a deux équilibres de Nash.

> [!question]- Pourquoi le Chicken Game est-il dangereux bien qu'il ait deux équilibres ?
> Chacun préfère l'équilibre où c'est l'autre qui braque. Si les deux tentent d'y arriver, ils vont tout droit et atteignent le pire résultat (−1000 / −1000), qui n'est pas un équilibre mais peut se produire.

## Sources
- Notes brutes : [[NB VWL V12 - 20261203]]
- Mankiw/Taylor, *Grundzüge der VWL*, 9e éd., chap. 13
