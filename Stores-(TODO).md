Stores in BigGlue are what actually wires together computations to form a pipeline. A generic data store has these functions:

`displayName(): String` displays the name of the data store.

`setName(newName: String) : Unit` likewise allows you to set the name of the data store.

`init(conf: PipeConfig): Unit` makes sure the data store is all set up and ready to go, making sure that it does what it needs to so it can access the data; This is usually called while initializing the DataNode pipeline.

`terminate(): Unit` terminates the connection between the data store and the actual data.

`put(data: Seq[Data]): Unit` puts data into the DataStore and then transmits the data to the parts of the pipeline the data store is connected to, if it is connected to the pipeline at all. You can also call `put(data: Data): Unit` or `add(data: Data)` to get the same effect.

`put_(data: Seq[Data]): Unit` just puts data into the DataStore.

`all(): Seq[Data]` gets all data that has been stored in the DataStore.

`extract(): Seq[Data]` gets all data that has been stored in the DataStore, and then reverts the DataStore into an empty state.

`size(): Int` gets the amount of data that has been put into the DataStore.

`iterator(): Iterator[Data]` creates an iterator that iterates through the DataStore.



*TODO*