# AssemblyLoadedVersionNumber Class
 

Maintains a version number that increments every time an <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> AssemblyLoad event is raised.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Reflection.AssemblyLoadedVersionNumber<br />
**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class AssemblyLoadedVersionNumber
```

**VB**<br />
``` VB
Public NotInheritable Class AssemblyLoadedVersionNumber
```

**C++**<br />
``` C++
public ref class AssemblyLoadedVersionNumber abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type AssemblyLoadedVersionNumber =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.AssemblyLoadedVersionNumber = function();

Type.createClass(
	'GSF.Reflection.AssemblyLoadedVersionNumber');
```

The AssemblyLoadedVersionNumber type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Reflection_AssemblyLoadedVersionNumber_VersionNumber">VersionNumber</a></td><td>
The number of times that the AppDomains's assembly could have changed; initial value starts at 1.</td></tr></table>&nbsp;
<a href="#assemblyloadedversionnumber-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />