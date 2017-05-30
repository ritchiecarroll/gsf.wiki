# FastObjectFactory(*T*) Class
 

Quickly creates new objects based on specified type.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.FastObjectFactory(T)<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class FastObjectFactory<T>
where T : class, new()

```

**VB**<br />
``` VB
Public NotInheritable Class FastObjectFactory(Of T As {Class, New})
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, gcnew()
public ref class FastObjectFactory abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type FastObjectFactory<'T when 'T : not struct, new()> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of object to create quickly.</dd></dl>&nbsp;
The FastObjectFactory(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_FastObjectFactory_1_CreateObjectFunction">CreateObjectFunction</a></td><td>
Gets delegate that quickly creates new instance of the specified type.</td></tr></table>&nbsp;
<a href="#fastobjectfactory(*t*)-class">Back to Top</a>

## Remarks
You can use the alternate <a href="T_GSF_FastObjectFactory">FastObjectFactory</a> implementation if you only have the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of an object available (such as when you are using reflection).

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />