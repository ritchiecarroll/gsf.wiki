# DataListener.OnDataExtracted Method 
 

Raises the <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnDataExtracted(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> data
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDataExtracted ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnDataExtracted(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ data
)
```

**F#**<br />
``` F#
abstract OnDataExtracted : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
override OnDataExtracted : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDataExtracted(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />Extracted time-series data to send to <a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />