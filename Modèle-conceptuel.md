![diagramme_afrique drawio](https://user-images.githubusercontent.com/115358407/213580433-fb92b643-a7ae-4946-a235-32e768771c55.png)


#  Explications du modèle conceptuel

## Introduction
A la base, j'étais parti sur une version plus complexe de ce modèle conceptuel qui comprenait également les occupations et les éventuelles organisations affiliées aux voyages de ces explorateurs. 

Cependant, je l'ai passablement simplifié afin de disposer d'une base de donnée plus pratique à utiliser (et également car la collecte d'informations à la main, même pour une dizaine de lignes, a pris passablement de temps). 

## Person, Birth et Death

Voilà donc ce nouveau diagramme. On peut y remarquer au centre, une classe "personne" qui va servir à donner des informations de base sur les explorateurs étudiés. "Birth" et "Death" sont deux autres classes reliées à "person", ce qui permet à mon modèle de disposer des années de naissances et de décès, qu'on pourra à la fois lier à la personne étudiée mais également à des lieux géographiques. 

## Geographical place

En effet, la classe "Geographical place", liée à "Death" et "Birth" permet de localiser ces événements temporels. Cette classe-ci est également liée à la classe "pursuit", très importante au sein du modèle conceptuel (puis de la base de données). 

## Pursuit

La classe "Pursuit", est reliée à "Person", "Geographical place" et "Exploration period". Cette classe-ci va servir à localiser temporellement et spatialement, toutes les étapes des différents voyages d'exploration menés par les explorateurs étudiés dans le cadre de ce travail. Le lien avec la classe "Person" permet de définir quelle  personne a effectué cette action et le lien avec "geographical place" permet de déterminer où cela a eu lieu. 

## Exploration period

Il reste la classe "Exploration period". Dans mon ébauche de base de données, cette classe n'a pas été très utile, car je me suis limité à la description d'un voyage par explorateur. Mais dans le cas d'un travail complet, la classe "exploration period" permettrait de séparer les différents déplacements des explorateurs en voyages bien distincts. Et on pourrait ensuite également retrouver quelles "pursuit" ont eu lieu lors de quel période d'exploration. 

## Conclusion

Ce modèle réduit et très simple nous permet déjà par exemple de déterminer quels explorateurs sont passés dans un certain pays à une certaine période (voir vue sur le Mali) et ce qu'ils y ont fait. On pourra donc avoir un aperçu temporel et spatial des différents voyages effectués par ces explorateurs. On pourra également essayer d'interpréter si la nationalité et le pays d'origine des explorateurs a une certaine influence sur les zones géographiques qu'ils explorent. 
