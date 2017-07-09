Composites are the artifacts of **NCop** processing.<br/>
Composites are a combination of [`Mixins`](https://github.com/sagifogel/NCop/wiki/Mixins) and [`Aspects`](https://github.com/sagifogel/NCop/wiki/Aspects).<br/>
In order to create a composite type **NCop** generates proxies at runtime using `System.Reflection.Emit` namespace.<br/>This results in proxies that are very efficient that require no reflective invocations.<br/>

For a more detailed information on how this process is done please refer to [`How does it work?`](https://github.com/sagifogel/NCop/wiki/How-does-it-work%3F).<br/>

**Advanced Topics**
 - [[Composites lifetime]]
 - [[Down casting composites]]
 - [[Disposing composites]]
 - [[Dependable mixins]]
 - [[Generic composites]]
 - [[Covariant composites]]