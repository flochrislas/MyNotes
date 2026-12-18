

# Gènes

Note de synthèse sur les gènes : la structure de l'ADN et de l'ARN, ce qu'un gène produit, le mécanisme qui mène à la protéine, et le débat inné/acquis. Consolidée et enrichie à partir d'une conversation avec Gemini.

## 1. Qu'est-ce qu'un gène ?

Un gène est une **séquence d'ADN** : une unité d'information stockée dans le noyau de la cellule. C'est avant tout une **recette**, pas un cuisinier.

Le dogme historique « **un gène = une protéine** » est aujourd'hui dépassé. La réalité est plus riche : le flux d'information part toujours de l'ADN et passe d'abord par l'ARN.

> **ADN (gène) → ARN → (parfois) protéine**

Un gène ne produit donc **jamais directement** une protéine : il est d'abord **transcrit en ARN**.

## 2. Les bases moléculaires : la structure de l'ADN

L'ADN (acide désoxyribonucléique) est une longue molécule en forme de **double hélice** — deux brins enroulés l'un autour de l'autre, telle une échelle torsadée (structure décrite par Watson et Crick en 1953, à partir des clichés de diffraction de Rosalind Franklin).

### Le nucléotide, la brique de base

Chaque brin est une chaîne de **nucléotides**. Un nucléotide = trois pièces :

1. un **groupe phosphate** ;
2. un **sucre** (le *désoxyribose*) ;
3. une **base azotée**, qui porte l'information.

Le phosphate et le sucre, en alternance, forment le **squelette** (la rambarde de l'échelle). Les bases, elles, sont les barreaux.

### Les 4 bases et l'appariement complémentaire

L'ADN n'utilise que **4 lettres** :

- **A** — Adénine
- **T** — Thymine
- **C** — Cytosine
- **G** — Guanine

Elles s'apparient toujours de façon **complémentaire**, par des liaisons hydrogène :

| Paire | Liaisons hydrogène |
|---|---|
| **A – T** | 2 |
| **C – G** | 3 |

C'est cette complémentarité qui est géniale : si l'on connaît un brin (ex. `A-T-G-C`), on connaît automatiquement l'autre (`T-A-C-G`). Chaque brin contient donc toute l'information nécessaire pour reconstruire l'autre.

### Brins antiparallèles et sens de lecture

Les deux brins sont **antiparallèles** : ils courent en sens inverse. On numérote les extrémités du sucre **5'** et **3'**, si bien qu'un brin va de 5'→3' tandis que l'autre va de 3'→5'. La machinerie cellulaire lit et fabrique toujours dans le sens **5' → 3'**.

### De la molécule au chromosome

L'ADN d'une seule cellule humaine mesurerait environ **2 mètres** déroulé. Pour tenir dans le noyau, il est compacté :

> ADN → enroulé autour de protéines (**histones**) → **nucléosomes** → fibre de **chromatine** → **chromosomes**.

L'humain possède **46 chromosomes** (23 paires). Cet enroulement n'est pas qu'un rangement : son degré de compaction **régule l'accès aux gènes** (un gène enfoui dans une chromatine très condensée est silencieux).

### La réplication

Avant chaque division cellulaire, l'ADN est **copié** intégralement. Les deux brins se séparent et chacun sert de modèle pour reconstruire son complémentaire (grâce à l'**ADN polymérase**). On obtient deux doubles hélices identiques, chacune gardant un ancien brin : on parle de réplication **semi-conservative**.

## 3. L'ARN : structure et différences avec l'ADN

L'ARN (acide ribonucléique) est le **messager mobile et temporaire** de la cellule. Il ressemble à l'ADN, avec trois différences clés :

