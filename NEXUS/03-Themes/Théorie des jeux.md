---
title: "Théorie des jeux"
aliases:
  - Spieltheorie
  - Game theory
  - Strategische Entscheidungen
tags:
  - type/theme
  - cours/vwl
  - exam/basis-2027-b2
---
> [!abstract] L'essentiel
> La théorie des jeux étudie les décisions stratégiques, où le résultat de chacun dépend aussi des choix des autres. Dans un jeu simultané, on cherche les stratégies dominantes et l'équilibre de Nash, où personne ne gagne à changer seul de stratégie. Le dilemme du prisonnier montre qu'un tel équilibre peut être mauvais pour tous : course aux armements, publicité et cartels suivent la même logique, et seule la répétition du jeu rend la coopération plus probable. D'autres jeux, comme la guerre des sexes ou le Chicken Game, ont deux équilibres et posent un problème de coordination. Dans un jeu séquentiel, l'induction à rebours montre qu'une menace n'a d'effet que si elle est crédible.

^essentiel

## Penser stratégiquement
Une décision est stratégique quand on tient compte des choix possibles et probables des autres, et pas seulement de ses propres préférences. Le cours en donne des exemples variés : les échecs, la concurrence fiscale entre États (baisser les impôts attire les investisseurs, mais si tous le font, tous y perdent), la surexploitation de ressources gratuites comme les pâturages communs ou la pêche, ou le ménage dans une colocation. Ce dernier cas rejoint le problème de l'[[Action collective]] vu en science politique.

La discipline naît avec John von Neumann et Oskar Morgenstern (1944). John Nash définit en 1950 l'équilibre qui porte son nom ; Harsanyi, Nash et Selten reçoivent le Nobel en 1994, Aumann et Schelling en 2005. Un jeu se décrit par trois aspects : les gains attachés à chaque combinaison de stratégies, l'ordre des coups et l'information disponible. Le cours traite les jeux à information complète, simultanés puis séquentiels.

## Quand la rationalité individuelle nuit à tous
Avant les matrices, le cours montre le problème avec des règles de vote. À la majorité simple, un candidat peut gagner alors qu'il est le pire choix pour 13 électeurs sur 21. Dans une élection par points, il suffit qu'un membre vote stratégiquement pour créer une égalité, et si tous le font, le candidat que tout le monde juge le plus faible est élu. Le stade de football résume l'idée : se lever améliore sa vue, mais si tout le monde se lève, personne ne voit mieux.

## Le dilemme du prisonnier
Dans le [[Dilemme du prisonnier]], deux suspects interrogés séparément ont chacun intérêt à avouer, quoi que fasse l'autre : avouer est une stratégie dominante. Les deux avouent et prennent cinq ans, alors qu'en niant ils n'auraient pris qu'un an. L'optimum commun n'est pas stable, car chacun gagnerait à s'en écarter.

La même structure se retrouve dans la course aux armements entre deux nations, dans la publicité (Marlboro et Camel font de la publicité et gagnent moins que s'ils s'en abstenaient tous les deux) et dans l'[[Oligopole]] (Shell et BP produisent trop pour maintenir le prix de cartel). Pour qui ce résultat est-il mauvais ? Pour les joueurs, toujours. Pour la société, cela dépend : la course aux armements est un gaspillage, mais l'échec d'un cartel profite aux consommateurs.

Le dilemme peut se résoudre quand le jeu se répète. La trahison rapporte une fois, puis l'autre cesse de coopérer : si les gains futurs comptent assez, coopérer devient rationnel. Dans l'exercice des vestes de plein air, le prof conclut qu'en jeu répété à l'infini, les deux firmes renoncent au marketing, et que cet équilibre n'est pas souhaitable pour l'économie.

## Équilibre de Nash et jeux de coordination
L'[[Équilibre de Nash]] est une combinaison de stratégies où chaque joueur fait de son mieux compte tenu de ce que font les autres. Le dilemme du prisonnier en a un seul, qui correspond aux stratégies dominantes. D'autres jeux n'ont pas de stratégie dominante mais deux équilibres. Dans la guerre des sexes, un couple veut passer la soirée ensemble, l'un préfère la danse, l'autre le bar : les deux équilibres sont « ensemble à la danse » et « ensemble au bar », et le modèle ne dit pas lequel l'emporte. Dans le Chicken Game, deux conducteurs foncent l'un vers l'autre : chacun veut que l'autre braque, et si aucun ne cède, la collision est le pire résultat possible.

