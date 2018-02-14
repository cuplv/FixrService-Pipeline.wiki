## Identifiables
Identifiables are wrappers for data. Identifiables consist of an Identity, and the actual data itself. Identifiables allow you to change their version: Setting a version on an Identifiable sets the Identity of the Identifiable to an Identity with that version. The Identifiable has a map to store additional data as well; You can add an embedded item to the map, which you can then get for later. (Used in Status tracking for IncrTrackerJobQueue and for Provenance in ProvenanceCurator)

Functions for Identifiables:

`getId(): String`: Get a string representation of the Identifiable's Identity.

`getVersion(): Option[String]`: Get a string representation of the Identifiable's Version if there is a version, or nothing if there isn't one.

`setVersion(version: String): Unit`: Set a version within the Identifiable.

`addEmbedded(key: String, value: String): Unit`: Add an extra item from the Identifiable.

`getEmbedded(key: String): String`: Get an extra item from the Identifiable.

There are different types of Identifiables:
### I
This is a very simple Identifiable wrapper for another data type. E.g. I(1). The identity is just the data type's string representation. This is by far the most useful Identifiable there. You can get the item back from the identifiable by calling i(). For example, I(1).i() will return 1.
### U
This is another simple Identifiable wrapper which just wraps another data type. E.g. U(1). The identity for this is a random UUID. Likewise, you can get the item back from the identifiable by calling u().
### Either
Either is an abstract Identifiable that takes a left Identifiable and a right Identifiable. Either is implemented with *Left* and *Right* Identifiables, which have the identities of what the left or right value would have had respectively, as well as showing whether or not the identity was that of a Left or Right Identifiable. Either is used for Parallel Pipes, or in the CompositeInstances Data Store
### Pair
Pair Identifiables also have a left Identifiable and a right Identifiable, but its Identity is the Identity of the left Identifiable merged with the right Identifiable. This is used for the Cartesian Pairwise Composer.

## Identity
Identities are classes that store an identity and a possible version. There are two different types of Identities:

`BasicIdentity(id: String)`
This is the Identity without a version.

`VersionedIdentity(id: String, version: String)`
This is the Identity with a version.

You can change from either one of these at any time by using the `dropVersion()` and `withVersion()` functions.

## Serializers

Serializers allow you to Serialize and Deserialize Identifiables into a JSON like format. There are two different traits that serialize Identifiables:

*Basic Serializers* serialize the Identifiables into a very simple JSON Object, with a possible version field if a version for the Identity exists, and a data field for the serialized data. You can serialize data by calling `serialize(a: A)`, and deserialize data by calling `deserialize(s: String)` Currently, there are two Basic Serializer objects; *IStringBasicSerializer* serializes I[String]s, and *IIntBasicSerializer* serializes I[Int]s.

*Json Serializers* serialize the Identifiables into JsObjects (JSON Objects). These objects have a possible `bg_version` field if there is a version in the Identity, and a few fields for the keys inside the Identifiable's maps added onto an JSObject that is specified with the `serialize_(a: A)` helper function.

If you implement a Serializer, it is expected that you implement `serialize_(a: A)` and `deserialize_(a: A)` helper functions, which serializes the data fields.