Welcome To The swift-meta-serialization Wiki
============================================

**This page currently gets restructured.**

## This is the old version

Here you will find information about the usage and the internal structure of meta-serialization. 

[Why does this framework exist?](https://github.com/cherrywoods/swift-meta-serialization/wiki/The-Problem)

[Ok... but what's serialization at all?](https://github.com/cherrywoods/swift-meta-serialization/wiki/Serialization)

[Using MetaSerialization](https://github.com/cherrywoods/swift-meta-serialization/wiki/Usage-of-meta-serialization)

## This will be the new version

- [ ] Better guide to using MetaSerialization
- [What is serialization at all?](https://github.com/cherrywoods/swift-meta-serialization/wiki/Serialization)
- [Why does this framework exist?](https://github.com/cherrywoods/swift-meta-serialization/wiki/The-Problem)
- [Using MetaSerialization](https://github.com/cherrywoods/swift-meta-serialization/wiki/Usage-of-meta-serialization)
- ["Illegal" Encoding or Decoding Code](https://github.com/cherrywoods/swift-meta-serialization/wiki/Illegal-Encoding-or-Decoding-Behaviours)

Description Of A Complete Encoding And Decoding Process
-------------------------------------------------------

This section describes a whole encoding and decoding process of an [example implementation](https://github.com/cherrywoods/meta-serialization-example) of MetaSerialization for the the 🚂 serialization format (a self invented useless serialization format).

The section includes the whole call hierarchy of a typical encoding process with the Codable environment and MetaSerialization.
- [Sample Encoding Process](https://github.com/cherrywoods/swift-meta-serialization/wiki/Sample-Encoding-Process)
- [Sample Decoding Process](https://github.com/cherrywoods/swift-meta-serialization/wiki/Sample-Decoding-Process)

Components Reference
--------------------
This section lists the documentation pages for the single components of MetaSerialization,
that are also referenced during the description of a complete encoding and decoding process.

- [CodingStack](https://github.com/cherrywoods/swift-meta-serialization/wiki/CodingStack-Reference)
- [MetaEncoder](https://github.com/cherrywoods/swift-meta-serialization/wiki/MetaEncoder-Reference)
- [Meta](https://github.com/cherrywoods/swift-meta-serialization/wiki/Meta-Reference)
- [Serialization and Representation](https://github.com/cherrywoods/swift-meta-serialization/wiki/Frontend-Blueprints)
- [Translator](https://github.com/cherrywoods/swift-meta-serialization/wiki/Translator-Reference)