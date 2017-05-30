# StatisticsExporter.GetStatistics Method 
 

Returns the calculated <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> from buffered data of the specified *export*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> GetStatistics(
	<a href="T_GSF_Historian_Exporters_Export">Export</a> export
)
```

**VB**<br />
``` VB
Protected Overridable Function GetStatistics ( 
	export As <a href="T_GSF_Historian_Exporters_Export">Export</a>
) As <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a>^ GetStatistics(
	<a href="T_GSF_Historian_Exporters_Export">Export</a>^ export
)
```

**F#**<br />
``` F#
abstract GetStatistics : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> 
override GetStatistics : 
        export : <a href="T_GSF_Historian_Exporters_Export">Export</a> -> <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> 
```

**JavaScript**<br />
``` JavaScript
function GetStatistics(export);
```


#### Parameters
&nbsp;<dl><dt>export</dt><dd>Type: <a href="T_GSF_Historian_Exporters_Export">GSF.Historian.Exporters.Export</a><br /><a href="T_GSF_Historian_Exporters_Export">Export</a> for which statistical values are to be calculated.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a><br />The calculated <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> from buffered data of the specified *export*.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_StatisticsExporter">StatisticsExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />