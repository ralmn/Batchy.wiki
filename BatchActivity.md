#BatchActivity

Ce type de batch activity classique sélectionne toutes les données d'un coup puis les reparties en différents paquet pour chaque BS. 

##Définition de la classe
```TypeScript
export default class BA_XXX extends BatchActivity<number, BS_XXX>
```

##Méthodes

###selectData
```TypeScript
public selectData(callback : {([]): void}, params?: any) : voi
```

`callback`: Fonction de callback avec la liste des éléments.

`params` paramètre données au lancement du batch (dans json du [[chainBatch|chainBatch]])

###splitData

```TypeScript
public splitData(datas: Array<T>) : Array<Array<T>
````

`data` Données récupéré par la méthode `selectData`

**Retourne** : Liste de packet (donc liste de liste d'éléments).

###createBatchSession

```TypeScript
public createBatchSession(): U;
```

**Retourne** : La classe de la Batch Session U (`BS_XXX`).

