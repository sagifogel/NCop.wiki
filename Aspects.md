Aspects aims to increase modularity by allowing the separation of cross-cutting concerns.

###### Defined by Wikipedia:
> Aspect-oriented programming entails breaking down program logic into distinct parts (so-called concerns, cohesive areas of functionality). Nearly all programming paradigms support some level of grouping and encapsulation of concerns into separate, independent entities by providing abstractions (e.g., functions, procedures, modules, classes, methods) that can be used for implementing, abstracting and composing these concerns. But some concerns defy these forms of implementation and are called crosscutting concerns because they "cut across" multiple abstractions in a program.

<br/>Let's say that you need to measure the elapsed time for a method in a specific class.<br/> You'll probably construct a new StopWatch object, call Start method before the code is executed and at the end of the code you'll call the Stop method.<br/>
```C#
public interface IDeveloper
{
    void Code();
}

public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        var stopwatch = new Stopwatch();

        stopwatch.Start();
        Console.WriteLine("C# coding");
        stopwatch.Stop();
        Console.WriteLine("Elapsed Ticks: {0}", stopwatch.ElapsedTicks);
    }
}
```
Now you've decided to implement the same pattern in other parts of the system you'll probably find yourself duplicating the code.<br/>
When it comes to coding the same operation in different areas of the system you can call it crosscutting concern because it "cut across" multiple areas.<br/><br/>
Another problem that lies within the solution is that you mix code that reflects your domain/business intentions and pure technical code that hinders the visibility of domain code.<br/>
Aspects abstracts the actual technical code within distinct parts (classes) which lets you focus on the business code while encapsulating the technical code in a different class.<br/><br/>
First we need to create the Aspect:
```c#
public class StopwatchInterceptionAspect : ActionInterceptionAspect
{
    private readonly Stopwatch stopwatch = null;

    public StopwatchInterceptionAspect() {
        stopwatch = new Stopwatch();
    }

    public override void OnInvoke(ActionInterceptionArgs args) {
        stopwatch.Restart();
        base.OnInvoke(args);
        stopwatch.Stop();
        Console.WriteLine("Elapsed Ticks: {0}", stopwatch.ElapsedTicks);
    }
}
```
We need to create a composite type.<br/>
For this purpose and symplicity we will choose to apply the [Atom Composite](https://github.com/sagifogel/NCop/wiki/Building-Your-First-Composite) approach by annotating the IDeveloper with **TransientCompositeAttribute** attribute.
```c#
using NCop.Composite.Framework;

[TransientComposite]
public interface IDeveloper
{
    void Code();
}
```
We need to refactor the code by removing all the stopwatch related code that hinders the business logic.
```c#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
Applying the aspect can be done using an aspect attribute like **MethodInterceptionAspectAttribue** attribute and supplying the type of the aspect.
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(StopwatchInterceptionAspect))]
    void Code();
}
```
We also need to refactor the code by removing all the stopwatch related code that hinders the business logic.<br/>
```c#
public class CSharpDeveloperMixin : IDeveloper
{
    public void Code() {
        Console.WriteLine("C# coding");
    }
}
```
The last thing that we have to do is create a **CompositeContainer** which will handle two things:<br/><br/>
1. Craft the real implmentation in runtime.<br/>
2. Act as a Dependency Injection Container that will resolve our type.<br/>
```C#
using System;
using NCop.Mixins.Framework;
using NCop.Composite.Framework;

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
 "C# coding"<br/>
 "Elapsed Ticks: [Number of ticks]"<br/>
Your end result of the code should be similar to this:

```C#
using System;
using NCop.Mixins.Framework;
using NCop.Composite.Framework;
using NCop.Aspects.Framework;
using System.Diagnostics;

namespace NCop.Samples
{
    [TransientComposite]
    [Mixins(typeof(CSharpDeveloperMixin))]
    public interface IDeveloper
    {
        [MethodInterceptionAspect(typeof(StopwatchInterceptionAspect))]
        void Code();
    }

    public class CSharpDeveloperMixin : IDeveloper
    {
        public void Code() {
            Console.WriteLine("C# coding");
        }
    }

    public class StopwatchInterceptionAspect : ActionInterceptionAspect
    {
        private readonly Stopwatch stopwatch = null;

        public StopwatchInterceptionAspect() {
            stopwatch = new Stopwatch();
        }

        public override void OnInvoke(ActionInterceptionArgs args) {
            stopwatch.Restart();
            base.OnInvoke(args);
            stopwatch.Stop();
            Console.WriteLine("Elapsed Ticks: {0}", stopwatch.ElapsedTicks);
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
}
```