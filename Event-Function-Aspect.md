Let's change a bit the contract that we've created in the [`Atom Composite`](https://github.com/sagifogel/NCop/wiki/Building-Your-First-Composite) example by adding a `OnCodeCompleted` event.

```C#
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    event Func<string> OnCodeCompleted;
    string Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public event Func<string> OnCodeCompleted;

    public string Code() {
        var onCodeCompleted = OnCodeCompleted;

        Console.WriteLine("C# coding");

        if (onCodeCompleted != null) {
            return onCodeCompleted();
        }

        return string.Empty;
    }
}
```
We want to apply the aspect on the `OnCodeCompleted` event therefore we need to create a new aspect that is derived from `EventFunctionInterceptionAspect`.<br/>

When you derive from an event interception aspect you'll get the option to insert pieces of code in several points in the program (a.k.a join points):<br/>

1. OnAddHandler - Called when a new delegate is added to this event.
2. OnInvokeHandler - Called when the event to which the current aspect is applied is fired.
3. OnRemoveHandler - Called when a delegate is removed from this event.

Each code piece is called advice. Let's write some code on each advice.

```C#
public class SimpleEventInterceptionAspect : EventFunctionInterceptionAspect<string>
{
    public override void OnAddHandler(EventFunctionInterceptionArgs<string> args) {
        Console.WriteLine("OnAddHandler");
        args.ProceedAddHandler();
    }

    public override void OnInvokeHandler(EventFunctionInterceptionArgs<string> args) {
        Console.WriteLine("OnInvokeHandler");
        args.ProceedInvokeHandler();
    }

    public override void OnRemoveHandler(EventFunctionInterceptionArgs<string> args) {
        Console.WriteLine("OnRemoveHandler");
        args.ProceedRemoveHandler();
    }
}
```
In order for **NCop** to apply `SimpleEventInterceptionAspect` as an aspect we need to annotate the `OnCodeCompleted` event with `EventInterceptionAspectAttribute` attribute.

```C#
using NCop.Mixins.Framework;
using NCop.Composite.Framework;
using NCop.Aspects.Framework;

[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [EventInterceptionAspect(typeof(SimpleEventInterceptionAspect))]
    event Func<string> OnCodeCompleted;

    string Code();
}
```
An aspect can be placed also on the Mixin's property.
```c#
public class CSharpDeveloperMixin : IDeveloper
{
    [EventInterceptionAspect(typeof(SimpleEventInterceptionAspect))]
    public event Func<string> OnCodeCompleted;

    public string Code() {
        var onCodeCompleted = OnCodeCompleted;

        Console.WriteLine("C# coding");

        if (onCodeCompleted != null) {
            return onCodeCompleted();
        }

        return string.Empty;
    }
}
```
The last thing that we have to do is create a `CompositeContainer` which will handle two things:<br/><br/>
1. Craft the real implementation in runtime.<br/>
2. Act as a Dependency Injection Container that will resolve our type.<br/>
```C#
using System;
using NCop.Aspects.Framework;
using NCop.Composite.Framework;
using NCop.Mixins.Framework;

internal class Program
{
    private static void Main(string[] args) {
        IDeveloper developer = null;
        var container = new CompositeContainer();
        Func<string> codeCompletionAction = () => "Code Completed";

        container.Configure();
        developer = container.Resolve<IDeveloper>();
        developer.OnCodeCompleted += codeCompletionAction;
        Console.WriteLine(developer.Code());
        developer.OnCodeCompleted -= codeCompletionAction;
    }
}
```
The expected output should be:<br/>
 "OnAddHandler"<br>
 "C# coding"<br>
 "OnInvokeHandler"<br>
 "Code Completed"<br>
 "OnRemoveHandler<br>
Your end result of the code should be similar to this:

```C#
using NCop.Aspects.Framework;
using NCop.Composite.Framework;
using NCop.Mixins.Framework;
using System;

namespace NCop.Samples
{
    [TransientComposite]
    [Mixins(typeof(CSharpDeveloperMixin))]
    public interface IDeveloper
    {
        [EventInterceptionAspect(typeof(SimpleEventInterceptionAspect))]
        event Func<string> OnCodeCompleted;

        string Code();
    }

    public class CSharpDeveloperMixin : IDeveloper
    {
        public event Func<string> OnCodeCompleted;

        public string Code() {
            var onCodeCompleted = OnCodeCompleted;

            Console.WriteLine("C# coding");

            if (onCodeCompleted != null) {
                return onCodeCompleted();
            }

            return string.Empty;
        }
    }

    public class SimpleEventInterceptionAspect : EventFunctionInterceptionAspect<string>
    {
        public override void OnAddHandler(EventFunctionInterceptionArgs<string> args) {
            Console.WriteLine("OnAddHandler");
            args.ProceedAddHandler();
        }

        public override void OnInvokeHandler(EventFunctionInterceptionArgs<string> args) {
            Console.WriteLine("OnInvokeHandler");
            args.ProceedInvokeHandler();
        }

        public override void OnRemoveHandler(EventFunctionInterceptionArgs<string> args) {
            Console.WriteLine("OnRemoveHandler");
            args.ProceedRemoveHandler();
        }
    }

    internal class Program
    {
        private static void Main(string[] args) {
            IDeveloper developer = null;
            var container = new CompositeContainer();
            Func<string> codeCompletionAction = () => "Code Completed";

            container.Configure();
            developer = container.Resolve<IDeveloper>();
            developer.OnCodeCompleted += codeCompletionAction;
            Console.WriteLine(developer.Code());
            developer.OnCodeCompleted -= codeCompletionAction;
        }
    }
}
```