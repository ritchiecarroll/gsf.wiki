# Equipment.ToString Method 
 

Converts the given equpiment ID to a string containing the name of the equipment.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> equipmentID
)
```

**VB**<br />
``` VB
Public Shared Function ToString ( 
	equipmentID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> equipmentID
)
```

**F#**<br />
``` F#
static member ToString : 
        equipmentID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.Equipment.ToString = function(equipmentID);
```


#### Parameters
&nbsp;<dl><dt>equipmentID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The ID of the equipment to be converted to a string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string containing the name of the equipment with the given ID.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_Equipment">Equipment Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />