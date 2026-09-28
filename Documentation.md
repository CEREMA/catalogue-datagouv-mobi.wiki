L'objectif de ce projet est de cataloguer les données de mobilité open data.
L'objectif final est d'alimenter un portail sur les données pour l'analyse des mobilités, qui pourrait être hébergé sur ecologie.data.gouv.fr

### en entrée:
- catalogue des datasets de data.gouv.fr : https://www.data.gouv.fr/datasets/catalogue-des-donnees-de-data-gouv-fr 
- liste des types de données (ou "sous-thèmes") utiles dans le domaine des études de mobilité : https://github.com/CEREMA/catalogue-datagouv-mobi/blob/main/ressources/types_donnees_mobi.csv 

**1) sélection de mots-clés pertinents pour chaque sous-thème**
La sélection est produite par un LLM à partir d'un prompt et relue.
Il est apparu qu'il y avait 2 types de mots-clés : 
- des mots-clés (termes ou expressions) "discriminants", càd que leur présence dans un dataset (dans le titre, les tags ou la description) garantit que
- des mots-clés contextuels, dont la présence doit être associée avec d'autres mots-clés pour garantir que le dataset est bien relatif au sous-thème
La sélection est donc un tableau qui complète le tableau des types de données par des colonnes mots-clés discriminants, contextuels et termes associés.
Ce tableau est en entrée du traitement suivant.

**2) création de listes de datasets correspondant aux mots-clés thématiques**
à partir de la liste datasets (non archivés) de data.gouv.fr et du tableau des mots-clés (discriminants et contextuels), le 2ème traitement produit un tableau pour chaque sous-thème, comprenant les datasets trouvés en faisant une requête sur les mots-clés thématiques.

## Prochaines étapes : 
- ce travail d'inscrit dans un projet avec le cahier des [charges suivant](spec)
- chaque tableau des datasets thématiques doit être relu ; pour cela une colonne de validation est ajoutée, avec un commentaire ; éventuellement la relecture permet de compléter les mots-clés pertinents pour le sous-thème puis de rejouer la requête.
- tous les tableaux ne sont pas pertinents : 
   - les sous-thèmes prioritaires sont ceux pour lesquels il est pertinent de , les types de
   - certains sous-thèmes (et donc types de données) sont déjà traités par transport.data.gouv. Dans un futur portail des données de mobilité, il suffira de faire un lien vers les datasets qualifiés par transport data gouv. La liste des datasets identifiés par nos mots-clés permet éventuellement de tester la pertinence de nos requêtes, et peut être ponctuellement d'identifier des datasets qui ne sont pas encore traités par transport.data.gouv.fr
   - certains sous-thèmes donnent peu de résultats et ne doivent pas faire l'objet d'une collection, pour l'instant 
   - il faut sans doute revoir la liste des types de données, cf. [ce tableau Grist](https://grist.numerique.gouv.fr/o/docs/tSEqeqXSZaRw/donnees-et-mobilite/p/9)

- on pourra avec la même méthode identifier les réutilisations, API, organisations correspondant à rattacher à chaque sous-thème et publier le résultat sous forme de tableaux Grist
