# `IRandom<T>`
Provides an interface `IRandom<T>` that abstracts away the use of `System.Random`. 

**Making your code testable**:
This way when using randomization in your code use the interface `IRandom<T>`, then in your tests you'll be able to rely on the type `TestRandom<T>`, which will return (echo) a value you provide. Refer to the [tests for example use](https://github.com/KodeFoxx/Common/blob/master/Source/Kf.Common.Tests/Randomization/TestRandomTests.cs).

**But where is System.Random?**
We provided a wrapper for `System.Random`, the type `SimpleInt32Random` takes over this function.
- Method `Next()`
```
IRandom<int> random = new SimpleInt32Random();
Console.WriteLine(random.Next()); // will print out a value between Int32.MinValue and Int32.MaxValue
```

- Method `Next(IRange<T>)`
```
IRandom<int> random = new SimpleInt32Random();
Console.WriteLine(random.Next(0.ToRange(5))); // will print out a value between 0 and 5
```