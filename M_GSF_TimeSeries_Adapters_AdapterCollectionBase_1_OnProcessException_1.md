# AdapterCollectionBase(*T*).OnProcessException Method (Exception)
 

**Note: This API is now obsolete.**

Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessException">ProcessException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
protected void OnProcessException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>
Protected Sub OnProcessException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)]
void OnProcessException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("Switch to using overload with MessageLevel parameter - this method may be removed from future builds.", 
	false)>]
member OnProcessException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnProcessException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Processing <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnProcessException">OnProcessException Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />