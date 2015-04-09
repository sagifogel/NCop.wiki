
When **NCop** crafts the proxy object it builds it with a specific constructor which accepts all mixin types.
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
public interface IPerson : IDeveloper, IMusician
{
}

/// Proxy
public class PersonProxyImpl : IPerson
{
    private readonly IMusician musician = null;
    private readonly IDeveloper developer = null;

    public PersonProxyImpl (IDeveloper developer, IMusician musician)
    {
        this.musician = musician;
        this.developer = developer;
    }
}
```
**NCop** will register a new entry in the [IoC container](https://github.com/sagifogel/NCop/wiki/NCop-IoC) for the interface and the implementation
`IPerson -> PersonImpl`, But also 
for each mixin and implementation.<br/> 
`IDeveloper -> CSharpDeveloperMixin` and `IMusician -> GuitarPlayerMixin`.<br/>
In order to register different implementations for the same interface you will need to order **NCop** to register a **named entry**.<br/>
Lets say that we want to create two different composites for `IDeveloper`.
```c#
[TransientComposite]
[Mixins(typeof(JavaScriptDeveloperMixin))]
public interface IJavaScriptDeveloper : IDeveloper
{
}

[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface ICSharpDeveloper : IDeveloper
{
}

public class JavaScriptDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("JavaScript coding");
    }
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
You'll have to order **NCop** to do two things:<br/><br/>
1. Down cast `ICSharpDeveloper` and `IJavaScriptDeveloper ` to `IDeveloper`
by applying the **As** parameter to the `TransientCompositeAttribute`attribute.<br/>
2. Name each of the composites by applying the `NamedAttribute` attribute.

```c#
[Named("JavaScript")]
[Mixins(typeof(JavaScriptDeveloperMixin))]
[TransientComposite(As = typeof(IDeveloper))]
public interface IJavaScriptDeveloper : IDeveloper
{
}

[Named("C#")]
[Mixins(typeof(CSharpDeveloperMixin))]
[TransientComposite(As = typeof(IDeveloper))]
public interface ICSharpDeveloper : IDeveloper
{
}
```
Now we can resolve both types using the `ResolveNamed` function of the `IoC`
```c#
class Program
{
    static void Main(string[] args) {
        IDeveloper developer = null;
        var container = new CompositeContainer();

        container.Configure();
        developer = container.ResolveNamed<IDeveloper>("C#");
        developer.Code();
        developer = container.ResolveNamed<IDeveloper>("JavaScript");
        developer.Code();
    }
}
```
The expected output should be:<br/>
"C# coding"<br/>
"JavaScript coding"<br/>
Your end result of the code should be similar to this:
```c#
using System;
using NCop.Composite.Framework;
using NCop.Mixins.Framework;

namespace NCop.Samples
{
    public interface IDeveloper
    {
        void Code();
    }

    public class JavaScriptDeveloperMixin : IDeveloper
    {
        public void Code() {
            Console.WriteLine("JavaScript coding");
        }
    }

    public class CSharpDeveloperMixin : IDeveloper
    {
        public void Code() {
            Console.WriteLine("C# coding");
        }
    }

    [Named("JavaScript")]
    [Mixins(typeof(JavaScriptDeveloperMixin))]
    [TransientComposite(As = typeof(IDeveloper))]
    public interface IJavaScriptDeveloper : IDeveloper
    {
    }

    [Named("C#")]
    [Mixins(typeof(CSharpDeveloperMixin))]
    [TransientComposite(As = typeof(IDeveloper))]
    public interface ICSharpDeveloper : IDeveloper
    {
    }

    class Program
    {
        static void Main(string[] args) {
            IDeveloper developer = null;
            var container = new CompositeContainer();

            container.Configure();
            developer = container.ResolveNamed<IDeveloper>("C#");
            developer.Code();
            developer = container.ResolveNamed<IDeveloper>("JavaScript");
            developer.Code();
        }
    }
}
```