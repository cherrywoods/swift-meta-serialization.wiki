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

Start Of The Encoding Process
=============================

The encoding process start with the call of either: `🚂Serialization().encode(train)` 
or `String(encoding: train) as 🚂`. 

- [ ] link to reference of Serialization and Representation.

The default implementations of these functions contain in essence the same code: `provideNewEncoder().encode(value)`.

Therefor the example call hierarchy starts:
```
-> + 🚂Serialization().encode(train)
   + -> provideNewEncoder()
   + -> .encode(value = train)
```

`provideNewEncoder()` needs to be implemented by the user. 

The example implements it this way: 
``` swift
return MetaEncoder(translator: 🚂Translator())
```
A new MetaEncoder instance is created with an instance of the custom implementation of the key protocol of MetaSerialization: the Translator.
- [ ] link to reference of MetaEncoder and Translator

This code will be pretty the same in all implementations. 
If a implementations uses it's own Encoder it needs to create a new instance of that type here.
All implementations need to replace 🚂Translator by their own implementation of Translator.
- [ ] link to reference of Translator.
We will see in a minute what Translator is doing.

The constructor of MetaEncoder optionally takes two more arguments:
 * a `[CodingKey]` "coding path" that is part of the Codable environment and is used to detect invalid encoding code (TODO: Add link for that) and for debugging purposes. The default value is an empty array (and this value is perfectly fine).
 * a `[CodingUserInfoKey : Any]` "user info" whose purpose is "[...] providing context during encoding and decoding." (https://developer.apple.com/documentation/swift/codinguserinfokey). The default value is an empty dictionary.

The constructor just sets it's field to the given values.
```
-> + 🚂Serialization().encode(train)
   + -> + provideNewEncoder()
   |    - -> MetaEncoder(translator: 🚂Translator())
   - -> + .encode(train)
```
(The real attribute names are replaced by the name of the variable, that was passed to them for better understanding. E.g. encode(train) is actually encode(value))

So this is pure boring initialisation code. 
The real encoding code starts with the call of `encode(value)` on the newly created `MetaEncoder`.

# MetaEncoders encode method

```
... 
-> + .encode(train)
   + -> let meta = wrap(train)
   + -> return representationOfEncodedValue(meta: meta)
```

The encode method of MetaEncoder calls two further methods of MetaEncoder.

## wrap

The first method is `wrap(value)`. This method already contains key functionality of MetaSerialization. 
It detects values that are directly supported by the current Translator (TODO: add link) implementation. 
If a value isn't directly supported, wrap calls `encode(to: )` (from Encodable) on the given value.