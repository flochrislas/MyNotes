---
aliases:
  - Modélisation 3D de villes
---
- [plateau view](https://plateauview.mlit.go.jp/) (3D Japan)
- [Lidar HD](https://www.ign.fr/institut/programme-lidar-hd-vers-une-nouvelle-cartographie-3d-du-territoire) (3D France)

# Introduction : des villes entières modélisées en 3D

**Oui, absolument.** La modélisation en 3D de villes entières n'est plus seulement un concept théorique ou un projet isolé : c'est aujourd'hui une réalité technologique en pleine expansion.

Ces projets dépassent désormais la simple représentation visuelle (comme on peut le voir de manière grand public dans Google Earth) pour devenir ce que l'on appelle des **« Jumeaux Numériques » (Digital Twins)**. Ce sont des répliques virtuelles exactes basées sur des données réelles, utilisées pour l'urbanisme, la gestion des risques ou la simulation climatique.

Qu'il s'agisse de géomètres utilisant des drones et la photogrammétrie, d'instituts nationaux utilisant le LiDAR aéroporté, ou d'urbanistes simulant l'avenir d'un quartier, la modélisation 3D de villes à l'échelle 1:1 est devenue un outil de décision quotidien pour la gestion de l'espace public.

# 1. Projets institutionnels et open data

De nombreux gouvernements et instituts cartographiques numérisent des pays entiers bâtiment par bâtiment.

## LiDAR HD — France (IGN)

Mené par l'IGN (Institut national de l'information géographique et forestière), ce projet titanesque vise à cartographier la France entière en 3D (à l'exception de la Guyane) d'ici la fin de l'année 2026. Grâce à des scanners laser embarqués dans des avions, l'IGN génère des modèles 3D ultra-précis du sol, de la végétation et de l'ensemble des bâtiments, disponibles gratuitement en Open Data.

L'IGN met à disposition gratuitement les nuages de points 3D ultra-précis issus de ses scans laser aéroportés. On peut naviguer sur la carte de France et télécharger les « dalles » (fichiers `.laz`) des villes déjà numérisées.

- Présentation du programme : [Programme LiDAR HD — IGN](https://www.ign.fr/institut/programme-lidar-hd-vers-une-nouvelle-cartographie-3d-du-territoire)
- Portail de téléchargement officiel : [LiDAR HD — Géoservices IGN](https://geoservices.ign.fr/lidarhd)

## PLATEAU — Japon (MLIT)

Initié par le ministère du Territoire, des Infrastructures, des Transports et du Tourisme (MLIT), ce projet vise à modéliser en 3D la quasi-totalité des villes japonaises. Ce modèle est utilisé pour simuler des évacuations en cas de séisme ou de tsunami, analyser la gestion de l'énergie et planifier le développement urbain.

PLATEAU a développé un visualiseur directement dans le navigateur web : il suffit de s'y connecter pour survoler des villes comme Tokyo en 3D ultra-détaillée. Bien que l'interface de base ressemble à une carte interactive améliorée, la communauté a utilisé ces données pour créer des simulations de marche et des applications XR (réalité étendue).

La géométrie 3D officielle (bâtiments texturés, points, routes) est centralisée en Open Data sur le catalogue national et téléchargeable aux formats standard du jeu vidéo (`.OBJ`, `.FBX`) ou de l'urbanisme (`CityGML`), via le site officiel ou via le _G-Spatial Information Center_.

- Site principal présentant la démarche : [Project PLATEAU Website (EN)](https://www.mlit.go.jp/plateau/en/)
- Portail général en japonais : [PLATEAU [プラトー]](https://www.mlit.go.jp/plateau/)
- Visualiseur web : [plateauview.mlit.go.jp](https://plateauview.mlit.go.jp/)
- Catalogue des jeux de données 3D : [PLATEAU — G-Spatial Information Center](https://gemini.google.com/app/3a886deca4b378aa)

## Jumeaux numériques des grandes métropoles

Certaines municipalités développent leurs propres plateformes 3D interactives interconnectées avec des capteurs en temps réel (IoT).

- **Singapour (Virtual Singapore) :** sans doute le projet le plus avancé au monde. Il s'agit d'un jumeau numérique complet en 3D de la cité-état. Il permet de simuler la circulation de l'air entre les gratte-ciels, l'exposition des toits au soleil pour l'installation de panneaux solaires, ou encore la propagation des ondes réseau.
- **Rennes, Paris, Bordeaux, Strasbourg :** en France, de nombreuses métropoles se sont dotées de maquettes numériques 3D complètes de leur territoire pour simuler l'impact thermique des futurs bâtiments ou concerter les projets d'aménagement avec les citoyens.

# 2. Standards et outils techniques

Pour modéliser des villes entières de manière automatisée sans dessiner chaque maison à la main, l'industrie s'appuie sur des standards ouverts et des outils collaboratifs.

## CityGML

C'est la norme internationale de description des modèles de villes en 3D. Elle permet de classer les objets urbains (un toit, une fenêtre, une route) non pas seulement comme des polygones graphiques, mais comme des objets intelligents possédant des attributs (matériaux, année de construction).

## OpenStreetMap (OSM)

De nombreux logiciels (comme _Esri ArcGIS CityEngine_ ou le générateur de ville de _D5 Render_) s'appuient sur les tracés 2D d'OpenStreetMap pour extruder automatiquement des villes entières en 3D en quelques clics. Le site internet **OpenStreetMap** permet d'exporter les plans de n'importe quel quartier du globe.

Pour générer une ville en quelques clics, l'extension open-source _Blender-OSM_ est l'outil le plus utilisé par les passionnés. Elle aspire les données d'OpenStreetMap pour extruder les bâtiments en 3D dans Blender (version gratuite et premium).

- Extension Blender : [Blender-OSM GitHub & Documentation](https://www.google.com/search?q=https://github.com/vvoovv/blender-osm)

## Moteurs de jeu (Unreal Engine, Unity, Blender)

Les technologies du jeu vidéo sont massivement utilisées pour rendre ces villes massives fluides et photoréalistes. Des démos techniques ont déjà modélisé des villes entières en combinant des scans réels et de la génération procédurale (comme la célèbre démo _Matrix Awakens_ basée sur la géométrie d'une vraie métropole).

- **Unity (le plus accessible) :** le projet PLATEAU a publié un **SDK officiel pour Unity**. On installe Unity (gratuit), on glisse le kit de développement, et on peut importer directement les morceaux de villes japonaises. En y ajoutant un simple script de personnage à la première personne (First-Person Controller), on peut marcher au milieu des immeubles en quelques minutes.
- **Unreal Engine (le plus photoréaliste) :** Unreal Engine possède également des outils pour importer du `CityGML` ou des données géospatiales. Grâce aux technologies de gestion géométrique de type _Nanite_, le moteur peut afficher des millions de bâtiments en 3D sans faire ramer l'ordinateur. On peut lancer le mode « Play » et explorer les rues avec la caméra.
- **Blender :** pour de la modélisation pure sans l'aspect moteur de jeu, des extensions gratuites comme _Blender-OSM_ permettent de sélectionner une zone sur une carte du monde (son propre quartier par exemple) et de générer automatiquement les bâtiments en 3D.

> **Note technique :** pour faire tourner des villes entières en 3D dans un moteur de jeu ou un visualiseur lourd, une configuration PC solide est recommandée (processeur moderne type i5/i7 ou Ryzen 5/7, 16 Go de RAM minimum, et une carte graphique dédiée récente pour gérer la géométrie des bâtiments).

# 3. Promenades virtuelles — solutions « clés en main »

Grâce à la convergence entre la cartographie et les moteurs de jeux vidéo (Unreal Engine, Unity), on peut désormais explorer de vraies villes à la première personne, manette en main ou avec un casque de réalité virtuelle. Si on veut explorer une ville immédiatement sans installer de logiciels complexes, plusieurs options existent :

- **PLATEAU VIEW (Japon) :** le visualiseur web officiel du projet PLATEAU (voir section 1) permet de survoler des villes japonaises directement dans le navigateur.
- **Plateformes de réalité virtuelle (VRChat, Cluster) :** c'est le moyen le plus simple de se promener à pied dans une vraie ville modélisée. Des développeurs passionnés ont récupéré les fichiers 3D officiels en Open Data de villes comme **Tokyo (quartiers de Shibuya ou Shinjuku), New York ou Paris**, et les ont importés dans des espaces virtuels. On peut s'y balader avec un avatar, seul ou avec des amis, directement via son PC ou un casque VR.
- **Démos techniques de moteurs de jeu :** la plus célèbre est **The Matrix Awakens** (basée sur Unreal Engine 5). Les développeurs ont pris les données urbanistiques réelles d'une grande métropole américaine pour générer une ville entière. On peut s'y promener à pied, conduire des voitures et modifier l'heure du jour en temps réel avec des graphismes photoréalistes.

# 4. Promenades virtuelles — importer une ville soi-même

Pour explorer la ville avec les commandes d'un jeu vidéo (le « mode Dieu »), on peut charger une ville entière dans un logiciel et la parcourir comme un créateur de jeu vidéo.

## Étape 1 : récupérer les données (Open Data)

La plupart des grands projets mettent leurs fichiers à disposition gratuitement.

- **Au Japon :** le site officiel du projet PLATEAU ou le _G-Spatial Information Center_ permettent de télécharger gratuitement les fichiers de Tokyo et d'autres villes aux formats `.OBJ`, `.FBX` ou `CityGML` (voir section 1).
- **En France :** l'IGN propose les données issues de ses scans LiDAR HD (voir section 1).
- **Partout dans le monde :** OpenStreetMap permet d'exporter les plans de n'importe quel quartier du globe (voir section 2).

## Étape 2 : importer la ville dans un moteur de jeu

Voir la section 2 « Moteurs de jeu » pour le détail des trois voies principales : **Unity** (SDK officiel PLATEAU, le plus accessible), **Unreal Engine** (le plus photoréaliste, via Nanite) et **Blender** (modélisation pure via Blender-OSM).

# 5. Projets de la communauté des passionnés

Au-delà des projets gouvernementaux à coups de millions de dollars, la communauté des passionnés (moddeurs, joueurs, historiens amateurs, passionnés de cartographie) accomplit un travail absolument phénoménal. Libérés des contraintes administratives, ces groupes se concentrent souvent sur deux axes : **le photoréalisme absolu** ou **la reconstruction historique**.

## 5.1. Reconstruction historique (le voyage dans le temps)

La numérisation officielle fige les villes au présent. Les passionnés, eux, utilisent la 3D pour ressusciter le passé.

- **Reconstructions de Paris et autres villes (« Cyber-Anjouan », etc.) :** des collectifs d'historiens et de modélisateurs 3D amateurs se regroupent régulièrement pour reconstruire des pans entiers de villes à des époques clés. On trouve par exemple des projets passionnés qui reconstruisent le **Paris médiéval** ou le **Londres du XIXe siècle** en combinant des plans cadastraux anciens et des moteurs de jeu.
- **Antiquité (Rome, Athènes) :** des groupes de passionnés d'histoire et de graphistes 3D ont créé des répliques entières de la Rome Antique sous Unreal Engine. Certaines de ces simulations permettent de marcher dans le Forum Romain tel qu'il était il y a 2000 ans, avec une précision validée par des archéologues bénévoles.
- **Rome Reborn (la référence sur l'Antiquité) :** développé initialement par des universitaires (UCLA) et enrichi par des infographistes passionnés, ce projet permet d'explorer la Rome Antique de l'an 320 avec une rigueur scientifique absolue. Le projet s'est structuré et distribue désormais ses visites virtuelles interactives via la plateforme Yorescape.
	- [Rome Reborn: Flight over Ancient Rome — Flyover Zone](https://www.flyoverzone.com/rome-reborn-flight-over-rome/)
- **Sketchfab (le hub des modélisateurs indépendants) :** pour voir des reconstitutions précises de bâtiments disparus ou de quartiers historiques entiers (comme le Paris médiéval ou la Venise de la Renaissance), la communauté des passionnés d'histoire utilise massivement Sketchfab pour partager ses modèles 3D interactifs (explorables directement à la souris ou en VR).
	- [Historical Architecture 3D Models — Sketchfab](https://sketchfab.com/3d-models/categories/cultural-heritage-history)

## 5.2. Les simulateurs comme incubateurs de villes gigantesques

La communauté des passionnés de simulation aérienne et routière est probablement la plus active du monde en matière de modélisation urbaine.

- **Sceneries de Microsoft Flight Simulator :** _Microsoft Flight Simulator_ utilise l'IA pour générer la Terre en 3D, mais le résultat au sol est souvent flou ou générique. Des milliers de moddeurs passionnés se réunissent sur des sites comme _Flightsim.to_ pour modéliser bénévolement des villes entières bâtiment par bâtiment, monument par monument (en utilisant la photogrammétrie par drone ou des logiciels d'architecture), afin de rendre les villes ultra-réalistes lorsque l'on passe au-dessus.
	- Section dédiée aux extensions de villes : [Cities Scenery for MSFS — Flightsim.to](https://flightsim.to/scenery/cities/3)
	- Catalogue général des environnements : [Scenery & Landmarks for MSFS — Flightsim.to](https://flightsim.to/scenery)
- **Cartes 1:1 d'Euro Truck Simulator 2 et Assetto Corsa :** des groupes de moddeurs fous furieux recréent des portions géantes de villes réelles à l'échelle exacte (1:1). Par exemple, sur le jeu de course _Assetto Corsa_, l'équipe de passionnés derrière **Shutoko Revival Project** a modélisé l'intégralité du réseau d'autoroutes urbaines de Tokyo (le Shuto Expressway) avec une précision millimétrique, permettant à des milliers de joueurs de s'y promener en voiture la nuit.
	- Serveur de discussion et de distribution : [Shutoko Revival Project sur Discord via Dyno](https://dyno.gg/server/500246817833877505/Shutoko-Revival-Project)

## 5.3. Build The Earth (Minecraft, brique par brique)

C'est probablement le projet de passionnés le plus titanesque de l'histoire de l'humanité.

**Build The Earth (BTE)**, lancé par des joueurs de Minecraft, a pour but de **recréer la Terre entière à l'échelle 1:1 dans Minecraft** (1 bloc = 1 mètre). Le projet est divisé par pays et par villes. Des équipes locales de milliers de constructeurs amateurs nettoient les données cartographiques (pour enlever les bugs d'élévation) et construisent ensuite, à la main, chaque rue, chaque immeuble, chaque détail de leur ville.

Comment l'explorer : on peut télécharger leur lanceur de jeu ou rejoindre leurs serveurs publics pour se promener à pied dans des répliques de Paris, New York, Tokyo ou de petits villages de campagne. Voir la section 6 ci-dessous pour le guide de connexion Minecraft détaillé.

- Plateforme centrale de l'équipe : [The Earth in Minecraft | BuildTheEarth](https://buildtheearth.net/)
- Page d'accueil pour commencer l'exploration ou la création : [Participate | BuildTheEarth](https://buildtheearth.net/join)

## 5.4. Mapper communities et extraction de données Google

Il existe une scène très active de « Data-miners » et de passionnés de géographie qui refusent d'attendre que les institutions publient des fichiers 3D.

- Ils utilisent des scripts open-source (comme _RenderDoc_) pour **extraire la 3D de Google Maps ou Google Earth** d'une ville spécifique.
- Ils nettoient ensuite ces fichiers (souvent lourds et « baveux ») dans Blender, optimisent les textures, et les partagent sur des plateformes comme GitHub ou des serveurs Discord dédiés. Ces projets collaboratifs servent ensuite de base pour créer des jeux vidéo indépendants ou des visites virtuelles interactives.

## 5.5. Comment rejoindre ces initiatives ?

Le point de ralliement de ces passionnés est presque toujours **Discord** et **GitHub**. Des projets comme _Build The Earth_ ou les communautés de modding de simulation ont des processus d'accueil très simples : on peut rejoindre leur serveur en tant que simple « Visiteur » pour explorer leurs villes en direct, ou postuler comme « Builder/Moddeur » pour y ajouter sa propre pierre (ou son propre immeuble).

# 6. Guide Minecraft pour Build The Earth

Pour visiter le projet **Build The Earth (BTE)**, la réponse courte dépend de la façon dont on veut se connecter, car le projet n'est pas un serveur unique mais une fédération d'équipes régionales.

## 6.1. Version recommandée : Minecraft Java Edition (PC)

C'est la version historique et indispensable pour la quasi-totalité du projet. En raison de la taille de la carte (échelle 1:1), les coordonnées géographiques sont trop immenses pour être gérées correctement par la version Bedrock (consoles, mobiles).

- **Quelle version chiffrée ?** Le hub central et la majorité des serveurs régionaux majeurs (BTE USA, BTE Europe, ASEAN, etc.) acceptent les connexions des versions modernes allant de la **1.20 à la 1.21.4**.
	- **JAPAN**: Use the IP **bte-japan.xtremcraft.fr:12013** (v 1.21.10)
	- New York City: nyc.buildtheearth.net
	- **France**: btefrance.fr (v 1.21.10)
	- Italy: mc.bteitalia.it
	- Alps: mc.alps-bte.com
	- More: https://buildtheearth.net/teams
- **Faut-il des mods ?**
	- **Pour visiter simplement :** non, généralement aucun mod n'est nécessaire. On lance le jeu en version « Vanilla » (sans mods), on entre l'adresse IP du serveur, et on peut se promener.
	- **Pour construire :** si on postule pour devenir constructeur, il faut installer le **modpack officiel BTE** (qui inclut des mods essentiels comme _Cubic Chunks_ pour dépasser la limite de hauteur de Minecraft et _TerraPlusPlus_ pour lier la carte au vrai système de projection géographique de la Terre).

## 6.2. Point d'entrée : le hub central

Pour explorer, la méthode la plus simple est de se connecter au serveur principal qui sert d'aiguillage vers les différents pays :

1. Lancer **Minecraft Java** (en version **1.20** ou supérieure).
2. Aller dans _Multijoueur_ → _Ajouter un serveur_.
3. Entrer l'adresse IP : `buildtheearth.net`
4. Une fois dans le lobby (le Hub), une boussole ou des menus textuels permettent de se téléporter directement vers les serveurs des différentes équipes locales (New York, Paris, Tokyo, etc.).

## 6.3. Cas particulier : Minecraft Bedrock Edition (Windows 10/11, consoles, Switch, smartphones)

Sans la version Java, l'accès est beaucoup plus restreint.

- Le serveur principal (`buildtheearth.net`) **ne supporte pas** Bedrock.
- Cependant, certaines équipes régionales ont mis en place des serveurs d'entraînement (appelés « Plot Servers ») ou des serveurs secondaires compatibles avec Bedrock via des passerelles (comme GeyserMC). Pour les trouver, il faut généralement passer par leur serveur Discord officiel afin de récupérer l'IP spécifique et le port de connexion (souvent le port `5000` ou `19132`).

**Conseil :** privilégier une installation propre de **Minecraft Java sur PC (1.20+)**. C'est le seul moyen garanti d'avoir accès aux plus belles reconstructions (comme Times Square ou les centres-villes européens) sans souffrir de bugs d'affichage ou de déconnexions.

# Search for more
- Togoda: https://togoda.com/search?query=Mod%C3%A9lisation%203D%20de%20villes
- Google: https://www.google.com/search?q=Modélisation+3D+de+villes
- Google FR: https://www.google.fr/search?q=Modélisation+3D+de+villes
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Modélisation+3D+de+villes
- Brave: https://search.brave.com/search?q=Modélisation+3D+de+villes
- DuckDuckGo: https://duckduckgo.com/?q=Modélisation+3D+de+villes
- Yandex: https://yandex.com/search/?text=Modélisation+3D+de+villes
- Bing: https://www.bing.com/search?q=Modélisation+3D+de+villes
- Reddit: https://www.reddit.com/search/?q=Modélisation+3D+de+villes
- Quora: https://www.quora.com/search?q=Mod%C3%A9lisation%203D%20de%20villes
- Wikipedia: https://www.wikipedia.org/wiki/Modélisation_3D_de_villes
- Internet Archive: https://archive.org/search?query=Modélisation+3D+de+villes
- Anna's Archive: https://annas-archive.se/search?q=Modélisation+3D+de+villes

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes:
***
Tags:
