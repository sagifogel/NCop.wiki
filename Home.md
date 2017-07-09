**What is NCop?**

**NCop** is a framework that implements Composite/Aspect Oriented Programming that encapsulates the concepts of [`Mixins`](https://github.com/sagifogel/NCop/wiki/Mixins), [`Aspects`](https://github.com/sagifogel/NCop/wiki/Aspects) and [`Dependency Injection`](https://github.com/sagifogel/NCop/wiki/NCop-IoC), using the standard .NET.

**Documentation**

1. Getting Started
    - [Building your first composite (Atom)](https://github.com/sagifogel/NCop/wiki/Building-Your-First-Composite)
    - [[Adding your first Aspect]]

2. Documentation
    1. [[Mixins]]
          - [[Mixin as a composite]]
          - [[Single mixin]]
          - [[Mutliple mixins]]
    2. [[Aspects]]
          - [[Method aspects]]
             - [Boundary aspect](https://github.com/sagifogel/NCop/wiki/OnMethodBoundaryAspect)
                 - [[Action boundary aspect]]
                 - [[Function boundary aspect]]
             - [Interception aspect](https://github.com/sagifogel/NCop/wiki/MethodInterceptionAspect)
                 - [[Action interception aspect]]
                 - [[Function interception aspect]]               
          - [[Property aspects]]
          - [[Event aspects]]  
             - [[Event action aspect]]     
             - [[Event function aspect]]    
          - [[Multiple Aspects]] 
          - [[Aspects priority]] 
    3. [[Composites]]
        - [[Composites lifetime]]
        - [[Down casting composites]]
        - [[Disposing composites]]
        - [[Dependable mixins]]
        - [[Generic composites]]
        - [[Covariant composites]]
3. [[How does it work?]]
4. [[NCop IoC]]
5. [[Roadmap]]