# IFrame.LastSortedMeasurement Property 
 

Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> LastSortedMeasurement { get; set; }
```

**VB**<br />
``` VB
Property LastSortedMeasurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ LastSortedMeasurement {
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ get ();
	void set (<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ value);
}
```

**F#**<br />
``` F#
abstract LastSortedMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LastSortedMeasurement();
function set_LastSortedMeasurement(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>

## Remarks

This value is used to help monitor slow moving measurements that are being sorted into the <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.

Implementers need only track the value.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_IFrame">IFrame Interface</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />