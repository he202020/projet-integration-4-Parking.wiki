# Project Overview

## Definition du projet

- [ ]  Technologies front-end  
    - [ ] Analyse des besoins    
    - [ ] Comparaison des alternative (language)
- [ ]  Technologies back-end  
    - [ ] Analyse des besoins
    - [ ] Comparaison des alternative (language)
- [x]  Ecrire une description du projet
- [ ]  Trouvez le client
- [x] Trouvez des solutions existantes similaire et analyse
- [ ] Cahier des charges
    - [ ] 


## Plannification du projet

- [ ]  Breakdown du projet en US et taches techniques
- [ ] Definir la methodologie de travail
    - [ ] Frequence et heures de reunions
    - [ ] Attribution des secretaires de chaques meeting
    - [ ] Attribution des responsables meeting
- [ ]  Definir les deadlines pour chaques taches / US
- [ ]  Definir le temps necessaire des US
- [ ]  Definir le temps necessaire des taches
- [ ]  Determiner la convention de code
- [ ]  Determiner les resources requise, formations, videos utiles ... Et le mettre a disposition sur Discord

## Implementing the Project Plan

- [ ]  Control the work in progress by monitoring and reviewing performance (*Milestone Chart*)
- [ ]  Provide feedback
- [ ]  Negotiate materials, supplies, and services
- [ ]  Resolve differences and changes

## Completing the Project

- [ ]  Check that the quality specifications of the project were met
- [ ]  Evaluation review

# Description du projet

## Sujet

Notre projet consiste à développer une application qui servira à trouver le parking libre le plus proche. Nous produirons conjointement à l’application, un appareil électronique couplé à une caméra pour identifier le véhicule entrant/sortant ainsi que compter le nombre de places restantes dans le parking.

Une fois lancée, l’application nous affiche (en tant qu’utilisateur) les différents parkings partenaires qui sont proches de notre localisation. Nous serons également informés pour chaque parking : de la distance entre nous et le parking mentionné, du nombre de places restantes et de la période d’affluence (cfr Maquette).

## Problématique

Nous avions d’abord pensé à développer cette application pour aider les étudiants de Louvain-la-Neuve à perdre moins de temps à la recherche d’un parking libre. Après nous être renseigné sur le sujet, nous sommes tombés sur le plan régional de mobilité « Good Move » qui a été adopté en Région Bruxelles-Capitale. Ce plan est une initiative du gouvernement bruxellois pour fluidifier la circulation et rendre plus efficace les réseaux de transports en commun.

Nous souhaitons apporter notre aide à ce plan en répondant à un des besoins concernant le problème du stationnement : « une voirie trop encombrée ».
C’est donc dans cette optique que nous souhaitons utiliser des parkings privés partiellement inoccupés pour désengorger la voirie au profit d’autres modes de transport. Nous proposons donc à des privés de gérer leur politique de stationnement pour tendre vers une utilisation plus responsable de leurs parkings. 

Nous choisissons aussi d’opérer sur les parkings privés qui ont une unique entrée/sortie par soucis de moyens techniques et financiers. Le parking derrière l'Ephec offre un environnement favorable à l'implémentation de notre prototype.

## Avantages

Nous sommes conscients que l’idée en elle-même n’est pas novatrice. Nous proposons cependant une solution plus complète que nos "concurrents" : 

### Polly

Polly est une application qui aide à trouver des places de parkings libres autour de soi. L’application va définir un itinéraire avec des probabilités de trouver un emplacement libre autour de l’adresse entrée. 
Le problème est que justement ce ne sont que des probabilités de trouver de la place donc ce n’est pas précis. 
De plus l’application n’est fonctionnelle que dans certaines zones car l’entreprise ne collecte des données que dans certaines villes.

_**Vise plutôt les particuliers**_

### Parking souterrain

A l’entrée des parkings de certains parkings souterrains il y a des panneaux digitaux qui indiquent si le parking est libre et affiche combien il reste de place. Il n’y a pas d’application mobile mais c’est sur place qu’on trouve l’information. Il y a un capteur par emplacement de parking donc c’est une façon très précise de savoir combien de place il reste.
 
_**Seulement cela demande une très grosse infrastructure et ce sont souvent des parkings payants.**_
_**On sait combien de places il y a,  mais on ne sait pas où elles se trouvent précisément.**_

### Parkki

Entreprise qui met en place plusieurs types de services liés au comptage de parking. Vise plutôt les entreprises ou institutions urbaines. C’est un service payant avec plusieurs types de services et différents types de comptage.
Il y a une application web et mobile qui permet de gérer et de personnaliser les services proposés.

_**C’est clairement une des solutions les plus abouties sur le marché mais il faut en payer le prix car c’est assez perfectionné.**_



# Maquette
![projet intgration maquette](https://user-images.githubusercontent.com/99193770/192212757-23765af9-5c95-4127-9cc9-43f9ddba4549.PNG)



# Objectifs et valeur ajoutée :
## Objectifs : 

L'objectif principal de cette application mobile est de faciliter l'accès aux parkings disponibles sur le site de Louvain la neuve dans un premier temps. L'application affichera les parkings proches de la position de l'utilisateur ainsi que leur disponibilité. Il pourra alors choisir le parking qui lui conviendra le mieux et aura un parcours gps le dirigeant vers celui-ci.

Cela permettra de diminuer le temps de recherche des utilisateurs d'une place de parking ainsi que les différents trajets pour trouver une place.

## Valeur ajoutée : 

Pour l'utilisateur de l'application, cela lui offrira un gain de temps évitant ainsi le temps perdu pour la recherche d'une place de parking. Il économisera de précieuses minutes, de l'essence  et réduira le stress de trouver une place.

Pour l'entreprise, c'est l'occasion d'adopter une démarche RSE qui profitera au développement des réseaux de transport en commun dans les villes. On leur évite également de se préoccuper de leur politique de stationnement et on leur fournit une "sécurité" à l'entrée du parking.

# Liste des contraintes (techniques, financières, technologiques, utilisateurs, …)

## Techniques

Les voitures doivent être comptées d'une manière ou une autre, nous avons donc choisi de le faire avec un système extérieur implémenté à l'entrée des parkings. Ceci permet de ne pas dépendre de la localisation des utilisateurs mais oblige à avoir un nombre fixe d'entrées et sorties et donc ne pourrait pas marcher sur des places de parking le long des routes.

## Financières

Il faut se procurer un système de comptage de voitures, ceci est un investissement, c'est pourquoi nous avons décidé de commencer avec un prototype et test de l'application sur un seul parking avec un nombre d'entrées fini.

Nous avons choisi le parking situé en face du bâtiment de l'école, il n'a qu'une seule entrée et sortie.

## Technologiques

## Utilisateurs 

Il n'y aurait pas de grandes contraintes pour les utilisateurs, ils devront bénéficier d'un smartphone avec un système de localisation afin de bénéficier des distances des différents parkings. De plus, l'application sera seulement utile aux utilisateurs possédant une voiture.

## Bibliographie

* https://bx1.be/categories/news/une-premiere-a-bruxelles-une-entreprise-publique-partage-son-parking-avec-les-riverains/ 

Résumé : partenariat entre 3 entités (VGC, parking.brussels, BePark) pour mettre à dispositions des riverains les places du parking d’un campus universitaire. Tout le monde peut s’y parquer moyennant un abonnement de 60 euros par mois. 
On y parle aussi de « Good Move » qui est un plan régional de mobilité pour la Région de Bruxelles-Capitale. Un des plans d’action de « Good Move » vise à désengorger les voiries pour permettre aux autres modes de transports de se développer dans la Région Bruxelles-Capitale.

* Informations sur « Good Move » : https://mobilite-mobiliteit.brussels/fr/good-move/les-declinaisons-good-move,  https://mobilite-mobiliteit.brussels/fr/good-move 

* https://blog.izix.eu/fr/pourquoi-mettre-une-politique-de-stationnement-en-place-dans-votre-entreprise 

Résumé : On y décrit ce qu’est une « politique de stationnement » et en quoi celle-ci permet d’adopter une démarche RSE.

* https://mobilite-mobiliteit.brussels/sites/default/files/gm_q7_stationnement_fr_v4.pdf 

Résumé : Ce document détail l’utilisation des places de parkings en région Bruxelles-capitale. 
