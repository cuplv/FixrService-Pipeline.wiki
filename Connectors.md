Connectors connect the platforms to form a pipeline. In practice, the connectors are seen just in between the inputs and the computations of the platform. With these connectors, you can specify how you want to pass data along the pipeline.

# Terminology
Send Down:
Signal Down:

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
## TODO
