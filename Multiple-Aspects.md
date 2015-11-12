Please refer to [`Adding your first Aspect`](https://github.com/sagifogel/NCop/wiki/Adding-your-first-Aspect) If you haven't read it yet.<br/><br/> 
**NCop** supports the option to run multiple aspects on the same method.<br/>
You just need to annotate the same method multiple times with your desired aspect.
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]
    [MethodInterceptionAspect(typeof(AnotherInterceptionAspectImpl))]
    void Code();
}

public class InterceptionAspectImpl: ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke of AnInterceptionAspect");
        base.OnInvoke(args);
    }
}

public class AnotherInterceptionAspectImpl : ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke of AnotherInterceptionAspect");
        base.OnInvoke(args);
    }
}
```

You can also mix different [Method Aspects](https://github.com/sagifogel/NCop/wiki/Method-Aspects)
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]         
    [OnMethodBoundaryAspect(typeof(OnMethodBoundaryAspectImpl))]
    void Code();
}
```
And apply multiple aspects on [Property Aspects](https://github.com/sagifogel/NCop/wiki/Property-Aspects) and [Event Aspects](https://github.com/sagifogel/NCop/wiki/Event-Aspects)