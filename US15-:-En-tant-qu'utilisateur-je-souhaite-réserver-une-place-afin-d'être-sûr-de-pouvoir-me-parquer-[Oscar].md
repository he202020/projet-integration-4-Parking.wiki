# Description, intérêt et objectif

Un utilisateur de l'application pourra réserver à l'avance une place de parking afin de la garder libre le temps de son trajet et être sûr de se garer à son endroit souhaité.
Cette fonctionnalité permet aux utilisateurs de pouvoir organiser leur déplacement et être certain de trouver une place libre sans avoir le stress que le parking se remplisse le temps d'arriver.
Pour l'utilisateur, c'est un gain de temps possible certains jours car au lieu de devoir vérifier quel parking est disponible lorsqu'il est proche et se déplacer jusqu'à celui-ci, il pourra directement le faire depuis chez lui.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur clique sur "réserver une place", la place lui est directement attribuée en fonction de sa plaque d'immatriculation.
* La place de parking est retirée des places disponibles dans le parking sélectionné.
* Lors de la réservation de la place, un timing de x minutes se lance pour la réservation de la place. Si à la fin de ce timer, l'utilisateur n'est pas encore arrivé, la place lui est démise.

## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 50 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement

Depuis la liste des parkings, l'utilisateur clique sur un parking, à la description et peut alors cliquer sur réserver. Il aura alors une notification comme quoi sa place de parking est réservée.

## Maquettes

- Page de garde : 

![image](https://user-images.githubusercontent.com/75579209/196884868-459023e3-aa45-4d90-83b6-62795ddbfc99.png)

- Infos parking : 

![image](https://user-images.githubusercontent.com/75579209/196884949-20bae960-0277-4516-bc94-9376ecbed5eb.png)

- Infos réservation : 

![image](https://user-images.githubusercontent.com/75579209/196884794-dfb07e4e-66a3-4a46-9328-9f3d6ada89c0.png)

# Dépendances techniques

## Prérequis

- La liste des parkings doit être créée
- La description des parkings doit être créée
- La liaison frontend base de données doit être créée.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Lecture de la DB pour avoir les places disponibles.
Ecriture sur la DB pour réserver la place et la lier avec la plaque d'immatriculation.

# Découpage en tâches

- Création d'un bouton pour réserver
- Création du backend pour traiter la demande de réservation
- Création du timer
- Liaison du backend et frontend

* Estimation du temps de réalisation : 12h
* Estimation de la complexité : abordable
