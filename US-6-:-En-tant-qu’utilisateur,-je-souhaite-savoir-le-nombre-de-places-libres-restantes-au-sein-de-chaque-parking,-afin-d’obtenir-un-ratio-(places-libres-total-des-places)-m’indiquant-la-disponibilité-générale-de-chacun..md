## Description de l'utilisateur :

Les utilisateurs de l'application sont des employés des entreprises partenaires qui souhaite avoir accès à une application pour trouver une place de parking proche de leur destination/localisation actuelle.

## Description, intérêts et objectifs :

Lorsque l'utilisateur se rendra sur la page principale de l'application, il aura droit à une liste des parkings proches. Chaque parking aura à côté de son nom, un quota des places disponibles sur le total existant.

Chaque entreprise peut avoir un/plusieurs parkings qui ont chacun un nombre défini de places. L'utilisateur se tiendra de ce fait informer du nombres de places qui sont déjà prises sur le nombre total de place que compte chaque parking (individuellement).

_Exemple : l'EPHEC à 1 parking qui compte 55 places, dont 30 sont déjà prises. On se retrouve donc avec un ratio : 30/55._

Cette fonctionnalité sera mise en place de la manière suivante :

Notre boîtier (qui comprendra un raspberry pi, une caméra et 2 capteurs infrarouge) enverra un signal qui sera interprété de différentes manières.

* Si le capteur 1 détecte un mouvement avant le capteur 2 et que les 2 restent allumé pendant un cours laps de temps, cela veut dire qu'une voiture rentre dans le parking (on incrémente). 

* Si le capteur 2 détecte un mouvement avant le capteur 1 et que les 2 restent allumé pendant un cours laps de temps, cela veut dire qu'une voiture sort du parking (on decrémente).

* Si le capteur 1/2 s'allume seul pendant un cours instant, on considère que ce n'est pas une voiture (on ne fait rien).

Cette incrémentation/décrémentation se fait dans la table "parking" de notre base de donnée. Une méthode est ensuite appelée depuis l'API pour récupérer le quota et l'envoyer sur la page "liste des parkings".

### Valeur de la User Story

Cette fonctionnalité permettra à l'utilisateur d'estimer quels sont ses chances de trouver une place en arrivant.
Notre application sert avant tout à ce que nos clients repèrent les parkings libres les plus proches. C'est une des fonctions clé de notre application. Son importance est assez haute : **9/10**.

## Critères d'acceptation

### Validation

* Les 2 capteurs fonctionnent et sont alimenté par le raspberry pi

### Scénarios

1. Le capteur 1 détecte un mouvement avant le capteur 2 et que les 2 restent allumé pendant un cours laps de temps, le quota s'est incrémenté de 1.
2. Le capteur 2 détecte un mouvement avant le capteur 1 et que les 2 restent allumé pendant un cours laps de temps, le quota s'est décrémenté de 1.
3. Le capteur 1/2 s'allume seul pendant un cours instant (une personne est passée devant), il n'y a aucun changement au niveau du quota.

### MAQUETTE D’ECRAN
![image](https://user-images.githubusercontent.com/82592862/196690167-cfef0ae4-64c8-41fd-a3d0-8dd3a9a9b4f3.png)

### ACCEPTANCE
* L’utilisateur accède à l’application.
* Il visionne la liste des parkings.
* Il visualise le nombre de places libres de chaque parking.
* Il visualise le pourcentage de places libres de chaque parking.

### TACHES TECHNIQUES
* Créer une colonne à côté de chaque parking qui affiche le nombre de places libres restantes.
* Créer une colonne à côté de chaque parking qui affiche le ratio {places libres/total des places} en pourcents.
