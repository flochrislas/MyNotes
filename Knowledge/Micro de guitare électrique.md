---
aliases:
  - Micro de guitare électrique
---


# Notes

Je voulais travailler sur ça en prépa, mais même papa ne comprenait pas comment ça marchait, car il n'y avait pas de courant qui circulé dans les bobines du micro, donc il ne pouvait pas uy avoir de champs magnétique.
Or, c'est un phénomène d'émant avec les cordes, qui en vibrant font varier le champs magnétique (due à l'émentation) et ca, ca créer un courant électrique dans la bobine du micro (qui possède un aimant permanent, que la bobine entoure).

# Fonctionnement

**Question :** j'ai appris qu'un champs magnétique peut émaner d'une bobine si un courant circule à travers elle. OK. Mais il n'y a pas de courant dans une guitare électrique, pourtant les bobines émettent un champs magnétiques, que les cordes font varier ?

Tu as mis le doigt sur un point subtil. En fait, ce n'est **pas la bobine qui crée le champ magnétique** dans un micro de guitare électrique. C'est l'inverse de ce que tu pensais.

## Comment fonctionne réellement un micro de guitare

Dans un micro de guitare électrique, il y a deux éléments :

1. **Un (ou plusieurs) aimant permanent** — c'est lui qui crée le champ magnétique en permanence, sans avoir besoin de courant.
2. **Une bobine de fil de cuivre** enroulée autour de cet aimant (ou autour de pièces polaires en contact avec l'aimant).

L'aimant magnétise légèrement les cordes en acier juste au-dessus de lui. Quand tu pinces une corde, celle-ci vibre dans le champ magnétique de l'aimant, ce qui **fait varier le flux magnétique qui traverse la bobine**.

## Et là, l'induction entre en jeu

C'est la **loi de Faraday** : quand le flux magnétique à travers une bobine varie dans le temps, cela **induit une tension électrique** aux bornes de la bobine. Donc :

- Aimant → champ magnétique constant
- Corde qui vibre → variation du flux magnétique dans la bobine
- Variation du flux → tension induite (un petit courant alternatif) dans la bobine
- Ce signal électrique est ensuite envoyé vers l'ampli

## Le lien avec ce que tu as appris

Tu as appris qu'**un courant qui circule dans une bobine crée un champ magnétique**. C'est vrai, et c'est le principe utilisé dans les électroaimants, les moteurs, les haut-parleurs, etc.

Le micro de guitare exploite la **réciproque** de ce phénomène : **une variation de champ magnétique à travers une bobine crée un courant**. C'est le principe de l'induction électromagnétique, qui est aussi utilisé dans les générateurs, les transformateurs, les plaques à induction, etc.

D'ailleurs, c'est pour ça qu'une guitare électrique classique a besoin de cordes en matériau ferromagnétique (acier) — des cordes en nylon comme sur une guitare classique ne perturberaient pas le champ magnétique, et le micro ne capterait rien.


***

## D'où vient le champ magnétique ?

Le champ magnétique provient d'un **aimant permanent** situé dans le micro. Un aimant permanent est un matériau dans lequel les moments magnétiques des atomes (liés au spin et au mouvement orbital des électrons) sont **alignés de manière durable** dans une même direction. Cet alignement collectif produit un champ magnétique macroscopique sans aucune source d'énergie externe.

Dans la plupart des matériaux, ces moments magnétiques atomiques sont orientés aléatoirement et s'annulent mutuellement. Dans les matériaux dits **ferromagnétiques**, ils peuvent s'aligner spontanément en petites zones appelées **domaines de Weiss**. Quand on fabrique un aimant permanent, on applique un champ magnétique très intense lors de la fabrication pour aligner tous ces domaines dans la même direction, et certains matériaux "gardent" cet alignement de façon stable.

## Quels matériaux sont utilisés dans les micros ?

Il y a principalement deux familles d'aimants utilisées dans les micros de guitare :

**L'Alnico** — c'est un alliage d'**al**uminium, **ni**ckel et **co**balt (avec un peu de fer et parfois du cuivre/titane). C'est historiquement le matériau le plus utilisé, notamment dans les micros Fender et Gibson vintage. Il existe en plusieurs grades (Alnico 2, 3, 4, 5, 8), qui ont des intensités magnétiques différentes. L'Alnico 5 est le plus courant — il est plus puissant et donne un son plus claquant. L'Alnico 2 est plus doux magnétiquement et donne un son plus chaud, plus vintage.

**Les aimants en céramique** (ferrite) — moins chers, plus puissants que la plupart des Alnico, utilisés souvent dans les micros modernes et les humbuckers à son agressif (metal, hard rock). Ils donnent typiquement un son plus "dur" et plus précis.

Plus rarement, on trouve des aimants en **néodyme** (NdFeB), très puissants, utilisés dans certains micros haut de gamme ou actifs.

Les **cordes**, elles, doivent être **ferromagnétiques** — typiquement en **acier nickelé** ou en **acier pur**. C'est indispensable : l'aimant magnétise légèrement la corde (on dit qu'il l'aimante par induction magnétique), ce qui fait que la corde devient elle-même une petite source magnétique qui bouge quand elle vibre.

## Puissance du champ magnétique

On exprime l'intensité d'un champ magnétique en **tesla (T)** ou plus couramment en **gauss (G)**, avec 1 T = 10 000 G.

Quelques ordres de grandeur typiques pour un micro de guitare, mesurés **à la surface des pièces polaires** (là où la corde est proche) :

- Micro simple bobinage Fender typique (Alnico 5) : entre **500 et 1200 G** (0,05 à 0,12 T)
- Humbucker Gibson PAF (Alnico 2) : environ **300 à 600 G**
- Micro céramique moderne : souvent **800 à 1500 G**, parfois plus

Pour comparer :

- Champ magnétique terrestre : environ **0,5 G** (soit 1000 fois plus faible)
- Aimant de frigo : environ **50 G**
- IRM médicale : **15 000 à 30 000 G** (1,5 à 3 T)
- Aimant de néodyme puissant : jusqu'à **13 000 G** en surface

Un micro de guitare est donc un aimant relativement modéré — suffisamment fort pour bien magnétiser les cordes d'acier à quelques millimètres, mais pas au point de perturber leur vibration (un champ trop fort peut "tirer" sur la corde et l'amortir, ce qui est un vrai sujet de lutherie).

## Taille et forme du champ

Le champ magnétique part des **pôles de l'aimant** et forme des **lignes de champ** qui sortent du pôle Nord, se referment dans l'espace, et reviennent vers le pôle Sud. C'est toujours une boucle fermée — un champ magnétique n'a jamais de "début" ou de "fin".

Dans un micro de guitare typique :

- L'aimant (ou les pièces polaires magnétisées) est orienté verticalement, avec un pôle vers le haut (vers les cordes) et l'autre vers le bas.
- Les lignes de champ sortent verticalement vers le haut, traversent la corde en acier juste au-dessus, puis se courbent et redescendent pour boucler vers le pôle Sud.
- La **zone d'influence utile** du champ (là où il est assez fort pour magnétiser efficacement la corde) ne dépasse guère **1 à 2 cm** au-dessus de la pièce polaire. Au-delà, le champ décroît très vite (typiquement en 1/r³ pour un dipôle magnétique).

C'est d'ailleurs pour ça que la **hauteur du micro** sous les cordes est un réglage critique : trop bas, le signal est faible ; trop haut, le champ tire sur la corde et peut créer des phénomènes de "wolf notes" ou de sustain diminué.

![[Pasted image 20260423120341.png]]

Le champ magnétique d'un micro vient uniquement de l'**alignement des moments magnétiques atomiques** dans un aimant permanent — typiquement en Alnico ou en céramique. Ce champ a une intensité de l'ordre de quelques centaines à quelques milliers de gauss à la surface de l'aimant, et son influence utile ne s'étend que sur environ un centimètre. Les lignes de champ partent du pôle Nord, traversent la corde en acier située juste au-dessus, et bouclent vers le pôle Sud à travers l'air — ce qui est juste suffisant pour magnétiser légèrement la corde et permettre l'induction dès qu'elle vibre.

***

La vibration de la corde crée un **courant électrique alternatif** dans la bobine. Entrons dans les détails.

## Pourquoi un courant apparaît

Reprenons la chaîne causale :

1. L'aimant magnétise la portion de corde située juste au-dessus de lui — cette portion devient elle-même un petit aimant.
2. Quand tu pinces la corde, elle vibre — elle s'éloigne et se rapproche de l'aimant plusieurs centaines de fois par seconde.
3. Comme la corde est magnétisée et qu'elle bouge, elle **fait varier le flux magnétique** qui traverse la bobine.
4. D'après la **loi de Faraday-Lenz**, toute variation de flux magnétique à travers une bobine induit une **force électromotrice** (une tension) à ses bornes : `e = -N × dΦ/dt`, où N est le nombre de spires et dΦ/dt la vitesse de variation du flux.
5. Comme la bobine est connectée à un circuit (câble jack → ampli), cette tension fait circuler un petit courant.

Plus la corde vibre vite et fort, plus le flux varie rapidement, plus la tension induite est grande. C'est pour ça qu'une corde frappée fort produit un signal plus puissant qu'une corde effleurée.

À noter : le **nombre de spires** joue énormément. Un micro de guitare typique a entre **5 000 et 10 000 tours** de fil de cuivre ultra-fin (environ 0,06 mm de diamètre, soit plus fin qu'un cheveu). C'est cet empilement de milliers de spires qui permet d'amplifier un phénomène physique minuscule en un signal exploitable.

## Quelle puissance électrique ?

Il faut distinguer **tension**, **courant** et **puissance**.

**Tension (ce que "voit" l'ampli)** : le signal produit par un micro passif typique est de l'ordre de **100 à 500 millivolts** crête-à-crête en jeu normal, et peut atteindre **1 à 2 volts** sur une attaque forte avec un micro puissant. C'est un signal alternatif, à la fréquence de la note jouée (environ 82 Hz pour la corde de Mi grave, 330 Hz pour la corde de Mi aigu, plus les harmoniques qui montent jusqu'à plusieurs kHz).

**Courant** : il est très faible, de l'ordre du **microampère** (µA), parfois quelques dizaines de µA au maximum. En effet, la bobine présente une impédance élevée (typiquement 5 à 15 kΩ en continu, bien plus en alternatif) et l'entrée d'un ampli à tube présente une impédance d'entrée très grande (autour de 1 MΩ), ce qui limite naturellement le courant.

**Puissance** : si on multiplie tension × courant, on obtient une puissance électrique de l'ordre du **microwatt** (10⁻⁶ W), voire moins. C'est vraiment minuscule — à peu près un million de fois moins qu'une ampoule LED de veilleuse. Pour donner une idée : l'énergie mécanique que tu mets dans la corde en la pinçant est de l'ordre du millijoule, et seule une fraction infime est convertie en signal électrique (le reste part en son acoustique, en chaleur dans la corde, en vibrations du manche, etc.).

C'est précisément pour ça qu'il faut **un amplificateur** — le signal est bien trop faible pour faire bouger directement un haut-parleur.

## Que devient ce courant ?

Voici la chaîne typique du signal dans une guitare électrique :

**1. Sortie du micro → potentiomètres de la guitare** Le signal passe d'abord par les potentiomètres de **volume** et de **tonalité** intégrés à la guitare elle-même. Le potentiomètre de volume est un simple diviseur de tension qui atténue le signal. Le potentiomètre de tonalité, lui, est associé à un condensateur et forme un **filtre passe-bas** : en le tournant, tu laisses passer plus ou moins les aigus.

**2. Câble jack → entrée de l'ampli** Le signal, toujours très faible (quelques centaines de mV), voyage dans un câble blindé pour éviter de capter les parasites électromagnétiques ambiants.

**3. Étage de préamplification** Dans l'ampli, la première étape est un **préamplificateur** qui porte le signal d'environ 0,1 V à quelques volts. C'est aussi à ce niveau qu'on trouve les réglages de **gain**, de **bass/mid/treble** (égalisation), et éventuellement de **saturation** (overdrive, distortion) — la saturation, c'est littéralement quand on pousse le préampli au-delà de sa plage linéaire, ce qui écrête le signal et crée les harmoniques caractéristiques du son "rock".

**4. Étage de puissance** Le signal préamplifié entre ensuite dans l'**amplificateur de puissance**, qui augmente considérablement le courant (pas juste la tension) pour pouvoir alimenter un haut-parleur. Un ampli de guitare typique délivre entre 5 et 100 watts à cette étape. Le gain total entre le micro et le haut-parleur est donc de l'ordre de **10⁷ à 10⁸** (cent millions de fois plus puissant).

**5. Haut-parleur** Enfin, le courant alternatif amplifié traverse la bobine mobile d'un haut-parleur, qui est placée dans le champ d'un autre aimant permanent. Là, on utilise le phénomène **inverse** de celui du micro : un courant qui circule dans une bobine placée dans un champ magnétique subit une force (loi de Laplace), ce qui fait bouger la bobine et donc la membrane du haut-parleur, qui pousse l'air et produit le son.

La boucle est ainsi bouclée : vibration mécanique de la corde → signal électrique minuscule → signal électrique amplifié → vibration mécanique de la membrane → son dans l'air.

## Le "caractère" du signal

Un détail intéressant : le signal sortant du micro n'est **pas une simple onde sinusoïdale**. C'est une forme d'onde complexe qui contient la fréquence fondamentale de la note, plus toutes ses **harmoniques** (multiples de la fondamentale), plus des résonances liées à la construction de la guitare, plus le "comportement" du micro lui-même.

En effet, la bobine combinée à la capacité parasite du câble forme un **circuit résonant** qui a un pic de résonance autour de 2-5 kHz selon les micros. Ce pic donne à chaque modèle de micro sa "couleur" sonore caractéristique — c'est pourquoi un micro Fender simple bobinage ne sonne pas comme un humbucker Gibson, même joué sur la même guitare avec le même ampli. La physique de la bobine fait partie du son.

# Double vs simple bobinage

C'est une des distinctions les plus importantes en matière de son de guitare électrique. La différence est à la fois simple dans son principe et très riche dans ses conséquences sonores.

## Le problème à résoudre : le bruit de fond

Avant de parler du double bobinage, il faut comprendre **pourquoi il a été inventé**. Le simple bobinage (inventé dans les années 1930-50, popularisé par Fender) a un défaut majeur : il agit comme une **antenne**.

La bobine du micro, avec ses milliers de spires, capte non seulement les variations de champ magnétique causées par la corde, mais aussi **tous les champs électromagnétiques parasites** ambiants :

- Le champ à 50 Hz (ou 60 Hz aux USA) rayonné par le secteur électrique, les transformateurs, les néons, les variateurs de lumière, les écrans, les chargeurs...
- Les interférences radio
- Le rayonnement des écrans d'ordinateur et des alimentations à découpage

Ces parasites induisent une tension dans la bobine **exactement comme le fait la corde**, et l'ampli les amplifie aveuglément. Résultat : un **ronflement** (hum) à 50 Hz bien audible, surtout quand on pousse le gain. C'est très gênant en studio ou en concert.

## L'astuce géniale du double bobinage

Le **humbucker** (littéralement "chasseur de ronflement") a été inventé par Seth Lover chez Gibson en 1955. L'idée repose sur un principe électrique élégant : **soustraire deux signaux identiques pour annuler leurs parties communes**.

Le humbucker, c'est **deux bobines côte à côte**, montées de façon très particulière :

**1. Les deux bobines sont enroulées dans des sens opposés** (l'une dans le sens horaire, l'autre antihoraire).

**2. Les deux bobines ont leurs aimants orientés dans des sens opposés** (sous une bobine le pôle Nord est en haut, sous l'autre c'est le pôle Sud).

**3. Les deux bobines sont connectées en série**, de sorte que leurs signaux s'additionnent.

Ces trois inversions combinées produisent un effet remarquable.

## Comment ça annule le bruit

Regardons ce qui arrive aux **parasites ambiants** (un champ à 50 Hz provenant d'une ampoule par exemple) :

- Le champ parasite arrive de façon **uniforme** sur les deux bobines (il vient de loin, donc il traverse les deux de la même manière).
- Comme les bobines sont enroulées en sens inverse, le parasite induit dans chacune des tensions de **signes opposés**.
- Quand on additionne les deux signaux (montage en série), les parasites **s'annulent**. Ils se soustraient exactement.

Maintenant, que fait le signal de la **corde** ?

- La corde produit un champ magnétique dont la polarité dépend de l'aimant sous lequel elle vibre.
- Comme les deux aimants sont orientés en sens inverse, la corde induit des tensions de **signes opposés** dans les deux bobines.
- Mais comme les bobines sont aussi enroulées en sens inverse, cette double inversion se compense : les deux signaux de corde sortent **en phase**.
- Quand on les additionne en série, les signaux de corde **s'ajoutent** (et deviennent même plus forts).

En bref : les deux inversions (bobinage + aimant) s'appliquent au signal de la corde mais pas au parasite. Le parasite, qui ne "voit" qu'une des deux inversions (celle du bobinage), se retrouve soustrait. Le signal utile, qui "voit" les deux inversions, se retrouve additionné.

![[Pasted image 20260423120834.png]]
## Les conséquences sonores

Au-delà de l'annulation du bruit, cette construction change aussi fortement le **timbre** du micro. Et c'est là que ça devient intéressant pour les musiciens.

**Le humbucker "lisse" les aigus.** Les deux bobines sont placées côte à côte, à environ 2 cm de distance, donc elles "échantillonnent" la corde à deux endroits différents. Pour les basses fréquences (longues ondulations), les deux bobines voient à peu près la même chose et s'additionnent bien. Mais pour les hautes fréquences (courtes ondulations), les deux bobines voient parfois des phases opposées du mouvement de la corde, et les aigus s'atténuent partiellement. C'est un phénomène appelé **filtrage en peigne**.

**Le humbucker a plus de niveau.** Deux bobines en série, c'est deux fois plus de spires au total — donc une tension de sortie plus élevée (typiquement 1,5 à 2 fois celle d'un simple bobinage). C'est pour ça que les humbuckers saturent plus facilement l'entrée d'un ampli.

**Le humbucker a une impédance plus élevée.** Plus de spires = plus d'inductance et de résistance. L'impédance en continu passe d'environ 5-7 kΩ (simple) à 8-15 kΩ (humbucker). Cette impédance, combinée à la capacité du câble, déplace la fréquence de résonance vers le bas — ce qui accentue encore l'effet "chaud et sombre".

## Le résultat en termes de son

Chacun des deux types a son caractère sonore propre, et c'est pour ça qu'aucun n'a "gagné" — les deux coexistent toujours aujourd'hui.

Le **simple bobinage** (Stratocaster, Telecaster) a un son **clair, brillant, claquant, aéré**, avec beaucoup de définition dans les aigus. Il est idéal pour le funk, le blues, la country, le rock classique, le surf. Son défaut reste le ronflement, surtout en son saturé.

Le **humbucker** (Les Paul, SG, ES-335) a un son plus **gras, chaud, épais, compressé**, avec plus de niveau et moins d'aigus brillants. Il excelle dans le rock, le hard rock, le metal, le jazz — partout où on veut un son dense, qui "pousse" l'ampli. Et il est silencieux.

## Quelques variantes modernes

Il existe aussi des solutions intermédiaires pour combiner les avantages :

Les **micros "stacked"** (empilés) sont des simples bobinages qui cachent en réalité deux bobines superposées verticalement au lieu de côte à côte. Ils annulent le bruit tout en gardant un format simple, mais sonnent généralement moins brillants qu'un vrai simple bobinage.

Le **split coil** (bobinage divisé) permet de désactiver une des deux bobines d'un humbucker via un interrupteur push-pull, pour retrouver un son proche d'un simple bobinage quand on le souhaite — très utile pour avoir les deux sons sur la même guitare.

Les **micros actifs** (comme les EMG utilisés en metal) intègrent un petit préamplificateur alimenté par une pile 9V. Leur bobine a beaucoup moins de spires, ce qui capte moins de parasites à la base, et le préampli assure un niveau de sortie élevé avec un son très précis.

# Search for more
- Togoda: https://togoda.com/search?query=Micro%20de%20guitare%20%C3%A9lectrique
- Google: https://www.google.com/search?q=Micro+de+guitare+électrique
- Google FR: https://www.google.fr/search?q=Micro+de+guitare+électrique
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Micro+de+guitare+électrique
- Brave: https://search.brave.com/search?q=Micro+de+guitare+électrique
- DuckDuckGo: https://duckduckgo.com/?q=Micro+de+guitare+électrique
- Yandex: https://yandex.com/search/?text=Micro+de+guitare+électrique
- Bing: https://www.bing.com/search?q=Micro+de+guitare+électrique

- Reddit: https://www.reddit.com/search/?q=Micro+de+guitare+électrique
- Quora: https://www.quora.com/search?q=Micro%20de%20guitare%20%C3%A9lectrique
- Wikipedia: https://www.wikipedia.org/wiki/Micro_de_guitare_électrique
- Internet Archive: https://archive.org/search?query=Micro+de+guitare+électrique
- Anna's Archive: https://annas-archive.se/search?q=Micro+de+guitare+électrique

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
