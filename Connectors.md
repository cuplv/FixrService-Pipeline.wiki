Connectors connect the platforms to form a pipeline. In practice, the connectors are seen just in between the inputs and the computations of the platform. With these connectors, you can specify how you want to pass data along the pipeline.

# Functions
*sendDown(data: Seq[Input]): Unit*: Sends data down the pipeline into the connector, of which the data can be stored or passed further down.

*sendDownModified(data: Seq[Data]): Unit*: Sends data down the pipeline into the connector, marked as modified in some way.

*signalDown(): Unit*: The connector signals further down the pipeline that it has new data for its platform to look at.

*retrieveUp(): Seq[Data]*: The connector returns the new data that it has stored, moving it down the pipeline.

*reportUp(status: Status, data: Seq[Data]): Unit*: The connector moves upstream that data has been processed with a Status Code. Useful for the case of IncrTrackerJobQueue.

*size(): Int*: Displays the amount of the newly stored data.

# Types of Connectors
BigGlue has a few different types of Connectors that might be useful for different purposes:

## Accumulator
The Accumulator connector silently accumulates batches of data into memory as it gets sent down, until it gets a certain amount of data in a batch. Once it does so, it signals down to the next connector that it has new inputs, which is then sent in as a batch. The default size of the batch, or limit, for the accumulator is 50 pieces of data.
## Actor Connector
Actor Connectors allow you to do some sort of parallelism while sending down data. It uses an inner connector which describes the behavior of this connector, and creates an Akka Actor and signals that actor to run the commands from the inner connector. whenever it gets a call to an action to do that action, making it somewhat concurrent.
## Adaptor
TODO
### IgnoreKeyAdaptor
TODO
## JobQueue
The JobQueue simply passes stuff down, storing the data in a queue while doing so. When it needs to retrieve up, it will pop everything from the queue and pass that along.
### IncrTrackerJobQueue
This appends a status to the data, and puts it in a status map. When a new piece of data comes along, it gets checked by the status map. If that piece of data has already been computed (the status is *Done*), then it will discard the data unless the data has been marked as *Modified*.
## SequencedConnector
This connector just connects two connectors together.
## WaitingConnector
This connector stores data that has been sent down into a data queue. The connector then waits for a set amount of time before sending the data in the queue downstream and signaling down. This is similar to the Accumulator, except it waits for a certain amount of time instead of waiting until it has 50 pieces of data. The default time interval for the waiting connector is 2 seconds, but can be changed through application.conf. You can also set a delay before the first interval, set at 2 seconds for default, and the amount of data sent during an interval, with the default being all of the data in the queue. 

# DO NOT USE UNLESS YOU KNOW WHAT YOU ARE DOING
## ParallelConnectors
This connector is made up of two inner connectors. When a function call is made to this connector, the result will be the result of making that call to the two inner connectors. This is used for the connector for the Pairwise Composers.
## PlatformStub
This is a connector a platform adds to wake itself up if it gets a signal down to it, showing that data is available for it to use.
