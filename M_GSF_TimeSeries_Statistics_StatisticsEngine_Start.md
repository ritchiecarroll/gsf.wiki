# StatisticsEngine.Start Method 
 

Starts the <a href="T_GSF_TimeSeries_Statistics_StatisticsEngine">StatisticsEngine</a> or restarts it if it is already running.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Starts the statistics engine or restarts it if it is already running.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public override void Start()
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Starts the statistics engine or restarts it if it is already running.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overrides Sub Start
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Starts the statistics engine or restarts it if it is already running.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual void Start() override
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Starts the statistics engine or restarts it if it is already running.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract Start : unit -> unit 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Starts the statistics engine or restarts it if it is already running.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override Start : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Start();
```


#### Implements
<a href="M_GSF_TimeSeries_Adapters_IAdapter_Start">IAdapter.Start()</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_StatisticsEngine">StatisticsEngine Class</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />