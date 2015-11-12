Please refer to [`Multiple Aspects`](https://github.com/sagifogel/NCop/wiki/Multiple-Aspects) If you haven't read it yet.<br/><br/>
Aspects can be prioritized by applying the `AspectPriority` variable to the aspect attribute.<br/>
Lets say that you want to apply two aspects on the same method, the first is of type `OnMethodBoundaryAspect` and<br/> the second is of type `MethodInterceptionAspect`.<br/><br/>
**Please note that by default `OnMethodBoundaryAspect` has a precedence over `MethodInterceptionAspect`**.<br/>
```C#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl))]
    [OnMethodBoundaryAspect(typeof(OnMethodBoundaryAspectImpl))]
    void Code();
}
```
The expected output should be:<br/>
"OnEntry"<br/>
"OnInvoke"<br/>
"C# coding"<br/>
"OnSuccess"<br/>
"OnExit"<br/><br/>

By setting the priority using the `AspectPriority` we can change the order of execution of the aspects:
```c#
[TransientComposite]
[Mixins(typeof(CSharpDeveloperMixin))]
public interface IDeveloper
{
    [MethodInterceptionAspect(typeof(InterceptionAspectImpl), AspectPriority = 1)]
    [OnMethodBoundaryAspect(typeof(OnMethodBoundaryAspectImpl), AspectPriority = 2)]
    void Code();
}
```
Now the expected output should be:<br/>
"OnInvoke"<br/>
"OnEntry"<br/>
"C# coding"<br/>
"OnSuccess"<br/>
"OnExit"<br/>