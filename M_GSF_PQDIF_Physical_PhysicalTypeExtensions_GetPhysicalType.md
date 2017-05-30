# PhysicalTypeExtensions.GetPhysicalType Method 
 

Gets the physical type that most closely maps to the given type.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> GetPhysicalType(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type
)
```

**VB**<br />
``` VB
Public Shared Function GetPhysicalType ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> GetPhysicalType(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type
)
```

**F#**<br />
``` F#
static member GetPhysicalType : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.PhysicalTypeExtensions.GetPhysicalType = function(type);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type to be converted to a PQDIF physical type.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a><br />The physical type that most closely maps to the given type.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_PhysicalTypeExtensions">PhysicalTypeExtensions Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />