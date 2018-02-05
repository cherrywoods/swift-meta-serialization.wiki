Illegal might be a bit over the top.

This page rather describes code that will make MetaSerialization throw an error. The same also applies for `JSONEncoder`/`JSONDecoder` and `PlistEncoder`/`PlistDecoder` largely. 

If you don't plan to do something weird in your encoding or decoding code this page isn't interesting for you, but it might indeed be, if your crashes for reasons you don't understand at all.

How do I know I did something wrong?
====================================

If your program crashes with one of the following descriptions (case 1):
> Requested a second container at the same coding path: ...

> Tried to encode a second value at the same coding path: ...

you may have done something wrong. 

You may also have done something wrong, if you catch a CodingStack.StackError (also case 1).

There are two more descriptions that can also indicate wrong de/encoding code (case 2):
> ReferencingEncoder deinitalized holding multiple containers

> ReferencingDecoder deinitalized holding multiple containers

However, those crashes should be rare and will only occur if you use the `superDecoder`/`superEncoder` methods (from Keyed(De|En)codingContainer and Unkeyed(De|En)codingContainer) and then do something you should not do.

Case 1: "(Requested|Tried to encode) a second (container|value) at the same coding path"
========================================================================================

This should be pretty simple. The reason should be some code like this:
```swift
func encode(to encoder: Encoder) throws {
    ...
    var keyed = encoder.container(keyedBy: ...)
    var unkeyed = encoder.unkeyedContainer()
    ...
}
```
The problem is that you are requesting two containers for your instance. You may not do this. You may only request one container for your instance. The reason for this is that this would make encoding and decoding both more complex than necessary. Furthermore you can represent something like this in some formats, but no one would understand it without knowing the background of your encoding code (I guess/I would not).

Note that it is ok to do this:
```swift
func encode(to encoder: Encoder) throws {
    ...
    var unkeyed = encoder.unkeyedContainer()
    var unkeyed = encoder.unkeyedContainer()
    ...
}
```
But you will get two (different) UnkeyedEncodingContainers referencing the same storage. 
In MetaSerialization it is currently also possible to do this with two KeyedEncodingContainers with different key types (but you better shouldn't do this, rather unify your CodingKey enum).

What should I do instead?
-------------------------
Request only one keyed or unkende container and then request nested containers on that container.

What was described before was code for the description:
> Requested a second container at the same coding path: ...

The other description:
> Tried to encode a second value at the same coding path: ...

should result from some code like this:
```swift
func encode(to encoder: Encoder) throws {
    ...
    var singleValue = encoder.singleValueContainer()
    ...
    singleValue.encode(firstValue)
    singleValue.encode(secondValue)
    ...
}
```
It should be pretty clear why you may not do this: You requested a **single** value container and then encoded two values... Rather request an unkeyed container and encode those two values to this container.

Case 2: "Referencing(De|En)coder deinitalized holding multiple containers"
==========================================================================
This error should really be rare. It will also only ever occur when you use the `super(De|En)coder` methods.

You may of course use those methods, but if any entity somehow manages to request two different containers (what should actually be prevented anyway, see above) or the (de|en)coding code of one of your properties values was interrupted, but your code ran on. It should be rare. It's rather an error that may occur if a serialization library uses it's own implementations for (De|En)codingContainers. 

- [ ] if you managed to do those "illegal" things, please open an issue/pull request
- [ ] have you an idea where Case 2 would fit better? 