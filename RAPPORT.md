# Embodied intelligence via learning and evolution

Par Nils Moreau--Thomas

## Méta données

- Titre de l'article : Embodied intelligence via learning and evolution
- Auteurs : Agrim Gupta, Silvio Savarese, Surya Ganguli et Li Fei-Fei
- Année de publication : 2021
- Conférence ou journal : Nature Communication
- Le nombre de citations : 353
- Sujet : Donner un corps qui évolue à une IA

## Contribution

Le papier propose DERL (Deep Evolutionary Reinforcement Learning), un framework qui fait évoluer simultanément la morphologie d'agents virtuels (leur corps) ET leur capacité à apprendre à se déplacer/manipuler des objets, via un processus inspiré de l'évolution darwinienne

Les corps sont représentés dans l'espace UNIMAL ou la tête est "la racine" de l'arbre morphologique et les membres, "les branches"(~10¹⁸ combinaisons possibles avec seulement 10 membres)

Le système d'évolution fonctionne avec un tournoi ou l'agent va choisir 1 parmi les 4 meilleurs agents du moment pour évoluer dans leur sens, avec une mutation (modification de paramètres de membres, ajout/suppression de membres). Ensuite l'enfant créer repart de 0 (il ne connait rien) mais avec son corps il apprend de plus en plus vite au fil des générations (effet Baldwin) et devient de plus en plus économe en énergie, le tout pour exploiter au mieux la physique controlée (causé par une action) et la physique passive (causé par la physique)

Les cycles de vies dans agents sont asynchrones également, ce qui optimise le temps de calcul

576 agent son évalués dans 1 des 3 environnements disponibles :

- FT : terrain plat
- VT : terrain issue de la combinaison de plusieurs (collines,débris,marches)
- MVT : terrain VT avec de la manipulation d'objet

Je n'ai juste pas compris clairement (au niveau du code) comment fonctionne le système "d'action-réaction" des agent et la signification du [schéma c](./ressources/fig1.png)

Ils utilisent MuJoCo comme moteur physique

L'idée est interressante car il y a une interface graphique, et une réel réplication du système évolutif classique, ce qui ouvre pleins de possibilités pour l'avenir et pour comprendre le passé (et peut être même prévoir l'évolution humaine à terme ?)

## Les données

Il n'y a pas de données de bases, l'agent apprend seul à partir de rien

## Les expérimentations

Ils ont mis les agents à la évolués sur 8 nouvelles tâches jamais vu, pour voir leurs adaptabilité. Résultat, les agents MVT apprenent plus vites et sont plus économes. Car "en souffrant ils sont devenu plus fort". Un environnement complexe les a rendu plus robustes et plus optimisés dans leurs sous-tâches (marche, manipulation d'objet, équilibre...)

Ils ont observé un effet baldwin en traçant le temps nécessaire aux 100 meilleurs agents pour atteindre le niveau de performance des meilleurs 25 % de la population initiale, génération par génération ==> divisé par 2 en 10 générations

## Les applications

Ce qui est proposé par le papier pourrait être utilisé pour comprend l'histoire de l'évolution des espèces en biologie
Ou peut être utilisé en robotique pour produire des machines performantes imitant des comportements de la nature

## Analyse critique (difficile)

Le papier est très interressant, il y a des statistiques, et pleins d'explications
Cependant certaines [stats (b)](./ressources/fig2.png) sont compliquées à comprendre
Le vocabulaire est aussi très complexe ("mechanistic basis" par exemple) ce qui a rendu ma lecture difficile

Une des limites de la solution est que les tâches n'étaient pas "humaines" dans le sens ou cela avait pour but d'imité des comportements d'animaux plus que ceux d'humain, c'est un peu dommage.

Le papier de recherche a été très interressant pour moi car j'ai pu approfondir ma compréhension de ce mechanisme de simulation d'évolution

## Les références

> Le papier de recherche

- Embodied intelligence via learning and evolution
    - Auteur : Agrim Gupta, Silvio Savarese, Surya Ganguli et Li Fei-Fei
    - Année de publication : 2021
    - Moyen de publication : Nature Communication
    - Lien : https://www.nature.com/articles/s41467-021-25874-z

> Pour comprendre les graphiques, et globalement l'entièreté du papier de recherche

- J'ai codé l'évolution de créatures qui grimpent
    - Auteur : CodeBH
    - Mois et Année de publication : 2025
    - Moyen de publication : Youtube
    - Lien : https://www.youtube.com/watch?v=PiWgzThhF9M

- J'ai codé des créatures qui s'adaptent aux éléments.
    - Auteur : CodeBH
    - Année de publication : 2026
    - Moyen de publication : Youtube
    - Lien : https://www.youtube.com/watch?v=p4maHUDj_a0

> Pour comprendre le code (j'ai vite abandonné l'idée)

- derl
    - Auteur : Agrim Gupta
    - Année de publication : 2021
    - Moyen de publication : GitHub
    - Lien : https://github.com/agrimgupta92/derl
