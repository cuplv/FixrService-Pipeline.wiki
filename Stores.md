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

## DataQueue

The DataQueue is an abstraction in the form of a queue. This Data Store includes:

`dequeue(): Option[Data]` pops the first part of data off the queue; Returns None if there's nothing in the queue.

`enqueue(data: Seq[Data]): Unit` puts the data into the queue; You can also call `enqueue(data: Data): Unit` to do the exact same thing.

## DataMap

The DataMap is an abstraction in the form of a map. This Data Store includes:

`put(key: Key, data: Data): Unit` puts data into the map with a specific key and value. If there was already data with that key, it will send it down the pipeline as modified.

`put_(key: Key, data: Data): Unit` puts data into the map with a specific key and value.

`get(key: Key): Option[Data]` gets the data that was put into the specific key; This returns None if there is no data put in with that key.

`getOrElse(key: Key, default: Data): Data` gets the data that was put into the key; This returns `default` if there is no data put in the key.

`contains(key: Key): Boolean` returns true if some data was put in with the key key.

`remove(keys: Seq[Key]): Unit` removes the data under the keys specified. You can also use `remove(key: Key): Unit` to serve the same purpose.

## DataMultiMap 

The DataMultiMap is an abstraction of a map. However, unlike DataMap, it is expected for each key to map to a set of data. This Data Store includes:

`put(key: Key, data: Set[Data]): Unit` puts a set of data into the map with a specific key. Then, it transmits the data down the pipeline if it is connected to a pipeline.

`put_(key: Key, data: Set[Data]): Unit` puts a set of data into the map with a specific key.

`contains(key: Key, data: Set[Data]): Boolean` returns true if a subset of the data stored in the key and false otherwise. You can also use `contains(key: Key, data: Data): Boolean` if the subset of data you're looking for has a size of one.

`remove(keys: Seq[Key]): Unit` removes the data with the keys specified. You can also use `remove(key: Key): Unit` if you just want to remove one key.

`remove(key: Key, data: Set[Data]): Unit` removes the subset of data specified from the set of data underneath the key.

`remove(data: Set[Data]): Unit` removes the subset of data specified within all keys.

`iterator(key: Key): Iterator[Data]` creates an iterator for the set of data underneath that key.

## IdDataMap

An IdDataMap is a DataMap for Identifiables, where their keys are the identities of the Identifiables stored.

# Current Implementations of Data Stores 

## InMemory 

The Data Stores in Memory are generally meant for prototyping purposes. They do not persist after the pipeline ends, making them ideal for when you are just prototyping your pipeline, or if you don't really care about the results of the intermediate step at all. The InMemory Stores that can be played around with are:

InMemLinearStore: This is just a very simple in memory list.

InMemDataQueue

InMemDataMap

InMemDataMultiMap

InMemIdDataMap

## Solr

The Solr Database is a No-SQL database that uses flat JSON to store it's data into it. Each piece of its data is a non-nested JSON object, with an identity "id". Using a SolrMap requires you to put in a JsonSerializer and the name of the core/collection (which is related to a table in SQL) you want to store your data in. Solr allows you to use:

SolrDataMap: This DataMap does require the data to be an Identifiable, but you can use any value for the key.

SolrMultiMap: This MultiMap does require the data to be an Identifiable, but you can use any value for the key.

SolrIdDataMap

## Kafka

*TODO*

## TextFile

You can (for better or for worse) store some data into a text file. It is recommended that this data is just read into the pipeline. This data map requires you to point to the file to read (and write) to. This allow you to use:

TextFileDataMap: This is the same as a DataMap with the key as an I[Int], signifying the line number, with the data being an I[String], which is the data on that line. Many features have not been implemented here either, unfortunately...

## FileSystem

You can also store some data into the file system. This data map requires you to point to which directory you want to go to. This allows you to use:

FileSystemDataMap: This is the same as a DataMap with the key as an I[String], which is the file name, and the data as an I[String], which are the contents of the file. 

FileSystemIdDataMap

FileSystemIterator: Iterates through the files in the subdirectory.

## TupleDataStore

Tuple Data Stores are abstractions of data stores that allow you to pass data along to two data stores simultaneously. This is only in use for instances where a computation splits between two data stores. This allows you to use:

TupleDataMap
