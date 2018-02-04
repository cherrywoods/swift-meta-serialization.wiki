_This documents references release 0.1.0_

**This page describes the `Translator` protocol in general** 

**Please consult the API documentation that can be found in the docs/ folder in this repository for answers on questions referring to actually method or properties.**

Overview
========

The `Translator` protocol is the key interaction interface of your framework to MetaSerialization. 

You set the types that are directly supported by your framework via the `Translator`. 

You also encode from the meta tree and decode to the meta tree via the `Translator`.

wrappingMeta(for:) und unwrap(meta:)
====================================

With these methods you tell MetaSerialization which types you support and which not.

Returning nil means, in both methods, that you do not support a type directly. 
Directly supported types are types that they are some kind of "primitives" in your serialization format. 
For JSON, these types would be Bool, all Ints, Double and Float, String and the nil value. Additionally Data and Date may be seen as such primitives. 

You also set the actual [Meta](https://github.com/cherrywoods/swift-meta-serialization/wiki/Meta-Reference) implementations for these specific types. 

There are two more methods for this purpose: `keyedContainerMeta()` and `unkeyedContainerMeta()`. 
With these methods you can set the `Meta` implementations used for keyed and unkeyed containers. 

encode(_) and decode(_)
=======================

This methods should encode from the "meta tree", the top Meta MetaSerialization generated to your format and decode from your format to the "meta tree".