---

[Type erasure using closures in Swift](https://medium.com/@johnsundell/type-erasure-using-closures-in-swift-1e6125231f8#.m77efv4hr) • *[John Sundell](https://medium.com/@johnsundell)* • February 24, 2017 

- John wants to highlight a situation that occurs when dealing with generics in Siwft, and how usually solves it using a [type erasure](https://en.m.wikipedia.org/wiki/Type_erasure) technique based on closures.
    - Type erasure refers tot he compile-time process by which explicit type annotation are removed from a program, before it is executed at run-time.
- The situation is writing a model-loading function using generics so as to not repeat it for every single model in the app.
- 

---

[Swift Evolution: a handful of things](http://ericasadun.com/2016/03/08/swift-evolution-a-handful-of-things/) • *[Erica Sadun](http://ericasadun.com)* • March 8, 2016

- She wants to share a handful of Swift proposals that were never fleshed out
    - Better compiler directives
        - A [compiler directive](https://en.m.wikipedia.org/wiki/Directive_(programming)) is a language construct that specifies how a compiler (or other translator) should process its input
        - She mentions the 'canonical Evan Maloney suite' and the 'classic William Dillon collection'?
    - Eliminating the 'Weak-Strong Self Dance' by adopting something like `guard self = self else {…}` that would simplify completion blocks by converting a weak self reference to a strong one.
    - Better [option set types](https://developer.apple.com/reference/swift/optionset). The current system is unnecessarily verbose and can be greatly simplified to make the intention of using them clearer.
        - She suggests implemeting this using a Macro system similar to what Rust does.
    - The ever-fleeting discussion of Struct Inheritance.
        - She expresses her understanding of the complexity, especially when talking about overriding methods, and keeping to a value type system.
        - She mentions the primary benefit of being able to extend structs with new members while still retaining access to its initial members without having to wrap everything in a new type.
    - Enum Case Collections – basically being able to dynamically enumerate over enum cases, count how many of them there are, etc. The [proposal](https://github.com/jtbandes/swift-evolution/blob/case-enumerable/proposals/0000-derived-collection-of-enum-cases.md) is currently closed and it [has been mentioned](https://github.com/apple/swift-evolution/pull/114) that it doesn't meet the Swift 4 criteria, as it's purely additive.
    - Other little things like decimal types, re-imagining ranges and intervals and extending guard constructs.
    
---
