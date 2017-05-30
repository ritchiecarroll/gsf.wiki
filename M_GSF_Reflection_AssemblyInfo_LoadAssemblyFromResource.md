# AssemblyInfo.LoadAssemblyFromResource Method 
 

Loads the specified assembly that is embedded as a resource in the assembly.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>]
public static void LoadAssemblyFromResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> assemblyName
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>>
Public Shared Sub LoadAssemblyFromResource ( 
	assemblyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>]
static void LoadAssemblyFromResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ assemblyName
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>>]
static member LoadAssemblyFromResource : 
        assemblyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.AssemblyInfo.LoadAssemblyFromResource = function(assemblyName);
```


#### Parameters
&nbsp;<dl><dt>assemblyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the assembly to load.</dd></dl>

## Remarks
Note that this function cannot be used to load GSF.Core itself, since this is where function resides.

## See Also


#### Reference
<a href="T_GSF_Reflection_AssemblyInfo">AssemblyInfo Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />