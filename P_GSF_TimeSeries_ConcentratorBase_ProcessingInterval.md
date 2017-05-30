# ConcentratorBase.ProcessingInterval Property 
 

Gets or sets the desired processing interval, in milliseconds, for the adapter.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ProcessingInterval { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ProcessingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ProcessingInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
abstract ProcessingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override ProcessingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessingInterval();
function set_ProcessingInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks

This property is normally only used when you need the concentrator to send data at faster than real-time speeds, e.g., faster than the defined <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a>. A use case would be pushing historical data through the concentrator where you want to sort and publish data as quickly as possible.

With the exception of the values of -1 and 0, this value specifies the desired processing interval for data, e.g., a timer interval, over which to process data. A value of -1 means to use the default processing interval, i.e., use the <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a>, while a value of 0 means to process data as fast as possible.

From a real-time perspective the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> defines its general processing interval based on the defined <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a> property. The frames per second property, however, is more than a basic processing interval since it is used to define the intervals in one second that will become the time sorting destination "buckets" used by the concentrator irrespective of the data rate of the incoming data. As an example, if the frames per second of the concentrator is set to 30 and the source data rate is 60fps, then data will be down-sampled to 30 frames of sorted incoming data but the assigned processing interval will be used to publish the frames at the specified rate.

The implemented functionality of the process interval property will be to respond to values in the following way:
&nbsp;<table><tr><th>Value</th><th>Response</th></tr><tr><td>< 0</td><td>In this case the default processing interval has been requested, as a result the <a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a> will be set to `false` and the concentrator processing interval will be defined based on the currently defined <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a> property, e.g., if the frames per second is 30 the processing interval will be 33.33ms.</td></tr><tr><td>0</td><td>In this case the processing interval has been defined to process data as fast as possible, as a result the <a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a> property will be set to `true` and <a href="P_GSF_TimeSeries_ConcentratorBase_UsePrecisionTimer">UsePrecisionTimer</a> property will be set to `false`. With a processing interval of zero data is expected to flow into the concentrator as quick as it can be provided. The <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a> property will still be used to sort data by time into appropriate frames, but the concentrator will use the reception time of the measurements against the defined lag-time to make sure needed data has arrived before publication and frames will be published at the same rate of data arrival.</td></tr><tr><td>> 0</td><td>In this case a specific processing interval has been defined for processing data, as a result both the <a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a> and <a href="P_GSF_TimeSeries_ConcentratorBase_UsePrecisionTimer">UsePrecisionTimer</a> properties will be set to `true`. With a specifically defined processing interval, data is expected to flow into the concentrator at a similar rate. The <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a> property will still be used to sort data by time into appropriate frames, but the concentrator will use the reception time of the measurements against the defined lag-time to make sure needed data has arrived before publication and frames will be published on the specified interval. If multiple frames are ready for publication when the processing interval executes, then all the ready frames will be published sequentially as quickly as possible.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />