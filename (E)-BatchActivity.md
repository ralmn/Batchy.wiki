#WIP

#BatchActivity

This typical type of Batch Activity select all the data at once, and divide them in differents packets for each BS.

##Definition of the class
```TypeScript
export default class BA_XXX extends BatchActivity<T, BS_XXX>
```

##Methods required to define

###selectData
```TypeScript
public selectData(callback : {([]): void}, params?: any) : void
```

`callback`: Return a callback with one paramater, the list of elements.

`params` Parameter set at the launch of the batch (json of the Chain Batch)

###splitData

```TypeScript
public splitData(datas: Array<T>) : Array<Array<T>
````

`data` Data recovered by `selectData`

**Return** : List of packet (a.k.a the list of elements).

###createBatchSession

```TypeScript
public createBatchSession(): U;
```

**Return** : The class of the Batch Session U (`BS_XXX`).

