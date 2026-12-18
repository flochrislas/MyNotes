---
aliases:
  - Le jeu de la vie
  - Conway's Game of Life
---

# Notes

J'ai découvert ce truc pour la première fois avec [une vidéo Youtube de Sciences étonnantes](https://youtu.be/S-W0NX97DB0?si=Uz1gpJ2_HC3_9GAQ).
Sur [son blog aussi](https://scienceetonnante.com/blog/2017/12/08/le-jeu-de-la-vie/).

Il s'agit de ce qu'on appelle un automate cellulaire.

Liens sur Internet:
- **Golly** (Le logiciel open-source ultime de simulation en 2D et 3D).    
- **LifeWiki** (Le Wikipédia dédié exclusivement au Jeu de la Vie).

En 2026 il sort une deuxième vidéo sur une évolution du jeu de la vie : LENIA. Ca passe du discret au continue dans toutes les dimensions, donc c'est beaucoup plus complexe.
Voir la vidéo [ici](https://youtu.be/PlzV4aJ7iMI?si=2_DpQUhaUhyxG-dx).

# C'est quoi ?

Le **Jeu de la Vie** (ou _Conway's Game of Life_) est l'un des concepts les plus fascinants à l'intersection des mathématiques, de l'informatique et de la philosophie.

Créé par le mathématicien britannique **John Horton Conway** en 1970, ce n'est pas un "jeu" au sens traditionnel : il n'y a pas de joueurs, pas de gagnants, et aucune action n'est requise après le lancement. C'est un **automate cellulaire**, un système "zéro joueur" où l'évolution du jeu est entièrement déterminée par son état initial.

Voici tout ce qu'il faut savoir sur ce chef-d'œuvre de la simulation.

## 1. Le Principe de Base : La Grille et les Cellules

Le jeu se déroule sur une grille bidimensionnelle infinie de cases carrées (les **cellules**). Chaque cellule peut être dans l'un des deux états possibles :

- **Vivante** (généralement colorée ou noire).
- **Morte** (blanche ou vide).

Chaque cellule possède **8 voisines** (les cases qui l'entourent horizontalement, verticalement et en diagonal).

## 2. Les Règles du Jeu (D'une simplicité absolute)

Le temps progresse par sauts discrets appelés **générations**. À chaque génération, l'état de toutes les cellules change simultanément en function de l'état de leurs voisines, selon **quatre règles strictes** :

1. **Surpopulation :** Une cellule vivante qui a **plus de 3 voisines vivantes** meurt (étouffement).
2. **Isolement :** Une cellule vivante qui a **moins de 2 voisines vivantes** meurt (solitude).
3. **Survie :** Une cellule vivante qui a **2 ou 3 voisines vivantes** reste en vie pour la génération suivante.
4. **Naissance :** Une cellule morte qui a **exactement 3 voisines vivantes** devient une cellule vivante (reproduction).

> **En résumé :**
>
> - $2 \text{ ou } 3 \text{ voisines} \rightarrow \text{Vie/Survie}$
> 	
> - $3 \text{ voisines exactement} \rightarrow \text{Naissance}$
> 	
> - $\text{Tout le reste} \rightarrow \text{Mort}$
> 	

## 3. Le Bestiaire : Les Structures Émergentes

Malgré la simplicité des règles, des formes complexes et récurrentes émergent rapidement. Les passionnés les ont classées en plusieurs catégories :

### Les Natures Mortes (Still Lives)

Ce sont des structures stables qui ne changent jamais d'une génération à l'autre.

- **Le Bloc (Block) :** Un carré de $2\times2$ cellules vivantes. Chaque cellule a 3 voisines, donc elle survit. Les cellules mortes autour n'ont pas assez de voisines pour naître.
- **La Ruche (Beehive) ou le Phare.**

### Les Oscillateurs

Ces structures changent de forme mais reviennent à leur état initial après un nombre fixe de générations (une période).

- **Le Clignotant (Blinker) :** Une ligne de 3 cellules qui alterne entre horizontal et verticale (période 2).
- **Le Crapaud (Toad) ou la Balise (Beacon).**

### Les Vaisseaux (Spaceships)

Ce sont des structures qui oscillent tout en **se déplaçant** à travers la grille.

- **Le Planeur (Glider) :** La structure la plus célèbre. Composé de 5 cellules, il se déplace en diagonal d'une case toutes les 4 générations.
- **Le Vaisseau Léger (LWSS) :** Il se déplace orthogonalement.

### Les Canons et Générateurs

- **Le Canon à planeurs (Glider Gun) :** Créé par Bill Gosper en 1970, c'est une structure oscillante qui, à chaque cycle, crée et projette un nouveau planeur à l'infini. Cette découverte a prouvé que des configurations initiales finies pouvaient croître indéfiniment.

## 4. Pourquoi est-ce si important ? (L'impact scientifique)

Le Jeu de la Vie n'est pas qu'un simple passetemps, c'est un concept fondamental pour plusieurs raisons :

- **L'Émergence :** Il démontre comment des lois initiales extrêmement simples peuvent générer une complexité infinie et un comportement d'apparence "organique". C'est un modèle pour comprendre la vie biologique, la formation des cristaux ou les movements de foule.
- **La Turing-Complétude :** On a prouvé que le Jeu de la Vie est **Turing-complet**. Cela signifie qu'on peut l'utiliser pour construire des portes logiques (ET, OU, NON) en utilisant des planeurs comme signaux électriques. En théorie, **on peut programmer n'importe quel ordinateur à l'intérieur du Jeu de la Vie**. Des ingénieurs ont d'ailleurs réussi à coder un processeur fonctionnel, et même _le Jeu de la Vie à l'intérieur du Jeu de la Vie_.
- **L'Auto-reproduction :** Il permet de créer des structures (comme le _Constructeur Universel de von Neumann_) capables de copier leur propre code et de se répliquer.

## 5. Comment le tester ?

Le meilleur moyen de comprendre le Jeu de la Vie est de le voir tourner. Il existe d'innombrables simulateurs en ligne gratuits (comme _Golly_ ou des versions web en HTML5) où vous pouvez dessiner vos propres formes ou charger des "canons" et des "vaisseaux" pour observer le chaos s'ordonner sous vos yeux.

C'est un excellent project de programmation classique si vous voulez vous faire la main sur la gestion des matrices et du rendu graphique !

# Modifications des règles ?

C'est une excellente question, et la réponse est un **non** retentissant ! C'est même tout le contraire : modifier les règles du Jeu de la Vie a ouvert la voie à un champ de recherche gigantesque appelé les **automates cellulaires "Life-like"** (similaires à la Vie).

Si beaucoup de modifications mènent effectivement à des résultats ennuyeux (soit tout meurt instantanément, soit la grille se remplit de bruit informe), certaines variations mineures révèlent des "univers alternatifs" absolument fascinants, avec leur propre physique et leur propre bestiaire.

Pour explorer ces variantes, les mathématiciens utilisent une notation simple : **B** (_Birth_ / Naissance) / **S** (_Stay alive_ / Survie).

> Le jeu de Conway original est noté **B3/S23** (Naissance si 3 voisines, Survie si 2 ou 3).

Voici quelques-uns des mondes alternatifs les plus intéressants découverts en changeant juste un ou deux chiffres :

## 1. HighLife (B36/S23)

- **La modification :** On ajoute juste une règle : une cellule morte naît aussi si elle a **exactement 6 voisines**.
- **Le résultat :** Ce minuscule changement rend le jeu incroyablement dynamique. On y trouve des structures similaires à Conway, mais avec une immense particularité : l'existence du **Réplicateur**. C'est une structure qui, en quelques générations, se divise en deux répliques parfaites d'elle-même, qui se divisent à leur tour à l'infini.
	

## 2. Seeds (B2/S)

- **La modification :** Aucune cellule ne survit jamais d'une génération à l'autre (S est vide). En revanche, une cellule naît si elle a **exactement 2 voisines**.
- **Le résultat :** C'est un monde d'une croissance explosive. Les formes s'étendent à une vitesse folle, créant des motifs géométriques complexes, des vagues de nids d'abeilles et des milliers de petits "vaisseaux" qui s'échappent du chaos central avant de s'éteindre.
	

## 3. Day & Night (B3678/S34678)

- **La modification :** Les règles sont choisies pour être parfaitement symétriques entre la vie et la mort.
- **Le résultat :** Le comportement est le même que vous regardiez les cellules vivantes sur fond mort, ou les cellules mortes sur fond vivant. Ce jeu génère des motifs stables massifs, des structures qui se déplacent et des zones d'ombres et de lumières qui s'équilibrent de manière très organique.
	

## 4. L'Immigration et les Automates Multicouleurs

- **La modification :** On garde les règles de Conway (B3/S23), mais on introduit **deux couleurs** de cellules (par example, Rouge et Bleu). Quand une cellule naît de 3 parentes, elle prend la couleur de la majorité.
- **Le résultat :** Les règles fondamentales ne changent pas, mais on peut désormais observer des phénomènes de "guerre de territoires", de génétique basique, et analyser comment deux populations de structures interagissent ou s'assimilent.
	

## La classification de Wolfram

Le scientifique Stephen Wolfram a étudié en profondeur tous ces automates cellulaires et les a classés en **4 grandes catégories** de comportement. Quand on change les règles au hasard, on tombe toujours sur l'une d'elles :

- **Classe 1 :** Tout meurt ou se fige (Ennuyeux).
- **Classe 2 :** Le jeu se stabilise rapidement en structures répétitives simples (Natures mortes ou clignotants isolés).
- **Classe 3 :** C'est le chaos total, tout resemble à de la friture d'écran de télévision.
- **Classe 4 (Le Graal) :** Un équilibre parfait entre l'ordre et le chaos. C'est là qu'apparaissent les vaisseaux, les calculus complexes et la vie. **Le jeu de Conway appartient à cette classe**, tout comme _HighLife_.
	

Trouver une règle de Classe 4 est difficile, mais quand on y parvient, le jeu génère des résultats tout aussi riches, voire plus complexes que le jeu original !


# Version en 3D

Oui, absolument ! Le passage de la 2D à la **3D** est l'une des évolutions logiques les plus spectaculaires du Jeu de la Vie.

Dans l'espace tridimensionnel, le concept reste le même : l'univers est désormais une grille de cubes (des **voxels**) et chaque cellule possède non plus 8, mais **26 voisines** (tous les cubes qui l'entourent, y compris par les sommets et les arêtes).

Cependant, transposer les règles de Conway en 3D a été un vrai défi pour les mathématiciens. Si on garde bêtement les règles d'origine, le jeu s'effondre (tout meurt instantanément par isolement) ou explose de manière chaotique. Il a fallu trouver de nouvelles règles d'équilibre.

## 1. La règle d'or de la 3D : Le modèle de Bays (Rule 4555)

En 1987, un mathématicien nommé Carter Bays a mené des recherches intensives pour trouver l'équivalent parfait du jeu de Conway en 3D, c'est-à-dire un jeu de **Classe 4** (qui génère des structures stables, des oscillateurs et des vaisseaux).

Il a découvert la règle **B56/S45** (souvent appelée _Rule 4555_) :

- **Naissance (B) :** Une cellule morte devient vivante si elle a **exactement 5 ou 6 voisines** vivantes.
- **Survie (S) :** Une cellule vivante reste en vie si elle a **4 ou 5 voisines** vivantes.
- **Mort :** Dans tous les autres cas (moins de 4 = isolement, plus de 5 = surpopulation).
	

### Le bestiaire 3D

Avec ces règles, l'espace s'anime d'une manière incroyable :

- Les **natures mortes** deviennent des sortes de polyèdres ou de cages cubiques stables.
- Les **oscillateurs** se tordent, pivotent ou pulsent dans l'espace.
- Les **vaisseaux** (gliders) ressemblent à de petits drones ou des flèches de blocs qui se déplacent en diagonal à travers la grille 3D.
	

## 2. Les autres variantes 3D fascinantes

D'autres chercheurs ont exploré des variantes qui simulent des phénomènes réels :

- **La croissance de cristaux :** Certaines règles 3D (avec des taux de naissance très bas) permettent de générer des structures qui ressemblent à s'y méprendre à des flocons de neige ou à la croissance de minéraux (comme le bismuth).
- **Les Nuages et Éponges :** Avec des règles comme _B4/S2345_, le jeu génère des structures poreuses massives qui rappellent les éponges de mer ou l'évolution des cumulus dans le ciel.
	

## 3. L'impact visuel et technologique

Le Jeu de la Vie en 3D est un spectacle visuel hypnotisant. En informatique, il est souvent utilisé pour :

- **Le design procédural :** Générer des architectures de niveaux de jeux vidéo, des textures ou des formes organiques complexes de manière algorithmique.
- **Le test de performance GPU :** Gérer des millions de cellules en 3D avec 26 voisins exige énormément de calculus. C'est un excellent benchmark pour tester la puissance de calcul parallèle des cartes graphiques (via des shaders ou du Compute (CUDA/WebGL)).
	

## Comment le tester ?

Pas besoin de coder un motor graphique de zéro pour l'admirer. Le logiciel open-source **Golly** (la référence absolute des automates cellulaires) gère parfaitement la 3D. Il existe aussi d'innombrables démo-scenes sur le web (souvent en Three.js / WebGL) où l'on peut manipuler la caméra autour de la matrice de voxels en temps réel.

Visualiser ces structures naître et mourir en volume donne vraiment l'impression d'observer un organisme biologique microscopique se développer dans une boîte de Petri virtuelle !


# In English

Pour explorer cet univers fascinant sur les motors de recherche anglophones, les wikis spécialisés (comme le _LifeWiki_) ou sur YouTube, voici les mots-clés essentiels classés par thématiques.

L'anglais est la langue reine sur ce sujet, ces termes t'ouvriront les portes d'une quantité gigantesque de simulations, de codes et de théories.

## 1. Les Concepts Fondamentaux

- **Conway's Game of Life** (Le nom officiel du jeu).
- **Cellular Automaton** (singulier) / **Cellular Automata** (pluriel — souvent abrégé **CA**).
- **Zero-player game** (Jeu à zéro joueur).
- **Grid-based simulation** (Simulation sur grille).
- **Emergent behavior** ou **Emergence** (Comportement émergent).
	

## 2. Le "Bestiaire" et les Structures (2D/3D)

- **Still lives** (Natures mortes).
- **Oscillators** (Oscillateurs).
- **Spaceships** (Vaisseaux / structures mobiles).
- **Glider** (Le fameux planeur).
- **Glider Gun** / **Gosper Glider Gun** (Le canon à planeurs).
- **Breeder** / **Puffer train** (Structures massives qui laissent des traînées derrière elles).
- **Replicator** (La structure qui s'auto-copie, spécifique à HighLife).
	

## 3. Les Variantes et Règles Alternatives

- **Life-like cellular automata** (Toutes les variantes qui ressemblent au jeu d'origine).
- **Rulestring** (La notation des règles, ex: `B3/S23`).
- **HighLife** / **Seeds** / **Day & Night** (Les noms des variantes célèbres).
- **Wolfram's classes** / **Class 4 cellular automata** (La classification du niveau de chaos).
- **Immigration game** / **QuadLife** (Les versions avec plusieurs couleurs/factions).
	

## 4. La Version 3D et le Rendu Graphique

- **3D Cellular Automata** (Automates cellulaires en 3D).
- **Carter Bays Life** (Le chercheur qui a trouvé les règles de la 3D).
- **Voxel Game of Life** (Voxel = le pendant 3D du pixel).
- **Procedural generation** (Génération procédurale de formes ou de textures via ces règles).
	

## 5. Côté Informatique et Calcul Avancé

- **Turing completeness** / **Turing complete Game of Life** (Pour voir les ordinateurs créés _dans_ le jeu).
- **Universal Constructor** (Le concept d'auto-réplication théorique).
- **Hashlife** (L'algorithme ultra-rapide utilisé par les logiciels pour calculer des milliards de générations en quelques secondes).
- **GPU Cellular Automata** / **WebGL Game of Life** (Pour les simulations fluides en 3D calculées par la carte graphique).
	

## Les Logiciels à chercher :

- **Golly** (Le logiciel open-source ultime de simulation en 2D et 3D).
- **LifeWiki** (Le Wikipédia dédié exclusivement au Jeu de la Vie).


# Search for more
- Togoda: https://togoda.com/search?query=Le%20jeu%20de%20la%20vie
- Google: https://www.google.com/search?q=Le+jeu+de+la+vie
- Google FR: https://www.google.fr/search?q=Le+jeu+de+la+vie
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Le+jeu+de+la+vie
- Brave: https://search.brave.com/search?q=Le+jeu+de+la+vie
- DuckDuckGo: https://duckduckgo.com/?q=Le+jeu+de+la+vie
- Yandex: https://yandex.com/search/?text=Le+jeu+de+la+vie
- Bing: https://www.bing.com/search?q=Le+jeu+de+la+vie
- Reddit: https://www.reddit.com/search/?q=Le+jeu+de+la+vie
- Quora: https://www.quora.com/search?q=Le%20jeu%20de%20la%20vie
- Wikipedia: https://www.wikipedia.org/wiki/Le_jeu_de_la_vie
- Internet Archive: https://archive.org/search?query=Le+jeu+de+la+vie
- Anna's Archive: https://annas-archive.se/search?q=Le+jeu+de+la+vie

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes:
***
Tags:
