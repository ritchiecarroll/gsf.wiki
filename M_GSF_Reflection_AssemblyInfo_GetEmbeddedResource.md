# AssemblyInfo.GetEmbeddedResource Method 
 

Gets the specified embedded resource from the assembly.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> GetEmbeddedResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceName
)
```

**VB**<br />
``` VB
Public Function GetEmbeddedResource ( 
	resourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ GetEmbeddedResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceName
)
```

**F#**<br />
``` F#
member GetEmbeddedResource : 
        resourceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> 

```

**JavaScript**<br />
``` JavaScript
function GetEmbeddedResource(resourceName);
```


#### Parameters
&nbsp;<dl><dt>resourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The full name (including the namespace) of the embedded resource to get.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The embedded resource.

## See Also


#### Reference
<a href="T_GSF_Reflection_AssemblyInfo">AssemblyInfo Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />