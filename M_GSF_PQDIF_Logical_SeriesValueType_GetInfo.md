# SeriesValueType.GetInfo Method 
 

Gets information about the series value type identified by the given ID.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Identifier">Identifier</a> GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> seriesValueTypeID
)
```

**VB**<br />
``` VB
Public Shared Function GetInfo ( 
	seriesValueTypeID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Identifier">Identifier</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Identifier">Identifier</a>^ GetInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> seriesValueTypeID
)
```

**F#**<br />
``` F#
static member GetInfo : 
        seriesValueTypeID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Identifier">Identifier</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesValueType.GetInfo = function(seriesValueTypeID);
```


#### Parameters
&nbsp;<dl><dt>seriesValueTypeID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The identifier for the series value type.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Identifier">Identifier</a><br />Information about the series value type.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_SeriesValueType">SeriesValueType Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />