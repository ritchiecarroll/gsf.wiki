# StatisticsEngine.Register Method (IAdapter, String, String, String)
 

Registers the given adapter with the statistics engine as a source of statistics.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Register(
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sourceCategory,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sourceAcronym,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> statisticMeasurementNameFormat = "{}"
)
```

**VB**<br />
``` VB
Public Shared Sub Register ( 
	adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>,
	sourceCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	sourceAcronym As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional statisticMeasurementNameFormat As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "{}"
)
```

**C++**<br />
``` C++
public:
static void Register(
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^ adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sourceCategory, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sourceAcronym, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ statisticMeasurementNameFormat = L"{}"
)
```

**F#**<br />
``` F#
static member Register : 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> * 
        sourceCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        sourceAcronym : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?statisticMeasurementNameFormat : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _statisticMeasurementNameFormat = defaultArg statisticMeasurementNameFormat "{}"
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Statistics.StatisticsEngine.Register = function(adapter, sourceCategory, sourceAcronym, statisticMeasurementNameFormat);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a><br />The source of the statistics.</dd><dt>sourceCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The category of the statistics.</dd><dt>sourceAcronym</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The acronym used in signal references.</dd><dt>statisticMeasurementNameFormat (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Format string used to name statistic measurements for this source.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_StatisticsEngine">StatisticsEngine Class</a><br /><a href="Overload_GSF_TimeSeries_Statistics_StatisticsEngine_Register">Register Overload</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />