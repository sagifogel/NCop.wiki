###Building a composite<br/>
In order to create a composite type **NCop** generates proxies at runtime using `System.Reflection.Emit` namespace.<br/>This results in proxies that are very efficient that require no reflective invocations.<br/>
**NCop** object composition is done by implementing the [`Decorator pattern`](http://en.wikipedia.org/wiki/Decorator_pattern)<br/>
###### Defined by Wikipedia:
> _In object-oriented programming, the decorator pattern (also known as Wrapper, an alternative naming shared with the Adapter pattern) is a design pattern that allows behavior to be added to an individual object, either statically or dynamically, without affecting the behavior of other objects from the same class._


Each proxy can decorate multiple target objects, thus allowing the notion of multiple inheritance ([`Mixins`](https://github.com/sagifogel/NCop/wiki/Mixins)).<br/>
Let's say that the composite will be constructed from `IDeveloper` and `IMusician` interfaces.<br/>
```C#
public interface IDeveloper
{
    void Code();
}

public interface IMusician
{
    void Play();
}
```
Each interface will have it's implementation:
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
Order **NCop** to match between interfaces and implementations using `MixinsAttribute` attribute:

```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
public interface IPerson : IDeveloper, IMusician
{
}
```
By applying the `Mixins` attribute to `IPerson` **NCop** builds at runtime new proxy type that implements `IPerson`.<br/>The new type will hold two fields in correspondence to the implemented types like the example below.<br/>
Each method of the proxy will delegate the call to the target method. 


```C#
public class PersonImpl : IPerson
{     
    private IMusician musician = null;
    private IDeveloper developer = null;
    
    public PersonImpl() {
        musician = new GuitarPlayerMixin();
        developer = new CSharpDeveloperMixin();
    }
     
    public void Code() {
        developer.Code(); 
    }

    public void Play() {
        musician.Play();
    }
}
```

##Applying an aspect<br/>
**NCop** delegates each method/property call from the proxy to a target object, thus allowing the possibility to intercepts the actual target invocation ([`Aspects`](https://github.com/sagifogel/NCop/wiki/Aspects)).<br/>

```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(StopwatchInterceptionAspect))]
    void Code();
}
```

By applying the aspect to the method, **NCop** calls the aspect instance which then calls the target method of the decorated object like the example below:

```c#
public class StopwatchInterceptionAspect : ActionInterceptionAspect
{    
    public virtual void OnInvoke(ActionInterceptionArgs args) {
        /// Will call the target method of the decorated object - developer.Code();
        args.Proceed();
    }
} 

public class PersonImpl : IPerson
{     
    private IMusician musician = null;
    private IDeveloper developer = null;
    
    public PersonImpl() {
        musician = new GuitarPlayerMixin();
        developer = new CSharpDeveloperMixin();
    }
    .
    .
    .
    public void Code() {
        var aspectArgs = new ActionInterceptionArgs(developer)
        AspectsRepository.stopwatchInterceptionAspectInstance.OnInvoke(aspectArgs);
    }
}
```