# Description, intérêt et objectif

Un utilisateur de l'application pourra voir l'adresse des parkings disponibles via le service sur son téléphone. Il aura alors une adresse complète : 
	* Entreprise propriétaire
	* Rue/Avenue/Place
	* Numéro
	* Ville et code postal
Cette fonctionnalité lui permet de préparer son déplacement à l'avance et savoir la distance du parking par rapport à son entreprise.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Les parkings sont correctement affichés dans l'application
* Lorsque l'utilisateur clique sur un parking, l'adresse de celui-ci est affichée en dessous.
* L'adresse est affichée aux normes postales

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

Dans la liste des parkings disponibles via l'application, l'utilisateur pourra cliquer sur un des parkings afin d'afficher directement l'adresse et les informations complémentaires du parking sélectionné.

## Maquettes

* Affichage des parkings  
![image](https://user-images.githubusercontent.com/75579209/193518365-0a94bd22-12d3-4aca-8323-06cff6a05f30.png)  

* Affichage de l'adresse du parking  
![image](https://user-images.githubusercontent.com/75579209/193518217-78c93287-13c3-4512-9332-7f5485f383aa.png)

# Dépendances techniques

## Prérequis

* La liste des parkings doit être accessible

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La DB sera lue pour pouvoir afficher les adresses des parkings.

# Découpage en tâches

- Dans la db, ajouter un champ d'adresse de parking
- Créer le frontend pour afficher les adresses
- Faire le backend et lier 

* Estimation du temps de réalisation : 
* Estimation de la complexité :