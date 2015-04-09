After **NCop** crafts a new proxy, it will register a new entry in the [IoC container](https://github.com/sagifogel/NCop/wiki/NCop-IoC).<br/>
This entry would not be owned by the container, meaning that releasing the object would not be a responsibility of the container.<br/>
Let's apply the operation on the same type that we've created in the [`Atom Composite`](https://github.com/sagifogel/NCop/wiki/Building-Your-First-Composite) example.<br/>
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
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
If you would like to release an object within the container then you'll have to do the following tasks:<br/><br/>
* Implement the `IDisposable` interface.<br/>
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}


public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }

    public void Dispose() {
        Console.WriteLine("Disposing CSharpDeveloperMixin");
    }
}
```
* Mark the composite as disposable using the `disposable` parameter of the `TransientCompositeAtrribute` atrribute.<br/>
```c#
[TransientComposite(Disposable = true)]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}
```

Now we can call the dispose method of the container:
```c#
class Program
{
    static void Main(string[] args) {
        IDeveloper developer = null;
        var container = new CompositeContainer();

        container.Configure();
        developer = container.Resolve<IDeveloper>();
        developer.Code();
        container.Dispose();
    }
}
```
The expected output should be:<br/>
 "C# coding"<br/>
 "Disposing CSharpDeveloperMixin"<br/>
Your end result of the code should be similar to this:

```C#
using NCop.Composite.Framework;
using NCop.Mixins.Framework;
using System;

namespace NCop.Samples
{
    [TransientComposite(Disposable = true)]
    [Mixins(typeof(CSharpDeveloperMixin))]
    public interface IDeveloper : IDisposable
    {
        void Code();
    }

    public class CSharpDeveloperMixin : IDeveloper
    {
        public void Code() {
            Console.WriteLine("C# coding");
        }

        public void Dispose() {
            Console.WriteLine("Disposing CSharpDeveloperMixin");
        }
    }

    class Program
    {
        static void Main(string[] args) {
            IDeveloper developer = null;
            var container = new CompositeContainer();

            container.Configure();
            developer = container.Resolve<IDeveloper>();
            developer.Code();
            container.Dispose();
        }
    }
}
```