Composite Oriented Programming strive for decoupling and separation of concerns which is not addressed by Object Oriented.<br/>
As a person we have multiple roles/tasks in life. <br/>
For example a person could be a developer and a musician. <br/>
We will be able to accomplish this decoupling by introducing multiple mixins.<br/><br/>
We will define these roles as types and implement each role as mixin.
```C#
public interface IDeveloper
{
    void Code();
}

public interface IMusician
{
    void Play();
}

public interface IPerson : IDeveloper, IMusician
{
}
```
Now we need to define concrete types that will implement each interface.<br/>
`IPerson` will serve the role of the composite.<br/>
We need to define concrete types only for `IDeveloper` and `IMusician`, **NCop** will do the rest and craft the 
`IPerson` composite.<br/><br/>
Let's define the concrete types.
```C#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}

public class GuitarPlayerMixin : IMusician
{
    public void Play() {
        Console.WriteLine("I am playing C# accord with Fender Telecaster");
    }
}
```

We need to order **NCop** to match between interfaces and implementations using `MixinsAttribute` attribute.<br/>

```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
public interface IPerson : IDeveloper, IMusician
{
}
```
That's all, we've finished creating the composite type.<br/>
Now we need to create a `CompositeContainer` which will handle two things:

1. Craft the real implementation for `IPerson` in runtime.
2. Act as a Dependency Injection Container that will resolve our type.

```C#
using System;
using NCop.Composite.Framework;
using NCop.Mixins.Framework;

namespace NCop.Samples
{
	class Program
	{
		static void Main(string[] args) {
			IPerson person = null;
			var container = new CompositeContainer();

			container.Configure();
			person = container.Resolve<IPerson>();
			person.Code();
                        person.Play();
		}
	}
}
```
The expected output should be<br/>
"C# coding"<br/>
"Playing C# accord with Fender Telecaster"<br/>
Your end result of the code should be similar to this:

```C#
using System;
using NCop.Composite.Framework;
using NCop.Mixins.Framework;

namespace NCop.Samples
{
	[TransientComposite]
	[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
	public interface IPerson : IDeveloper, IMusician
	{
	}

	public interface IDeveloper
	{
		void Code();
	}

	public interface IMusician
	{
		void Play();
	}

	public class GuitarPlayerMixin : IMusician
	{
		public void Play() {
			Console.WriteLine("Playing C# accord with Fender Telecaster");
		}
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
			person.Play();
		}
	}
}
```