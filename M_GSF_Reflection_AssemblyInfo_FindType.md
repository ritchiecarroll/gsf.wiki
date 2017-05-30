# AssemblyInfo.FindType Method 
 

Finds the specified *typeName* searching through all loaded assemblies.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> FindType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> typeName
)
```

**VB**<br />
``` VB
Public Shared Function FindType ( 
	typeName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ FindType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ typeName
)
```

**F#**<br />
``` F#
static member FindType : 
        typeName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.AssemblyInfo.FindType = function(typeName);
```


#### Parameters
&nbsp;<dl><dt>typeName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Fully qualified type name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> found; otherwise `null`.

## See Also


#### Reference
<a href="T_GSF_Reflection_AssemblyInfo">AssemblyInfo Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />