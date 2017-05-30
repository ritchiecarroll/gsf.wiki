# DataGapRecoverer.LogDataGap Method 
 

Logs a new data gap for processing.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LogDataGap(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime,
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forceLog = false
)
```

**VB**<br />
``` VB
Public Function LogDataGap ( 
	startTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>,
	endTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>,
	Optional forceLog As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LogDataGap(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forceLog = false
)
```

**F#**<br />
``` F#
member LogDataGap : 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> * 
        ?forceLog : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _forceLog = defaultArg forceLog false
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function LogDataGap(startTime, endTime, forceLog);
```


#### Parameters
&nbsp;<dl><dt>startTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />Start time of data gap.</dd><dt>endTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />End time of data gap.</dd><dt>forceLog (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether to skip data gap validation and force the outage to be logged.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if data gap was logged for processing; otherwise, `false`.

## Remarks
Data gap will not be logged for processing if the *startTime* and *endTime* do not represent a valid time span for recovery according to <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MinimumRecoverySpan">MinimumRecoverySpan</a> and <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MaximumRecoverySpan">MaximumRecoverySpan</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />