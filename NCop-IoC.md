**NCop** IoC is based on [`Funq`](http://funq.codeplex.com/) - which was adopted because of its excellent performance and memory characteristics.<br/> **NCop**'s version of Funq has been enhanced with Expression-based Auto-wiring using the `System.Linq.Expressions` namespace, resulting in a compiled factory per registration, which means no reflective invocations at all.

If you so wish, you can still select to use your favourite IoC by creating an `INCopDependencyContainerAdapter` for them. See below for examples of adapters for popular IoC's.

##Using another IoC container
```c#
public interface INCopDependencyContainerAdapter : INCopDependencyContainer, INCopRegistry
{
}

public interface INCopRegistry
{
    void Register(Type concreteType, Type serviceType, string name = null);
}

public interface INCopDependencyContainer : INCopDependencyResolver, ICanCreateChildContainer
{
}

public interface INCopDependencyResolver : IDisposable
{
	void Configure();
	TService Resolve<TService>();
	TService TryResolve<TService>();
	TService ResolveNamed<TService>(string name);
	TService TryResolveNamed<TService>(string name);
}

public interface ICanCreateChildContainer
{
    INCopDependencyContainer CreateChildContainer();
}
```
###Use structureMap
```c#
public class StructureMapAdapter : INCopDependencyContainerAdapter
{
    private readonly IContainer container = null;

    public StructureMapAdapter() {
        container = ObjectFactory.Container;
    }

    private StructureMapAdapter(IContainer container) {
        this.container = container;
    }

    public void Configure() { }

    public TService Resolve<TService>() {
        return container.GetInstance<TService>();
    }

    public TService TryResolve<TService>() {
        return container.TryGetInstance<TService>();
    }

    public TService ResolveNamed<TService>(string name) {
        return container.GetInstance<TService>(name);
    }

    public TService TryResolveNamed<TService>(string name) {
        return container.TryGetInstance<TService>(name);
    }

    public void Dispose() {
        container.Dispose();
    }

    public INCopDependencyContainer CreateChildContainer() {
        return new StructureMapAdapter(container.GetNestedContainer());
    }

    public void Register(Type concreteType, Type serviceType, string name = null) {
        container.Configure(x => {
            var ctor = concreteType.GetConstructors()[0];
            var @params = ctor.GetParameters();
            var use = x.For(serviceType)
                       .Use(concreteType);

            if (!string.IsNullOrEmpty(name)) {
                use.Named(name);
            }

            foreach (var item in @params) {
                use.CtorDependency<object>(item.Name);
            }
        });
    }
}
```
