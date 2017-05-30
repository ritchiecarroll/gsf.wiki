# BitwiseCast Class
 

Defines specialized bitwise integer data type conversion functions


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.BitwiseCast<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class BitwiseCast
```

**VB**<br />
``` VB
Public NotInheritable Class BitwiseCast
```

**C++**<br />
``` C++
public ref class BitwiseCast abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type BitwiseCast =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast = function();

Type.createClass(
	'GSF.BitwiseCast');
```

The BitwiseCast type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToInt16">ToInt16</a></td><td>
Performs proper bitwise conversion between unsigned and signed value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToInt24">ToInt24</a></td><td>
Performs proper bitwise conversion between unsigned and signed value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToInt32">ToInt32</a></td><td>
Performs proper bitwise conversion between unsigned and signed value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToInt64">ToInt64</a></td><td>
Performs proper bitwise conversion between unsigned and signed value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToUInt16">ToUInt16</a></td><td>
Performs proper bitwise conversion between signed and unsigned value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToUInt24">ToUInt24</a></td><td>
Performs proper bitwise conversion between signed and unsigned value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToUInt32">ToUInt32</a></td><td>
Performs proper bitwise conversion between signed and unsigned value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitwiseCast_ToUInt64">ToUInt64</a></td><td>
Performs proper bitwise conversion between signed and unsigned value</td></tr></table>&nbsp;
<a href="#bitwisecast-class">Back to Top</a>

## Remarks
This class allows for proper bitwise casting between signed and unsigned integers. It may be most useful in languages that do not allow override of numerical overflow checks. For example, C# provides an "unchecked" keyword to allow for bitwise casting, but VB.NET does not.

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />