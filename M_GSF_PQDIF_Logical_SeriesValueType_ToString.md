# SeriesValueType.ToString Method 
 

Returns the name of the given series value type.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> seriesValueTypeID
)
```

**VB**<br />
``` VB
Public Shared Function ToString ( 
	seriesValueTypeID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> seriesValueTypeID
)
```

**F#**<br />
``` F#
static member ToString : 
        seriesValueTypeID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesValueType.ToString = function(seriesValueTypeID);
```


#### Parameters
&nbsp;<dl><dt>seriesValueTypeID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The GUID tag which identifies the series value type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The name of the given series value type.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_SeriesValueType">SeriesValueType Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />