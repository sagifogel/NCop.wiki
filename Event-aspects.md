An Aspect that, when applied on an event, intercepts invocations of its Add, Remove and the actual invocation.<br/>
In order to apply an aspect for an event the first thing you need to do is write the aspect itself.<br/>
You need to create a class that derives from one of these types:<br/>
* [`EventActionInterceptionAspect`](https://github.com/sagifogel/NCop/wiki/Event-Action-Aspect)
* [`EventFunctionInterceptionAspect`](https://github.com/sagifogel/NCop/wiki/Event-Function-Aspect)
<br/>

**NCop** differentiates between functions and subroutines the same way as the .NET delegates (`System.Func<T>, System.Action`).<br/><br/>
If you want to create an event aspect for a subroutine (method that returns void in C# or Sub in VB) you will need to derive from `EventActionInterceptionAspect` and to derive from `EventFunctionInterceptionAspect` for a function  event.<br/><br/>
**NCop** supports events that has up until 8 parameters:<br/>
For [`EventActionInterceptionAspect`](https://github.com/sagifogel/NCop/wiki/Event-Action-Aspect)<br/>
```C#
EventActionInterceptionAspect
EventActionInterceptionAspect<TArg1>
EventActionInterceptionAspect<TArg1, TArg2>
EventActionInterceptionAspect<TArg1, TArg2, TArg3>
EventActionInterceptionAspect<TArg1, TArg2, TArg3, TArg4>
EventActionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5>
EventActionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6>
EventActionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7>
EventActionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8>
```
For [`EventFunctionInterceptionAspect`](https://github.com/sagifogel/NCop/wiki/Event-Function-Aspect)<br/>
```C#
EventFunctionInterceptionAspect<TResult>
EventFunctionInterceptionAspect<TArg1, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TResult>
EventFunctionInterceptionAspect<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult>
```