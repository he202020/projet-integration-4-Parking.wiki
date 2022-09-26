# Description du projet

Ce projet vise à développer une application pour téléphone qui indique à son utilisateur les places de parking libres les plus proches. Les utilisateurs de l'application auront une liste de parkings proches de lui avec la distance en voiture indiquée. En plus de cela, un code couleur sera proposé afin de voir la tendance d'utilisation du parking en temps réel. 

Pour des soucis de simplicité et de réalisme financier, le système de comptage des voitures se fera à l'entrée des parkings, un mécanisme sera installé et comptera les voitures qui sont passées dans un sens et celles passées dans un autre sens. 
Dans le cadre de ce prototype nous allons nous limiter à un certain nombre de parking dans Louvain-la-Neuve car l'implémentation nécessite une infrastructure sur les parkings et c'est pourquoi nous nous limiterons dans un premier temps à un seul, voir deux parkings.
Certains parkings UCLouvain de Louvain la neuve offrent un environnement favorable à cette implémentation. Ils ont souvent un nombre fini d'entrées et sorties, ont des périodes de grandes affluences et sont souvent remplis. De plus, les utilisateurs ont souvent besoin d'une place de parking assez rapidement et proche d'un endroit précis.

# Schéma
![projet intgration maquette](https://user-images.githubusercontent.com/99193770/192212757-23765af9-5c95-4127-9cc9-43f9ddba4549.PNG)



# Objectifs et valeur ajoutée : 
## Objectifs : 

L'objectif principal de cette application mobile est de facilité l'accès aux parkings disponibles sur le site de Louvain la neuve. L'application affichera les parkings proches de la position de l'utilisateur ainsi que leur disponibilité. Il pourra alors choisir le parking qui lui conviendra le mieux et aura un parcours gps le dirigeant vers celui-ci.

Cela permettra de diminuer le temps de recherche des utilisateurs d'une place de parking ainsi que les différents trajets pour trouver une place.

## Valeur ajoutée : 

Pour un utilisateur de l'application, l'application offrira un gain de temps qui est souvent perdu pendant la recherche d'une place de parking. Il économisera de précieuses minutes, de l'essence  et réduira le stress de trouver une place.

# Liste des contraintes (techniques, financières, technologiques, utilisateurs, …)

## Techniques

Les voitures doivent être comptées d'une manière ou une autre, nous avons donc choisi de le faire avec un système extérieur implémenté à l'entrée des parkings. Ceci permet de ne pas dépendre de la localisation des utilisateurs mais oblige à avoir un nombre fixe d'entrées et sorties et donc ne pourrait pas marcher sur des places de parking le long des routes.

## Financières

Il faut se procurer un système de comptage de voitures, ceci est un investissement, c'est pourquoi nous avons décidé de commencer avec un prototype et test de l'application sur un seul parking avec un nombre d'entrées fini.

Nous avons choisi le parking situé en face du bâtiment de l'école, il n'a qu'une seule entrée et sortie.

## Technologiques

## Utilisateurs 

Il n'y aurait pas de grandes contraintes pour les utilisateurs, ils devront bénéficier d'un smartphone avec un système de localisation afin de bénéficier des distances des différents parkings. De plus, l'application sera seulement utile aux utilisateurs possédant une voiture.