Ces équilibres reposent sur des hypothèses fortes, que le prof liste dans l'exercice des vestes : rationalité des joueurs, connaissance commune de cette rationalité, information complète, jeu joué une seule fois et simultanément.

## Jeux séquentiels et menaces crédibles
Quand les joueurs décident l'un après l'autre, on dessine un arbre de décision et on raisonne par induction à rebours, en partant de la dernière décision ([[Jeu séquentiel]]). Dans l'exemple du cours, UPS menace Swift d'une guerre des prix si elle entre sur le marché autrichien. Mais une fois Swift entrée, la guerre coûterait à UPS plus que la cohabitation ; Swift l'anticipe et entre. Pour dissuader, la menace doit être crédible : c'est le cas si le marché est le cœur de métier de la firme en place ou si elle a déjà mené des guerres des prix. Ce type de guerre des prix fait partie des pratiques que la [[Politique de la concurrence]] juge controversées.

---

## Pour réviser

### Comparaison
| | Dilemme du prisonnier | Guerre des sexes | Chicken Game | Jeu séquentiel (entrée) |
|---|---|---|---|---|
| Ordre des coups | simultané | simultané | simultané | l'un après l'autre |
| Stratégie dominante | oui | non | non | (résolu par induction à rebours) |
| Nombre d'équilibres | 1 | 2 | 2 | 1 |
| Problème central | coopération instable | coordination | escalade | crédibilité de la menace |
| Exemple du cours | Bonnie et Clyde, armement, pub, Shell/BP | danse ou bar | voitures face à face | UPS et Swift |

### ⚠️ Pièges d'examen
- Équilibre de Nash ≠ meilleur résultat : il est **stable**, pas forcément souhaitable.
- Une stratégie dominante se vérifie pour **chaque** choix de l'autre joueur, pas seulement un.
- Il peut y avoir un équilibre de Nash sans stratégie dominante (guerre des sexes).
- Dans un jeu séquentiel, commencer par le **dernier** joueur.
- « Socialement mauvais » : préciser pour qui ; un cartel qui échoue est bon pour les consommateurs.

### Questions de synthèse
> [!question]- Montrez que le cartel d'oligopole et la course aux armements ont la même structure. Pourquoi la répétition peut-elle changer le résultat ?
> Dans les deux cas, chaque joueur a une stratégie dominante (produire beaucoup, s'armer) et l'équilibre est pire pour les deux que la coopération (production basse, désarmement). Si le jeu se répète, une trahison est punie aux tours suivants ; la coopération devient rationnelle quand la perte des gains futurs dépasse le gain immédiat de la trahison.

> [!question]- Expliquez pourquoi une menace de guerre des prix ne dissuade pas toujours un entrant, et ce qui la rend crédible.
> Par induction à rebours, l'entrant regarde ce que la firme en place fera une fois l'entrée réalisée. Si la guerre des prix lui coûte plus que la cohabitation, elle ne la mènera pas : la menace est vide. Elle devient crédible si le marché est vital pour la firme ou si elle s'est construit une réputation en menant déjà des guerres des prix.

> [!question]- Pourquoi la théorie des jeux est-elle nécessaire pour l'oligopole, mais pas pour la concurrence parfaite ou la concurrence monopolistique ?
> Dans ces deux structures, chaque firme est trop petite pour que ses choix influencent les autres : elle prend le marché comme donné. En oligopole, chaque firme est assez grande pour que sa production change le prix des autres ; elle doit anticiper leurs réactions, ce qui est précisément une décision stratégique.

> [!question]- En quoi les exemples de vote du cours illustrent-ils la même idée que le dilemme du prisonnier ?
> Dans l'élection par points, chacun améliore ses chances en sous-notant ses meilleurs rivaux ; si tous le font, le plus faible candidat est élu. Comme dans le dilemme, un comportement rationnel pour chacun conduit à un résultat que tous jugent mauvais.

## Sources
- Notes brutes : [[NB VWL V12 - 20261203]]
- Lectures : Mankiw/Taylor, *Grundzüge der VWL*, 9e éd., chap. 13
- Mankiw, *Principles of Economics*, 9e éd. (angl.), section 17-2 (dilemme du prisonnier et bien-être)
