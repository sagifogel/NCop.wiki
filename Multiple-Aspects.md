Please refer to [`Adding your first Aspect`](https://github.com/sagifogel/NCop/wiki/Adding-your-first-Aspect) If you haven't read it yet.<br/><br/> 
**NCop** supports the option to run multiple aspects on the same method.<br/>
You just need to annotate the same method multiple times with your desired aspect.<br/><br/>
Lets define some aspects:
```c#
public class InterceptionAspectImpl: ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke");
        base.OnInvoke(args);
    }
}

public class AnotherInterceptionAspectImpl : ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke of AnotherInterceptionAspectImpl");
        base.OnInvoke(args);
    }
}

public class OnMethodBoundaryAspectImpl : OnActionBoundaryAspect
{
    public override void OnEntry(ActionExecutionArgs args) {
        Console.WriteLine("OnEntry");
        base.OnEntry(args);
    }

    public override void OnSuccess(ActionExecutionArgs args) {
        Console.WriteLine("OnSuccess");
        base.OnSuccess(args);
    }

    public override void OnException(ActionExecutionArgs args) {
        Console.WriteLine("OnException");
        base.OnException(args);
    }

    public override void OnExit(ActionExecutionArgs args) {
        Console.WriteLine("OnExit");
        base.OnExit(args);
    }
}
```
Lets annotate the method with multiple aspects of type `MethodInterceptionAspect`
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(AnotherInterceptionAspectImpl))]
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]
    void Code();
}
```
So for the code below:
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(AnotherInterceptionAspectImpl))]
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]
    void Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}

public class InterceptionAspectImpl : ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke");
        base.OnInvoke(args);
    }
}

public class AnotherInterceptionAspectImpl : ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke of AnotherInterceptionAspectImpl");
        base.OnInvoke(args);
    }
}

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
The expected output should be:<br/>
"OnInvoke"<br/>
"OnInvoke of AnotherInterceptionAspeImpl"<br/>
"C# coding"
***
For different [Method Aspects](https://github.com/sagifogel/NCop/wiki/Method-Aspects) types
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
And for the code below:
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]         
    [OnMethodBoundaryAspect(typeof(OnMethodBoundaryAspectImpl))]
    void Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}

public class InterceptionAspectImpl : ActionInterceptionAspect
{
    public override void OnInvoke(ActionInterceptionArgs args) {
        Console.WriteLine("OnInvoke");
        base.OnInvoke(args);
    }
}

public class OnMethodBoundaryAspectImpl : OnActionBoundaryAspect
{
    public override void OnEntry(ActionExecutionArgs args) {
        Console.WriteLine("OnEntry");
        base.OnEntry(args);
    }

    public override void OnSuccess(ActionExecutionArgs args) {
        Console.WriteLine("OnSuccess");
        base.OnSuccess(args);
    }

    public override void OnException(ActionExecutionArgs args) {
        Console.WriteLine("OnException");
        base.OnException(args);
    }

    public override void OnExit(ActionExecutionArgs args) {
        Console.WriteLine("OnExit");
        base.OnExit(args);
    }
}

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
The expected output should be:<br/>
"OnEntry"<br/>
"OnInvoke"<br/>
"C# coding"<br/>
"OnSuccess"<br/>
"OnExit"<br/>

You can also apply multiple aspects on [Property Aspects](https://github.com/sagifogel/NCop/wiki/Property-Aspects) and [Event Aspects](https://github.com/sagifogel/NCop/wiki/Event-Aspects)