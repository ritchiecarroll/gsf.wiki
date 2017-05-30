# StatisticsExporter.Statistics.Calculate Method 
 

Calculates <a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics</a> from the provided *data* and clear the *data* when done.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Calculate(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> data,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filerClause
)
```

**VB**<br />
``` VB
Public Sub Calculate ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>,
	filerClause As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void Calculate(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ data, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filerClause
)
```

**F#**<br />
``` F#
member Calculate : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> * 
        filerClause : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Calculate(data, filerClause);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> containing buffered real-time time-series data.</dd><dt>filerClause</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Filter clause to be applied for limiting the data included in the calculation.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_StatisticsExporter_Statistics">StatisticsExporter.Statistics Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />