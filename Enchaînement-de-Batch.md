#Enchaînement de Batch

Le système de batch permet l'enchaînement de plusieurs batchs automatiquement.

Pour cela il faut définir dans le dossier `chainBatch` deux fichier: 
* <NomDeLaChaine>.ts
* <NomDeLaChaine>.json

##Fichier Typescript

###Contenue
```Typescript
/// <reference path="../batchManager.d.ts" />
/// <reference path="../config.d.ts" />
/// <reference path="../typings/index.d.ts" />
import base from './base';

base("<NomDuBatch>");
```

C'est ce fichier la qu'il faudra executer (enfin ça version compilé en javascript)

##Fichier JSON

Il contient la définition des étapes d'enchaînement.

###Example
```json
[
  {"name":"BA_FirstStep","numberBS":10,"packSize":10},
  {"name":"BA_Step2","numberBS":10,"packSize":10},
  ...
]

```

###Contenue

`name` : **Obligatoire** Nom de la Batch activity
`numberBS` : **Obligatoire**  Nombre de Batch session a lancer
`packSize` : **Obligatoire**  Taille de chaque paquet
`params`: **Facultatif** Paramètres qui seront transmis a la Batch Activity