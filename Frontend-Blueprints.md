MetaSerialization provides two blueprints for two diffrent modes of serialization you may provide to the user of your library. 
# Serialization
The Serialization protocol specifies the `encode(value: ) -> Raw` and `decode(toType: , from: ) -> D` methods, that have default implementations, for se by the user of your library.
The methods `provideNewEncoder() -> MetaEncoder` and `provideNewDecoder(raw: ) -> MetaDecoder` need to be implemented by you. You return a new MetaEncoder or MetaDecoder that you feeded with your implementation of Translator. Of course, you might also extend these types and provide your own implementations.
The frontend user will then use your framework by some instance of the Serialization implementation, calling encode or decode for each object and raw representation, that should be serialized or deserialized.

There's also implementation of Serialization provided: SimpleSerialization. You initalize a SimpleSerialization instance passing a Translator to it, and here you go.
# Representation
The Representation protocol provides a blueprint for an environement, that will "hide" your library more than the Serialization protocol environment. At best, you provide a short further protocol extending Representation thats called as your serialization format (JSON for example). 
Then you will extend the Raw format type you serialize to (for example Data or maybe String) to conform to the Representation type. You provide a TranslatingCoder instance (a verry simple type you init with your implementation of Translator) for every instance of your Raw type. 
The enduser will then use the swift standard library environment directly, calling for example .init(from: data as JSON) (where data is a Data instance) on some of his model classes.