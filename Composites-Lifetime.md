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
`Per Thread` - Only one composite object instance will be created on a per-thread basis.
```c#
[PerThreadComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}

```

`Per http request` - A new object is created for each HTTP request.<br/>
(Will throw a LifetimeStragtegyException in case HttpContext.Current is null)
```c#
[PerHttpRequestComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}
```

`Per hybrid request` - `PerHttpRequestComposite` or `PerThreadComposite`<br/> (depends on the context).

```c#
[PerHybridRequestComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper : IDisposable
{
    void Code();
}
```