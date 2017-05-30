# StatisticsEngine.Unregister Method 
 

Unregisters the given source, removing it from the list of statistic sources so that it no longer generates statistics.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Unregister(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> source
)
```

**VB**<br />
``` VB
Public Shared Sub Unregister ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
static void Unregister(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ source
)
```

**F#**<br />
``` F#
static member Unregister : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Statistics.StatisticsEngine.Unregister = function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The adapter to be unregistered with the statistics engine.</dd></dl>

## Remarks
Sources that implement <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> do not need to explicitly unregister themselves from the statistics engine. The engine automatically unregisters them by attaching to the <a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a> event.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_StatisticsEngine">StatisticsEngine Class</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />