##Principle

Batches are made to process a huge amount of data automatically.

##[[How it works ?|HowItWorksE]]

##Layout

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

The names of the Batch Activity classes and Batch Session classes must be similar to the name of their files

##Type of Batch Activty

1. [[BatchActivity|BatchActivityE]]
2. [[BatchActivityCursor|BatchActivityCursorE]]
3. [[BatchActivityCursorCluster|BatchActivityCursorClusterE]]

##[[BatchSession|BatchSessionE]]

##[[Batch chaining|BatchChainingE]]