# DataGapRecoverer.DataMonitoringInterval Property 
 

Gets or sets the interval, in seconds, over which the data monitor will check for new data.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Time">Time</a> DataMonitoringInterval { get; set; }
```

**VB**<br />
``` VB
Public Property DataMonitoringInterval As <a href="T_GSF_Units_Time">Time</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Units_Time">Time</a> DataMonitoringInterval {
	<a href="T_GSF_Units_Time">Time</a> get ();
	void set (<a href="T_GSF_Units_Time">Time</a> value);
}
```

**F#**<br />
``` F#
member DataMonitoringInterval : <a href="T_GSF_Units_Time">Time</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataMonitoringInterval();
function set_DataMonitoringInterval(value);
```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Value cannot be zero or a negative number.</td></tr></table>

## Remarks
Once a connection is established a timer is enabled to monitor for new incoming data. The data monitoring timer exists to make sure data is being received so that the process of recovery does not wait endlessly for data that may never come because of a possible error in the recovery process. The DataMonitoringInterval allows the consumer to adjust the interval over which the timer will check for new incoming data. 
It will take some time, perhaps a couple of seconds, to start the temporal subscription and begin the process of recovering data for an <a href="T_GSF_IO_Outage">Outage</a>. Make sure the value for DataMonitoringInterval is sufficiently large enough to handle any initial delays in data transmission.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />