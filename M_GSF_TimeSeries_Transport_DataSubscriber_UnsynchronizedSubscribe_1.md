# DataSubscriber.UnsynchronizedSubscribe Method (Boolean, Boolean, String, String, Boolean, Double, Double, Boolean, String, String, String, Int32, String, Int32)
 

**Note: This API is now obsolete.**

Subscribes (or re-subscribes) to a data publisher for an unsynchronized set of data points.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Preferred method uses SubscriptionInfo object to subscribe.", 
	false)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UnsynchronizedSubscribe(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> compactFormat,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> throttled,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filterExpression,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dataChannel = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime = true,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime = 10,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime = 5,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useLocalClockAsRealTime = false,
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
Public Overridable Function UnsynchronizedSubscribe ( 
	compactFormat As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	throttled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	filterExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional dataChannel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional includeTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional lagTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 10,
	Optional leadTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 5,
	Optional useLocalClockAsRealTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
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
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UnsynchronizedSubscribe(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> compactFormat, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> throttled, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filterExpression, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dataChannel = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime = 10, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime = 5, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useLocalClockAsRealTime = false, 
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
abstract UnsynchronizedSubscribe : 
        compactFormat : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        throttled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dataChannel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?includeTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?useLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?stopTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?constraintParameters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?processingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?waitHandleNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?waitHandleTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _dataChannel = defaultArg dataChannel null
        let _includeTime = defaultArg includeTime true
        let _lagTime = defaultArg lagTime 10
        let _leadTime = defaultArg leadTime 5
        let _useLocalClockAsRealTime = defaultArg useLocalClockAsRealTime false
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
override UnsynchronizedSubscribe : 
        compactFormat : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        throttled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dataChannel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?includeTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?useLocalClockAsRealTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?stopTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?constraintParameters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?processingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?waitHandleNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?waitHandleTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _dataChannel = defaultArg dataChannel null
        let _includeTime = defaultArg includeTime true
        let _lagTime = defaultArg lagTime 10
        let _leadTime = defaultArg leadTime 5
        let _useLocalClockAsRealTime = defaultArg useLocalClockAsRealTime false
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
function UnsynchronizedSubscribe(compactFormat, throttled, filterExpression, dataChannel, includeTime, lagTime, leadTime, useLocalClockAsRealTime, startTime, stopTime, constraintParameters, processingInterval, waitHandleNames, waitHandleTimeout);
```


#### Parameters
&nbsp;<dl><dt>compactFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines if the compact measurement format should be used. Set to `false` for full fidelity measurement serialization; otherwise set to `true` for bandwidth conservation.</dd><dt>throttled</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines if data should be throttled at a set transmission interval or sent on change.</dd><dt>filterExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Filtering expression that defines the measurements that are being subscribed.</dd><dt>dataChannel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Desired UDP return data channel connection string to use for data packet transmission. Set to `null` to use TCP channel for data transmission.</dd><dt>includeTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean value that determines if time is a necessary component in streaming data.</dd><dt>lagTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />When *throttled* is `true`, defines the data transmission speed in seconds (can be sub-second).</dd><dt>leadTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />When *throttled* is `true`, defines the allowed time deviation tolerance to real-time in seconds (can be sub-second).</dd><dt>useLocalClockAsRealTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When *throttled* is `true`, defines boolean value that determines whether or not to use the local clock time as real-time. Set to `false` to use latest received measurement timestamp as real-time.</dd><dt>startTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines a relative or exact start time for the temporal constraint to use for historical playback.</dd><dt>stopTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines a relative or exact stop time for the temporal constraint to use for historical playback.</dd><dt>constraintParameters (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines any temporal parameters related to the constraint to use for historical playback.</dd><dt>processingInterval (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Defines the desired processing interval milliseconds, i.e., historical play back speed, to use when temporal constraints are defined.</dd><dt>waitHandleNames (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Comma separated list of wait handle names used to establish external event wait handles needed for inter-adapter synchronization.</dd><dt>waitHandleTimeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum wait time for external events, in milliseconds, before proceeding.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if subscribe transmission was successful; otherwise `false`.

## Remarks

When the *startTime* or *stopTime* temporal processing constraints are defined (i.e., not `null`), this specifies the start and stop time over which the subscriber session will process data. Passing in `null` for the *startTime* and *stopTime* specifies the subscriber session will process data in standard, i.e., real-time, operation.

With the exception of the values of -1 and 0, the *processingInterval* value specifies the desired historical playback data processing interval in milliseconds. This is basically a delay, or timer interval, over which to process data. Setting this value to -1 means to use the default processing interval while setting the value to 0 means to process data as fast as possible.

The *startTime* and *stopTime* parameters can be specified in one of the following formats:
&nbsp;<table><tr><th>Time Format</th><th>Format Description</th></tr><tr><td>12-30-2000 23:59:59.033</td><td>Absolute date and time.</td></tr><tr><td>*</td><td>Evaluates to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-20s</td><td>Evaluates to 20 seconds before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-10m</td><td>Evaluates to 10 minutes before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1h</td><td>Evaluates to 1 hour before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1d</td><td>Evaluates to 1 day before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_UnsynchronizedSubscribe">UnsynchronizedSubscribe Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />