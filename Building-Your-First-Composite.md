Composites are the artifacts of **NCop** processing, And are composed from [Mixins](https://github.com/sagifogel/NCop/wiki/Mixins) and [Aspects](https://github.com/sagifogel/NCop/wiki/Aspects).


The smallest composite type is called **Atom Composite**.<br/>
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