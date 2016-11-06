# Français
(english version comming soon, if a people would like translate the french version)

##Principe

Les batchs sont fait pour faire du traitement de données de masse de façon automatique.

##[[Comment ça marche|comment-ca-marche]]

##Structure

```

|-- batchs
    |-- BA_XXX.ts
    |-- BA_YYY.ts
    |-- BS_XXX.ts
    |-- BS_YYY.ts
|-- chainBatch
    |-- batch1.ts
    |-- batch1.json

```

Le nom des classes des Batch Activity et des Batch Session doivent être similaire au nom de leurs fichiers

##Type de Batch Activty

1. [[BatchActivity|BatchActivity]]
2. [[BatchActivityCursor|BatchActivityCursor]]
3. [[BatchActivityCursorCluster|BatchActivityCursorCluster]]

##[[BatchSession|BatchSession]]

##[[Enchaînement de Batch|Enchaînement de Batch]]