| | ADN | ARN |
|---|---|---|
| **Sucre** | désoxyribose | ribose |
| **Bases** | A, T, C, G | A, **U**, C, G (la Thymine est remplacée par l'**Uracile**) |
| **Structure** | double brin (hélice) | simple brin (généralement) |
| **Stabilité** | très stable, archive durable | instable, copie jetable |
| **Localisation** | confiné au noyau | circule dans tout le cytoplasme |

Étant simple brin, l'ARN peut aussi se replier sur lui-même et adopter des **formes tridimensionnelles** complexes — ce qui lui permet d'agir comme une véritable machine (cas de l'ARNr et de l'ARNt, voir §5).

## 4. De l'ADN à la protéine : transcription et traduction

Le passage du gène à la protéine se fait en deux grandes étapes, séparées dans l'espace (noyau puis cytoplasme).

### Étape 1 — La transcription (ADN → ARN), dans le noyau

1. Des **facteurs de transcription** se fixent sur une zone signal en amont du gène (le **promoteur**).
2. L'**ARN polymérase** s'y arrime, ouvre localement la double hélice et lit le **brin matrice** dans le sens 3'→5'.
3. Elle assemble un ARN complémentaire (en mettant un **U** en face de chaque A), jusqu'à une zone d'arrêt (le **terminateur**).

Le produit brut est un **pré-ARNm** qui doit être **maturé** avant de sortir du noyau :

- **Coiffe en 5'** : une protection ajoutée à la tête de l'ARN.
- **Queue poly-A en 3'** : une longue série d'adénines qui stabilise la molécule.
- **Épissage** : l'ADN d'un gène est entrecoupé de régions non codantes, les **introns**, intercalées entre les régions codantes, les **exons**. L'épissage **retire les introns** et **recolle les exons**. (C'est en gardant ou non certains exons qu'opère l'**épissage alternatif** — voir §5.)

### Étape 2 — La traduction (ARN → protéine), dans le cytoplasme

L'ARNm mature sort du noyau et est pris en charge par le **ribosome**, qui le lit **trois lettres à la fois**.

#### Le code génétique

