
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
  
For each mixin/implementation **NCop** will register also a new entry in the [IoC container](https://github.com/sagifogel/NCop/wiki/NCop-IoC) `IDeveloper -> CSharpDeveloperMixin`.<br/>
The entry is basically a compiled factory for the mixin:
```c#
Func<IMusician> musicianFactory = () => new GuitarPlayerMixin();
Func<IDeveloper> developerFactory = () => new CSharpDeveloperMixin();
```
Each mixin is instantiated using its default parameterless constructor.<br/>
**NCop** uses the IoC container in order to inject the dependent mixins to the composite.<br/>
```c#
var musician = container.Resolve<IMusician>();
var developer = container.Resolve<IDeveloper>();
var person = container.Resolve<IPerson>(developer, musician);
```
By choosing the injection pattern and not creating a direct instantiation of the mixin within the composite, <br/> **NCop** supports the  possibility to register complex object graphs for each mixin.
