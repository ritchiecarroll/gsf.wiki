# DataListener.Data Property 
 

Gets the newest time-series data received by the <a href="T_GSF_Historian_DataListener">DataListener</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> Data { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
Public ReadOnly Property Data As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ Data {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
member Data : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_Data();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)

## Remarks
WARNING: Data is thread unsafe. Synchronized access is required.

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />