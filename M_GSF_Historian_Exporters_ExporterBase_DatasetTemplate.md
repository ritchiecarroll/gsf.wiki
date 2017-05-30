# ExporterBase.DatasetTemplate Method 
 

Returns a template <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> that can be used for storing time-series data in a tabular format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> DatasetTemplate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dataTableName
)
```

**VB**<br />
``` VB
Public Shared Function DatasetTemplate ( 
	dataTableName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ DatasetTemplate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dataTableName
)
```

**F#**<br />
``` F#
static member DatasetTemplate : 
        dataTableName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.ExporterBase.DatasetTemplate = function(dataTableName);
```


#### Parameters
&nbsp;<dl><dt>dataTableName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> that will be used for storing the time-series data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> object.

## Remarks

The returned <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> consists of two <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>s with the following structure:<br />

Table 1 is to be used for storing time-series data.
&nbsp;<table><tr><th>Column Name</th><th>Column Description</th></tr><tr><td>Instance</td><td>Historian instance providing the time-series data.</td></tr><tr><td>ID</td><td><a href="P_GSF_Historian_IDataPoint_HistorianID">HistorianID</a> of the time-series data.</td></tr><tr><td>Time</td><td><a href="P_GSF_Historian_IDataPoint_Time">Time</a> of the time-series data.</td></tr><tr><td>Value</td><td><a href="P_GSF_Historian_IDataPoint_Value">Value</a> of the time-series data.</td></tr><tr><td>Quality</td><td><a href="P_GSF_Historian_IDataPoint_Quality">Quality</a> of the time-series data.</td></tr></table>&nbsp;
Table 2 is to be used for providing information about Table 1.
&nbsp;<table><tr><th>Column Name</th><th>Column Description</th></tr><tr><td>RunTime</td><td><a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> (in UTC) when the data in Table 1 was populated.</td></tr><tr><td>RecordCount</td><td>Number of time-series data points in Table 1.</td></tr><tr><td>RefreshSchedule</td><td>Interval (in seconds) at which the data in Table 1 is to be refreshed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />