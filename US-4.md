En tant qu'utilisateur, je souhaite avoir une liste des parkings afin de savoir ceux qui ont au moins une place de libre et ceux qui sont complets
 
# Description, intérêt et objectif
 
Cette fonctionnalité permet de voir les parkings avec des places libres ou non. En cliquant sur un des parkings disponibles autour de soi on peut directement avoir l’itinéraire pour y arriver.
 
L’objectif est qu’on puisse trouver les parkings avec de la place et pouvoir rapidement calculer l’itinéraire pour arriver à ceux-ci. L’intérêt est ici de ne pas perdre son temps à chercher dans plusieurs parkings différents mais d'aller directement dans ceux qui ont des emplacements libres.
 
# Critères d'acceptation
 
L’application a accès à la géolocalisation de l’appareil
Les noms des différents parking sont affichés
Le nombre de place libre est affiché à côté des noms des parkings
Cliquer sur un nom de parking ouvre un itinéraire jusqu’à celui-ci
 
## Validations fonctionnelles spécifiques à la US
 
Lorsque l’utilisateur ouvre l’application :
La liste des parkings autour de lui est affichée avec les disponibilités de chaque parking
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
 
## Emplacement
 
Cette fonctionnalité est visible sur l’écran principal de l’application c'est-à-dire la fenêtre quand ouvre l’application.
 
## Maquettes
 
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]
 
# Dépendances techniques
 
## Prérequis
 
La base de donnée avec les parkings doit être mise en place
L’application doit pouvoir localisé de manière simple l’utilisateur avec la géolocalisation de l’appareil
 
## Utilisation de l'API
 
GET localisation
GET parkings
POST parking/disponibility
 
## Librairies
 
[Librairies nécessaires pour l'implémentation de la US]
 
## Impact sur la DB
 
[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]
 
Cette fonctionnalité utilise la DB en lecture uniquement.
 
# Découpage en tâches
 
Récupérer la localisation de l’appareil
Récupérer les parkings autour de l’appareil
Afficher les parkings ainsi récupéré
Récupérer les disponibilités des parkings dans la DB
Pouvoir lancer un itinéraire pour arriver au parking sur lequel on vient de cliquer
 
* Estimation du temps de réalisation : 10 à 20 heures
* Estimation de la complexité : moyennement complexe
 


