# QuantityCharacteristic.GetInfo Method 
 

Gets information about the quantity characteristic identified by the given ID.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Identifier">Identifier</a> GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> quantityCharacteristicID
)
```

**VB**<br />
``` VB
Public Shared Function GetInfo ( 
	quantityCharacteristicID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Identifier">Identifier</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Identifier">Identifier</a>^ GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> quantityCharacteristicID
)
```

**F#**<br />
``` F#
static member GetInfo : 
        quantityCharacteristicID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Identifier">Identifier</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.QuantityCharacteristic.GetInfo = function(quantityCharacteristicID);
```


#### Parameters
&nbsp;<dl><dt>quantityCharacteristicID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The identifier for the quantity characteristic.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Identifier">Identifier</a><br />Inforamtion about the quantity characteristic.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_QuantityCharacteristic">QuantityCharacteristic Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />