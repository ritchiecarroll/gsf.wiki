# DataSubscriber.RemotelySynchronizedSubscribe Method 
 

**Note: This API is now obsolete.**

Subscribes (or re-subscribes) to a data publisher for a remotely synchronized set of data points.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Preferred method uses SubscriptionInfo object to subscribe.", 
	false)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RemotelySynchronizedSubscribe(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> compactFormat,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filterExpression,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dataChannel = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useLocalClockAsRealTime = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreBadTimestamps = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowSortsByArrival = true,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> timeResolution = 10000,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowPreemptivePublishing = true,
	<a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> downsamplingMethod = <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>.LastReceived,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> startTime = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> stopTime = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> constraintParameters = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processingInterval = -1,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> waitHandleNames = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> waitHandleTimeout = 0
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Preferred method uses SubscriptionInfo object to subscribe.", 
	false)>
Public Overridable Function RemotelySynchronizedSubscribe ( 
	compactFormat As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	framesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	lagTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	leadTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	filterExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional dataChannel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional useLocalClockAsRealTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional ignoreBadTimestamps As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional allowSortsByArrival As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional timeResolution As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a> = 10000,
	Optional allowPreemptivePublishing As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional downsamplingMethod As <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> = <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>.LastReceived,
	Optional startTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional stopTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional constraintParameters As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional processingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1,
	Optional waitHandleNames As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional waitHandleTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"Preferred method uses SubscriptionInfo object to subscribe.", 
	false)]
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RemotelySynchronizedSubscribe(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> compactFormat, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filterExpression, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dataChannel = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useLocalClockAsRealTime = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreBadTimestamps = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowSortsByArrival = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> timeResolution = 10000, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowPreemptivePublishing = true, 
	<a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> downsamplingMethod = <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>::LastReceived, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ startTime = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ stopTime = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ constraintParameters = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processingInterval = -1, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ waitHandleNames = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> waitHandleTimeout = 0
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Preferred method uses SubscriptionInfo object to subscribe.", 
	false)>]
abstract RemotelySynchronizedSubscribe : 
        compactFormat : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        framesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dataChannel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?useLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?ignoreBadTimestamps : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?allowSortsByArrival : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?timeResolution : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        ?allowPreemptivePublishing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?downsamplingMethod : <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> * 
        ?startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?stopTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?constraintParameters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?processingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?waitHandleNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?waitHandleTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _dataChannel = defaultArg dataChannel null
        let _useLocalClockAsRealTime = defaultArg useLocalClockAsRealTime false
        let _ignoreBadTimestamps = defaultArg ignoreBadTimestamps false
        let _allowSortsByArrival = defaultArg allowSortsByArrival true
        let _timeResolution = defaultArg timeResolution 10000
        let _allowPreemptivePublishing = defaultArg allowPreemptivePublishing true
        let _downsamplingMethod = defaultArg downsamplingMethod <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>.LastReceived
        let _startTime = defaultArg startTime null
        let _stopTime = defaultArg stopTime null
        let _constraintParameters = defaultArg constraintParameters null
        let _processingInterval = defaultArg processingInterval -1
        let _waitHandleNames = defaultArg waitHandleNames null
        let _waitHandleTimeout = defaultArg waitHandleTimeout 0
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Preferred method uses SubscriptionInfo object to subscribe.", 
	false)>]
override RemotelySynchronizedSubscribe : 
        compactFormat : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        framesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dataChannel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?useLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?ignoreBadTimestamps : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?allowSortsByArrival : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?timeResolution : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        ?allowPreemptivePublishing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?downsamplingMethod : <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> * 
        ?startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?stopTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?constraintParameters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?processingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?waitHandleNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?waitHandleTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _dataChannel = defaultArg dataChannel null
        let _useLocalClockAsRealTime = defaultArg useLocalClockAsRealTime false
        let _ignoreBadTimestamps = defaultArg ignoreBadTimestamps false
        let _allowSortsByArrival = defaultArg allowSortsByArrival true
        let _timeResolution = defaultArg timeResolution 10000
        let _allowPreemptivePublishing = defaultArg allowPreemptivePublishing true
        let _downsamplingMethod = defaultArg downsamplingMethod <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a>.LastReceived
        let _startTime = defaultArg startTime null
        let _stopTime = defaultArg stopTime null
        let _constraintParameters = defaultArg constraintParameters null
        let _processingInterval = defaultArg processingInterval -1
        let _waitHandleNames = defaultArg waitHandleNames null
        let _waitHandleTimeout = defaultArg waitHandleTimeout 0
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function RemotelySynchronizedSubscribe(compactFormat, framesPerSecond, lagTime, leadTime, filterExpression, dataChannel, useLocalClockAsRealTime, ignoreBadTimestamps, allowSortsByArrival, timeResolution, allowPreemptivePublishing, downsamplingMethod, startTime, stopTime, constraintParameters, processingInterval, waitHandleNames, waitHandleTimeout);
```


#### Parameters
&nbsp;<dl><dt>compactFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines if the compact measurement format should be used. Set to `false` for full fidelity measurement serialization; otherwise set to `true` for bandwidth conservation.</dd><dt>framesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The desired number of data frames per second.</dd><dt>lagTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Allowed past time deviation tolerance, in seconds (can be sub-second).</dd><dt>leadTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Allowed future time deviation tolerance, in seconds (can be sub-second).</dd><dt>filterExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Filtering expression that defines the measurements that are being subscribed.</dd><dt>dataChannel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Desired UDP return data channel connection string to use for data packet transmission. Set to `null` to use TCP channel for data transmission.</dd><dt>useLocalClockAsRealTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines whether or not to use the local clock time as real-time.</dd><dt>ignoreBadTimestamps (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines if bad timestamps (as determined by measurement's timestamp quality) should be ignored when sorting measurements.</dd><dt>allowSortsByArrival (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Gets or sets flag that determines whether or not to allow incoming measurements with bad timestamps to be sorted by arrival time.</dd><dt>timeResolution (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Gets or sets the maximum time resolution, in ticks, to use when sorting measurements by timestamps into their proper destination frame.</dd><dt>allowPreemptivePublishing (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Gets or sets flag that allows system to preemptively publish frames assuming all expected measurements have arrived.</dd><dt>downsamplingMethod (Optional)</dt><dd>Type: <a href="T_GSF_TimeSeries_DownsamplingMethod">GSF.TimeSeries.DownsamplingMethod</a><br />Gets the total number of down-sampled measurements processed by the concentrator.</dd><dt>startTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines a relative or exact start time for the temporal constraint to use for historical playback.</dd><dt>stopTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines a relative or exact stop time for the temporal constraint to use for historical playback.</dd><dt>constraintParameters (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines any temporal parameters related to the constraint to use for historical playback.</dd><dt>processingInterval (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Defines the desired processing interval milliseconds, i.e., historical play back speed, to use when temporal constraints are defined.</dd><dt>waitHandleNames (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Comma separated list of wait handle names used to establish external event wait handles needed for inter-adapter synchronization.</dd><dt>waitHandleTimeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum wait time for external events, in milliseconds, before proceeding.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if subscribe transmission was successful; otherwise `false`.

## Remarks

When the *startTime* or *stopTime* temporal processing constraints are defined (i.e., not `null`), this specifies the start and stop time over which the subscriber session will process data. Passing in `null` for the *startTime* and *stopTime* specifies the subscriber session will process data in standard, i.e., real-time, operation.

With the exception of the values of -1 and 0, the *processingInterval* value specifies the desired historical playback data processing interval in milliseconds. This is basically a delay, or timer interval, over which to process data. Setting this value to -1 means to use the default processing interval while setting the value to 0 means to process data as fast as possible.

The *startTime* and *stopTime* parameters can be specified in one of the following formats:
&nbsp;<table><tr><th>Time Format</th><th>Format Description</th></tr><tr><td>12-30-2000 23:59:59.033</td><td>Absolute date and time.</td></tr><tr><td>*</td><td>Evaluates to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-20s</td><td>Evaluates to 20 seconds before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-10m</td><td>Evaluates to 10 minutes before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1h</td><td>Evaluates to 1 hour before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1d</td><td>Evaluates to 1 day before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />