# RawDataExporter.GetBufferedData Method 
 

Returns a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> containing the buffered real-time time-series data.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> GetBufferedData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> exportName
)
```

**VB**<br />
``` VB
Protected Function GetBufferedData ( 
	exportName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ GetBufferedData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ exportName
)
```

**F#**<br />
``` F#
member GetBufferedData : 
        exportName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> 

```

**JavaScript**<br />
``` JavaScript
function GetBufferedData(exportName);
```


#### Parameters
&nbsp;<dl><dt>exportName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_Export_Name">Name</a> of the export whose buffered data is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> object if buffered data exists; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_RawDataExporter">RawDataExporter Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />