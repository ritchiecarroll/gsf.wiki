# Equipment.GetInfo Method 
 

Gets information about the equipment identified by the given ID.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Identifier">Identifier</a> GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> equipmentID
)
```

**VB**<br />
``` VB
Public Shared Function GetInfo ( 
	equipmentID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Identifier">Identifier</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Identifier">Identifier</a>^ GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> equipmentID
)
```

**F#**<br />
``` F#
static member GetInfo : 
        equipmentID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Identifier">Identifier</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.Equipment.GetInfo = function(equipmentID);
```


#### Parameters
&nbsp;<dl><dt>equipmentID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The identifier for the equipment.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Identifier">Identifier</a><br />Information about the equipment.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_Equipment">Equipment Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />