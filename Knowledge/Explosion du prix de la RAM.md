---
aliases:
  - Explosion du prix de la RAM
  - Crise de la RAM 2025
  - Pénurie HBM
---

# Sources

- Vidéo Underscore — [https://youtu.be/gtIwKyWDtj8](https://youtu.be/gtIwKyWDtj8?si=V-cFW0WaBbqC6Bi1)
- Autre vidéo sur le sujet, par Kang — [https://youtu.be/kKF4qeTl2uI](https://youtu.be/kKF4qeTl2uI?si=n4NQZhQXaoQUy1OJ)

# Le phénomène

Depuis fin 2024, les **prix des composants informatiques explosent** : barrettes de RAM, cartes graphiques, SSD, et même vidéoprojecteurs subissent des **hausses de 2 à 4 fois** leur prix habituel.

| Composant | Cause directe | Hausse observée |
|---|---|---|
| RAM DDR4/DDR5 (PC) | Migration de la production vers la HBM | × 2 à × 3 |
| Cartes graphiques (GPU grand public) | Conflit d'allocation avec les GPU IA | × 1,5 à × 2 |
| SSD (NAND) | Effet de débordement du marché mémoire | × 1,5 à × 2 |
| Mémoire HBM (entreprises) | Demande exponentielle des datacenters IA | × 4 et plus, avec rupture |
| Barrettes RAM grand public | Abandon partiel par les fabricants | hausse continue |

**Cause centrale** : ce n'est ni l'inflation, ni la géopolitique, mais la **demande exponentielle générée par l'intelligence artificielle générative**, qui consomme un type très spécifique de mémoire (**HBM**) fabriqué par seulement 3 acteurs au monde.

Selon les prévisions du secteur, **les tensions devraient persister jusqu'en 2028 au moins**, le temps que de nouvelles capacités de production entrent en service.

# L'IA, déclencheur de la crise

## ChatGPT et l'effet boule de neige

L'arrivée de **ChatGPT en novembre 2022** a fait basculer le secteur :
- L'**architecture Transformer** (publiée par Google en 2017 dans le papier *Attention is All You Need*) est extrêmement gourmande en **mémoire à haute bande passante** : entraîner et faire tourner un LLM exige de déplacer en permanence des téraoctets de poids et d'activations entre GPU et mémoire.
- Échelle vertigineuse : **GPT-3.5 = ~350 millions de paramètres** ; les modèles actuels (GPT-4o, Claude 4.7, Gemini 2.5, Llama 4) atteignent **~1 500 milliards de paramètres** — une multiplication par **~4 000** en 3 ans.
- Chaque nouveau palier de modèle multiplie la demande en HBM.

## La course aux GPU des hyperscalers

- **Microsoft, Meta, Google, Amazon, xAI, OpenAI** investissent des **centaines de milliards de dollars** dans des datacenters IA.
- Achats de **centaines de milliers de GPU H100/H200/B200 (Nvidia)** par client.
- Chaque GPU H100 nécessite **80 Go de HBM3** ; un B200 monte à **192 Go de HBM3e**.
- Conséquence : la production mondiale de HBM est **pré-réservée** sur 12 à 18 mois.

# Anatomie des mémoires

## NAND, DRAM, HBM, VRAM — distinctions clés

| Type | Volatile ? | Usage | Particularités |
|---|---|---|---|
| **NAND** | Non | Stockage permanent (SSD, clés USB, mémoire flash) | Conserve les données hors tension ; lent en écriture aléatoire |
| **DRAM** | Oui | Mémoire vive (PC, smartphones, serveurs standards) | Volatile, accès rapide, nécessite un rafraîchissement continu |
| **HBM** | Oui | Mémoire haute bande passante pour GPU IA | Variante 3D de DRAM, bande passante × 5 à × 10 |
| **VRAM** | Oui | Mémoire dédiée à la carte graphique | Terme générique : GDDR (grand public) ou HBM (IA) |

**Précision importante** :
- **VRAM** est un terme **fonctionnel** (« vidéo RAM ») et non technique : il désigne *toute* mémoire dédiée à un GPU.
- Les GPU grand public (RTX, Radeon) utilisent de la **GDDR6/GDDR7** — moins coûteuse, moins rapide.
- Les GPU pour IA (H100, B200, MI300) utilisent de la **HBM3/HBM3e** — empilage 3D, bande passante extrême.

## Pourquoi la HBM est si difficile à produire

La HBM (*High Bandwidth Memory*) n'est pas une « grosse barrette de DRAM rapide ». C'est une **architecture en 3 dimensions** :

1. **Empilage vertical** de **8 à 16 puces DRAM** (analogie : un immeuble de RAM).
2. **Traversées par des TSV** (*Through-Silicon Vias*) — trous microscopiques (~5 µm de diamètre, soit un **millième de cheveu humain**) percés à travers les puces et remplis de cuivre conducteur.
3. **Bonding** : assemblage par micro-soudures de quelques microns.
4. **Interposeur** (*interposer*) : substrat passif en silicium qui relie le module HBM au GPU sur le même package.

Chaque couche ajoute du risque :
- Un défaut sur **une seule des 12 couches** = puce entière à jeter.
- **Rendements (yield) bas** : ~50-70 % seulement pour les générations récentes (HBM3e), contre ~90 % pour de la DRAM classique.
- Coût de production **5 à 10 fois supérieur** par gigaoctet vs DRAM standard.

C'est cette complexité qui maintient l'**oligopole** des 3 fabricants — voir ci-dessous.

# La chaîne d'approvisionnement complète

La fabrication d'un GPU IA moderne (type Nvidia H100 ou B200) mobilise **une demi-douzaine d'acteurs spécialisés**, chacun monopolistique ou oligopolistique sur son maillon. Schéma général :

```
Designer fabless  →  Foundry (gravure)  →  Memory maker (HBM)  →  OSAT/advanced packaging  →  Distributeur final
   (Nvidia)            (TSMC)              (SK Hynix)             (TSMC CoWoS)              (Nvidia/HPE/Dell)
                          ↑
                    Outils de gravure
                       (ASML)
```

## 1. Conception : les « fabless »

- **Nvidia, AMD, Apple, Qualcomm, Broadcom, MediaTek** : ils **conçoivent** les puces (architecture, jeu d'instructions, layout) mais **ne possèdent aucune usine**.
- Modèle dit **« fabless »** : ils sous-traitent intégralement la fabrication.
- Marges colossales : Nvidia atteint des marges nettes de **~55 %** en 2024-2025, du jamais vu pour une entreprise de cette taille.

## 2. Fabrication des wafers : les fonderies

- **TSMC** (Taiwan Semiconductor Manufacturing Company) — **~62 % du marché mondial**, **~90 % du marché des nœuds avancés** (3 nm et inférieur). Quasi-monopole sur le haut de gamme.
- **Samsung Foundry** — Corée du Sud, ~12 % du marché, en difficulté sur le 3 nm.
- **Intel Foundry Services (IFS)** — USA, tente un retour à coups de milliards (CHIPS Act).
- **GlobalFoundries**, **SMIC** (Chine, bloquée aux gros nœuds par les sanctions US).

TSMC fabrique le **die GPU** lui-même, sur nœud **TSMC N4** (Hopper H100) ou **TSMC N4P** (Blackwell B200).

## 3. Fabrication de la mémoire HBM : l'oligopole

| Fabricant | Pays | Part du marché HBM | Particularités 2025 |
|---|---|---|---|
| **SK Hynix** | Corée du Sud | **~52 %** | Fournisseur exclusif de Nvidia pour HBM3e (jusqu'en 2024) |
| **Samsung Memory** | Corée du Sud | **~38 %** | Difficultés à certifier sa HBM3e chez Nvidia |
| **Micron Technology** | USA | **~10 %** (en hausse) | Seul acteur américain, croissance rapide |

Ces 3 acteurs contrôlent **~100 % de la HBM** et **~95 % de la DRAM mondiale**. Aucun nouveau entrant crédible avant 5+ ans.

**Stratégies récentes** :
- Tous ont **réorienté massivement leurs capacités vers la HBM** au détriment de la DRAM grand public.
- **Micron a discrètement arrêté** une partie de sa production sous la marque grand public **Crucial**, ne fournissant plus que partiellement le marché retail.
- Samsung et SK Hynix ont **augmenté de 30 à 60 % les prix de leurs DRAM standards** lors des renégociations de contrats avec Apple, Dell, HP, Lenovo.

## 4. Assemblage avancé (advanced packaging) : le goulet caché

C'est l'étape la moins visible mais la plus tendue :

- **TSMC CoWoS** (*Chip-on-Wafer-on-Substrate*) : technologie d'assemblage qui combine le die GPU + les piles HBM + l'interposeur sur un seul package. **Capacité mondiale CoWoS = ~70 000 wafers/mois en 2025**, doit doubler en 2026, encore insuffisant.
- **Concurrents** : Intel Foveros, Samsung X-Cube, ASE Group SiP.
- Sans CoWoS, **pas de GPU IA**. C'est aujourd'hui le **vrai goulot** : TSMC ne peut pas assembler assez de packages malgré toute la HBM disponible.

## 5. Distribution et clients finaux

- **Nvidia, AMD** vendent leurs GPU à :
  - **Hyperscalers** : Microsoft (Azure), Google Cloud, AWS, Meta, Oracle.
  - **Constructeurs OEM** : Dell, HPE, Supermicro, Lenovo pour les serveurs.
  - **Néo-clouds** : CoreWeave, Lambda, Crusoe.
- **Particularité** : Nvidia **ne possède pas la mémoire** des GPU qu'il vend. Les acheteurs cloud doivent parfois **négocier directement avec SK Hynix / Samsung / Micron** pour garantir leur allocation HBM, parallèlement à leur commande Nvidia.

# ASML, le maillon le plus critique de toute la chaîne

Si la chaîne entière repose sur TSMC, TSMC repose sur **une seule entreprise** : la néerlandaise **ASML**.

| Indicateur | Valeur (2024-2025) |
|---|---|
| Siège | **Veldhoven**, Pays-Bas |
| Création | **1984** (filiale Philips, puis indépendance) |
| Chiffre d'affaires | **~28 Md€** (2024) |
| Capitalisation boursière | **~250-300 Md€** (n°1 européen tech, dépasse SAP) |
| Effectif | **~44 000** personnes (60+ pays) |
| Clients EUV | **5 seulement** : TSMC, Samsung, Intel, SK Hynix, Micron |
| Monopole | **100 %** des machines EUV mondiales |

## Ce qu'ASML fabrique : les machines de photolithographie

ASML fabrique les **machines** qui **gravent les motifs nanométriques** sur les wafers de silicium. Sans ces machines, **personne ne peut fabriquer de puce moderne**.

Deux générations actuelles :

### DUV (*Deep Ultraviolet*) — 193 nm

- Lumière laser à 193 nm projetée à travers un masque sur le wafer.
- Utilisé pour les nœuds anciens (28 nm, 16 nm, 10 nm, 7 nm).
- ASML est leader mais a des concurrents : Canon et Nikon (Japon).
- Prix d'une machine : **40-80 M$**.

### EUV (*Extreme Ultraviolet*) — 13,5 nm

- **Monopole absolu d'ASML** : aucune autre entreprise ne sait fabriquer une machine EUV en production.
- Indispensable pour les nœuds avancés : **7 nm, 5 nm, 4 nm, 3 nm, 2 nm**.
- Donc indispensable pour : tous les GPU Nvidia récents, les processeurs Apple M, les SoCs Snapdragon, et bien sûr la fabrication des **piles DRAM des modules HBM**.

## Comment fonctionne une machine EUV (résumé technique)

C'est probablement **l'objet manufacturé le plus complexe jamais produit en série** :

1. Un laser CO₂ ultra-puissant tire **50 000 fois par seconde** sur des gouttelettes d'**étain en fusion** de quelques dizaines de microns.
2. L'impact vaporise l'étain et produit un plasma à **plus de 200 000 °C**.
3. Ce plasma émet de la lumière EUV à **13,5 nm de longueur d'onde**.
4. La lumière est collectée par **des miroirs ultra-polis** (les plus parfaits jamais fabriqués : variation de surface < 50 picomètres, soit **< 1/100 d'un atome**) — fournis par **Carl Zeiss SMT** (Allemagne).
5. La lumière traverse un **masque** portant le dessin du circuit.
6. Elle est **projetée et focalisée** sur le wafer de silicium recouvert de **résine photosensible**.
7. La résine exposée est ensuite gravée chimiquement.
8. Chaque wafer subit **des centaines de passes** avec des masques différents pour fabriquer toutes les couches du circuit.

## Les machines EUV en chiffres

- **Poids** : ~180 tonnes (NXE:3800).
- **Composants** : ~100 000 pièces.
- **Prix unitaire** : **180-200 M$** par machine EUV standard.
- **Prix d'une machine EUV High-NA (nouvelle génération)** : **~350-380 M$** — chaque exemplaire est livré dans **20 conteneurs** + **3 jets cargo Boeing 747**.
- **Délai de livraison** : 12 à 18 mois après commande.
- **Production annuelle** : ~50-60 machines EUV en 2024, ASML vise ~90 en 2026.

## Une chaîne d'approvisionnement elle-même très fragile

ASML s'appuie sur ~5 000 fournisseurs, dont certains uniques :
- **Carl Zeiss SMT** (Allemagne) : miroirs et optique — 24,9 % d'ASML détenu en réciproque depuis 2016.
- **TRUMPF** (Allemagne) : lasers CO₂.
- **VDL Groep** (Pays-Bas) : pièces mécaniques de précision.
- **Cymer** (Californie, rachetée par ASML en 2013) : sources de lumière.
- **Vitesco / Bosch** : composants électroniques.

Toute interruption sur l'un de ces fournisseurs **bloque toute la chaîne mondiale des semi-conducteurs avancés**.

## Contrôles à l'exportation et géopolitique

C'est le **point névralgique de la guerre tech USA-Chine** :

- Depuis **2019**, le gouvernement néerlandais (sous pression des USA) **interdit l'exportation de machines EUV vers la Chine**.
- En **2023**, l'interdiction est étendue à certaines machines **DUV avancées** (les NXT:2000i et plus récentes).
- En **2024**, ASML doit cesser tout service après-vente sur certaines machines DUV chinoises.
- Résultat : **SMIC** (Chine) peut produire jusqu'à du **7 nm** (péniblement, avec multipatterning DUV) mais **pas en dessous**. Les sous-générations Huawei Ascend 910C restent ~2 générations derrière Nvidia.

## Importance stratégique

Comme l'a dit un dirigeant néerlandais en 2023 : *« Sans ASML, pas de TSMC. Sans TSMC, pas de Nvidia. Sans Nvidia, pas d'IA générative. »*

ASML est donc **le point d'étranglement ultime** de l'industrie mondiale des semi-conducteurs — et indirectement de la crise actuelle de la RAM, puisque la production de HBM passe par les nœuds DRAM les plus avancés, eux-mêmes gravés sur machines EUV ASML.

# Pourquoi cet oligopole tient et persiste

## Histoire de cartels et de condamnations

Les fabricants de DRAM ont été **condamnés à plusieurs reprises** pour entente sur les prix :
- **2002-2006** : enquête américaine sur un **cartel DRAM** impliquant Samsung, Hynix (avant fusion SK), Infineon, Elpida, Micron, NEC. Amendes totales : **~730 M$** ; le DOJ américain inflige des peines de prison à plusieurs dirigeants.
- **2010** : Commission européenne inflige **331 M€** d'amende au même cartel pour des faits 1998-2002.
- **2018** : nouveau recours collectif aux USA sur fixation de prix DRAM 2016-2018 — réglé en 2024.

**Question récurrente** : la flambée actuelle est-elle organique (vraie demande IA) ou aidée par une **coordination implicite** entre les 3 fabricants ? Les autorités américaines et coréennes ont annoncé surveiller la situation, sans poursuite à ce stade.

## Barrières à l'entrée

Pour entrer dans le marché HBM, il faudrait :
1. Maîtriser un **process DRAM avancé** (10 nm ou inférieur) — ~10 ans de R&D.
2. Maîtriser les **TSV** (Through-Silicon Vias) — process différent du logique.
3. Avoir accès aux **machines EUV** d'ASML — embargo possible (cas chinois).
4. Investir **plusieurs dizaines de milliards** dans une nouvelle fab.
5. Obtenir la **certification de Nvidia** (la HBM3e de Samsung a mis 18 mois à être certifiée).

Conclusion : **aucun nouveau entrant crédible avant 2030 au plus tôt**, sauf un investissement massif chinois ou un nouveau plan industriel de l'UE/USA.

# Gagnants et perdants

## Les grands gagnants

| Acteur | Bénéfice principal |
|---|---|
| **SK Hynix** | Quasi-doublement du CA HBM en un an, marges record |
| **Samsung Memory** | Hausse des prix DRAM + montée en puissance HBM |
| **Micron** | Renaissance américaine du segment mémoire |
| **TSMC** | Marges record, plein emploi du CoWoS |
| **Nvidia** | Marges historiques (~55 %), capitalisation > 3 000 Md$ |
| **ASML** | Carnet de commandes plein jusqu'en 2027 |

## Les perdants

- **Consommateurs finaux** : doublement des prix RAM/SSD/GPU sans alternative.
- **Constructeurs PC** : Dell, HP, Lenovo, Asus, Acer — marges écrasées, ou hausses répercutées.
- **Apple lui-même** : a dû accepter de **doubler le prix de ses commandes RAM** auprès de Samsung — fait inédit pour un client de ce poids.
- **Joueurs PC** : prix des cartes graphiques RTX 5080/5090 inaccessibles.
- **PME et startups IA** : ne peuvent pas s'aligner sur les commandes des hyperscalers.

# Souveraineté et alternatives

## La Chine, bloquée par les sanctions

- **CXMT** (Changxin Memory Technologies) et **YMTC** (Yangtze Memory) — fabricants chinois.
- Maîtrisent la DRAM en générations passées (~18 nm), mais **pas la HBM en production de masse**.
- Bloqués par l'**embargo EUV** (voir ASML supra).
- Investissements massifs du gouvernement chinois (plan **« Big Fund »** : ~50 Md$ + ~80 Md$ en 2024), mais résultats à 5+ ans.

## Les alternatives architecturales

- **TPU de Google** : processeurs IA propriétaires conçus pour TensorFlow → Jax. **Mais** : utilisent eux aussi de la **HBM** fournie par Samsung. Pas d'échappatoire à la dépendance mémoire.
- **AWS Trainium / Inferentia** : puces IA Amazon. Même histoire.
- **Groq, Cerebras, SambaNova** : startups d'accélérateurs IA alternatifs. Approches techniques différentes (Groq mise sur SRAM massive sur le die), mais volumes anecdotiques.
- **Apple Silicon (M-series)** : utilisent de la **LPDDR5X** unifiée, moins gourmande mais limitée en bande passante.

## L'efficience logicielle, une réponse de fond

Effet bénéfique paradoxal de la crise : la **rareté du matériel** pousse à **optimiser le code** :
- Regain d'intérêt pour des **langages performants** : Rust (au lieu de JavaScript/Python), C++, Zig.
- **Quantization** : LLM stockés en INT4 ou INT8 au lieu de FP16, divisant par 4 à 8 l'empreinte mémoire.
- **Distillation** : modèles plus petits aussi performants (DeepSeek, Mistral Small, Phi-4).
- **Mixture of Experts (MoE)** : seuls quelques sous-modèles activés à la fois.

Tendance à surveiller : un **« reverse Wirth's law »** où l'optimisation reprendrait le pas sur la consommation matérielle débridée.

# Perspective d'avenir

## Logique d'économie de guerre

Le marché de la HBM ressemble aujourd'hui à une **économie de guerre** : offre durablement très inférieure à la demande, allocations stratégiques, prix dictés par les vendeurs.

## Capacités à venir

- **SK Hynix** : nouvelle fab M15X (Cheongju) opérationnelle fin 2025, dédiée à la HBM3e/HBM4.
- **Samsung** : nouvelle fab P4 (Pyeongtaek) prévue 2026.
- **Micron** : nouvelle fab à Boise (Idaho), construction 2024-2027 grâce au **CHIPS Act** américain (~6,1 Md$ de subventions).
- **TSMC CoWoS** : capacité prévue × 2,5 entre 2024 et 2026.

## Calendrier estimé du retour à la normale

- **2025-2026** : tensions à leur maximum.
- **2027** : début de détente sur la HBM avec les nouvelles fabs.
- **2028+** : retour progressif à un marché équilibré — *si* la demande IA ne continue pas à croître exponentiellement.

# Coût économique pour le consommateur

- Un **GPU IA moderne** : **~50 % du coût est la puce GPU**, **~50 % est la mémoire HBM** — d'où l'impact démesuré de la mémoire sur le prix final.
- Pour un PC grand public, la part RAM/SSD/GPU peut atteindre **40 à 60 % du prix total**.
- Effet domino sur d'autres produits : SSD, vidéoprojecteurs, équipements télécoms — tous touchés par les mêmes tensions.

# Points clés à retenir

- L'**explosion des prix RAM/VRAM/SSD 2024-2026** est causée par la **demande IA exponentielle** post-ChatGPT, pas par l'inflation ni la géopolitique.
- La mémoire **HBM** (empilage 3D de DRAM, via TSV microscopiques) est techniquement très complexe, contrôlée par **3 acteurs seulement** : SK Hynix, Samsung, Micron.
- La chaîne d'approvisionnement passe par : **fabless (Nvidia/AMD) → foundry (TSMC) → memory makers → advanced packaging CoWoS → distribution**.
- **ASML** est le point d'étranglement final : monopole mondial sur les machines EUV nécessaires à toute la chaîne. Sans ASML, ni HBM avancée, ni GPU moderne.
- L'**embargo EUV** vers la Chine maintient un retard structurel de ~2 générations.
- **Les fabricants ont déjà été condamnés pour entente sur les prix** dans les années 2000 — la situation actuelle pose la question d'un possible cartel implicite.
- Tensions probables **jusqu'en 2028**, le temps des nouvelles fabs HBM et de l'expansion du CoWoS.
- Le **consommateur final** est le grand perdant ; les **fabricants mémoire, TSMC, Nvidia, ASML** sont les grands gagnants.

# Schémas

![[Pasted image 20260527192710.png]]

![[Pasted image 20260527192900.png]]

![[Pasted image 20260527192802.png]]
