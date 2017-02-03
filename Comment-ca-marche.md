#Comment ça marche

Chaque batch est découpé en deux partie :100: 
 
1. La "Batch Activty" qui s'occupe de sélectionner les données à traiter.
2. La "Batch Session" qui fait le traitement des données 1 à 1

Pour un batch on a qu'une seul Batch Activity pour N Batch Session. La Batch Activity va répartir les données dans chaque Batch Session pour permettre le traitement des données en parallèle (attention a la concurrence des donnée). 
