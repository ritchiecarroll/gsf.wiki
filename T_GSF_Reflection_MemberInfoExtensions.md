# MemberInfoExtensions Class
 

Defines extensions methods related to <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> objects and derived types (e.g., <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>, <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>, <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a>, etc.).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Reflection.MemberInfoExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class MemberInfoExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class MemberInfoExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class MemberInfoExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type MemberInfoExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.MemberInfoExtensions = function();

Type.createClass(
	'GSF.Reflection.MemberInfoExtensions');
```

The MemberInfoExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_AttributeExists__2">AttributeExists(TMemberInfo, TAttribute)</a></td><td>
Returns a boolean flag that determines if the specified *TAttribute* exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_GetFriendlyClassName__1">GetFriendlyClassName(TMemberInfo)</a></td><td>
Gets the friendly class name of the provided <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, trimming generic parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttribute__1">TryGetAttribute(TMemberInfo)(TMemberInfo, String, Attribute)</a></td><td>
Attempts to get the specified *attribute* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttribute__1_1">TryGetAttribute(TMemberInfo)(TMemberInfo, Type, Attribute)</a></td><td>
Attempts to get the specified *attribute* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttribute__2">TryGetAttribute(TMemberInfo, TAttribute)(TMemberInfo, TAttribute)</a></td><td>
Attempts to get the specified *attribute* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttributes__1">TryGetAttributes(TMemberInfo)(TMemberInfo, String, Attribute[])</a></td><td>
Attempts to get the specified *attributes* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttributes__1_1">TryGetAttributes(TMemberInfo)(TMemberInfo, Type, Attribute[])</a></td><td>
Attempts to get the specified *attributes* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MemberInfoExtensions_TryGetAttributes__2">TryGetAttributes(TMemberInfo, TAttribute)(TMemberInfo, TAttribute[])</a></td><td>
Attempts to get the specified *attributes* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.</td></tr></table>&nbsp;
<a href="#memberinfoextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />