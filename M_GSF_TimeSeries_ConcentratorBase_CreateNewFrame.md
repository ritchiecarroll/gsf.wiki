# ConcentratorBase.CreateNewFrame Method 
 

Creates a new <a href="T_GSF_TimeSeries_IFrame">IFrame</a> for the given *timestamp*.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_TimeSeries_IFrame">IFrame</a> CreateNewFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Protected Overridable Function CreateNewFrame ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="T_GSF_TimeSeries_IFrame">IFrame</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_TimeSeries_IFrame">IFrame</a>^ CreateNewFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
abstract CreateNewFrame : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> <a href="T_GSF_TimeSeries_IFrame">IFrame</a> 
override CreateNewFrame : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> <a href="T_GSF_TimeSeries_IFrame">IFrame</a> 
```

**JavaScript**<br />
``` JavaScript
function CreateNewFrame(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp for new <a href="T_GSF_TimeSeries_IFrame">IFrame</a> in <a href="T_GSF_Ticks">Ticks</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_IFrame">IFrame</a><br />New <a href="T_GSF_TimeSeries_IFrame">IFrame</a> at given *timestamp*.

## Remarks
Derived classes can override this method to create a new custom <a href="T_GSF_TimeSeries_IFrame">IFrame</a>. Default behavior creates a basic <a href="T_GSF_TimeSeries_Frame">Frame</a> to hold synchronized measurements.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />