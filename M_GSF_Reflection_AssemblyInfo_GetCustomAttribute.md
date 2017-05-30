# AssemblyInfo.GetCustomAttribute Method 
 

Gets the specified assembly attribute if it is exposed by the assembly.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yh3c6wh2" target="_blank">CustomAttributeData</a> GetCustomAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> attributeType
)
```

**VB**<br />
``` VB
Public Function GetCustomAttribute ( 
	attributeType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yh3c6wh2" target="_blank">CustomAttributeData</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/yh3c6wh2" target="_blank">CustomAttributeData</a>^ GetCustomAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ attributeType
)
```

**F#**<br />
``` F#
member GetCustomAttribute : 
        attributeType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yh3c6wh2" target="_blank">CustomAttributeData</a> 

```

**JavaScript**<br />
``` JavaScript
function GetCustomAttribute(attributeType);
```


#### Parameters
&nbsp;<dl><dt>attributeType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of the attribute to get.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yh3c6wh2" target="_blank">CustomAttributeData</a><br />The requested assembly attribute if it exists; otherwise null.

## Remarks
This method always returns `null` under Mono deployments.

## See Also


#### Reference
<a href="T_GSF_Reflection_AssemblyInfo">AssemblyInfo Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />