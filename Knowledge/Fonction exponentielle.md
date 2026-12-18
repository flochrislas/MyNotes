---
aliases:
  - Fonction exponentielle
  - Exponential function
---


# Nombre d'Euler

En mathématiques, le **$e$** est une constante fondamentale, appelée souvent **nombre d'Euler** ou **constante de Néper**. C'est un nombre irrationnel et transcendent, ce qui signifie qu'il ne peut pas être exprimé par une fraction simple et qu'il n'est la racine d'aucun polynôme à coefficients entiers.

Voici ce qu'il faut en retenir pour bien comprendre sa nature :

### 1. Valeur numérique

Il s'agit d'un nombre dont les premières décimales sont :

$$e \approx 2,718281828459...$$

### 2. Une définition liée à la croissance (La limit)

Le nombre $e$ apparaît naturellement dans les problèmes de croissance. Il est défini comme la limit de la suite $(1 + \frac{1}{n})^n$ quand $n$ tend vers l'infini :

$$\lim_{n \to +\infty} \left( 1 + \frac{1}{n} \right)^n = e$$

_Pour visualiser cela, imaginez des intérêts composés : si vous avez un capital qui fructifie avec un taux de 100% sur une période, et que vous augmentez la fréquence de calcul de ces intérêts (mensuelle, quotidienne, à chaque seconde), la valeur finale plafonne vers $e$ fois votre capital initial._

### 3. La propriété unique de la function $f(x) = e^x$

C'est la raison pour laquelle cette function est si importante en calcul différentiel : **la function exponentielle est sa propre dérivée.**

Si vous prenez la function $f(x) = e^x$, alors sa pente (sa dérivée) en tout point $x$ est égale à la valeur de la function elle-même :

$$\frac{d}{dx} e^x = e^x$$

### 4. Pourquoi est-ce si important ?

- **Modélisation naturelle :** Toute grandeur dont le taux de variation est proportionnel à sa valeur actuelle (croissance de population, désintégration radioactive, refroidissement d'un object, intérêts financiers continus) suit une loi exponentielle basée sur $e$.
- **Lien avec la trigonométrie :** Via la célèbre formule d'Euler ($e^{i\theta} = \cos(\theta) + i\sin(\theta)$), $e$ fait le point entre l'analyse, l'algèbre et la géométrie circulaire.

En résumé, $e$ n'est pas seulement un chiffre, c'est **la base naturelle de la croissance** dans l'univers mathématique.

# A ne pas confondre avec la function factorielle

La **function factorielle**, notée avec un point d'exclamation (**$n!$**), est une opération mathématique simple mais extrêmement puissante qui consiste à multiplier un nombre entier positif par tous les entiers qui le précèdent jusqu'à 1.

### 1. La Définition

Pour un entier naturel $n$ (où $n \geq 1$), la factorielle de $n$ est définie par :

$$n! = n \times (n-1) \times (n-2) \times ... \times 2 \times 1$$

Par convention, on pose également que **$0! = 1$**.

**Examples :**
- $3! = 3 \times 2 \times 1 = 6$
- $4! = 4 \times 3 \times 2 \times 1 = 24$
- $5! = 5 \times 4 \times 3 \times 2 \times 1 = 120$

### 2. Pourquoi est-ce utile ? (Combinatoire)

La factorielle répond à une question très simple : **« De combien de façons différentes peut-on organiser un ensemble d'objets ? »**

Si vous avez 3 livres sur une étagère :

- Pour la 1ère place, vous avez 3 choix.
- Une fois le premier placé, il reste 2 choix pour la 2ème place.
- Il ne reste plus qu'un seul choix pour la dernière place.
- Total : $3 \times 2 \times 1 = 6$ permutations possibles.

C'est la base du calcul des probabilités et du dénombrement.

### 3. Croissance ultra-rapide

La function factorielle croît beaucoup plus vite que les functions exponentielles ou polynomiales. C'est un concept classique en informatique pour analyser la complexité des algorithms. Par example, un algorithme ayant une complexité en $O(n!)$ (comme la résolution naïve du problème du voyageur de commerce) devient pratiquement impossible à exécuter pour des valeurs de $n$ relativement petites.

### 4. Propriété récursive

Une propriété très utile, notamment en programmation, est que la factorielle peut se définir par elle-même :

$$n! = n \times (n-1)!$$


# Croissance d'une population de bactérie

La croissance d'une population de bactéries qui double à intervalles réguliers est décrite par une **function exponentielle**.

### Pourquoi une function exponentielle ?

Dans ce modèle, le taux de croissance est proportionnel à la quantité actuelle de bactéries. En mathématiques, si $N_0$ est le nombre initial de bactéries et $t$ le temps écoulé, la population $N(t)$ est donnée par :

$$N(t) = N_0 \cdot 2^{t/d}$$

Où :
- $N_0$ est la population initiale.
- $d$ est la période de doublement (ici, $d = 20$ minutes).
- $t$ est le temps total écoulé.

### La terminologie mathématique

- **Croissance exponentielle :** C'est le terme général pour ce type de function.
- **Temps de doublement :** C'est la caractéristique spécifique de votre example. En biologie et en physique, on utilise souvent le terme de **temps de génération** ou **temps de doublement** pour définir la constante $d$.
- **Base 2 :** Puisque le phénomène est un "dédoublement", on utilise une base 2. Si l'on voulait utiliser le nombre $e$ (le nombre d'Euler dont nous parlions plus tôt), on écrirait la function sous la forme :
	$$N(t) = N_0 \cdot e^{kt}$$

	où $k$ est le taux de croissance instantané ($k = \frac{\ln(2)}{20} \approx 0,0346$).

C'est un example classique de la puissance de l'exponentielle : avec un doublement toutes les 20 minutes, une seule bactérie devient plus d'un milliard en seulement 10 heures (soit $2^{30}$ générations).

***

C'est une excellente réflexion qui touche au cœur de la confusion fréquente entre les functions **puissance** et les functions **exponentielles**.

En réalité, le dédoublement des bactéries **est** une function exponentielle, et voici pourquoi mathématiquement, ce n'est pas une function puissance.

### La différence fondamentale

La distinction repose sur la position de la variable (ce qui change) dans l'équation :

1. **Function Puissance ($f(x) = x^n$) :** La base est la variable et l'exposant est une constante.
	
	- _Exemple :_ L'aire d'un carré $A(s) = s^2$. Si vous doublez le côté, l'aire est multipliée par 4.
		
2. **Function Exponentielle ($f(x) = a^x$) :** La base est une constante et l'exposant est la variable.
	
	- _Exemple :_ Vos bactéries $N(t) = 2^{t/20}$. Ici, la base ($2$) est fixe, et ce qui varie, c'est le nombre de fois que vous multipliez par 2 (le temps).
		

### Pourquoi le nombre d'Euler ($e$) n'est pas obligatoire

Vous avez raison : on peut écrire la croissance bactérienne sans utiliser $e$. L'utilisation de $e$ n'est qu'une question de **base préférée**.

- Vous pouvez dire : "Le nombre de bactéries double toutes les 20 minutes" $\rightarrow$ base **2**.
- Vous pouvez dire : "Le nombre de bactéries est multiplié par 10 toutes les heures" $\rightarrow$ base **10**.
- Vous pouvez dire : "Le nombre de bactéries augmente avec un taux de croissance instantané de $k$" $\rightarrow$ base **$e$**.
	

Toutes ces expressions sont mathématiquement équivalentes. Elles sont liées par la formule :

$$2^x = e^{x \ln(2)}$$

### Pourquoi utilise-t-on $e$ en mathématiques avancées ?

Si on utilise si souvent $e$, c'est pour une raison de **praticité calculatoire**. Comme je l'expliquais précédemment, $e^x$ est la seule function qui est égale à sa propre dérivée ($\frac{d}{dx}e^x = e^x$).

Si vous utilisez la base 2 ($2^x$), sa dérivée est $2^x \cdot \ln(2)$. Ce facteur $\ln(2)$ (environ 0,693) devient très vite encombrant dans les calculus complexes, les intégrations ou la résolution d'équations différentielles. En utilisant la base $e$, on "absorbe" ce facteur dans la constante de croissance $k$, ce qui simplifie énormément la modélisation mathématique du phénomène.

**En résumé :**

La croissance bactérienne est une exponentielle parce que **la variable est dans l'exposant**. Le fait de ne pas voir $e$ est simplement parce que vous utilisez une base pratique (la base 2, celle du doublement), mais le comportement fondamental de la courbe est identique à celui d'une base $e$.

# Rapidité de la croissance

Ca touche à ce qu'on appelle en mathématiques et en informatique la **hiérarchie de croissance** (ou _Big O notation_).

Pour répondre directement : la function **factorielle** monte beaucoup plus vite que la function exponentielle.

Voici le classement de la vitesse de croissance, de la plus lente à la plus rapide (pour des valeurs de $n$ qui deviennent grandes) :

### 1. Hiérarchie de croissance (croissante)

1. **Logarithmique :** $\log(n)$ (très lente)
2. **Polynômiale :** $n^k$ (ex: $n^2$, $n^3$)
3. **Exponentielle :** $a^n$ (ex: $2^n$, $e^n$)
4. **Factorielle :** $n!$ (très, très rapide)
5. **Exponentielle de puissance (ou "double exponentielle") :** $n^n$ (le "boss final" de la croissance)

### 2. Pourquoi la factorielle dépasse-t-elle l'exponentielle ?

Pour bien comprendre, regardons comment elles se comportent :

- **Exponentielle ($2^n$) :** Vous multipliez toujours par le même nombre. Par example, $2^{10} = 2 \times 2 \times 2 \times 2 \times 2 \times 2 \times 2 \times 2 \times 2 \times 2 = 1 024$.
- **Factorielle ($n!$) :** Vous multipliez par un nombre qui **augmente** à chaque étape. Pour $10!$, vous faites $10 \times 9 \times 8 \times 7 \times 6 \times 5 \times 4 \times 3 \times 2 \times 1 = 3 628 800$.

La différence est colossale : à measure que $n$ grandit, le facteur multiplicateur de la factorielle devient gigantesque, alors que celui de l'exponentielle reste constant.

### 3. Visualisation concrète

Voici une comparison pour quelques valeurs de $n$ :

|**n**|**Exponentielle (2n)**|**Factorielle (n!)**|
|---|---|---|
|5|32|120|
|10|1 024|3 628 800|
|20|1 048 576|~2,43 x $10^{18}$|

À partir de $n=4$, la factorielle dépasse déjà l'exponentielle et l'écart devient rapidement astronomique.

### 4. Note pour vos projects (Complexité algorithmique)

En tant que développeur, ce classement est crucial pour l'analyse de complexité :

- Un algorithme en **$O(2^n)$** est déjà très lourd.
- Un algorithme en **$O(n!)$** est considéré comme "intractable" (impossible à résoudre) pour des valeurs de $n$ à peine supérieures à 20 ou 30. C'est le cas typique du problème du voyageur de commerce (Traveling Salesman Problem) ou de la recherche exhaustive de mots de passe.

Si vous travaillez sur votre jeu de plateforme, cette distinction est vitale pour ne pas créer de goulots d'étranglement dans vos systèmes de calcul (comme la génération procédurale ou l'IA complexe).


# Glossaire

Voici un glossaire essentiel pour parler de ces concepts mathématiques et de complexité algorithmique en anglais. J'ai classé les termes par catégories pour faciliter leur mémorisation.

### 1. Functions et Croissance (Functions & Growth)

- **Exponential function:** Function exponentielle.
- **Factorial function:** Function factorielle.
- **Power function:** Function puissance.
- **Growth rate:** Taux de croissance.
- **To grow / To increase:** Croître / Augmenter.
- **To skyrocket:** "Monter en flèche" (très utile pour décrire une croissance très rapide).
- **Steep curve:** Une courbe "raide" (forte pente).
- **Steeply:** Raidement / Fortement.	

### 2. Terminologie Mathématique (Mathematical Terminology)

- **Constant:** Une constante.
- **Variable:** Une variable.
- **Base:** La base (dans une puissance ou une exponentielle).
- **Exponent:** L'exposant.
- **Limit:** Une limit.
- **Derivative:** Une dérivée.
- **Irrational / Transcendental number:** Nombre irrationnel / transcendent.
- **Doubling time:** Temps de doublement.
- **Natural base:** Base naturelle (pour $e$).	

### 3. Informatique et Algorithms (Computer Science & Algorithms)

- **Computational complexity:** Complexité computationnelle.
- **Big O notation:** Notation grand O (utilisée pour décrire la complexité).
- **Intractable:** "Intraitable" (un problème qu'on ne peut pas résoudre en un temps raisonnable, comme le $O(n!)$).
- **Bottleneck:** Un "goulot d'étranglement" (le point qui ralentit tout le système).
- **Recursive function:** Function récursive.
- **Overhead:** La "charge" supplémentaire ou le surcoût (en termes de performance ou de resources).
- **Scalability:** La capacité d'un système à rester performant quand la taille des données augmente (passer à l'échelle).	

### 4. Expressions utiles pour vos discussions

- _"The factorial function grows much faster than the exponential function."_ (La function factorielle croît beaucoup plus vite que la function exponentielle.)
- _"The base of the exponent is constant, while the exponent itself is the variable."_ (La base de l'exposant est constante, tandis que l'exposant lui-même est la variable.)
- _"This algorithm is computationally expensive due to its $O(n!)$ complexity."_ (Cet algorithme est coûteux en termes de calcul à cause de sa complexité en $O(n!)$.)
- _"It's a classic case of exponential growth."_ (C'est un cas classique de croissance exponentielle.)	


# Search for more
- Togoda: https://togoda.com/search?query=Fonction%20exponentielle
- Google: https://www.google.com/search?q=Fonction+exponentielle
- Google FR: https://www.google.fr/search?q=Fonction+exponentielle
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Fonction+exponentielle
- Brave: https://search.brave.com/search?q=Fonction+exponentielle
- DuckDuckGo: https://duckduckgo.com/?q=Fonction+exponentielle
- Yandex: https://yandex.com/search/?text=Fonction+exponentielle
- Bing: https://www.bing.com/search?q=Fonction+exponentielle
- Reddit: https://www.reddit.com/search/?q=Fonction+exponentielle
- Quora: https://www.quora.com/search?q=Fonction%20exponentielle
- Wikipedia: https://www.wikipedia.org/wiki/Fonction_exponentielle
- Internet Archive: https://archive.org/search?query=Fonction+exponentielle
- Anna's Archive: https://annas-archive.se/search?q=Fonction+exponentielle

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes:
***
Tags:
