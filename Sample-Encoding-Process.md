_This documents references release 0.1.0_

Overview
========
In this section, this instance:
```
let train = Train(length: 150,
                  speed: 100.7,
                  productionLine: .tgv,
                  passengers: [ "Fred": Passenger()!,
                                "Maria": Passenger()!,
                                "Pedro": Passenger("😞")!, // the tickets were expensive
                                "Amy": Passenger()! ])
```
will be encoded to this representation in the 🚂 format:
```
🚂["passengers": -1>, "speed": "100.7", "productionLine": "TGV", "length": "150"]¬["Amy": "😄", "Maria": "😄", "Fred": "😄", "Pedro": "😞"]
```

Please note that this document assembles code from this repository and the [meta serialization example](https://github.com/cherrywoods/meta-serialization-example) repository and shows it side by side, without any differentiation.

Start Of The Encoding Process
=============================

The encoding process start with the call of either: `🚂Serialization().encode(train)` 
or `String(encoding: train) as 🚂`. You can find more details about those two different ways of encoding [here](https://github.com/cherrywoods/swift-meta-serialization/wiki/Frontend-Blueprints).

The default implementations of these functions contain in essence the same code: `provideNewEncoder().encode(value)`.

Therefor the example call hierarchy starts:
```
-> + 🚂Serialization().encode(train)
   + -> provideNewEncoder()
   + -> .encode(train)
```
(The real attribute names are replaced by the name of the variable, that was passed to them for better understanding. E.g. encode(train) is actually encode(value))

`provideNewEncoder()` needs to be implemented by the user. 

The example implements it this way: 
``` swift
return MetaEncoder(translator: 🚂Translator())
```
A new [MetaEncoder](https://github.com/cherrywoods/swift-meta-serialization/wiki/MetaEncoder-Reference) instance is created with an instance of the custom implementation of the key protocol of MetaSerialization: the [Translator](https://github.com/cherrywoods/swift-meta-serialization/wiki/Translator-Reference).

This code will be pretty the same in all implementations. 
If a implementations uses it's own Encoder it needs to create a new instance of that type here.
All implementations need to replace 🚂Translator by their own implementation of Translator.
We will see in a minute what Translator is doing.

The constructor of MetaEncoder optionally takes two more arguments:
 * a `[CodingKey]` "coding path" that is part of the Codable environment. It is used to detect [illegal encoding code](https://github.com/cherrywoods/swift-meta-serialization/wiki/Illegal-Encoding-or-Decoding-Behaviours) and for debugging purposes. The default value is an empty array.
 * a `[CodingUserInfoKey : Any]` "user info" whose purpose is "[...] providing context during encoding and decoding." (https://developer.apple.com/documentation/swift/codinguserinfokey). The default value is an empty dictionary.

The constructor just sets it's properties to the given values.
The codingPath property is actually a computed property.
The constructor instead creates a new `CodingStack` with the given coding path and set's the stack property.

The `CodingStack` manages the created metas and is therefor an important part of the MetaEncoder. 
It also manages the coding path and detect invalid encoding code. See [the CodingStack reference](https://github.com/cherrywoods/swift-meta-serialization/wiki/CodingStack-Reference/) for detailed information about the coding stack.
```
-> + 🚂Serialization().encode(train)
   + -> + provideNewEncoder()
   |    - -> MetaEncoder(translator: 🚂Translator())
   - -> + .encode(train)
```

So this was pure boring initialisation code. 
The real encoding code starts with the call of `encode(value)` on the newly created `MetaEncoder`.

MetaEncoders encode method
==========================
```
... 
-> + .encode(train)
   + -> let meta = wrap(train)
   + -> return representationOfEncodedValue(meta: meta)
```
The encode method of MetaEncoder calls two further methods of MetaEncoder.

wrap
----

The first method is `wrap(value)`. This method already contains key functionality of MetaSerialization. 
It detects values that are directly supported by the current Translator (TODO: add link) implementation. 
If a value isn't directly supported, wrap calls `encode(to: )` (from Encodable) on the given value. Because it is called more than once during this sample process it has [it's own page](https://github.com/cherrywoods/swift-meta-serialization/wiki/wrap(_)-Function-of-MetaEncoder) that explains it's code in detail.

For now it is enough to know that `Train` isn't directly supported and `encode(to:)` is called on it because if that.
```
... 
-> + .encode(train)
   + -> + let meta = wrap(train)
        - -> train.encode(to: encoder)
   + -> return representationOfEncodedValue(meta: meta)
```

Trains encode(to:) implementation
=================================

`Train` contains a implementation of `encode(to: ) that should be pretty similar to the encoding code that is automatically generated by swift (see [the swift standard library documentation](https://developer.apple.com/documentation/foundation/archives_and_serialization/encoding_and_decoding_custom_types)).
```swift
func encode(to encoder: Encoder) throws {
    var keyed = encoder.container(keyedBy: CodingKeys.self)

    try keyed.encode(self.length, forKey: .length)
    try keyed.encode(self.speed, forKey: .speed)
    try keyed.encode(self.productionLine, forKey: .productionLine)
    try keyed.encode(self.passengers, forKey: .passengers)
}
```
`CodingKeys` just contains the names of all properties (this is by default also generated by swift for `Codable` types in pretty the same way anyway).

So what we see is a call of `container(keyedBy:)` and four similar calls of `encode(_, forKey:)` on this container. 
```
... 
-> + train.encode(to: encoder)
   + -> var keyed = encoder.container(keyedBy: CodingKeys.self)
   + -> 4x keyed.encode(..., forKey: ...)
```

container(keyedBy:)
-------------------

The `container(keyedBy:)` is very similar to the other two container methods (`unkeyedContainer()` and `singleValueContainer()`), but returns a **keyed container**. 

Keyed containers are like Dictionaries, but you can only put values for certain `CodingKeys` into them. Unless expected they are in general **not** used to encode Dictionaries (Dictionaries often encode as unkeyed containers). Instead they are mostly used to encode custom classes and structs. Each property is represented by a coding key and the value of that property of a certain instance is set as value for that key. 

The code from `Train` above does exactly this. It requests a keyed container by calling `container(keyedBy:)` and then puts the values of it's properties into it.

The implementation of `container(keyedBy:)` in `MetaEncoder` will try to push a new meta to the stack and then return a `MetaKeyedEncodingContainer` referencing that meta.
The meta that is pushed is created by a method of the translator: `keyedContainerMeta()`. 

The implementation of this function in the example project just creates a new `ContainerMeta`.
This custom implementation unifies the behaviours of `KeyedContainerMeta` and `UnkeyedContainerMeta` because the example format just knows one kind of container. There is also a default implementations for `keyedContainerMeta()`, that returns a `DictionaryKeyedContainerMeta`. 
```
... 
-> + train.encode(to: encoder)
   + -> + var keyed = encoder.container(keyedBy: CodingKeys.self)
   |    - -> + encoder.container(keyedBy: CodingKeys.self)
   |         + -> + request keyed container meta from the translator
   |         |    - -> return ContainerMeta()
   |         + -> push the new meta
   |         - -> return a new MetaKeyedEncodingContainer referencing the new meta
   + -> 4x keyed.encode(..., forKey: ...)
```

This means after `encoder.container(keyedBy: CodingKeys.self)` was executed, there is an empty KeyedContainerMeta on the [CodingStack](https://github.com/cherrywoods/swift-meta-serialization/wiki/CodingStack-Reference) of encoder.

Please note that the `MetaKeyedEncodingContainer` and the `KeyedContainerMeta` are two different things. The first is a implementation of the [`KeyedEncodingContainerProtocol`](https://developer.apple.com/documentation/swift/keyedencodingcontainerprotocol) protocol from the swift standard library, that relies on a `KeyedContainerMeta` as storage of the keys and values passed to it. 
The first is passed to the user of your serialization library as an abstract interface to any serialization library, because all libraries that use the `Codable` environment will have an implementation of `KeyedEncodingContainerProtocol`. The second instead is a protocol from MetaSerialization for the implementor of a serialization library that holds keys and values that any user passed to a `MetaKeyedEncodingContainer`.

encode(_, forKey:)
------------------
Please don't get confused with the army of different methods called encode. This is a method of `MetaKeyedEncodingContainer`. 

This method will mainly call the `wrap` method of `MetaEncoder` again. You can see [here](https://github.com/cherrywoods/swift-meta-serialization/wiki/wrap(_)-Function-of-MetaEncoder) what it does.

Because UInt, Double and String are primitive types of the example serialization format (== directly supported by the translator == `translator.wrappingMeta` returns a non-nil value), metas for them are quickly created. 
The call hierarchy for "length" is included in the next diagram, the hierarchy for "speed" is omitted. 

```
-> + 🚂Serialization().encode(train)
   + -> + provideNewEncoder()
   |    - -> MetaEncoder(translator: 🚂Translator())
   + -> + .encode(train)
        + -> + let meta = wrap(train)
        |    - -> + train.encode(to: encoder)
        |         + -> + var keyed = encoder.container(keyedBy: CodingKeys.self)
        |         |    - -> + encoder.container(keyedBy: CodingKeys.self)
        |         |         + -> + request keyed container meta from the translator
        |         |         |    - -> return ContainerMeta()
        |         |         + -> push the new meta
        |         |         - -> return a new MetaKeyedEncodingContainer referencing the new meta
        |         + -> + keyed.encode(self.length, forKey: .length)
        |         |    + -> + let meta = encoder.wrap(length)
        |         |    |    + -> + translator.wrappingMeta(for: length)
        |         |    |    |    - -> return SingleValueMeta()
        |         |    |    - -> newMeta.set(length)
        |         |    - -> set value for key: ".length" of referenced KeyedContainerMeta to meta
        |         + -> + keyed.encode(self.speed, forKey: .speed)
        |         |    - -> omitted, same as above
        |         - -> 2x keyed.encode(..., forKey: ...)
        - -> return representationOfEncodedValue(meta: meta)
```

As you can see, now two more properties ("productionLine" and "passengers") still need to be encoded, and `representationOfEncodedValue(meta: meta)` still needs to be executed. 

The encoding of the two properties will be very similar to the encoding of train itself.

### keyed.encode(self.productionLine, forKey: .productionLine)
Now ProductionLine is a custom type itself. Due to this reason, the call hierarchy for it looks something like this:
```
-> + keyed.encode(self.productionLine, forKey: .productionLine)
   + -> + let meta = encoder.wrap(productionLine)
   |    + -> + productionLine.encode(to: encoder)
   |    |    + -> let sVC = encoder.singleValueContainer()
   |    |    - -> + sVC.encode( productionLine.rawValue )
   |    |         - -> + let meta = encoder.wrap( productionLine.rawValue )
   |    |              + -> + translator.wrappingMeta(for: productionLine.rawValue)
   |    |              |    - -> return SingleValueMeta()
   |    |              - -> newMeta.set( productionLine.rawValue )
   |    - -> return the meta that was created for productionLine
   - -> set value for key: ".productionLine" of referenced KeyedContainerMeta to meta
```
See [wrap](https://github.com/cherrywoods/swift-meta-serialization/wiki/wrap(_)-Function-of-MetaEncoder) for more details.

You may see, that this is much the same as happened for train itself. The difference is, that productionLine didn't request a keyed container, but a single value container (for just a single value) and encoded therefor just one value into that container (it's raw value, in our example "TGV"). This should be very similar to the code that's autogenerated by swift for enums with raw types.

### keyed.encode(self.passengers, forKey: .passengers)
This is the last statement from the encoding code of `Train`.

The code that is executed now is similar to the case before, but now passengers is a dictionary. We therefor need to look at the swift standard library implementation to see the actual code. The implementation of `Dictionary` is pretty much as one would expect it. The following code is from the swift 5.0 branch, because it is easier to read than the implementation form 4.0, but the content is the same. 
```swift
public func encode(to encoder: Encoder) throws {
    // shortened code just for the example case
    var container = encoder.container(keyedBy: /* in essence the keys of the dictionary */)
    for (key, value) in self {
        let codingKey = /* create coding key from key */
        try container.encode(value, forKey: codingKey)
    }
}
```
You can find that code [here](https://github.com/apple/swift/blob/swift-5.0-branch/stdlib/public/core/Codable.swift.gyb).

So as we can see in our example this code will request a keyed container and then call `container.encode(_, forKey:)` four times. Those calls will again call `wrap`. 

That `Passenger` implements `DirectlyEncodable` shows that it is a primitive type. Because of this the same as for the `UInt` and `String` values from above will happen for `Passenger` values.

You will see the complete call hierarchy for this later.

The finished "meta tree"
========================

Up to this point, MetaSerialization finished to build it's internal format, the "meta tree". The advantage of this format is that it is closer to the final format and should be convertible easily. 

The whole call hierarchy up to this point is:
```
-> + 🚂Serialization().encode(train)
   + -> + provideNewEncoder()
   |    - -> MetaEncoder(translator: 🚂Translator())
   + -> + .encode(train)
        + -> + let meta = wrap(train)
        |    - -> + train.encode(to: encoder)
        |         + -> + var keyed = encoder.container(keyedBy: CodingKeys.self)
        |         |    - -> + encoder.container(keyedBy: CodingKeys.self)
        |         |         + -> + request keyed container meta from the translator
        |         |         |    - -> return ContainerMeta()
        |         |         + -> push the new meta
        |         |         - -> return a new MetaKeyedEncodingContainer referencing the new meta
        |         + -> + keyed.encode(self.length, forKey: .length)
        |         |    + -> + let meta = encoder.wrap(length)
        |         |    |    + -> + translator.wrappingMeta(for: length)
        |         |    |    |    - -> return SingleValueMeta()
        |         |    |    - -> newMeta.set(length)
        |         |    - -> set value for key: ".length" of referenced KeyedContainerMeta to meta
        |         + -> + keyed.encode(self.speed, forKey: .speed)
        |         |    - -> omitted, same as above
        |         + -> + keyed.encode(self.productionLine, forKey: .productionLine)
        |         |    + -> + let meta = encoder.wrap(productionLine)
        |         |    |    + -> + productionLine.encode(to: encoder)
        |         |    |    |    + -> let sVC = encoder.singleValueContainer()
        |         |    |    |    - -> + sVC.encode( productionLine.rawValue )
        |         |    |    |         - -> + let meta = encoder.wrap( productionLine.rawValue )
        |         |    |    |              + -> + translator.wrappingMeta(for: productionLine.rawValue)
        |         |    |    |              |    - -> return SingleValueMeta()
        |         |    |    |              - -> newMeta.set( productionLine.rawValue )
        |         |    |    - -> return the meta that was created for productionLine
        |         |    - -> set value for key: ".productionLine" of referenced KeyedContainerMeta to meta
        |         - -> + keyed.encode(passengers, forKey: .passengers)
        |              + -> + let meta = encoder.wrap(passengers)
        |              |    + -> + passengers.encode(to: encoder)
        |              |    |    + -> let container = encoder.container(keyedBy: ...)
        |              |    |    + -> + container.encode( the first passenger, forKey: "Fred")
        |              |    |    |    - -> + let meta = encoder.wrap( the first passenger )
        |              |    |    |         + -> + translator.wrappingMeta(for: the first passenger )
        |              |    |    |         |    - -> return SingleValueMeta()
        |              |    |    |         - -> newMeta.set( the first passenger )
        |              |    |    + -> + container.encode( the second passenger, forKey: "Maria")
        |              |    |    |    - omitted, see above
        |              |    |    + -> + container.encode( the third passenger, forKey: "Pedro")
        |              |    |    |    - omitted, see above
        |              |    |    - -> + container.encode( the second passenger, forKey: "Amy")
        |              |    |        - omitted, see above
        |              |    - -> return the meta that was created for passengers
        |              - -> set value for key: ".passengers" of referenced KeyedContainerMeta to meta
        - -> return representationOfEncodedValue(meta: meta)
```

The created meta tree looks very similar to the call hierarch.
This "meta tree" is actually just the first meta, but due to the nesting and the keyed or unkeyed containers it can be seen as a tree.

```
ContainerMeta
| - key: "length", 
|   value: 
|   | - SingleValueMeta with value "150" 
| - key: "speed", 
|   value: 
|   | - SingleValueMeta with value "100.7"
| - key: "productionLine"
|   value:
|   | - SingleValueMeta with value "TGV"
| - key: "passengers"
|   value:
|   | - ContainerMeta
|   |   | - key: "Amy"
|   |   |   value:
|   |   |   | - SingleValueMeta with value "😄"
|   |   | - key: "Maria"
|   |   |   value:
|   |   |   | - SingleValueMeta with value "😄"
|   |   | - key: "Fred"
|   |   |   value:
|   |   |   | - SingleValueMeta with value "😄"
|   |   | - key: "Pedro"
|   |   |   value:
|   |   |   | - SingleValueMeta with value "😞"
```

Call of representationOfEncodedValue(meta: meta)
================================================

This is the last step of encoding. The main thing this method does, is calling `translator.encode(meta)`.
The Translator is now able to encode meta (which is the top meta of the meta tree), because it consists only of primitive type in SingleValueMetas and ContainerMetas.

The call of encode results in returning the string
```
🚂["passengers": -1>, "speed": "100.7", "productionLine": "TGV", "length": "150"]¬["Amy": "😄", "Maria": "😄", "Fred": "😄", "Pedro": "😞"]
```

And that's the end! 🎈