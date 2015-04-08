Composites are the artifacts of **NCop** processing.<br/>
Composites are a combination of [`Mixins`](https://github.com/sagifogel/NCop/wiki/Mixins) and [`Aspects`](https://github.com/sagifogel/NCop/wiki/Aspects).<br/>
In order to create a composite type **NCop** generates proxies at runtime using `System.Reflection.Emit` namespace.<br/>This results in proxies that are very efficient that require no reflective invocations.<br/>

For a more detailed information on how this process is done please refer to [`How does it work?`](https://github.com/sagifogel/NCop/wiki/How-does-it-work%3F).<br/>
###Composite Lifetime
After **NCop** is done crafting the composite type it registers the new type in the [IoC](https://github.com/sagifogel/NCop/wiki/NCop-IoC).<br/>
Currently **NCop** supports two types of composite lifecycle:

`Transient` - A new object is created for each logical request.
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}

```

`Singleton` - Only one composite object instance will be created.

```c#
[SingletonComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}
```

When **NCop** crafts the proxy object it builds it with a specific constructor which accepts all mixin types.
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin), typeof(GuitarPlayerMixin))]
public interface IPerson : IDeveloper, IMusician
{
}

/// Proxy
public class PersonImpl : IPerson
{
    private readonly IMusician musician = null;
    private readonly IDeveloper developer = null;

    public PersonImpl(IDeveloper developer, IMusician musician)
    {
        this.musician = musician;
        this.developer = developer;
    }
}
```
  
For each mixin/implementation **NCop** will register also a new entry in the [IoC container](https://github.com/sagifogel/NCop/wiki/NCop-IoC) (e.g. `IDeveloper -> CSharpDeveloperMixin`)