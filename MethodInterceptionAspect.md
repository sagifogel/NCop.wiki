An aspect that when applied on a method, intercepts invocations of this method.<br/><br/>
In order to apply an aspect on a method or a property, the first thing you need to do is write the aspect itself.<br/>
You need to create a class that derives from one of these types:<br/>
* [ActionInterceptionAspect](https://github.com/sagifogel/NCop/wiki/Action-Interception-Aspect)
* [FunctionInterceptionAspect](https://github.com/sagifogel/NCop/wiki/Function-Interception-Aspect)
<br/>

**NCop** differentiates between functions and subroutines the same way as the .NET delegates (System.Func&lt;T&gt; and System.Action).<br/><br/>
If you want to create an aspect for a subroutine (method that returns void in C# or Sub in VB) you will need to derive from **ActionInterceptionAspect** and to derive from **FunctionInterceptionAspect** for a function.