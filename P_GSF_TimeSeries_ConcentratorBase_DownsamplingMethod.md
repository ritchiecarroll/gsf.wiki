# ConcentratorBase.DownsamplingMethod Property 
 

Gets or sets the <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> to be used by the concentrator.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> DownsamplingMethod { get; set; }
```

**VB**<br />
``` VB
Public Property DownsamplingMethod As <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> DownsamplingMethod {
	<a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> get ();
	void set (<a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> value);
}
```

**F#**<br />
``` F#
member DownsamplingMethod : <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DownsamplingMethod();
function set_DownsamplingMethod(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>

## Remarks
The down-sampling method determines the algorithm to use if input is being received at a higher-resolution than the defined output.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />