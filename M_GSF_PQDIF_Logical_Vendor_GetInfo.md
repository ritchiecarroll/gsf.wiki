# Vendor.GetInfo Method 
 

Gets information about the vendor identified by the given ID.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Identifier">Identifier</a> GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> vendorID
)
```

**VB**<br />
``` VB
Public Shared Function GetInfo ( 
	vendorID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Identifier">Identifier</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Identifier">Identifier</a>^ GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> vendorID
)
```

**F#**<br />
``` F#
static member GetInfo : 
        vendorID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Identifier">Identifier</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.Vendor.GetInfo = function(vendorID);
```


#### Parameters
&nbsp;<dl><dt>vendorID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Globally unique identifier for the vendor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Identifier">Identifier</a><br />The information about the vendor.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_Vendor">Vendor Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />