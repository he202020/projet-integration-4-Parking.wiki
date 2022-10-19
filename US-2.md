En tant qu’utilisateur, je souhaite voir la distance qui me sépare d’un parking afin de faire mon choix et afin de connaître mon heure d'arrivée
 
# Description, intérêt et objectif
 
Cette fonctionnalité permet de voir les parkings les plus proches et d’afficher la distance à laquelle l’utilisateur se trouve par rapport à ces derniers. En cliquant sur un des parkings disponibles autour de soi on peut directement avoir l’itinéraire pour y arriver.
 
L’objectif est qu’on puisse, en fonction de sa géolocalisation, trouver les parkings les moins loin de soi et pouvoir rapidement calculer l’itinéraire pour arriver à ceux-ci. L’intérêt est aussi de savoir combien de temps de route il y a jusqu’au parking.
 
# Critères d'acceptation
 
L’application a accès à la géolocalisation de l’appareil
Les noms des différents parking sont affichés
La distance entre la position actuelle de l’utilisateur et les parkings est affiché
Cliquer sur un nom de parking ouvre un itinéraire jusqu’à celui-ci
 
## Validations fonctionnelles spécifiques à la US
 
Lorsque l’utilisateur ouvre l’application :
La liste des parkings autour de lui est affichée avec la distance et le temps pour arriver à ceux-ci
Si sa localisation n’est pas activée, un pop l’invite à activer celle-ci sans quoi l’application ne peut être utilisée
Si il n’y a aucun parking dans les 5 kilomètres à la ronde, un message indique qu’il n’y a aucun parking proche
Lorsque l’utilisateur clique sur un des parking affichés, un itinéraire s’ouvre dans l’application de carte par défaut de l’appareil utilisé.
 
## Validations génériques
 
* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
 
# Apparence / Layout

![iPhone 8 - 1](https://user-images.githubusercontent.com/94972132/196721423-de2d8808-0ea8-4728-bea2-f9c950dbefef.png)
 
## Emplacement
 
Cette fonctionnalité est visible sur l’écran principal de l’application c'est-à-dire la fenêtre quand ouvre l’application.
 
## Maquettes
 
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]
 
# Dépendances techniques
 
## Prérequis
 
La base de donnée avec les parkings doit être mise en place
L’application doit pouvoir localisé de manière simple l’utilisateur avec la géolocalisation de l’appareil
 
## Utilisation de l'API
 
* GET localisation
* POST localisation
* GET parkings
* POST parkings/:id/itinerary
 
## Librairies
 
### API Google maps
* Distance Matrix API
* Geolocation API
 
## Impact sur la DB
 
Cette fonctionnalité utilise la DB en lecture uniquement.
 
# Découpage en tâches
 
Récupérer la localisation de l’appareil
Récupérer les parkings autour de l’appareil
Afficher les parkings ainsi récupéré
Calculer la distance entre la position de l’appareil mobile et un parking
Récupérer la localisation de l’appareil
Récupérer la localisation d’un parking
Calculer la distance entre les 2 localisations
Afficher l’information à côté du nom du parking
Pouvoir lancer un itinéraire pour arriver au parking sur lequel on vient de cliquer
 
* Estimation du temps de réalisation : 20 à 30 heures
* Estimation de la complexité : moyennement complexe à assez complexe
 

