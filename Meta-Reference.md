_This documents references release 0.1.0_

**This page describes the `Translator` protocol in general** 

**Please consult the API documentation that can be found in the docs/ folder in this repository for answers on questions referring to actually method or properties.**

Overview
========

Implementations of the `Meta` protocol are the format MetaSerialization serialises to, before you serialise from this format to your format. The special thing is that you set the implementations used in it via the [Translator](https://github.com/cherrywoods/swift-meta-serialization/wiki/Translator-Reference). 

`Meta` itself is just the very abstract super protocol for some kind of container for some value.

The subprotocols `KeyedContainerMeta` and `UnkeyedContainerMeta` describe more methods that are necessary to use them as keyed or unkeyed storages.

The `NilMetaProtocol` subprotocol is used to indicate nil values during decoding.

There also some default implementations that will probably be used most. 

GenericMeta
===========

`GenericMeta` is a subprotocol of Meta that has a property of a generic type and provides default implementations for the `get` and `set` methods.

`SimpleGenericMeta` is a concrete implementation of this protocol, that does nothing special. 

WrappingMeta
============

`WrappingMeta` can be used if you want to convert any convertible value to another type. If this other type is string, many implementations are provided by MetaSerialization.