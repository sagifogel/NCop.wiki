An aspect that when applied on a method, inserts pieces of code before and after the execution of the method.<br/><br/>
In order to apply an aspect on a method or a property, the first thing you need to do is write the aspect itself.<br/>
You need to create a class that derives from one of these types:<br/>
* [OnActionBoundaryAspect](https://github.com/sagifogel/NCop/wiki/Action-Boundary-Aspect)
* [OnFunctionBoundaryAspect](https://github.com/sagifogel/NCop/wiki/Function-Boundary-Aspect)
<br/>

**NCop** differentiates between functions and subroutines the same way as the .NET delegates (System.Func&lt;T&gt; and System.Action).<br/><br/>
If you want to create an aspect for a subroutine (method that returns void in C# or Sub in VB) you will need to derive from **OnActionBoundaryAspect** and to derive from **OnFunctionBoundaryAspect** for a function.