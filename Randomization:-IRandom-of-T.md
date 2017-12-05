# `IRandom<T>`
Provides an interface `IRandom<T>` that abstracts away the use of `System.Random`. 

**Making your code testable**:
This way when using randomization in your code use the interface `IRandom<T>`, then in your tests you'll be able to rely on the type `TestRandom<T>`, which will return (echo) a value you provide.