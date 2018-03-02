Stores in BigGlue are abstractions to simple data structures, which wire the computations together in the pipeline. A generic data store has these functions:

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

# Types of Data Stores

## DataMap

The DataMap is an abstraction in the form of a map. This Data Store includes:

`put(key: Key, data: Data): Unit` puts data into the map with a specific key and value. If there was already data with that key, it will send it down the pipeline as modified.

`put_(key: Key, data: Data): Unit` puts data into the map with a specific key and value.

`get(key: Key): Option[Data]` gets the data that was put into the specific key; This returns None if there is no data put in with that key.

`getOrElse(key: Key, default: Data): Data` gets the data that was put into the key; This returns `default` if there is no data put in the key.

`contains(key: Key): Boolean` returns true if some data was put in with the key key.

`remove(keys: Seq[Key]): Unit` removes the data under the keys specified. You can also use `remove(key: Key): Unit` to serve the same purpose.

## DataQueue

The DataQueue is an abstraction in the form of a queue. This Data Store includes:

`dequeue(): Option[Data]` pops the first part of data off the queue; Returns None if there's nothing in the queue.

`enqueue(data: Seq[Data]): Unit` puts the data into the queue; You can also call `enqueue(data: Data): Unit` to do the exact same thing.

*TODO*