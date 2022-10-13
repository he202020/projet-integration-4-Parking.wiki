# Description, intérêt et objectif

Un utilisateur de l'application pourra réserver à l'avance une place de parking afin de la garder libre le temps de son trajet et être sûr de se garer à son endroit souhaité.
Cette fonctionnalité permet aux utilisateurs de pouvoir organiser leur déplacement et être certain de trouver une place libre sans avoir le stress que le parking se remplisse le temps d'arriver.
Pour l'utilisateur, c'est un gain de temps possible certains jours car au lieu de devoir vérifier quel parking est disponible lorsqu'il est proche et se déplacer jusqu'à celui-ci, il pourra directement le faire depuis chez lui.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur clique sur "reserver une place", la place lui est directement attribuée en fonction de sa plaque d'immatriculation.
* Si l'utilisateur ne se présente pas avec sa voiture après un temps x, la place lui est désatribuée.

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement

Depuis la liste des parkings, l'utilisateur clique sur un parking, à la description et peut alors cliquer sur réserver. Il aura alors une notification comme quoi sa place de parking est réservée.

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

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
- Création d'un décompte afin de lancer le temps de réservation.

* Estimation du temps de réalisation : 
* Estimation de la complexité :


Proposition : En tant qu'utilisateur, je souhaite ajouter du temps avant la fin de la réservation de ma place afin d'être sur de l'avoir si j'ai du retard.