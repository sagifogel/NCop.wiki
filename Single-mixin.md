Let's create a new interface type that will inherit its functionality using a single mixin.<br/>
The first thing that we have to do is define an interface and a class that implements the interface. 
```C#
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
Now we need to define a composite type.<br/>
**IPerson** will act as the composite type.<br/>
In order for **NCop** to identify this type as a composite we should annotate the type with **TransientCompositeAttribute** attribute.
```C#
[TransientComposite]
public interface IPerson : IDeveloper
{
}
```
In order for **NCop** to match between interface and implementation we need to annotate the composite type with 
a **MixinsAttribute** attribute.<br/>
```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IPerson : IDeveloper
{
}
```
That's all, we've finished creating the composite type.<br/>
Now we need to create a **CompositeContainer** which will handle two things:<br/><br/>
1. Craft the real implmentation for **IPerson** in runtime.<br/>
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
using NCop.Composite.Framework;
using NCop.Mixins.Framework;

namespace NCop.Samples
{
	[TransientComposite]
	[Mixins(typeof(CSharpDeveloperMixin))]
	public interface IPerson : IDeveloper
	{
	}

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

	class Program
	{
		static void Main(string[] args) {
			IPerson person = null;
			var container = new CompositeContainer();

			container.Configure();
			person = container.Resolve<IPerson>();
			person.Code();
		}
	}
}
```