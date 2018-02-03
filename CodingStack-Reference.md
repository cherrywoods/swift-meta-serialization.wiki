_This documents references release 0.1.0_

**This page describes the goal and behaviour of `CodingStack` in general** 

**Please consult the API documentation that can be found in the docs/ folder in this repository for answers on questions referring to actually method or properties.**

# Overview 
`CodingStack` stores all metas that are currently in use in a encoding or decoding process and the coding paths that was added up to the currently encoding or decoding entity. 

From this position it also detects illegal encoding or decoding code respectively method calls.
The Detecting Illegal Behaviours section describes this part in detail.

# Structure
A `CodingStack` manages an array of `Meta`s and an array of `CodingKey`s that are both seen as stacks.

A `CodingStack` behaves similar to a normal stack in the way that the LIFO (last in first out) principle applies for the managed `Meta`s as well as for the managed `CodingKey`s.

Beyond that metas and coding keys can be read from any index on the stack.

However the important behaviour of a `CodingStack`is that the two stacks it manages need to grow and shrink evenly.

This means that for every coding key added to a coding stack a meta needs to be pushed before another coding key may be added. This also applies for pushed metas. No further meta may be pushed if the number of appended coding stacks and pushed metas is equal. 

This rule is implemented by the status property. 
A meta may only be pushed if status is "pathMissesMeta" and a coding key may only be appended if status is "pathFilled". The same way `pop()` may only be called if status is "pathFilled" and `removeLastCodingKey()` may only be called if the status is "pathMissesMeta". 
All these method "toggle" the status, this means if status was "pathMissesMeta" before, it will be "pathFilled" if the method returned regularly and if status was "pathFilled" it will be "pathMissesMeta" afterwards.

The user can pass a initial coding path to the constructor. The rule from above does not apply for these coding keys.

The user can also set the initial status of a coding path. 

# Example Usage
Any entity calls `container(keyedBy: )` on a `MetaEncoder`.
The `MetaEncoder` now tries to push a new `KeyedContainerMeta` that was created by a `Translator` to it's stack.

If no error was thrown, a new `MetaKeyedEncodingContainer` is returned to the calling entity. 
The stack is now in state "pathFilled".

The entity may now for example call `encode(12, forKey: .number)` on the returned keyed encoding container.

The given coding key is appended to the coding stack of the encoder that created the encoding container.
Now the stack is in state "pathMissesMeta".

After that `encode(12, forKey: .number)` tries to wrap the given value (12 in this example) into an `Meta` by calling the method `wrap` of the encoder. If a meta is returned, this meta is pushed to the stack. Then the stack is in the state "pathFilled" again and another value may be encoded.

# Detecting Illegal Behaviours
`CodingStack` has a build in behaviour to detect illegal [encoding or decoding behaviour](https://github.com/cherrywoods/swift-meta-serialization/wiki/Illegal-Encoding-or-Decoding-Behaviours). 

This ability results from the rule, that all metas need to be accompanied by a coding key and vice versa, before a new coding key can be added and new may only be added if there's already a coding key for them.

This for example prevents entities to encode two values for a single coding key.