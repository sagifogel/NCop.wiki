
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