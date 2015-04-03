Composites are the artifacts of **NCop** processing, and composed from [Mixins](https://github.com/sagifogel/NCop/wiki/Mixins) and [Aspects](https://github.com/sagifogel/NCop/wiki/Aspects).


The smallest composite type is called **[Atom Composite](https://github.com/sagifogel/NCop/wiki/Building-Your-First-Composite#Atom)**. <br/>
The first thing that we have to do is define an interface.

```C#
public interface IDeveloper
{
    void Code();
}
```
In order for **NCop** to identify this type as a composite we should annotate the type with **TransientCompositeAttribute** attribute.

```C#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code();
}
```
Now `IDeveloper` can be detected as a composite but it does not have an implementation.<br/>
Let's create a new type that will implement `IDeveloper`.

```C#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
In order for **NCop** to apply the implementation of `CSharpDeveloperMixin` to `IDeveloper`, we need 
to introduce a Mixin.<br/> We do that by annotating the composite with a **MixinsAttribute** attribute 
that has a specification of CSharpDeveloperMixin as the implementation type.
```C#
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    void Code();
}
```
That's all, we've finished creating the composite type.<br/>
Now we need to create a **CompositeContainer** which will handle two things:<br/><br/>
1. Craft the real implementation in runtime.<br/>
2. Act as a Dependency Injection Container that will resolve our type.<br/>

```C#
using System;
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

class Program
{
    static void Main(string[] args) {
        IDeveloper developer = null;
        var container = new CompositeContainer();

        container.Configure();
        developer = container.Resolve<IDeveloper>();
        developer.Code();
    }
}
```
The expected output should be "C# coding".<br/>
Your end result of the code should be similar to this:

```C#
using System;
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

namespace NCop.Samples
{   
    [TransientComposite]
    [Mixins(typeof(CSharpDeveloperMixin))]
    public interface IDeveloper
    {
        void Code();
    }

    public class CSharpDeveloperMixin : IDeveloper
    {
        public void Code() {
            Console.WriteLine("C#");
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
        }
    }
}
```
<a name="Atom"></a>
**Atom Composite** - The smallest composite type which acts as the mixin interface and the composite type   altogether.