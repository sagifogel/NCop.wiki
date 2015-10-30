**NCop** allows to create composites that inherit from generic co-variant types.<br/>
Lets create a `ICSharpDeveloper` that implements a generic `ICovariantDeveloper<out T>`.
```c#
public interface ICovariantDeveloper<out T>
{
    string Code();
}

public abstract class CILLanguage
{
    public abstract string Name { get; }
}

public class CSharpLanguage : CILLanguage
{
    public override string Name {
        get {
            return "C# coding";
        }
    }
}

public interface ICSharpDeveloper : ICovariantDeveloper<CILLanguage>
{
}
```
Now we can create a mixin that implements ICovariantDeveloper<CILLanguage> and annotate the `ICSharpDeveloper` to create the composite.
```C#

public class GenericCovariantDeveloperMixin<T> : ICovariantDeveloper<T> where T : CILLanguage, new()
{
    private readonly T langugae = new T();

    public string Code() {
        return langugae.Name;
    }
}

[TransientComposite]
[Mixins(typeof(GenericCovariantDeveloperMixin<CSharpLanguage>))]
public interface ICSharpDeveloper : ICovariantDeveloper<CILLanguage>
{
}
```
That's all, we've finished creating the composite type.<br/>
Now we need to create a `CompositeContainer` which will handle two things:<br/><br/>
1. Craft the real implementation in runtime.<br/>
2. Act as a Dependency Injection Container that will resolve our type.<br/>

```C#
using System;
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

class Program
{
    static void Main(string[] args) {
        var container = new CompositeContainer();

        container.Configure();
        var person = container.Resolve<ICSharpDeveloper>();
        Console.WriteLine(person.Code());
    }
}
```
The expected output should be "C# coding".<br/>
Your end result of the code should be similar to this:

```C#
using NCop.Composite.Framework;
using NCop.Mixins.Framework;
using System;

namespace NCop.Samples
{
    public class GenericCovariantDeveloperMixin<T> : ICovariantDeveloper<T> where T : CILLanguage, new()
    {
        private readonly T langugae = new T();

        public string Code() {
            return langugae.Name;
        }
    }

    public interface ICovariantDeveloper<out T>
    {
        string Code();
    }

    public abstract class CILLanguage
    {
        public abstract string Name { get; }
    }

    public class CSharpLanguage : CILLanguage
    {
        public override string Name {
            get {
                return "C# coding";
            }
        }
    }

    [TransientComposite]
    [Mixins(typeof(GenericCovariantDeveloperMixin<CSharpLanguage>))]
    public interface ICSharpDeveloper : ICovariantDeveloper<CSharpLanguage>
    {
    }

    class Program
    {
        static void Main(string[] args) {
            var container = new CompositeContainer();

            container.Configure();
            var person = container.Resolve<ICSharpDeveloper>();
            Console.WriteLine(person.Code());
        }
    }
}
```