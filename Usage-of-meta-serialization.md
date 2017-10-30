# Decoding and Encoding
For both decoding and encoding, you provide a single implementation, and if you like to also a single object. 
This implementation is your implementation of the Translator protocol. 
## Translator
Translator has 6 required methods in total, with 2 default implementations provided. 
These methods may be structured into 2 sections. 
### Final coding section
These are the methods, that do the heavy work, the final transition between known types you are able to handle directly (and you chose (see the next section)) and your raw format. 
In this step you decode from (in this example from JSON (note that this JSON might be errornous)) 
``` json
{
    "name": "Merlin",
    "height": 12.57,
}
```
to a swift object of a certain type:
``` swift
struct Tree: Codable {
    var name: String
    var height: Float
}
```
And the other way around (encoding). 
The methods that faciliate these work are called decode(raw:) and encode(meta:). 
This methods take or return once something raw (this type is generic and set by you) and than some meta. 
### Metas
TODO:
