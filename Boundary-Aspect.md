An aspect that when applied on a method, inserts pieces of code before and after the execution of the method.<br/><br/>
In order to apply an aspect on a method or a property, the first thing you need to do is write the aspect itself.<br/>
In order to do it you first need to create a class that derives from one of these types:<br/>
* [OnActionBoundaryAspect](https://github.com/sagifogel/NCop/wiki/Action-Boundary-Aspect)
* [OnFunctionBoundaryAspect](https://github.com/sagifogel/NCop/wiki/Function-Boundary-Aspect)<br/><br/>
**NCop** differentiates between functions and subroutines the same way as the .NET delegates (System.Func&lt;T&gt; and System.Action).<br/>
Let's apply the aspect on the same type that we've created in the [[Atom Composite]] example.

```C#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
We want to apply the aspect on the 'Code' subroutine (it does not returns a value), therefore we need to create a new aspect that is derived from OnActionBoundaryAspect.<br/>

```C#
public class StopwatchInterceptionAspect : OnActionBoundaryAspect
{
    private readonly Stopwatch stopwatch = null;

    public StopwatchInterceptionAspect() {
        stopwatch = new Stopwatch();
    }
}
```

If the Code subroutine accepted one parameter of type string

```C#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code(string language);
}
```
then our aspect would derive from OnActionBoundaryAspect&lt;string&gt;

```C#
public class StopwatchInterceptionAspect : OnActionBoundaryAspect<string>
{
}
```
When you derive from a boundary aspect you'll get the option to insert pieces of code in several points in the program (a.k.a join points):
```C#
public class StopwatchInterceptionAspect : OnActionBoundaryAspect<string>
{
private readonly Stopwatch stopwatch = null;

    public StopwatchInterceptionAspect() {
        stopwatch = new Stopwatch();
    }

    public override void OnEntry(ActionExecutionArgs args) { }

    public override void OnException(ActionExecutionArgs args) { }

    public override void OnExit(ActionExecutionArgs args) { }

    public override void OnSuccess(ActionExecutionArgs args) { }
}
```
1. OnEntry - Called before the execution of the method.
2. OnSuccess - Called when the execution of the methodis done executing and there were no exceptions.
3. OnException - Called when an unhandled exception has been raised.
4. OnExit - Called after the execution of the method.