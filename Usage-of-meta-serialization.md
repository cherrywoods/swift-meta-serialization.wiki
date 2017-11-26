# Decoding and Encoding
For both decoding and encoding, you provide a single implementation, and if you like to also a single object. 
This implementation is your implementation of the Translator protocol. 
## Translator
Translator has 6 required methods in total, with 2 default implementations provided. 
These methods may be structured into 2 sections. 
### Final coding section
These are the methods, that do the heavy work, the final transition between known types you are able to handle directly (choosen by you, see below) and your raw format. 
In this step you decode from (in this example from JSON) 
``` json
{
    "name": "Merlin",
    "height": 12.57,
}
```
to a swift object of a certain type:
``` swift
struct Tree: Codable {
    var name: String
    var height: Float
}
```
And the other way around (encoding). 
The methods that faciliate these work are called `decode(raw: ) -> Meta` and `encode(meta: ) -> Raw`. 
This methods take or return once something raw (this type is generic and set by you) and than some meta. 
### Metas
MetaSerialization faciliates Encoding and Decoding by En/Decoding to a Meta format first. This format consists of objects conforming to the Meta protocol. Meta just stores a value, a primitive value you can handle directly.
The Metas that MetaSerialization uses, are created by the Translator in the method `wrapingMeta(forSwiftType: ) -> Meta?`. MetaSerialization calles that method for any object passed to it (so it is called verry often). If you can encode a type directly (call it a primitive type) you return a Meta for it (if not: return nil. This will tell MetaSerialization to let the type encode itself). There are predefined implementations of Meta, but if you have a special need, you may implement it yourself. 
There are also two special types of Metas (KeyedContainerMeta and UnkeyedContainerMeta). For those special types there are two special methods (`keyedContainerMeta() -> KeyedContainerMeta`and `unkeyedContainerMeta() -> UnkeyedContainerMeta`). There are default implementations for those methods and therefor also implementations of those special methods.
For decoding there's also a method: `unwrap<T>(meta: ) throws -> T?`. This method is called after the call of `decode(raw: )`. The relevant thing is the generic parameter T. The Metas passed to you are created by you in `decode(raw: )` anyway. But this doesn't mean you can unwrap them **to T**. MetaSerialization will ask you to unwrap some types you never heard of, for all this types you return nil. Only if your primitive types are passed to you, you should extract the value from the meta casted to this type.
## Frontend 
MetaSerialization provides two frontend serialization blueprints for you: [Serialization and Representation](https://github.com/cherrywoods/swift-meta-serialization/wiki/Frontend-Blueprints).