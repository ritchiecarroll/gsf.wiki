# DataGapRecoverer.RecoveryProcessingInterval Property 
 

Gets or sets the data recovery processing interval, in whole milliseconds, to use in the temporal data subscription when recovering data for an <a href="T_GSF_IO_Outage">Outage</a>.<br /> A value of `-1` indicates the default processing interval will be requested.<br /> A value of `0` indicates data will be processed as fast as possible.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RecoveryProcessingInterval { get; set; }
```

**VB**<br />
``` VB
Public Property RecoveryProcessingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RecoveryProcessingInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member RecoveryProcessingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_RecoveryProcessingInterval();
function set_RecoveryProcessingInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
With the exception of the values of -1 and 0, the RecoveryProcessingInterval value specifies the desired historical data playback processing interval in milliseconds. This is basically a delay, or timer interval, over which to process data. Setting this value to -1 means to use the default processing interval while setting the value to 0 means to process data as fast as possible, i.e., as fast as the historian can query the data. Depending on the available bandwidth, this parameter may need to be adjusted such that the data being recovered does not adversely interfere with the ongoing transmission of real-time data.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />