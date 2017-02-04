# API Caviste

L'application "Caviste" est un web service qui permet à un utilisateur d'accéder et de gérer son cellier en ligne.
Elle permet d'ajouter, modifier ou effacer un vin du cellier. Un moteur de recherche permet une recherche rapide dans le cellier de l'utilisateur.

[Installation](Installation)


## Fonctionnalités

### Formulaire de recherche
Le formulaire de recherche permet de récupérer et afficher une liste de vins à partir d'un terme pour peu qu'il existe une correspondance entre le terme et le nom du vin.

### Formulaire d'édition 
Le formulaire principal de la page à plusieurs fonction: 
* La consultation des données d'un vin .
* La création et l'ajout d'un nouveau vin au cellier.
* La modification d'un vin.

### Actions possibles 
Listes des actions de l'interface: 
* Champ de recherche et bouton "Search": Lance une recherche de vins sur un terme.
* Champs du formulaire d'édition du vin: Affiche les données d'un vin ou les récupère pour l'ajouter/ le mettre à jour.
* Bouton _save_: valide le formulaire et sauvegarde / modifie le vin affiché.
* Bouton _delete_: Efface le vin sélectionné.
* Bouton : Vide le formulaire d'édition.

## Développement

### Structure des fichiers
L'API est développé à partir de seulement 3 fichiers:
* Le squelette de la page au format HTLM
* Un feuille de style CSSs
* Un fichier Javascript contenant les fonctionnalités

### Technologies
Les fonctionnalité sont développées en JavaScript.
Les ressources extérieures sont récupérées via des requêtes AJAX.

## Dépendances
L'API est un 



