# Catalogue des informations

Dans cette partie du dossier, j'explicite comment j'ai interprété les informations extraites et utilisées lors de la production de données. Les titres correspondent aux termes qui sont utilisées pour nommer les tables de la base de données. Après les avoir explicités, je donne également une définition des différentes instances de la table. 

# Person
- Cette notion de "person" regroupe les êtres humains regroupés dans les sources utilisées sous le "terme parapluie" d'explorateur de l'Afrique. 
Le terme explorateur est défini comme tel par le dictionnaire Larousse: 

   *Personne qui fait un voyage de découverte dans un pays lointain, une région inconnue.* 

Cette définition reste assez vague et en réalité le terme d'explorateur est très ambigu. C'est souvent une condition temporaire des "person" citées dans cette recherche, qui effectuent avant, pendant ou après leurs explorations, d'autres activités par exemple militaire, politique ou autres (d'ailleurs cela a passablement complexifié l'extraction de données depuis DbPedia). Etudier les autres activités de ces explorateurs serait intéressant, mais je n'ai pas souhaité ajouter cette recherche à mon travail. Ces personnes seront donc étudiées uniquement au moment où elles effectuent des explorations sur le continent africain. 

- **Name** : Forme de langage qui désigne les "person" étudiées. Tout en étant conscient que les personnes étudiées peuvent avoir plusieurs noms, où le changer au cours de leur vie, j'ai décidé de me limiter à un seul nom dans le cadre de ce travail. J'ai repris celui que les sources indiquait en tant que titre d'article. J'ai également regroupé sous le terme "name" le nom + le prénom de la personne. 

- **Gender** : Information relative au genre de la personne, dans le cadre de ce travail, il peut être Masculin (M) ou Féminin (F). 

- **Native country** : Information qui désigne le pays d'origine de la personne. Dans le cadre de ce travail, j'ai simplifié cette notion en faisant le choix de limiter l'information à un seul pays (peu problématique car les "doubles nationalités" sont moins fréquentes par le passé). 


# Birth
- Information qui correspond à l'évènement temporel constitué par la naissance de la "person" étudiée. 
- **Year** : Information qui désigne l'année lors de laquelle s'est produite cette naissance (je me suis limité à l'année car + de précision m'aurait semblé superflu par rapport à mes questionnements). 

# Death
- Information qui correspond à l'évènement temporel constitué par la mort de la "person" étudiée. 
- **Year** : Information qui désigne l'année lors de laquelle s'est produite cette mort (je me suis limité à l'année car + de précision m'aurait semblé superflu par rapport à mes questionnements). 

# Geographical place
-Cette information désigne une portion limitée de l'espace (mise en lien dans la base de données avec des actions, personnes, etc). 

- **Name** : Information qui désigne le terme par lequel cet espace est désigné. Là aussi, les noms peuvent être multiples et pourtant je n'en présente qu'un seul pour la clarté du dossier (le plus commun, selon notre vision européano-centrée de la géographie africaine). Plutôt que de créer une catégorie "type" (ce que je ferais certainement dans un dossier plus complet), j'indique directement dans le nom s'il s'agit d'un lac, d'un désert (sans spécification une ville ou un village). 

- **Country** : Information qui désigne le pays dans lequel se trouve la "geographical place". IMPORTANT : dans le cadre de ce travail, j'ai indiqué le pays selon les frontières actuelles, mais dans le cadre d'une recherche élargie, il faudrait déterminer le pays ou l'entité territoriale qui comprenait le lieu à l'époque concernée. 

- **Continent** : Information qui désigne le continent dans lequel se trouve le lieu géographique. Encore une fois, cela concerne les considérations géographiques contemporaines. 

- **Region** : Information qui désigne la région dans lequel se trouve le lieu géographique. Région est un terme très vague. Dans le cadre de ce dossier, l'information région me sert surtout à déterminer dans quelle "grande partie" de l'Afrique a eu lieu chaque expédition. En faisant des recherches, je suis tombé sur [cette catégorisation régionale](https://fr.m.wikipedia.org/wiki/Fichier:R%C3%A9gions_d%27Afrique.svg) qui sépare l'Afrique en 4 régions que j'ai conservées pour compléter mes données. Afrique septentrionale, Afrique occidentale, Afrique orientale, Afrique australe. 

# Exploration period 
- Cette information n'est pas la plus pertinente dans le cadre de mon travail car je n'ai pas eu le temps de récolter assez de données. Dans une base de données bien remplie, la "période d'exploration" désignerait un voyage en particulier effectué par un explorateur. (Pour les étudier séparément s'il y en a plusieurs). Pour que ce soit efficace, il faudrait éplucher la biographie et les récits d'aventures des aventuriers pour être capable de bien séparer les différents voyages d'explorations. Les sources consultées pour effectuer le présent travail n'étaient de loin pas suffisantes pour clairement différencier les voyages, les résultats ne seront donc pas très précis. (Mais ils pourraient l'être dans un travail plus détaillé).

- **Name** : Nom donné à la période d'exploration. Dans ce travail, donné subjectivement par moi-même. 

- **Definition** :  Information qui permet de décrire sommairement sous forme de texte en quoi consiste ce voyage. 

# Pursuit 
- Cette information est celle qui lie différentes tables de la base de données entre elle (en mettant en relation, personne, voyage d'exploration, et lieu géographique), tout en leur donnant une temporalité. En effet, la "pursuit" désigne un événement temporaire, faisant lui-même parti d'un des voyages d'exploration effectué par l'explorateur étudié. Ainsi, on peut décomposer chacun des voyages effectué en étapes auxquelles on peut attribuer associer de multiples informations. 

- **label** : cette information consiste en quelques mots qui peuvent permettre d'identifier rapidement l'évènement décrit par "pursuit". 

- **definition** : Cette information permet de décrire l'évènement de la "pursuit". 

- **begin_date** : Cette information définit le moment où débute l'évènement, sous forme de date signifiée en format YYYY-MM-DD. (Complète ou partielle)

- **end_date** : Cette information définit le moment où se termine l'évènement, sous forme de date signifiée en format YYYY-MM-DD. (Complète ou partielle)