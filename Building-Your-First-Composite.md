Composites are the artifacts of **NCop** processing.<br/>
Composites are a combination of [Mixins](https://github.com/sagifogel/NCop/wiki/Mixins) and [Aspects](https://github.com/sagifogel/NCop/wiki/Aspects).



The first thing that we have to do is define an interface.

```C#
public interface IDeveloper
{
    void Code();
}
```
In order for **NCop** to identify this type as a composite<br/>
we should annotate the type with **TransientCompositeAttribute**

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
In order for **NCop** to apply the implementation of CSharpDeveloperMixin to IDeveloper we need <br/>
to introduce a Mixin. We do that by annotating the composite with a **MixinsAttribute**. <br/>
with a specification that implemented type is going to be CSharpDeveloperMixin 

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