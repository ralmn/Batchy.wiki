#Batch Session

La Batch Session va s'occuper du traitement

##Définition

```Typescript
export default class BS_XXX extends BatchSession {
```

## Méthode obligatoire a définir

###doElement

```Typescript
public doElement<T>(element: T): void
```

`element`: Élément a traiter

## Méthode

###finishOneData
```Typescript
protected finishOneData(returningCode: number)
```
> Indique la fin de traitement d'un élément. 

**Doit obligatoirement être appelé a la fin du traitement d'un élément
`returningCode` : Code de retour 
* -1 : Tout c'est bien passée
* de 1 à 9 : Erreur non bloquante, le traitement des autres éléments peut continuer
* de 10 à +infini : Erreur bloquante la traitement des autres éléments se stop