Composites are the artifacts of **NCop** processing, and composed from [Mixins](https://github.com/sagifogel/NCop/wiki/Mixins) and [Aspects](https://github.com/sagifogel/NCop/wiki/Aspects).


The smallest composite type is called **Atom Composite** and it is basically a composite type that <br/>
composed of only one type.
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
Now IDeveloper can be detected as a composite but it has not implementation.<br/>
Let's create a new type that will implement IDeveloper.

```C#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C#");
    }
}
```
In order for **NCop** to apply the implementation of CSharpDeveloperMixin to IDeveloper, we need 
to introduce a Mixin.<br/> We do that by annotating the composite with a **MixinsAttribute** attribute 
that has a specification of CSharpDeveloperMixin as the implemented type.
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
That's all We've finish creating the composite type.<br/>
Now we need to create an NCopContainer which will handle two things
* Craft the real implmentation in runtime.
* Act as a DependencyInjection Container that will resolve are type.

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
        developer = container.TryResolve<IDeveloper>();
        developer.Code();
    }
}
```
The expected output should be "C#".