_This documents references release 0.1.0_

**This page describes the goal and behaviour of `MetaEncoder` in general** 

**Please consult the API documentation that can be found in the docs/ folder in this repository for answers on questions referring to actually method or properties.**

Overview
========

`MetaEncoder` is MetaSerializations implementation of the `Encoder` protocol. 

This class holds the [coding stack](https://github.com/cherrywoods/swift-meta-serialization/wiki/CodingStack-Reference). 

Instances of this encoder are passed to the `encode(to:)` method. 

ReferecingMetaEncoder
=======================

This class is a special subclass of `MetaEncoder` that is used by the `superEncoder` methods. 

The special thing about it is that it will write the final content of it's stack to the encoder it references to.
This means that the encoding process needs to have finished before the encoder deinitalizes.