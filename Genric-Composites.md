**NCop** allows to create composites that inherit from generic types.<br/>
Lets create a `ICSharpDeveloper` that implements a generic `IDeveloper<T>`.
```c#
public interface IDeveloper<T>
{
    string Code();
}

public abstract class CILLanguage
{
    public abstract string Name { get; }
}

public class CSharpLanguage : CILLanguage
{
    public override string Name {
        get {
            return "C#";
        }
    }
}

public interface ICSharpDeveloper : IDeveloper<CSharpLanguage>
{
}
```
Now we can create a mixin that implements IDeveloper<CSharpLanguage> and annotate the `ICSharpDeveloper` to create the composite.
```C#

public class GenericCSharpDeveloperImpl : IDeveloper<CSharpLanguage>
{
    public string Code() {
        return new CSharpLanguage().Name;
    }
}

[TransientComposite]
[Mixins(typeof(GenericCSharpDeveloperImpl))]
public interface ICSharpDeveloper : IDeveloper<CSharpLanguage>
{
}
```