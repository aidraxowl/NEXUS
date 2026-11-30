---
title: "Jeu séquentiel"
aliases:
  - Sequentielles Spiel
  - Sequential game
  - Rückwärtsinduktion
  - Induction à rebours
  - Menace crédible
  - Entscheidungsbaum
tags:
  - type/concept
  - cours/vwl
  - exam/basis-2027-b2
---

> [!abstract] L'essentiel
> **Définition :** jeu où les joueurs décident **l'un après l'autre**, en connaissant le coup précédent (==sequentielles Spiel==), contrairement au jeu simultané. On le représente par un arbre de décision (==Entscheidungsbaum==) et on le résout par **induction à rebours** (==Rückwärtsinduktion==) : on part de la dernière décision et on remonte.
> **Pourquoi c'est important :** l'induction à rebours sépare les menaces **crédibles** de celles qui ne le sont pas. Une menace que le joueur n'aurait pas intérêt à exécuter le moment venu ne dissuade personne.
> **Exemple :** UPS menace Swift d'une guerre des prix si elle entre sur le marché autrichien ; mais une fois Swift entrée, la guerre des prix coûterait à UPS : la menace n'est pas crédible et Swift entre.

^essentiel

## Explication
**Exemple du cours (V12) : entrée sur le marché.** UPS domine la livraison de colis en Autriche, Swift hésite à entrer. Gains (Swift / UPS) :

```mermaid
flowchart LR
  S{Swift} -->|n'entre pas| A["0 / 300"]
  S -->|entre| U{UPS}
  U -->|guerre des prix| B["−200 / −100"]
  U -->|pas de guerre| C["100 / 100"]
```

**Induction à rebours, pas à pas.**
1. Dernière décision : UPS, une fois Swift entrée, compare −100 (guerre) et 100 (pas de guerre) -> pas de guerre.
2. On remonte : Swift sait que UPS ne fera pas la guerre ; elle compare 0 (rester dehors) et 100 (entrer) -> elle entre.
3. Résultat : 100 / 100.

**Menace crédible.** Avant l'entrée, UPS a intérêt à annoncer une guerre des prix, car si Swift y croyait, elle resterait dehors et UPS garderait 300. Mais l'annonce est vide tant qu'UPS n'a pas intérêt à l'exécuter. Selon le cours, la menace devient ==glaubhaft== si :
- le marché est le cœur de métier de la firme (elle ne peut pas le céder) ;
- la firme a déjà mené plusieurs guerres des prix par le passé (réputation).

**Lien avec la politique de la concurrence.** La guerre des prix destinée à empêcher une entrée est le ==ruinöser Preiskampf== cité parmi les pratiques controversées ([[Politique de la concurrence]]).

## Exemples
- **Militaire :** la dissuasion repose sur la crédibilité. Une menace de riposte n'empêche une agression que si l'adversaire croit qu'elle sera exécutée une fois l'agression commise ; d'où l'importance des engagements difficiles à renier.
- **Civil :** un employeur qui annonce qu'il ne négociera jamais avec un syndicat ; si la grève lui coûte plus cher qu'un accord, l'annonce n'est pas crédible.

## Forces / Limites
**Forces**
- Méthode mécanique et sûre pour les jeux à information complète.
- Explique la valeur de la réputation et des engagements irréversibles.

**Limites**
- Suppose que chaque joueur connaît tous les gains et anticipe parfaitement les autres.
- Dans un jeu répété, une firme peut exécuter une menace coûteuse pour construire sa réputation, ce que l'arbre simple ne montre pas.

## Comparaison / Pièges
| Concept | Différence clé | ⚠️ Piège |
|---|---|---|
| Jeu simultané ([[Équilibre de Nash]]) | décisions sans connaître celle de l'autre ; matrice | ne pas résoudre un jeu séquentiel avec une matrice sans tenir compte de l'ordre |
| Menace vs menace crédible | crédible = dans l'intérêt du joueur au moment de l'exécuter | commencer l'analyse par le **premier** joueur au lieu du dernier |

## Liens
- **Thème :** [[Théorie des jeux]]
- **Proche de :** [[Équilibre de Nash]], [[Politique de la concurrence]], [[Barrières à l'entrée]], [[Oligopole]]
- **U-Fragen :** [[UF VWL V12]]

## Questions de compréhension
> [!question]- Pourquoi l'induction à rebours commence-t-elle par la dernière décision ?
> Parce que le joueur qui décide en premier doit savoir ce que l'autre fera ensuite. La dernière décision ne dépend plus d'aucune anticipation : on peut la résoudre directement, puis remonter.

> [!question]- Que devrait changer UPS pour que Swift reste dehors ?
> Rendre la guerre des prix rentable ou inévitable une fois Swift entrée (engagement de capacité, réputation de combattre), de sorte que Swift anticipe un gain négatif en entrant.

## Sources
- Notes brutes : [[NB VWL V12 - 20261203]]
- Mankiw/Taylor, *Grundzüge der VWL*, 9e éd., chap. 13
