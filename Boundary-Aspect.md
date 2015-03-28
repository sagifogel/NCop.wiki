An aspect that when applied on a method, inserts pieces of code before and after the execution of the method.<br/><br/>
In order to apply an aspect on a method or a property, the first thing you need to do is write the aspect itself.<br/>
**NCop** differentiates between functions and subroutines the same way as the .NET delegates (Func<T> and Action).<br/>
Let's apply the aspect on the same type that we've created in the [[Atom Composite]] example.

```C#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
We want to apply the aspect on the 'Code' subroutine (it does not returns a value), therefore we need to create a new aspect that is derived from OnActionBoundaryAspect.<br/>

```C#
public class StopwatchInterceptionAspect : OnActionBoundaryAspect
{
}
```

If the Code subroutine accepted one parameter of type string

```C#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code(string language);
}
```
then our aspect would derive from OnActionBoundaryAspect<string>

```C#
public class StopwatchInterceptionAspect : OnActionBoundaryAspect<string>
{
}
```