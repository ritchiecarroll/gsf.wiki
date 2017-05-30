# DataSubscriber.OnDataStartTime Method 
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_DataStartTime">DataStartTime</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void OnDataStartTime(
	<a href="T_GSF_Ticks">Ticks</a> startTime
)
```

**VB**<br />
``` VB
Protected Sub OnDataStartTime ( 
	startTime As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
protected:
void OnDataStartTime(
	<a href="T_GSF_Ticks">Ticks</a> startTime
)
```

**F#**<br />
``` F#
member OnDataStartTime : 
        startTime : <a href="T_GSF_Ticks">Ticks</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnDataStartTime(startTime);
```


#### Parameters
&nbsp;<dl><dt>startTime</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Start time, in <a href="T_GSF_Ticks">Ticks</a>, of first measurement transmitted.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />