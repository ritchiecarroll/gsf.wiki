# FastObjectFactory Class
 

Quickly creates new objects based on specified type.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.FastObjectFactory<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class FastObjectFactory
```

**VB**<br />
``` VB
Public NotInheritable Class FastObjectFactory
```

**C++**<br />
``` C++
public ref class FastObjectFactory abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type FastObjectFactory =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.FastObjectFactory = function();

Type.createClass(
	'GSF.FastObjectFactory');
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_FastObjectFactory_GetCreateObjectFunction">GetCreateObjectFunction(Type)</a></td><td>
Gets delegate that creates new instance of the *type*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_FastObjectFactory_GetCreateObjectFunction__1">GetCreateObjectFunction(T)(Type)</a></td><td>
Gets delegate of specified return type that creates new instance of the *type*.</td></tr></table>&nbsp;
<a href="#fastobjectfactory-class">Back to Top</a>

## Remarks
FastObjectFactory should be used when you only have the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of an object available (such as when you are using reflection), otherwise you should use the generic <a href="T_GSF_FastObjectFactory_1">FastObjectFactory(T)</a>.

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />