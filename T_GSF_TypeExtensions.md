# TypeExtensions Class
 

Extensions to all <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> objects.

Extensions to all <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> objects.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TypeExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class TypeExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class TypeExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class TypeExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type TypeExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TypeExtensions = function();

Type.createClass(
	'GSF.TypeExtensions');
```

The TypeExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_GetFriendlyClassName">GetFriendlyClassName</a></td><td>
Gets the friendly class name of the provided type, trimming generic parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_GetRootType">GetRootType</a></td><td>
Gets the root type in the inheritance hierarchy from which the specified *type* inherits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_IsNumeric">IsNumeric</a></td><td>
Determines if the specified type is a native structure that represents a numeric value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_LoadImplementations">LoadImplementations(Type)</a></td><td>
Loads public types from assemblies in the application binaries directory that implement the specified *type* either through class inheritance or interface implementation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_LoadImplementations_1">LoadImplementations(Type, Boolean)</a></td><td>
Loads public types from assemblies in the application binaries directory that implement the specified *type* either through class inheritance or interface implementation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_LoadImplementations_2">LoadImplementations(Type, String)</a></td><td>
Loads public types from assemblies in the specified *binariesDirectory* that implement the specified *type* either through class inheritance or interface implementation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TypeExtensions_LoadImplementations_3">LoadImplementations(Type, String, Boolean, Boolean)</a></td><td>
Loads public types from assemblies in the specified *binariesDirectory* that implement the specified *type* either through class inheritance or interface implementation.</td></tr></table>&nbsp;
<a href="#typeextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />