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

These functions contain in essence the same code: `provideNewEncoder().encode(value)`.

Therefor the example call hierarchy starts:
```
-> 🚂Serialization().encode(train)
   |-> provideNewEncoder()
       |-> ...
   |-> .encode(value)
```
