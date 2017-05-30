# Frame.LastSortedMeasurement Property 
 

Gets or sets reference to last measurement that was sorted into this <a href="T_GSF_TimeSeries_Frame">Frame</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> LastSortedMeasurement { get; set; }
```

**VB**<br />
``` VB
Public Property LastSortedMeasurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ LastSortedMeasurement {
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ get () sealed;
	void set (<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract LastSortedMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> with get, set
override LastSortedMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_LastSortedMeasurement();
function set_LastSortedMeasurement(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>

#### Implements
<a href="P_GSF_TimeSeries_IFrame_LastSortedMeasurement">IFrame.LastSortedMeasurement</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Frame">Frame Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />