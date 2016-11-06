###BatchActivityCursor

Ce type de Batch Activity permet de faire la sélection des données progressivement et d'executer les Batch Sessions dans des process différents. 

##Définition

```Typescript
export default class BA_XXX extends BatchActivityCursorCluster<T, BS_XXXr> 
```

##Méthodes obligatoire a définir

###getCountData
```Typescript
public getCountData( callback : {(count : number): void}, params?: any ): void; 
```
`callback`: prends en paramètre le nombre d'élément a traiter

`params` paramètre données au lancement du batch (dans json du [[chainBatch|chainBatch]])

###getData
```Typescript
public getData( starting: number, size: number ,callback : {(datas : T[]): void}, params?: any ): void;
```
`starting`: Index du 1er élément à récupérer

`size`: Nombre d'élément à récupérer (*correspond au packSize*)

`callback`: Prends en paramètre la listes des éléments

`params` paramètre données au lancement du batch (dans json du [[chainBatch|chainBatch]])

###createBatchSession

```TypeScript
public createBatchSession(): U;
```

**Retourne** : La classe de la Batch Session U (`BS_XXX`).