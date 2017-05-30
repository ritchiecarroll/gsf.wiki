# ImmediateMeasurements.DefineTaggedMeasurements Method 
 

Defines tagged measurements from a data table.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void DefineTaggedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> taggedMeasurements
)
```

**VB**<br />
``` VB
Public Sub DefineTaggedMeasurements ( 
	taggedMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>
)
```

**C++**<br />
``` C++
public:
void DefineTaggedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>^ taggedMeasurements
)
```

**F#**<br />
``` F#
member DefineTaggedMeasurements : 
        taggedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function DefineTaggedMeasurements(taggedMeasurements);
```


#### Parameters
&nbsp;<dl><dt>taggedMeasurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">System.Data.DataTable</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> to use for defining the tagged measurements.</dd></dl>

## Remarks
Expects <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> based tag field to be aliased as "Tag" and <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based measurement ID field to be aliased as "ID".

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />