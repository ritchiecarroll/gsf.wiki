# EnumExtensions Class
 

Defines extension methods related to enumerations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.EnumExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class EnumExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class EnumExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class EnumExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type EnumExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.EnumExtensions = function();

Type.createClass(
	'GSF.EnumExtensions');
```

The EnumExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetDescription">GetDescription</a></td><td>
Retrieves the description of the value that this <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> represents extracted from the <a href="http://msdn2.microsoft.com/en-us/library/xwb66ftt" target="_blank">DescriptionAttribute</a>, or the enumeration name if no description is available.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueByDescription">GetEnumValueByDescription</a></td><td>
Gets the enumeration of the specified *type* whose description matches this *description*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueByName">GetEnumValueByName</a></td><td>
Gets the enumeration value with the specified name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Object, Type, Object)</a></td><td>
Gets the enumeration constant for value, if defined in the enumeration, or a default value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object, Object)</a></td><td>
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_EnumExtensions_GetFormattedName">GetFormattedName</a></td><td>
Retrieves a formatted name of the value that this <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> represents for visual display.</td></tr></table>&nbsp;
<a href="#enumextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />