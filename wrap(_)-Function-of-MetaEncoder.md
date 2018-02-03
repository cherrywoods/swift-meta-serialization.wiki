_This documents references release 1.0.0_

# wrap

wrap is a method of [MetaEncoder](https://github.com/cherrywoods/swift-meta-serialization/wiki/MetaEncoder-Reference).

```swift
open func wrap<E>(_ value: E) throws -> Meta where E: Encodable
```

It checks first, whether the given value is directly supported by `self.translator` of this `MetaEncoder`.
It does so by calling translator.wrappingMeta(for:). If this method returns a non-nil value, the value passed to it is directly supported, if it returns nil, it is not:

```swift
if var newMeta = self.translator.wrappingMeta(for: value) {
```
In case `newMeta` is a non-nil value, `wrap` tries to call `set(value:)` on `newMeta`. 
`set` may throw an error, if if the given value has a invalid configuration and can not be stored by this meta. 
Note that checking this is the job of `Meta`, not `Translator` the `wrappingMeta(for:)` should only check for types.

However, if set succeeded, wrap directly returns newMeta.
```swift
    try newMeta.set(value: value)
    return newMeta
```
The call of `set` is actually part of the initialisation of a new `Meta`.
```swift         
}
```
In the other case, if `newMeta` was nil (the value was not directly supported by `translator`), wrap will succeed by trying to call `encode(to:)` on value itself.

Before it does so, it needs to check, that a new meta may be pushed to `self.stack`. 
This ensures that entities that tried to encode itself or another representing value on a `SingleValueEncodingContainer` only encode values that are primitive types (== directly supported by `translator`) (Also prevents endless recursion for those values).

If no new meta may be pushed, `EncodingError.invalidValue` is thrown (documentation for this error can be found [here](https://developer.apple.com/documentation/swift/encodingerror/2894215-invalidvalue)).
```swift
guard self.stack.mayPushNewMeta else {
    throw EncodingError.invalidValue( /* omitted */ )
}
```
However, if a new meta may be pushed to the coding stack, wrap calls:
```swift
try value.encode(to: self)
```
The called method contains the custom encoding code of value. 
value may now request any container to encode itself and calling `encode(_)` on such a container will result in another call of wrap again.

If no error was thrown, it is checked, that `encode(_)` really encoded something. 
That is indicated by a state change of stack from "mayPushNewMeta" (we checked before that stack is in this state) to "mayPopMeta".
It is in theory also possible to remove a coding key instead of requesting a new container and calling `encode(_)` on that container. **Never ever do so!***. As far as I can see, it can't be prevented right now, because it requires a new visibility modifier, but you should definitely not do so.
```swift
if self.stack.mayPopMeta {
```
If this is true, pop the new meta and return it.
```swift
    return try! self.stack.pop()
```
If there was no meta pushed, the documentation of Encodable specifies that a empty keyed container should be returned instead (see [here](https://developer.apple.com/documentation/swift/encodable/2893603-encode)). 
```swift
} else {
   
   return translator.keyedContainerMeta()
            
}
```
