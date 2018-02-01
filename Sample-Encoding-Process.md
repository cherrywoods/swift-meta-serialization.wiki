Overview
========
In this section, this instance:
```
Train(length: 150, speed: 100.7, productionLine: ExampleForMetaSerialization.Train.ProductionLine.tgv, passengers: ["Maria": 😄, "Fred": 😄, "Amy": 😄, "Pedro": 😞])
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

These functions contain in essence the same code: `provideNewEncoder().encode(value)`.

Therefor the example call hierarchy starts:
```
-> 🚂Serialization().encode(train)
   |-> provideNewEncoder()
   |-> .encode(value)
```

`provideNewEncoder()` needs to be implemented by the user. 

The example implements it this way: 
``` swift
return MetaEncoder(translator: 🚂Translator())
```
A new MetaEncoder instance is created with an instance of the custom implementation of the key protocol of MetaSerialization: the Translator.
- [ ] link to reference of MetaEncoder and Translator
