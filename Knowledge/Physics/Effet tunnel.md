---
aliases:
  - Effet tunnel
  - Quantum tunnelling
  - トンネル効果
---
# Présentation

## Traverser un mur sans le franchir
Imaginez lancer une bille contre une colline trop haute : en physique classique, si elle n'a pas assez d'élan, elle redescend, un point c'est tout. À l'échelle quantique, c'est différent : une particule peut parfois se retrouver de l'autre côté d'une barrière qu'elle n'aurait « pas assez d'énergie » pour franchir. C'est l'effet tunnel — comme si elle passait à travers le mur par un tunnel invisible.

## Pourquoi c'est possible
Une particule quantique n'est pas un point bien localisé, mais une onde de probabilité étalée. Cette onde ne s'arrête pas net devant la barrière : elle y pénètre, et si la barrière est assez mince, une petite partie ressort de l'autre côté. La particule a donc une chance non nulle de « se matérialiser » au-delà. Plus la barrière est large ou haute, plus cette chance est faible — d'où le fait qu'on ne traverse jamais les vrais murs.

## Où on le rencontre
- Le **Soleil brille** grâce à lui : les noyaux d'hydrogène parviennent à fusionner en se traversant malgré leur répulsion.
- La **radioactivité** : certaines particules s'échappent du noyau par effet tunnel.
- La technologie : le microscope à effet tunnel (qui « voit » les atomes un par un), les mémoires flash (clés USB), les diodes tunnel. C'est aussi une limite pour la miniaturisation des puces, où les électrons finissent par « fuir » à travers des barrières trop fines.

# Points techniques

L'effet tunnel est le phénomène quantique par lequel une particule franchit une barrière de potentiel d'énergie supérieure à son énergie totale — ce qu'interdit la mécanique classique. C'est une conséquence directe du caractère ondulatoire de la matière ([[Dualité onde-particule]], [[Mécanique quantique]]).

## Origine : l'équation de Schrödinger
Dans une région où $V>E$, l'équation de Schrödinger stationnaire $-\dfrac{\hbar^2}{2m}\psi''+V\psi=E\psi$ admet des solutions non pas oscillantes mais **exponentiellement décroissantes**, $\psi(x)\propto e^{-\kappa x}$, avec
$$\kappa=\frac{\sqrt{2m(V-E)}}{\hbar}$$
La fonction d'onde ne s'annule pas à l'intérieur de la barrière : il subsiste une amplitude non nulle de l'autre côté.

## Coefficient de transmission
Pour une barrière épaisse ($\kappa L\gg 1$), la probabilité de transmission décroît exponentiellement avec la largeur $L$ :
$$T\approx e^{-2\kappa L}=\exp\!\left(-\frac{2L}{\hbar}\sqrt{2m(V-E)}\right)$$
- Sensibilité **exponentielle** à la largeur $L$, à la masse $m$ et au déficit d'énergie $V-E$ → effet négligeable pour les objets macroscopiques, dominant pour électrons et protons.
- Barrière de forme quelconque : approximation **WKB**, $T\approx\exp\!\left(-\dfrac{2}{\hbar}\displaystyle\int\sqrt{2m(V(x)-E)}\,dx\right)$.

## Manifestations et applications
- **Fusion stellaire** (facteur de Gamow) : franchissement de la barrière coulombienne → [[Corps célestes]], [[Cosmologie]].
- **Radioactivité α** (Gamow, 1928) : première grande application historique.
- **Microscope à effet tunnel (STM)** : courant tunnel $\propto e^{-2\kappa d}$, d'où une résolution atomique.
- **Électronique** : diode tunnel, jonction Josephson, mémoires flash ; la fuite par effet tunnel limite la finesse de gravure des transistors.
- **Désintégration d'un faux vide** par nucléation : effet tunnel appliqué à un champ → [[Décomposition du vide]].

Voir [[Mécanique quantique]], [[Théorie quantique des champs]], [[Dualité onde-particule]].

# Search for more
- Togoda: https://togoda.com/search?query=Effet%20tunnel
- Google: https://www.google.com/search?q=Effet+tunnel
- Google FR: https://www.google.fr/search?q=Effet+tunnel
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Effet+tunnel
- Brave: https://search.brave.com/search?q=Effet+tunnel
- DuckDuckGo: https://duckduckgo.com/?q=Effet+tunnel
- Yandex: https://yandex.com/search/?text=Effet+tunnel
- Bing: https://www.bing.com/search?q=Effet+tunnel

- Reddit: https://www.reddit.com/search/?q=Effet+tunnel
- Quora: https://www.quora.com/search?q=Effet%20tunnel
- Wikipedia: https://www.wikipedia.org/wiki/Effet_tunnel
- Internet Archive: https://archive.org/search?query=Effet+tunnel
- Anna's Archive: https://annas-archive.se/search?q=Effet+tunnel

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: #science/physics
