# Angle.Average Method 
 

Calculates an average of the specified sequence of <a href="T_GSF_Units_Angle">Angle</a> values.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_Angle">Angle</a> Average(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Units_Angle">Angle</a>> source
)
```

**VB**<br />
``` VB
Public Shared Function Average ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Units_Angle">Angle</a>)
) As <a href="T_GSF_Units_Angle">Angle</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_Angle">Angle</a> Average(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Units_Angle">Angle</a>>^ source
)
```

**F#**<br />
``` F#
static member Average : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Units_Angle">Angle</a>> -> <a href="T_GSF_Units_Angle">Angle</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Angle.Average = function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Units_Angle">Angle</a>)<br />Sequence of <a href="T_GSF_Units_Angle">Angle</a> values over which to calculate average.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Angle">Angle</a><br />Average of the specified sequence of <a href="T_GSF_Units_Angle">Angle</a> values.

## Remarks
For Angles that wrap, e.g., between -180 and +180, this algorithm takes the wrapping into account when calculating the average.

## See Also


#### Reference
<a href="T_GSF_Units_Angle">Angle Structure</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />