A mixin is an interface with implemented methods.<br/> 
Mixins exists in .NET in the form of object oriented interfaces implementation.

###### Defined by Wikipedia:
> _In object-oriented programming languages, a mixin is a class which contains a combination of methods from other classes. How such a combination is done depends on the language, but it is not by inheritance. If a combination contains all methods of combined classes it is equivalent to multiple inheritance._

**NCop** allows the notion of multiple inheritance as opposed to .NET object oriented.<br/>
Mixins fits well with the concept of composition over inheritance.<br/>

####Single mixin example
Let's create a new interface type that will inherit its functionality using a mixin.<br/>
The first thing that we have to do is define an interface and a class that implements the interface. 
```C#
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
```
Now we need to define a composite type.
```C#
public interface IPerson : IDeveloper
{
}
```
In order for **NCop** to match between interface and implementation we need to annotate the interface with 
a **MixinsAttribute** attribute.<br/>
Please note that we used **TransientCompositeAttribute** attribute to indicate that IPerson is a composite type.
```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IPerson : IDeveloper
{
}
```
That's all we've finished creating the composite type.<br/>
Now we need to create an **CompositeContainer** which will handle two things:<br/>
1. Craft the real implmentation in runtime.<br/>
2. Act as a Dependency Injection Container that will resolve our type.<br/>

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
			Console.WriteLine("C#");
		}
	}

	class Program
	{
		static void Main(string[] args) {
			IPerson developer = null;
			var container = new CompositeContainer();

			container.Configure();
			developer = container.Resolve<IPerson>();
			developer.Code();
		}
	}
}
```
####Mutliple mixins example
Now Let's create a new interface type that will inherit its functionality using multiple mixins.<br/>
Composite Oriented Programming strive for decoupling and separation of concerns which does not addressed by Object Oriented.<br/>
As a person we have multiple roles/tasks in life. <br/>
For example a person could be a developer and a musician. <br/>
Let's define these roles as types.<br/>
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
IPerson will serve the role of the composite.<br/>
We need to define concrete types only for IDeveloper and IMusician **NCop** will do the rest and craft the 
IPerson composite.<br/>
Let's define the concrete types.
```C#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C#");
    }
}

public class GuitarPlayerMixin : IMusician
{
    public void Play() {
        Console.WriteLine("I am playing C# accord with Fender Telecaster");
    }
}
```

Again we need to order **NCop** to match between interfaces and implementations using **MixinsAttribute** attribute.<br/>

```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
public interface IPerson : IDeveloper, IMusician
{
}
```
Again we need to create an **CompositeContainer**.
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
			Console.WriteLine("I am playing C# accord with Fender Telecaster");
		}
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
			IPerson developer = null;
			var container = new CompositeContainer();

			container.Configure();
			developer = container.Resolve<IPerson>();
			developer.Code();
		}
	}
}
```