Chaque triplet de nucléotides est un **codon** qui désigne un acide aminé (la brique d'une protéine).

- 4 lettres en groupes de 3 → **64 codons** possibles, pour seulement **20 acides aminés** : le code est dit **dégénéré** (plusieurs codons codent le même acide aminé, ce qui amortit beaucoup de mutations).
- **AUG** = codon « start » (et code la méthionine).
- **UAA, UAG, UGA** = codons « stop » : ils arrêtent la fabrication.
- Le code est **quasi universel** : il est presque identique chez la bactérie, la plante et l'humain — preuve d'une origine commune du vivant.

#### Le mécanisme

Le ribosome avance codon par codon. Pour chaque codon, un **ARNt** (ARN de transfert) portant l'**anticodon** complémentaire vient livrer le bon acide aminé. Les acides aminés sont reliés en chaîne, qui se replie ensuite en **protéine** fonctionnelle. Au codon stop, le ribosome se détache et libère la protéine.

> **Récapitulatif du flux :** Gène (ADN) → transcription → pré-ARNm → maturation → ARNm → traduction (codons lus par le ribosome, acides aminés livrés par les ARNt) → protéine.

## 5. Que produit un gène ?

Tout gène produit une forme d'**ARN**. C'est ensuite que les chemins divergent.

| Produit | Rôle |
|---|---|
| **ARNm** (ARN messager) | Plan de construction temporaire, traduit ensuite en **protéine** |
| **ARNt** (ARN de transfert) | Les « camions de livraison » qui apportent les acides aminés (briques des protéines) |
| **ARNr** (ARN ribosomique) | Composants structuraux du ribosome (l'usine à protéines) |
| **miARN** (micro-ARN) | Petits interrupteurs qui bloquent ou détruisent les ARNm pour réguler la production de protéines |
| **lncRNA** (long ARN non codant) | Longues molécules qui modifient la structure des chromosomes, guident des enzymes ou contrôlent l'activation d'autres gènes |

Deux grandes familles :

- **Gènes codants** : produisent un ARNm qui sera traduit en protéine.
- **Gènes à ARN non codants** : produisent un ARN qui est *lui-même* l'outil fonctionnel final (ARNt, ARNr, miARN, lncRNA). Une immense partie de nos gènes appartient à cette catégorie.

### Un gène, plusieurs protéines : l'épissage alternatif

Même pour un gène codant, la règle « un pour un » est fausse. Grâce à l'**épissage alternatif** (*alternative splicing*), un seul gène peut voir ses exons assemblés de plusieurs façons. Un même gène peut ainsi coder des dizaines, voire des milliers de variantes de protéines selon le tissu (muscle, cerveau, foie…).

> *Analogie : une même phrase peut prendre plusieurs sens selon les mots que l'on garde.*

## 6. Un gène seul ne peut rien faire

Un gène isolé est une **information inerte** — comme une recette imprimée sur une feuille : elle ne mélange rien, n'allume pas le four, ne se cuisine pas toute seule.

Pour qu'un gène « prenne vie », il faut une **machinerie cellulaire complète**, où chaque élément dépend des autres :

1. **Facteurs de transcription** (les recruteurs) — des protéines qui se fixent sur l'ADN près du gène pour le signaler. Sans eux, le gène reste invisible.
2. **ARN polymérase** (la photocopieuse) — une enzyme qui ouvre la double hélice et copie le gène en ARNm.
3. **Ribosome** (l'usine d'assemblage) — lit l'ARNm et fabrique la protéine. Il est lui-même fait d'ARNr et de protéines.
4. **ARNt** (les camions) — livrent les acides aminés dans l'ordre dicté par l'ARNm.

### Le paradoxe de la poule et de l'œuf

Pour exprimer un gène, il faut déjà des protéines (ARN polymérase, facteurs de transcription, ribosome). Et pour avoir ces protéines, il a fallu exprimer d'autres gènes auparavant. C'est la **cellule vivante**, en tant que système global, qui est la véritable unité du vivant — le gène n'étant que sa base de données.

## 7. Qui peut générer de l'ARN ?

Dans une cellule normale, **seul un gène (séquence d'ADN) sert de matrice** pour fabriquer de l'ARN : l'ARN est une copie, le gène est le moule. Mais il existe des exceptions :

- **Virus à ARN** (grippe, Ebola, VIH, coronavirus) : leur patrimoine est directement de l'ARN. Grâce à une *ARN polymérase ARN-dépendante*, ils génèrent de l'ARN à partir d'ARN, sans passer par l'ADN.
- **Rétrovirus et rétrotransposons** : ils font le chemin inverse (ARN → ADN) grâce à la **transcriptase inverse**. Les **rétrotransposons** (« gènes sauteurs ») sont des vestiges d'anciens virus intégrés à notre génome, qui se copient en ARN puis se réinsèrent ailleurs (copier-coller). Plutôt des parasites internes que de vrais gènes.
- **Synthèse artificielle** (laboratoire) : on assemble chimiquement les nucléotides (A, U, C, G) selon une séquence informatique, sans gène ni cellule. C'est ainsi qu'ont été fabriqués les **vaccins à ARNm**.

## 8. Les mutations : quand le texte change

Une **mutation** est une modification de la séquence d'ADN. Principaux types :

- **Substitution** : une lettre remplacée par une autre.
- **Insertion / délétion** : ajout ou perte de lettre(s). Si le nombre n'est pas un multiple de 3, tout le cadre de lecture en codons est décalé (*frameshift*) — souvent catastrophique.

Selon l'effet sur la protéine, une substitution peut être :

- **Silencieuse** : grâce à la dégénérescence du code, le nouveau codon désigne le même acide aminé → aucun changement.
- **Faux-sens** : change un acide aminé → protéine plus ou moins altérée.
- **Non-sens** : crée un codon stop prématuré → protéine tronquée.

Les mutations sont le **moteur de l'évolution** (variabilité) mais aussi la cause de nombreuses maladies génétiques. Ce sont elles qui, accumulées sur des millions d'années, expliquent les différences entre espèces (voir §10).

## 9. L'ADN « poubelle » et le génome humain

Le génome humain compte ~**3 milliards de paires de bases** et environ **20 000 gènes** codant pour des protéines.

- Seulement **~1,5 %** de l'ADN code réellement des protéines.
- Mais **70 à 80 %** de l'ADN est tout de même transcrit en ARN (ARN non codants, séquences de régulation).

On a longtemps appelé le reste l'« **ADN poubelle** » (*junk DNA*), à tort : c'est là que se trouvent les **commandes de régulation** qui font qu'une cellule devient un neurone plutôt qu'un globule blanc — et qui différencient en grande partie l'humain du chimpanzé.

## 10. Comparaison humain / chimpanzé

Nous partageons environ **98,8 %** de notre ADN avec le chimpanzé, mais le chiffre dépend de ce que l'on mesure :

- **Similarité de séquence** : pour des gènes orthologues, les « lettres » sont identiques à près de **99 %** → protéines quasi identiques.
- **Gènes strictement 100 % identiques** : seulement **~29 %** des gènes codants sont identiques au nucléotide près. Les 71 % restants portent au moins une petite mutation (souvent sans effet sur la fonction).
- **Similarité globale** : en tenant compte des duplications, insertions et pertes de morceaux d'ADN, on descend plutôt à **95–96 %**.

La différence majeure ne tient donc pas au « catalogue » de gènes, mais à :

- **L'expression des gènes** : mêmes gènes, mais activés à des moments, endroits et intensités différents — surtout dans le cerveau.
- **Les duplications et insertions** : gains et pertes de segments d'ADN entiers.

## 11. Génétique et comportement : inné vs acquis

L'extrême similarité génétique entre humains (deux personnes partagent **99,9 %** de leur ADN) ne permet **pas** de conclure que le comportement dépend uniquement du contexte. Comportement = **interaction permanente** entre gènes et environnement.

### L'effet des « petits pourcentages »

0,1 % de différence à l'échelle du génome, c'est énorme :

> 3 000 000 000 × 0,1 % = **3 000 000**

Soit **~3 millions de différences génétiques** entre deux personnes. Beaucoup sont neutres, mais d'autres influencent la structure du cerveau ou la sensibilité aux neurotransmetteurs (dopamine → motivation/plaisir ; sérotonine → humeur).

### Les études sur les jumeaux

La **génétique comportementale** (notamment via les vrais jumeaux séparés à la naissance) établit que la plupart des traits de personnalité sont **héritables à 40–50 %** :

- **Génétique (~40–50 %)** : des jumeaux identiques élevés séparément se ressemblent de façon frappante dans leurs goûts et réactions.
- **Environnement (~50–60 %)** : un terrain génétique propice à l'anxiété s'exprime pleinement dans un contexte stressant, ou reste silencieux dans un cadre sécurisant.

### L'épigénétique

Le contexte (stress, alimentation, traumatismes, apprentissage) **ne modifie pas la séquence de l'ADN**, mais agit comme un surligneur qui « allume » ou « éteint » certains gènes (notamment via la **méthylation** de l'ADN et la modification des **histones**, qui resserrent ou desserrent la chromatine — voir §2). Gènes et environnement se parlent en permanence.

> **En résumé :** nous ne sommes pas des pages blanches façonnées uniquement par la culture, mais nos gènes ne sont pas non plus un destin figé. Le bagage génétique donne des **tendances et sensibilités** ; le contexte détermine **comment et si** elles s'expriment.

## 12. Application : répondre au « c'est dans son ADN »

À ceux qui disent qu'un enfant est difficile/agressif « à cause de son ADN » (sous-entendu : c'est sa nature, on n'y peut rien), on oppose le fait que c'est du **déterminisme génétique dépassé**. Trois angles :

1. **L'ADN est un interrupteur, pas un destin.** Les gènes donnent un *tempérament* de base (énergie, réactivité), pas un comportement. Que cette énergie devienne créativité, détermination ou virulence dépend du cadre et de l'éducation.

2. **L'épigénétique.** L'environnement modifie l'expression des gènes. Un enfant naturellement réactif a *encore plus* besoin qu'on lui apprenne à réguler ses émotions. Baisser les bras, c'est ignorer tout ce que l'apprentissage peut changer.

3. **La métaphore de la graine.** L'ADN décide si c'est un chêne ou un roseau, mais c'est la qualité du sol, de l'eau et du soleil qui décide si l'arbre pousse droit. Un enfant intense a besoin d'un tuteur différent, pas d'être décrété « perdu d'avance ».

> **Formule courte :** « Les gènes chargent le pistolet, mais c'est l'environnement qui appuie sur la gâchette. Rien n'est écrit à l'avance dans l'ADN. »

***
Nodes: 
***
Tags: #biologie #génétique #ADN #ARN #épigénétique
